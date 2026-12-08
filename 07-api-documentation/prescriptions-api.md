---
title: "واجهات الروشتات"
project: "Smart Pharmacy"
document_id: "SP-07-004"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# واجهات الروشتات

> **وصف الوثيقة:** توثق هذه الوثيقة واجهات رفع الروشتة ومعالجتها بالـ OCR ومراجعة النتائج وحذفها.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. الواجهات

| الطريقة | المسار | الصلاحية | الوصف |
|---|---|---|---|
| POST | `/v1/prescriptions` | CUSTOMER متحقق | إنشاء سجل والحصول على رابط رفع موقّع (صالح 5 دقائق) |
| POST | `/v1/prescriptions/{id}/process` | المالك | تشغيل OCR (يخصم من الرصيد عند النجاح) |
| GET | `/v1/prescriptions` | المالك | سجل الروشتات |
| GET | `/v1/prescriptions/{id}` | المالك، صيدلية طلب مرفق، ADMIN | النتائج |
| GET | `/v1/prescriptions/{id}/image-url` | المالك، صيدلية طلب مرفق، ADMIN | رابط عرض موقّع 5 دقائق (يُسجل في التدقيق) |
| PATCH | `/v1/prescriptions/{id}/items/{itemId}` | المالك | تعديل سطر (state=USER_EDITED) |
| POST | `/v1/prescriptions/{id}/items` | المالك | إضافة سطر يدوياً |
| DELETE | `/v1/prescriptions/{id}/items/{itemId}` | المالك | حذف سطر |
| DELETE | `/v1/prescriptions/{id}` | المالك | حذف الروشتة وصورتها |

## 2. التدفق

1. `POST /v1/prescriptions` ← `{ id, uploadUrl, expiresAt }`.
2. رفع الصورة مباشرة إلى `uploadUrl` (PUT، `Content-Type: image/jpeg`، حد 4 MB بعد الضغط).
3. `POST /v1/prescriptions/{id}/process`.

## 3. استجابة المعالجة

```json
{ "data": {
  "id": "0193…", "status": "PROCESSED",
  "disclaimer": "نتيجة مساعدة ولا تغني عن مراجعة الصيدلي",
  "usage": { "usedToday": 3, "dailyLimit": 5 },
  "items": [
    { "id": "…", "lineText": "Amoxil 500mg caps", "state": "CONFIRMED", "confidence": 0.91,
      "match": { "medicineId": "…", "name": "Amoxil" }, "strengthText": "500mg", "formText": "caps",
      "candidates": [ { "medicineId": "…", "name": "Amoxil", "score": 0.91 } ] },
    { "id": "…", "lineText": "Augm… 1g", "state": "UNCERTAIN", "confidence": 0.62,
      "match": null, "candidates": [ { "medicineId": "…", "name": "Augmentin", "score": 0.62 } ] }
  ] } }
```

الأسماء أعلاه أمثلة لشكل البيانات فقط. لا يتضمن الرد أي حقل جرعة أو تكرار مستنتج (BR-01).

## 4. الأخطاء الخاصة

| الحالة | HTTP | الرمز | أثر الرصيد |
|---|---|---|---|
| لا رصيد | 402 | QUOTA_EXCEEDED | لا خصم |
| الصورة لم تُرفع | 409 | IMAGE_MISSING | لا خصم |
| فشل Google Vision | 502 | UPSTREAM_ERROR | إعادة الوحدة |
| لا نص مقروء | 200 | status=FAILED, reason=NO_TEXT | إعادة الوحدة |

---

## الوثائق ذات الصلة

- [نظرة عامة على API](../07-api-documentation/api-overview.md)
- [معمارية Backend](../05-system-architecture/backend-architecture.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [قراءة الروشتات](../08-ai-and-intelligence/prescription-ocr.md)
- [واجهات الاشتراكات](../07-api-documentation/subscriptions-api.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
