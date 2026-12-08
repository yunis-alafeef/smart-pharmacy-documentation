---
title: "واجهات المصادقة والمستخدمين"
project: "Smart Pharmacy"
document_id: "SP-07-002"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# واجهات المصادقة والمستخدمين

> **وصف الوثيقة:** توثق هذه الوثيقة واجهات الجلسة والملف الشخصي والعناوين والأجهزة وحذف الحساب، وآلية التكامل مع Firebase Authentication.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. آلية المصادقة

```mermaid
sequenceDiagram
    participant App as التطبيق
    participant FB as Firebase Auth
    participant API as Backend
    App->>FB: signIn أو signUp
    FB-->>App: ID Token صالح ساعة + Refresh Token
    App->>API: POST /v1/auth/session مع Bearer ID Token
    API->>FB: التحقق من التوقيع والجمهور والانتهاء
    API->>API: upsert users + قراءة الأدوار
    API-->>App: ملف المستخدم والأدوار
```

لا يخزن الخادم كلمات مرور. التحقق من البريد واستعادة كلمة المرور تتم عبر Firebase.

## 2. الواجهات

| الطريقة | المسار | الصلاحية | الوصف |
|---|---|---|---|
| POST | `/v1/auth/session` | مسجل في Firebase | إنشاء/مزامنة المستخدم وإرجاع الأدوار |
| GET | `/v1/me` | مسجل | الملف الشخصي والأدوار والرصيد المختصر |
| PATCH | `/v1/me` | مسجل | تعديل الاسم واللغة |
| DELETE | `/v1/me` | مسجل | حذف الحساب (BR-62) |
| GET | `/v1/me/addresses` | مسجل | قائمة العناوين |
| POST | `/v1/me/addresses` | مسجل | إضافة عنوان |
| PATCH | `/v1/me/addresses/{id}` | مالك العنوان | تعديل |
| DELETE | `/v1/me/addresses/{id}` | مالك العنوان | حذف |
| POST | `/v1/devices` | مسجل | تسجيل رمز FCM |
| DELETE | `/v1/devices/{token}` | مسجل | إلغاء الرمز عند الخروج |
| GET | `/v1/admin/users` | ADMIN | بحث المستخدمين |
| PATCH | `/v1/admin/users/{id}` | ADMIN | تعليق/تفعيل، تعديل الأدوار |

## 3. أمثلة

**POST /v1/auth/session** — الاستجابة:

```json
{ "data": { "id": "0193…", "email": "user@example.com", "emailVerified": true,
  "roles": ["CUSTOMER"], "pharmacies": [], "locale": "ar" } }
```

**DELETE /v1/me** — الاستجابة `202 Accepted`؛ يُعطّل الحساب فوراً وتُحذف البيانات الصحية خلال 30 يوماً، ويُحذف حساب Firebase.

---

## الوثائق ذات الصلة

- [نظرة عامة على API](../07-api-documentation/api-overview.md)
- [معمارية Backend](../05-system-architecture/backend-architecture.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
