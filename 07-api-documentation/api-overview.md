---
title: "نظرة عامة على واجهات API"
project: "Smart Pharmacy"
document_id: "SP-07-001"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# نظرة عامة على واجهات API

> **وصف الوثيقة:** تحدد هذه الوثيقة اصطلاحات واجهات REST: العنوان، الإصدار، المصادقة، الترقيم، الأخطاء، وحدود المعدل، وفهرس الواجهات.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. الأساسيات

| البند | القيمة |
|---|---|
| النمط | REST + JSON |
| العنوان الأساسي | `https://api.<domain>/v1` |
| الإصدار | في المسار (`/v1`) |
| المصادقة | `Authorization: Bearer <Firebase ID Token>` |
| اللغة | ترويسة `Accept-Language: ar` أو `en` |
| التوثيق التلقائي | OpenAPI 3 عبر `@nestjs/swagger` على `/docs` (محمي في الإنتاج) |
| الترقيم | `?page=1&limit=20` (حد أقصى 50) مع `meta.total` |
| التواريخ | ISO 8601 بتوقيت UTC |

## 2. صيغة الاستجابة الناجحة

```json
{ "data": { }, "meta": { "page": 1, "limit": 20, "total": 134 } }
```

## 3. حدود المعدل

| النطاق | الحد |
|---|---|
| عام لكل مستخدم/IP | 60 طلباً في الدقيقة |
| البحث | 30 في الدقيقة |
| تفعيل الأكواد | 5 محاولات فاشلة ثم حظر 15 دقيقة |
| OCR | محكوم بالرصيد + 3 في الدقيقة |

## 4. صيغة الأخطاء

```json
{ "error": { "code": "QUOTA_EXCEEDED", "message": "انتهى رصيدك اليومي", "details": {} } }
```

| HTTP | الرمز | المعنى |
|---|---|---|
| 400 | VALIDATION_ERROR | مدخلات غير صالحة |
| 401 | UNAUTHENTICATED | توكن مفقود أو منتهٍ |
| 402 | QUOTA_EXCEEDED | لا رصيد لخدمة محتسبة |
| 403 | FORBIDDEN | لا صلاحية أو خارج نطاق الصيدلية |
| 403 | EMAIL_NOT_VERIFIED | البريد غير متحقق |
| 404 | NOT_FOUND | غير موجود |
| 409 | CONFLICT | تعارض (مخزون، كود مستخدم) |
| 422 | BUSINESS_RULE | مخالفة قاعدة عمل (مثل BR-20) |
| 429 | RATE_LIMITED | تجاوز الحد |
| 502 | UPSTREAM_ERROR | فشل خدمة خارجية (OCR) |

## 5. فهرس الواجهات

| المجموعة | الوثيقة |
|---|---|
| المصادقة والمستخدمون | [authentication-api.md](authentication-api.md) |
| الأدوية والبحث | [medicines-api.md](medicines-api.md) |
| الروشتات | [prescriptions-api.md](prescriptions-api.md) |
| الطلبات والصيدليات والمخزون | [orders-api.md](orders-api.md) |
| الاشتراكات والاستخدامات | [subscriptions-api.md](subscriptions-api.md) |

---

## الوثائق ذات الصلة

- [نظرة عامة على API](../07-api-documentation/api-overview.md)
- [معمارية Backend](../05-system-architecture/backend-architecture.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
