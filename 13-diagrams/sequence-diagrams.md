---
title: "مخططات التسلسل"
project: "Smart Pharmacy"
document_id: "SP-13-007"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# مخططات التسلسل

> **وصف الوثيقة:** تعرض هذه الوثيقة مخططات التسلسل لتسجيل المستخدم، وقراءة الروشتة، والبحث عن دواء، وإنشاء طلب.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. تسجيل المستخدم

```mermaid
sequenceDiagram
    actor U as المستخدم
    participant APP as التطبيق
    participant FB as Firebase Auth
    participant API as Backend
    participant DB as PostgreSQL
    U->>APP: الاسم، البريد، كلمة المرور، الموافقة على الشروط
    APP->>FB: createUserWithEmailAndPassword
    FB-->>APP: مستخدم + ID Token
    APP->>FB: sendEmailVerification
    APP->>API: POST /v1/auth/session
    API->>FB: verifyIdToken
    FB-->>API: uid, email, email_verified=false
    API->>DB: INSERT users, user_profiles, user_roles CUSTOMER
    API-->>APP: الملف الشخصي + الأدوار
    U->>FB: يفتح رابط التحقق من البريد
    APP->>FB: reload + getIdToken forceRefresh
    APP->>API: POST /v1/auth/session
    API->>DB: UPDATE users SET email_verified = true
    API-->>APP: متحقق
```

## 2. قراءة الروشتة

```mermaid
sequenceDiagram
    actor U as العميل
    participant APP as التطبيق
    participant API as Backend
    participant DB as PostgreSQL
    participant R2 as Cloudflare R2
    participant GV as Google Vision
    U->>APP: تصوير الروشتة
    APP->>APP: ضغط + تصحيح اتجاه + حذف EXIF
    APP->>API: POST /v1/prescriptions
    API->>DB: INSERT prescriptions UPLOADED
    API->>R2: إنشاء رابط PUT موقّع 5 دقائق
    API-->>APP: id + uploadUrl
    APP->>R2: PUT الصورة
    APP->>API: POST /v1/prescriptions/id/process
    API->>DB: BEGIN, قفل usage_counters, فحص الحد
    alt لا رصيد
        API-->>APP: 402 QUOTA_EXCEEDED
    else يوجد رصيد
        API->>DB: usage_ledger RESERVED, used+1, COMMIT
        API->>R2: قراءة الصورة
        API->>GV: DOCUMENT_TEXT_DETECTION
        alt نجاح
            GV-->>API: نص + ثقة الكلمات
            API->>DB: مطابقة pg_trgm مع medicines
            API->>DB: INSERT prescription_items + ledger COMMITTED
            API-->>APP: الأسطر بالحالات والثقة
            U->>APP: مراجعة وتعديل الأسطر
        else فشل أو لا نص
            API->>DB: ledger REFUNDED, used-1
            API-->>APP: خطأ + إعادة التصوير
        end
    end
```

## 3. البحث عن دواء

```mermaid
sequenceDiagram
    actor U as المستخدم
    participant APP as التطبيق
    participant LDB as SQLite محلي
    participant API as Backend
    participant DB as PostgreSQL
    U->>APP: يكتب 3 أحرف فأكثر
    APP->>APP: انتظار 300ms
    alt متصل
        APP->>API: GET /v1/medicines/search?q=
        API->>API: تطبيع النص العربي
        API->>DB: FTS + similarity WHERE status=PUBLISHED
        DB-->>API: نتائج مرتبة
        API-->>APP: النتائج
        U->>APP: يختار دواء
        APP->>API: GET /v1/medicines/id و availability
        API-->>APP: التفاصيل + التوفر
        APP->>LDB: حفظ مع synced_at
    else غير متصل
        APP->>LDB: بحث في البيانات المحلية
        LDB-->>APP: نتائج محلية
        APP-->>U: عرض مع شارة غير متصل
    end
```

## 4. إنشاء طلب

```mermaid
sequenceDiagram
    actor U as العميل
    participant APP as التطبيق
    participant API as Backend
    participant DB as PostgreSQL
    participant FCM as FCM
    actor PH as الصيدلي
    U->>APP: تأكيد السلة والعنوان
    APP->>API: POST /v1/orders/quote
    API->>DB: توفر، نطاق، ساعات، أصناف وصفة أو مقيدة
    API-->>APP: الملخص + requiresPrescription
    opt يحتاج وصفة
        U->>APP: إرفاق روشتة
    end
    APP->>API: POST /v1/orders
    API->>DB: BEGIN, قفل inventory_items
    alt مخالفة قاعدة أو نفاد
        API->>DB: ROLLBACK
        API-->>APP: 422 أو 409 مع السبب
    else سليم
        API->>DB: INSERT orders, order_items, status_history
        API->>DB: حركات RESERVE, COMMIT
        API->>FCM: NEW_ORDER لموظفي الصيدلية
        API-->>APP: الطلب PENDING أو PENDING_REVIEW
        FCM-->>PH: إشعار طلب جديد
        PH->>API: accept
        API->>FCM: ORDER_STATUS للعميل
        FCM-->>U: قبلت الصيدلية طلبك
    end
```

---

## الوثائق ذات الصلة

- [تحليل النظام](../04-system-analysis/system-analysis.md)
- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [قاعدة البيانات](../06-database-design/database-design.md)
- [حالات الاستخدام](../03-requirements-analysis/use-cases.md)
- [واجهات API](../07-api-documentation/api-overview.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
