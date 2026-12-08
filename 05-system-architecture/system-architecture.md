---
title: "معمارية النظام"
project: "Smart Pharmacy"
document_id: "SP-05-001"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# معمارية النظام

> **وصف الوثيقة:** تصف هذه الوثيقة المعمارية العامة للنظام ونمطها والمكونات وتفاعلها والقرارات المعمارية الرئيسية (ADRs).
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. النمط المعماري

**Modular Monolith** في Backend واحد (NestJS) مقسم إلى وحدات (Modules) مستقلة منطقياً، مع قاعدة PostgreSQL واحدة. هذا النمط أنسب للـ MVP من الخدمات المصغرة (Microservices) لأنه أقل تكلفة تشغيل وأسهل صيانة لفريق من مهندسين، ويمكن فصل وحدة إلى خدمة مستقلة لاحقاً عند الحاجة.

## 2. المكونات

| المكون | التقنية | الاستضافة | المسؤولية |
|---|---|---|---|
| Mobile App | Flutter | المتاجر | واجهة العميل ووضع الصيدلي |
| Admin Panel | React + Vite (SPA) | Cloudflare Pages | الإدارة والصيدليات |
| API | NestJS (TypeScript) | Hetzner CX23 (Docker) | منطق العمل والصلاحيات |
| Database | PostgreSQL 16 + pg_trgm + unaccent | نفس الخادم (Docker volume) | البيانات |
| Reverse Proxy | Caddy | نفس الخادم | TLS تلقائي، ضغط، حدود معدل أولية |
| Object Storage | Cloudflare R2 | سحابي | صور الروشتات والأدوية والنسخ الاحتياطية |
| OCR | Google Cloud Vision | سحابي | استخراج النص |
| Identity | Firebase Authentication | سحابي | الهوية والتحقق |
| Push | Firebase Cloud Messaging | سحابي | الإشعارات |
| Jobs | مهام مجدولة داخل NestJS (@nestjs/schedule) | نفس الخادم | تنبيهات المخزون، حذف الصور، إعادة الرصيد |

## 3. المخطط

```mermaid
flowchart TB
    subgraph Clients["العملاء"]
        M["Flutter App<br/>SQLite محلي"]
        W["Admin Panel React"]
    end
    subgraph Edge["Cloudflare"]
        P["Pages: Admin static"]
        R2[("R2: صور + نسخ احتياطي")]
    end
    subgraph VPS["Hetzner CX23 - Docker Compose"]
        C["Caddy TLS"] --> API["NestJS API<br/>Modules"]
        API --> DB[("PostgreSQL 16")]
    end
    subgraph Google["Google / Firebase"]
        FA["Firebase Auth"]
        FCM["FCM"]
        GV["Cloud Vision OCR"]
    end
    M -->|HTTPS| C
    W --> P
    W -->|HTTPS| C
    M -->|"رفع برابط موقّع"| R2
    M --> FA
    W --> FA
    API -->|"تحقق ID Token"| FA
    API --> FCM
    API --> GV
    API -->|"روابط موقعة"| R2
    FCM --> M
```

## 4. القرارات المعمارية (ADR)

| الرمز | القرار | البدائل المرفوضة | السبب |
|---|---|---|---|
| ADR-01 | Modular Monolith | Microservices | تكلفة وتعقيد أقل للـ MVP |
| ADR-02 | Flutter | تطبيقان أصليان، React Native | قاعدة كود واحدة بأداء جيد ودعم RTL ممتاز؛ مطلوب في وثيقة المشروع |
| ADR-03 | NestJS بدل FastAPI | FastAPI | لغة واحدة (TypeScript) مع لوحة React تقلل الجهد؛ بنية Modules وحقن اعتماديات مناسبة للصيانة |
| ADR-04 | PostgreSQL ذاتي الاستضافة في MVP | Supabase/خدمة مُدارة | أوفر بنحو الثلثين في البداية (R-02، R-03) مع نسخ احتياطي مزدوج |
| ADR-05 | Firebase Auth | مصادقة مبنية يدوياً | تحقق البريد واستعادة كلمة المرور وGoogle/Apple جاهزة ومجانية (R-10)، يوفر وقت تطوير |
| ADR-06 | رفع الصور مباشرة إلى R2 بروابط موقعة | الرفع عبر الخادم | تخفيف حمل الخادم والنطاق الترددي؛ الخروج من R2 مجاني (R-09) |
| ADR-07 | بحث PostgreSQL | Elasticsearch/Meilisearch | كافٍ حتى عشرات الآلاف من الأصناف دون خادم إضافي |
| ADR-08 | لا AI توليدي في MVP | AI لتحليل الروشتة | التكلفة والمخاطر؛ المطابقة النصية تحقق الهدف الأساسي |
| ADR-09 | لوحة React SPA بدل Next.js | Next.js | لا حاجة لـ SEO أو SSR؛ استضافة ثابتة مجانية |

## 5. الخصائص النوعية

- **الأمان:** TLS، RBAC من الخادم، Bucket خاص، تدقيق. انظر [خطة الأمان](../11-security-and-privacy/security-plan.md).
- **الأداء:** فهارس GIN، تخزين مؤقت للتصنيفات في الذاكرة، ضغط الصور.
- **التوسع:** API عديم الحالة. انظر [خطة تكاليف التوسع](../02-costs-and-operations/scaling-cost-plan.md).

---

## الوثائق ذات الصلة

- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [التقنيات](../05-system-architecture/technology-stack.md)
- [مخطط المعمارية](../13-diagrams/system-architecture-diagram.md)
- [معمارية Backend](../05-system-architecture/backend-architecture.md)
- [معمارية الهاتف](../05-system-architecture/mobile-architecture.md)
- [معمارية النشر](../05-system-architecture/deployment-architecture.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
