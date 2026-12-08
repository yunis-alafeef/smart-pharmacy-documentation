---
title: "واجهات الطلبات والصيدليات والمخزون"
project: "Smart Pharmacy"
document_id: "SP-07-005"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# واجهات الطلبات والصيدليات والمخزون

> **وصف الوثيقة:** توثق هذه الوثيقة واجهات إنشاء الطلبات ومتابعتها ومعالجتها من الصيدلية، وإدارة الصيدليات والمخزون والمواقع، والإشعارات.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. واجهات العميل

| الطريقة | المسار | الصلاحية | الوصف |
|---|---|---|---|
| POST | `/v1/orders/quote` | CUSTOMER | التحقق من السلة: توفر، نطاق، ساعات، رسوم توصيل، حاجة لروشتة |
| POST | `/v1/orders` | CUSTOMER متحقق | إنشاء طلب |
| GET | `/v1/orders` | CUSTOMER | سجل الطلبات |
| GET | `/v1/orders/{id}` | المالك، صيدلية الطلب، ADMIN | تفاصيل وتاريخ الحالات |
| POST | `/v1/orders/{id}/cancel` | المالك | إلغاء قبل OUT_FOR_DELIVERY (BR-23) |
| POST | `/v1/orders/{id}/reorder` | المالك | إرجاع سلة جاهزة من طلب سابق |

**POST /v1/orders** — الطلب:

```json
{ "pharmacyId": "…", "addressId": "…", "prescriptionId": "…",
  "items": [ { "medicineId": "…", "quantity": 2 } ], "notes": "" }
```

قواعد التحقق في الخادم: BR-20 (روشتة لأصناف الوصفة)، BR-21 (منع المقيد)، BR-22 (النطاق والساعات)، BR-24 (صيدلية واحدة). عند النجاح تُحجز الكميات (حركة RESERVE).

## 2. واجهات الصيدلية

| الطريقة | المسار | الصلاحية | الوصف |
|---|---|---|---|
| GET | `/v1/pharmacies/{pid}/orders?status=` | PHARMACIST+ | طلبات الصيدلية |
| POST | `/v1/pharmacies/{pid}/orders/{id}/accept` | PHARMACIST+ | قبول (مع تعديل كميات اختياري) |
| POST | `/v1/pharmacies/{pid}/orders/{id}/reject` | PHARMACIST+ | رفض بسبب |
| POST | `/v1/pharmacies/{pid}/orders/{id}/status` | PHARMACIST+ | PREPARING / OUT_FOR_DELIVERY / DELIVERED / FAILED_DELIVERY |
| GET | `/v1/pharmacies/{pid}` | PHARMACY_MANAGER | الإعدادات |
| PATCH | `/v1/pharmacies/{pid}` | PHARMACY_MANAGER | النطاق، الساعات، إظهار المواقع |
| CRUD | `/v1/pharmacies/{pid}/staff` | PHARMACY_MANAGER | الموظفون |
| CRUD | `/v1/pharmacies/{pid}/locations` | PHARMACIST+ | مواقع التخزين |
| GET | `/v1/pharmacies/{pid}/locations/{id}/label` | PHARMACIST+ | ملصق للطباعة (رمز + QR) |
| GET | `/v1/pharmacies/{pid}/inventory?q=&locationId=&lowStock=&expiringDays=` | PHARMACIST+ | بحث المخزون مع المواقع |
| POST | `/v1/pharmacies/{pid}/inventory` | PHARMACIST+ | إضافة صنف (RECEIVE) |
| PATCH | `/v1/pharmacies/{pid}/inventory/{itemId}` | PHARMACIST+ | تعديل الحد الأدنى والسعر والانتهاء |
| POST | `/v1/pharmacies/{pid}/inventory/{itemId}/adjust` | PHARMACIST+ | تعديل كمية بسبب (ADJUST) |
| POST | `/v1/pharmacies/{pid}/inventory/{itemId}/transfer` | PHARMACIST+ | نقل إلى موقع آخر |
| GET | `/v1/pharmacies/{pid}/inventory/{itemId}/movements` | PHARMACIST+ | سجل الحركات |
| POST | `/v1/pharmacies/{pid}/imports/inventory` | PHARMACY_MANAGER | استيراد CSV |
| GET | `/v1/pharmacies/{pid}/stats` | PHARMACY_MANAGER | إحصاءات أساسية |
| CRUD | `/v1/admin/pharmacies` | ADMIN | إدارة الصيدليات والتحقق من الترخيص |
| GET | `/v1/admin/orders` | ADMIN | كل الطلبات |

**POST /…/transfer** — الطلب `{ "toLocationId": "…", "quantity": 10 }`. التفاصيل في [فهرس الرفوف](../09-pharmacy-management/shelf-mapping.md#4-نقل-دواء-من-رف-إلى-آخر).

## 3. أثر الحالات على المخزون

| الانتقال | حركة المخزون |
|---|---|
| إنشاء الطلب | RESERVE (زيادة reserved_quantity) |
| REJECTED / CANCELLED / FAILED_DELIVERY | RELEASE |
| DELIVERED | SELL (خصم quantity وreserved_quantity) |

## 4. رسوم التوصيل

تحددها الصيدلية في إعداداتها (مبلغ ثابت في MVP)؛ لا تحتسب المنصة عمولة في MVP.

## 5. الإشعارات

| الحدث | المستلم | النوع |
|---|---|---|
| طلب جديد | موظفو الصيدلية | NEW_ORDER |
| تغيّر الحالة | العميل | ORDER_STATUS |
| مخزون منخفض | مدير الصيدلية | LOW_STOCK |
| قرب الانتهاء | مدير الصيدلية | EXPIRY_SOON |
| انتهاء الاشتراك قريباً | العميل | SUBSCRIPTION_EXPIRING |

`GET /v1/notifications` و`POST /v1/notifications/{id}/read` لقائمة الإشعارات داخل التطبيق.

---

## الوثائق ذات الصلة

- [نظرة عامة على API](../07-api-documentation/api-overview.md)
- [معمارية Backend](../05-system-architecture/backend-architecture.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [إدارة الطلبات](../10-ecommerce-and-delivery/order-management.md)
- [المخزون](../09-pharmacy-management/medicine-inventory.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
