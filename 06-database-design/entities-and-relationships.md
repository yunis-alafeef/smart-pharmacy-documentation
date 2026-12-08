---
title: "الكيانات والعلاقات"
project: "Smart Pharmacy"
document_id: "SP-06-002"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# الكيانات والعلاقات

> **وصف الوثيقة:** تشرح هذه الوثيقة الكيانات الرئيسية وعلاقاتها وتعدديتها والقرارات التصميمية الخاصة بكل علاقة.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. العلاقات الرئيسية

| الكيان أ | العلاقة | الكيان ب | التعددية | ملاحظة |
|---|---|---|---|---|
| users | يملك | user_roles | 1 : N | مستخدم بعدة أدوار |
| users | يملك | addresses | 1 : N | |
| users | يعمل في | pharmacies عبر pharmacy_staff | N : M | الدور داخل الصيدلية في pharmacy_staff |
| manufacturers | تصنع | medicines | 1 : N | BR-18 |
| dosage_forms | شكل | medicines | 1 : N | BR-18 |
| medicines | تحتوي | active_ingredients عبر medicine_ingredients | N : M | مع التركيز لكل مادة |
| medicines | تنتمي | categories | N : 1 | القسم |
| medicines | تصنف | therapeutic_classes | N : 1 | هرمي |
| medicines | تُستخدم لـ | indications عبر medicine_indications | N : M | |
| medicines | بديل لـ | medicines عبر medicine_alternatives | N : M (ذاتية) | يتطلب approved_by (BR-15) |
| medicines | لها | medicine_prices | 1 : N | لكل سعر data_source (BR-16) |
| pharmacies | تملك | storage_locations | 1 : N | هرمي بـ parent_id |
| pharmacies | تخزن | inventory_items | 1 : N | |
| inventory_items | في | storage_locations | N : 1 | BR-40 |
| inventory_items | مرتبط بـ | medicines | N : 1 | |
| inventory_items | لها | inventory_movements | 1 : N | BR-41 |
| users | يرفع | prescriptions | 1 : N | |
| prescriptions | تحتوي | prescription_items | 1 : N | مع matched_medicine_id اختياري |
| users | ينشئ | orders | 1 : N | |
| pharmacies | تستقبل | orders | 1 : N | BR-24 |
| orders | تحتوي | order_items | 1 : N | |
| orders | ترفق | prescriptions | N : 1 اختياري | |
| orders | لها | order_status_history | 1 : N | |
| plans | تحدد | subscriptions | 1 : N | |
| users | يملك | subscriptions | 1 : N | نشط واحد في وقت واحد |
| activation_codes | تُنشئ | subscriptions | 1 : 0..1 | BR-12 |
| users | لديه | usage_counters / usage_ledger | 1 : N | |

## 2. هيكل مواقع التخزين

`storage_locations` جدول ذاتي الارتباط:

```mermaid
flowchart TB
    S["SECTION: A - أدوية القلب"] --> U1["SHELF: A-03"]
    S --> U2["FRIDGE: A-F1"]
    U1 --> B1["BIN: A-03-1"]
    U1 --> B2["BIN: A-03-2"]
    U2 --> B3["BIN: A-F1-1"]
```

الأنواع: SECTION، SHELF، CABINET، FRIDGE، DRAWER، BIN. يُربط المخزون عادة بأدنى مستوى (BIN أو SHELF).

## 3. قرارات تصميمية

- **فصل السعر عن الدواء:** لأن السعر يتغير ويتعدد مصدره؛ نحتفظ بالتاريخ.
- **فصل المخزون عن الموقع:** نفس الدواء في مواقع متعددة ودفعات بتواريخ انتهاء مختلفة.
- **دفتر الاستخدام (ledger) + عداد يومي:** العداد للسرعة، والدفتر للتدقيق والاسترجاع.
- **staging للبيانات المستوردة:** لا يُكتب مصدر خارجي في الجداول المنشورة مباشرة (BR-19).

---

## الوثائق ذات الصلة

- [تصميم قاعدة البيانات](../06-database-design/database-design.md)
- [الكيانات والعلاقات](../06-database-design/entities-and-relationships.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [مخطط ERD](../13-diagrams/erd-diagram.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
