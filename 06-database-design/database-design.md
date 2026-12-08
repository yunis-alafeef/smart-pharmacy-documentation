---
title: "تصميم قاعدة البيانات"
project: "Smart Pharmacy"
document_id: "SP-06-001"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# تصميم قاعدة البيانات

> **وصف الوثيقة:** تصف هذه الوثيقة مبادئ تصميم قاعدة بيانات PostgreSQL، والمجالات، والفهارس، واستراتيجيات البحث والسلامة والأداء.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. المبادئ

- **محرك واحد:** PostgreSQL 16 لكل البيانات في MVP.
- **المعرفات:** UUID v7 (مرتبة زمنياً) لكل الجداول.
- **التوقيت:** `timestamptz` بتوقيت UTC، والعرض بتوقيت Asia/Aden.
- **الحذف:** منطقي (`deleted_at`) للأدوية والصيدليات والمستخدمين؛ فعلي لصور الروشتات وفق مدة الاحتفاظ.
- **التدقيق:** `created_at`، `updated_at`، و`audit_logs` للعمليات الحساسة.
- **النقود:** `numeric(12,2)` مع عمود `currency` (افتراضياً YER).
- **التسمية:** snake_case بالإنجليزية، جداول بصيغة الجمع.

## 2. المجالات (Domains) والجداول

| المجال | الجداول |
|---|---|
| الهوية | users, user_roles, user_profiles, addresses, device_tokens |
| الكتالوج | medicines, active_ingredients, medicine_ingredients, manufacturers, categories, therapeutic_classes, dosage_forms, indications, medicine_indications, medicine_alternatives, medicine_prices, data_sources, medicine_staging |
| الصيدليات | pharmacies, pharmacy_staff, pharmacy_hours |
| المخزون والمواقع | storage_locations, inventory_items, inventory_movements |
| الروشتات | prescriptions, prescription_items |
| الطلبات | orders, order_items, order_status_history |
| الفوترة | plans, subscriptions, activation_codes, usage_counters, usage_ledger |
| أخرى | favorites, notifications, app_settings, audit_logs, import_jobs |

المخطط الكامل في [ERD](../13-diagrams/erd-diagram.md)، والتفاصيل في [قاموس البيانات](data-dictionary.md).

## 3. البحث

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS unaccent;

-- عمود نصي مطبّع يُحدّث عبر trigger
-- search_text = normalize_ar(trade_name_ar || ' ' || trade_name_en || ' ' || scientific_names || ' ' || manufacturer_name)
CREATE INDEX idx_medicines_search_trgm ON medicines USING gin (search_text gin_trgm_ops);
CREATE INDEX idx_medicines_search_fts  ON medicines USING gin (search_vector);
```

دالة `normalize_ar` توحد: (أ، إ، آ ← ا)، (ة ← ه)، (ى ← ي)، وتحذف التشكيل والتطويل. هذا جزء توثيقي للتصميم وليس كوداً للتطبيق.

## 4. الفهارس الرئيسية

| الجدول | الفهرس | الغرض |
|---|---|---|
| medicines | GIN على search_text وsearch_vector | البحث |
| medicines | (status) جزئي WHERE status='PUBLISHED' | تصفية المنشور |
| inventory_items | (pharmacy_id, medicine_id) | التوفر |
| inventory_items | (pharmacy_id, location_id) | محتوى الموقع |
| orders | (pharmacy_id, status, created_at) | لوحة الصيدلية |
| orders | (customer_id, created_at) | سجل العميل |
| usage_counters | UNIQUE (user_id, day) | الرصيد اليومي |
| activation_codes | UNIQUE (code_hash) | التفعيل |
| storage_locations | UNIQUE (pharmacy_id, code) | رمز الموقع |

## 5. السلامة والقيود

- `CHECK (quantity >= 0)` في inventory_items.
- `CHECK (confidence BETWEEN 0 AND 1)` في prescription_items.
- مفاتيح أجنبية مع `ON DELETE RESTRICT` افتراضياً.
- التزامن: `SELECT ... FOR UPDATE` عند حجز المخزون والرصيد.

## 6. حجم البيانات المتوقع (السيناريو 1)

| الجدول | سجلات متوقعة بعد سنة | ملاحظة |
|---|---|---|
| medicines | 5,000 – 15,000 | يعتمد على تغطية الكتالوج |
| inventory_items | 3 صيدليات × 3,000 | |
| orders | ≈ 1,800 | 150 شهرياً |
| prescriptions | ≈ 3,600 | 300 شهرياً |
| usage_ledger | ≈ 3,600 | |

الحجم الكلي المتوقع أقل من 1 GB، أي ضمن قرص الخادم (40 GB) بهامش كبير.

---

## الوثائق ذات الصلة

- [تصميم قاعدة البيانات](../06-database-design/database-design.md)
- [الكيانات والعلاقات](../06-database-design/entities-and-relationships.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [مخطط ERD](../13-diagrams/erd-diagram.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
