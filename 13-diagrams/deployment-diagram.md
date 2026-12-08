---
title: "مخطط النشر (Deployment Architecture)"
project: "Smart Pharmacy"
document_id: "SP-13-006"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# مخطط النشر (Deployment Architecture)

> **وصف الوثيقة:** يعرض هذا المخطط العقد الفيزيائية والسحابية التي يُنشر عليها النظام في MVP والاتصالات والمنافذ.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

```mermaid
flowchart TB
    subgraph Devices["أجهزة المستخدمين"]
        AND["Android 8+<br/>APK/AAB من Google Play"]
        IOS["iOS 15+<br/>من App Store"]
        BR["متصفح<br/>لوحة الإدارة"]
    end
    subgraph CFN["Cloudflare"]
        DNS["DNS + Registrar"]
        PAGES["Pages: admin.domain"]
        R2B[("R2 Buckets<br/>prescriptions - خاص<br/>media - عام<br/>backups - خاص")]
    end
    subgraph HZ["Hetzner Cloud - ألمانيا<br/>CX23: 2 vCPU, 4GB, 40GB NVMe"]
        subgraph DOCKER["Docker Compose"]
            CADDY["caddy :80 :443"]
            API["api :3000<br/>NestJS"]
            PG[("postgres :5432<br/>شبكة داخلية")]
            BAK["backup-cron"]
        end
        HBK["Hetzner Backups"]
    end
    subgraph GCP["Google"]
        FBAUTH["Firebase Auth"]
        FCMS["FCM"]
        GVIS["Cloud Vision API"]
    end
    subgraph CI["GitHub"]
        GHA["Actions"]
        GHCR["Container Registry"]
    end
    AND & IOS -->|"HTTPS 443 api.domain"| CADDY
    BR -->|HTTPS| PAGES
    BR -->|"HTTPS api.domain"| CADDY
    AND & IOS -->|"PUT موقّع"| R2B
    CADDY --> API --> PG
    BAK --> PG
    BAK -->|"S3 API"| R2B
    API -->|HTTPS| FBAUTH & FCMS & GVIS
    API -->|"S3 API"| R2B
    GHA --> GHCR -->|"docker pull عبر SSH"| DOCKER
    GHA --> PAGES
    HZ -.-> HBK
```

| العقدة | المواصفات | التكلفة الشهرية |
|---|---|---|
| Hetzner CX23 | 2 vCPU، 4 GB، 40 GB، 20 TB | 5.49 يورو + 20% نسخ احتياطي (R-03) |
| Cloudflare Pages / R2 / DNS | – | 0 ضمن الحصص (R-09، R-14) |
| Firebase / FCM | – | 0 (R-10) |
| Cloud Vision | – | 0 حتى 1,000 وحدة (R-01) |

---

## الوثائق ذات الصلة

- [تحليل النظام](../04-system-analysis/system-analysis.md)
- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [قاعدة البيانات](../06-database-design/database-design.md)
- [معمارية النشر](../05-system-architecture/deployment-architecture.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
