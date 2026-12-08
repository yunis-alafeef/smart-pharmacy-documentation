---
title: "معمارية النشر"
project: "Smart Pharmacy"
document_id: "SP-05-005"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# معمارية النشر

> **وصف الوثيقة:** تصف هذه الوثيقة بيئات التشغيل ومكونات النشر على الخادم والشبكة والنسخ الاحتياطي ومسار CI/CD.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. البيئات

| البيئة | الاستضافة | الغرض |
|---|---|---|
| Development | أجهزة المطورين + Docker Compose | التطوير |
| Staging | نفس خادم الإنتاج بحاويات منفصلة وقاعدة منفصلة، أو مؤقتاً على جهاز محلي | الاختبار قبل النشر |
| Production | Hetzner CX23 | التشغيل |

تشغيل Staging على نفس الخادم مقبول في MVP لتوفير التكلفة، مع حدود موارد للحاويات؛ يُفصل في المرحلة الثانية.

## 2. مكونات الخادم

```mermaid
flowchart TB
    subgraph Host["Hetzner CX23 - Ubuntu LTS"]
        FW["Firewall: 22 من IP محدد، 80، 443 فقط"]
        subgraph DC["Docker Compose"]
            CADDY["caddy:443/80"]
            API1["api:3000"]
            PG[("postgres:5432 - شبكة داخلية فقط")]
            BK["backup cron: pg_dump + age encrypt"]
        end
    end
    CADDY --> API1 --> PG
    BK --> PG
    BK -->|"rclone"| R2[("Cloudflare R2: backups bucket")]
```

## 3. النسخ الاحتياطي والاستعادة

| الطبقة | الآلية | الاحتفاظ |
|---|---|---|
| الخادم كاملاً | Hetzner Backups (+20%) | وفق سياسة Hetzner |
| قاعدة البيانات | pg_dump يومي مشفر بـ age إلى R2 | 30 يومياً + 12 شهرياً |
| الصور | R2 (متينة ومستقلة عن الخادم) | وفق BR-63 |

تمرين استعادة شهري على جهاز محلي للتأكد من صلاحية النسخ (NFR-06).

## 4. CI/CD

```mermaid
flowchart LR
    G["GitHub push"] --> A["GitHub Actions: lint + test"]
    A --> B["Build Docker image"]
    B --> REG["GHCR"]
    REG --> D["SSH deploy: docker compose pull && up -d"]
    G --> P["Cloudflare Pages: build admin"]
    G --> F["Flutter build: APK/AAB + IPA"]
```

- ترحيلات قاعدة البيانات تُنفذ تلقائياً قبل تشغيل النسخة الجديدة (`prisma migrate deploy`).
- بناء iOS يحتاج macOS؛ يمكن استخدام خدمات CI بخطة مجانية محدودة أو جهاز Mac متاح (يحتاج تحقق من الحدود عند التنفيذ).

## 5. الأسرار

- متغيرات البيئة في ملف `.env` على الخادم بصلاحيات 600، ولا تُرفع إلى Git.
- مفاتيح Google Cloud بحساب خدمة (Service Account) بأقل صلاحية (Vision فقط).
- مفاتيح R2 محصورة في Buckets محددة.

مخطط النشر الكامل في [Deployment Diagram](../13-diagrams/deployment-diagram.md).

---

## الوثائق ذات الصلة

- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [التقنيات](../05-system-architecture/technology-stack.md)
- [مخطط المعمارية](../13-diagrams/system-architecture-diagram.md)
- [خطة النشر](../12-implementation/deployment-plan.md)
- [مخطط النشر](../13-diagrams/deployment-diagram.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
