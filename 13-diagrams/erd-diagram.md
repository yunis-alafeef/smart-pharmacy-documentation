---
title: "مخطط الكيانات والعلاقات (ERD)"
project: "Smart Pharmacy"
document_id: "SP-13-004"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# مخطط الكيانات والعلاقات (ERD)

> **وصف الوثيقة:** يعرض هذا المخطط جداول قاعدة البيانات وعلاقاتها كما في قاموس البيانات.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. الهوية والكتالوج

```mermaid
erDiagram
    users ||--o{ user_roles : has
    users ||--o| user_profiles : has
    users ||--o{ addresses : owns
    users ||--o{ device_tokens : registers
    users ||--o{ favorites : saves
    manufacturers ||--o{ medicines : makes
    dosage_forms ||--o{ medicines : shapes
    categories ||--o{ medicines : groups
    therapeutic_classes ||--o{ medicines : classifies
    therapeutic_classes ||--o{ therapeutic_classes : parent
    medicines ||--o{ medicine_ingredients : contains
    active_ingredients ||--o{ medicine_ingredients : in
    medicines ||--o{ medicine_indications : for
    indications ||--o{ medicine_indications : of
    medicines ||--o{ medicine_alternatives : has
    medicines ||--o{ medicine_prices : priced
    data_sources ||--o{ medicine_prices : sources
    data_sources ||--o{ medicine_staging : feeds
    medicines ||--o{ favorites : in

    users {
        uuid id PK
        string firebase_uid UK
        string email UK
        boolean email_verified
        string status
    }
    medicines {
        uuid id PK
        string trade_name_en
        string trade_name_ar
        uuid manufacturer_id FK
        uuid dosage_form_id FK
        uuid category_id FK
        boolean requires_prescription
        boolean controlled
        string status
    }
    medicine_prices {
        uuid id PK
        uuid medicine_id FK
        decimal price
        uuid data_source_id FK
        date effective_date
    }
    medicine_alternatives {
        uuid medicine_id FK
        uuid alternative_id FK
        string basis
        uuid approved_by FK
    }
```

## 2. الصيدليات والمخزون والطلبات

```mermaid
erDiagram
    pharmacies ||--o{ pharmacy_staff : employs
    users ||--o{ pharmacy_staff : works
    pharmacies ||--o{ pharmacy_hours : opens
    pharmacies ||--o{ storage_locations : has
    storage_locations ||--o{ storage_locations : parent
    pharmacies ||--o{ inventory_items : stocks
    medicines ||--o{ inventory_items : stocked
    storage_locations ||--o{ inventory_items : holds
    inventory_items ||--o{ inventory_movements : logs
    users ||--o{ prescriptions : uploads
    prescriptions ||--o{ prescription_items : lines
    medicines |o--o{ prescription_items : matches
    users ||--o{ orders : places
    pharmacies ||--o{ orders : receives
    addresses ||--o{ orders : ships
    prescriptions |o--o{ orders : attached
    orders ||--o{ order_items : contains
    medicines ||--o{ order_items : ordered
    orders ||--o{ order_status_history : tracks

    storage_locations {
        uuid id PK
        uuid pharmacy_id FK
        uuid parent_id FK
        string type
        string code
    }
    inventory_items {
        uuid id PK
        uuid pharmacy_id FK
        uuid medicine_id FK
        uuid location_id FK
        date expiry_date
        int quantity
        int reserved_quantity
        int min_quantity
    }
    inventory_movements {
        uuid id PK
        uuid inventory_item_id FK
        string type
        int quantity
        uuid performed_by FK
    }
    prescription_items {
        uuid id PK
        uuid prescription_id FK
        string line_text
        uuid matched_medicine_id FK
        decimal confidence
        string state
    }
    orders {
        uuid id PK
        uuid customer_id FK
        uuid pharmacy_id FK
        uuid prescription_id FK
        string status
        decimal total
    }
```

## 3. الفوترة والتشغيل

```mermaid
erDiagram
    plans ||--o{ subscriptions : defines
    plans ||--o{ activation_codes : grants
    users ||--o{ subscriptions : holds
    activation_codes |o--o| subscriptions : creates
    users ||--o{ usage_counters : counts
    users ||--o{ usage_ledger : records
    users ||--o{ notifications : receives
    users ||--o{ audit_logs : acts
    import_jobs ||--o{ medicine_staging : produces

    plans {
        uuid id PK
        string code UK
        int daily_limit
        int duration_days
    }
    activation_codes {
        uuid id PK
        string code_hash UK
        uuid plan_id FK
        string status
        timestamp expires_at
    }
    usage_ledger {
        uuid id PK
        uuid user_id FK
        string service
        string status
        uuid reference_id
    }
```

الأعمدة الكاملة في [قاموس البيانات](../06-database-design/data-dictionary.md).

---

## الوثائق ذات الصلة

- [تحليل النظام](../04-system-analysis/system-analysis.md)
- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [قاعدة البيانات](../06-database-design/database-design.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
