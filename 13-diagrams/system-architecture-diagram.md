---
title: "مخطط معمارية النظام"
project: "Smart Pharmacy"
document_id: "SP-13-005"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# مخطط معمارية النظام

> **وصف الوثيقة:** يعرض هذا المخطط مكونات النظام وطبقاته والاتصالات بينها، بما يطابق معمارية النظام ووحدات الـ Backend.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

```mermaid
flowchart TB
    subgraph Presentation["طبقة العرض"]
        MA["Flutter App<br/>Riverpod + drift SQLite"]
        AP["Admin Panel<br/>React + Vite"]
    end
    subgraph Gateway["طبقة البوابة"]
        CF["Cloudflare Pages + DNS"]
        CD["Caddy: TLS + Rate limit"]
    end
    subgraph App["طبقة التطبيق - NestJS Modular Monolith"]
        AU["Auth / Users"]
        CA["Catalog / Search"]
        PR["Prescriptions"]
        OR["Orders"]
        PHM["Pharmacies / Inventory"]
        BI["Billing"]
        NO["Notifications"]
        ADM["Admin / DataSources"]
        JB["Scheduled Jobs"]
    end
    subgraph Data["طبقة البيانات"]
        PG[("PostgreSQL 16<br/>pg_trgm + FTS")]
        OBJ[("Cloudflare R2")]
    end
    subgraph External["خدمات خارجية"]
        FBA["Firebase Auth"]
        FCM["FCM"]
        VIS["Cloud Vision"]
        LLM["Gemini - المرحلة 2"]
    end
    MA --> CD
    AP --> CF
    AP --> CD
    CD --> AU & CA & PR & OR & PHM & BI & ADM
    PR --> BI
    OR --> PHM
    OR --> NO
    PHM --> NO
    JB --> PHM & BI & PR
    AU & CA & PR & OR & PHM & BI & NO & ADM --> PG
    PR --> OBJ
    ADM --> OBJ
    AU --> FBA
    NO --> FCM
    PR --> VIS
    PR -.-> LLM
```

---

## الوثائق ذات الصلة

- [تحليل النظام](../04-system-analysis/system-analysis.md)
- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [قاعدة البيانات](../06-database-design/database-design.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
