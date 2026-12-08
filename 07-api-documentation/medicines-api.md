---
title: "واجهات الأدوية والبحث"
project: "Smart Pharmacy"
document_id: "SP-07-003"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# واجهات الأدوية والبحث

> **وصف الوثيقة:** توثق هذه الوثيقة واجهات البحث وتفاصيل الدواء والتصنيفات والتوفر وإدارة الكتالوج والمراجعة والاستيراد.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. الواجهات العامة

| الطريقة | المسار | الصلاحية | الوصف |
|---|---|---|---|
| GET | `/v1/medicines/search?q=&category=&manufacturer=&form=&class=&indication=` | عام | البحث |
| GET | `/v1/medicines/{id}` | عام | تفاصيل الدواء |
| GET | `/v1/medicines/{id}/availability?lat=&lng=` | عام | الصيدليات المتوفر لديها مرتبة بالمسافة |
| GET | `/v1/medicines/{id}/alternatives` | عام | البدائل المراجعة فقط |
| GET | `/v1/catalog/categories` | عام | الأقسام |
| GET | `/v1/catalog/manufacturers` | عام | الشركات |
| GET | `/v1/catalog/dosage-forms` | عام | الأشكال |
| GET | `/v1/catalog/therapeutic-classes` | عام | التصنيف الهرمي |
| GET | `/v1/catalog/indications` | عام | الدواعي |
| GET | `/v1/me/favorites` | مسجل | المفضلة |
| PUT | `/v1/me/favorites/{medicineId}` | مسجل | إضافة |
| DELETE | `/v1/me/favorites/{medicineId}` | مسجل | إزالة |
| GET | `/v1/pharmacies/nearby?lat=&lng=` | عام | أقرب الصيدليات النشطة |

## 2. واجهات الإدارة

| الطريقة | المسار | الصلاحية | الوصف |
|---|---|---|---|
| POST | `/v1/admin/medicines` | DATA_REVIEWER, ADMIN | إنشاء مسودة |
| PATCH | `/v1/admin/medicines/{id}` | DATA_REVIEWER, ADMIN | تعديل |
| POST | `/v1/admin/medicines/{id}/submit` | DATA_REVIEWER, ADMIN | إرسال للمراجعة |
| POST | `/v1/admin/medicines/{id}/publish` | DATA_REVIEWER, ADMIN | نشر |
| POST | `/v1/admin/medicines/{id}/reject` | DATA_REVIEWER, ADMIN | إعادة مع ملاحظة |
| DELETE | `/v1/admin/medicines/{id}` | ADMIN | حذف منطقي |
| POST | `/v1/admin/medicines/{id}/prices` | DATA_REVIEWER, ADMIN | إضافة سعر بمصدر |
| POST | `/v1/admin/medicines/{id}/alternatives` | DATA_REVIEWER | اعتماد بديل |
| POST | `/v1/admin/medicines/{id}/image-upload-url` | DATA_REVIEWER, ADMIN | رابط رفع صورة |
| POST | `/v1/admin/imports/medicines` | DATA_REVIEWER, ADMIN | استيراد CSV |
| GET | `/v1/admin/imports/{id}` | DATA_REVIEWER, ADMIN | حالة وتقرير الاستيراد |
| CRUD | `/v1/admin/catalog/{type}` | ADMIN | إدارة التصنيفات والشركات |
| CRUD | `/v1/admin/data-sources` | ADMIN | إدارة مصادر البيانات |

## 3. مثال البحث

`GET /v1/medicines/search?q=بنادول&limit=2`

```json
{ "data": [
  { "id": "0193…", "tradeNameAr": "بنادول", "tradeNameEn": "Panadol",
    "strength": "500 mg", "form": "أقراص", "manufacturer": "…",
    "requiresPrescription": false, "controlled": false, "score": 0.92 }
], "meta": { "page": 1, "limit": 2, "total": 7 } }
```

البيانات أعلاه توضيحية لشكل الاستجابة فقط وليست معلومات دوائية.

## 4. تفاصيل الدواء

تُعيد الواجهة الحقول المتوفرة فقط، وكل سعر بالشكل:

```json
{ "averagePrice": { "value": 0, "currency": "YER", "source": "اسم المصدر", "updatedAt": "2026-12-01" } }
```

الحقول التحذيرية تتضمن `source` إلزامياً (BR-17). عند طلب مستخدم بدور صيدلي لصيدلية، تُضاف `locations: [{code, quantity}]` في التوفر.

## 5. قالب CSV للاستيراد

`trade_name_en, trade_name_ar, manufacturer, dosage_form_code, strength_text, pack_size, ingredients(name:value:unit;…), category, requires_prescription, price, price_source, price_date`

---

## الوثائق ذات الصلة

- [نظرة عامة على API](../07-api-documentation/api-overview.md)
- [معمارية Backend](../05-system-architecture/backend-architecture.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [البحث الذكي](../08-ai-and-intelligence/smart-search.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
