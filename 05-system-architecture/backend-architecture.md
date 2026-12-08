---
title: "معمارية الـ Backend"
project: "Smart Pharmacy"
document_id: "SP-05-004"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# معمارية الـ Backend

> **وصف الوثيقة:** تصف هذه الوثيقة بنية NestJS: الوحدات، الطبقات، المعاملات، المهام المجدولة، والتعامل مع الخدمات الخارجية.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. الوحدات (Modules)

| الوحدة | المسؤولية | الجداول الرئيسية |
|---|---|---|
| AuthModule | التحقق من Firebase ID Token، إنشاء المستخدم، الأدوار | users, user_roles |
| UsersModule | الملف الشخصي، العناوين، الأجهزة، الحذف | user_profiles, addresses, device_tokens |
| CatalogModule | الأدوية، التصنيفات، الشركات، البدائل، الأسعار، المراجعة | medicines, manufacturers, categories, … |
| SearchModule | البحث والتطبيع | (قراءة من الكتالوج) |
| PrescriptionsModule | الرفع، OCR، المطابقة | prescriptions, prescription_items |
| OrdersModule | السلة على الخادم عند الإرسال، الطلبات، الحالات | orders, order_items, order_status_history |
| PharmaciesModule | الصيدليات، الموظفون، ساعات العمل، النطاق | pharmacies, pharmacy_staff, pharmacy_hours |
| InventoryModule | المخزون، المواقع، الحركات، التنبيهات | inventory_items, storage_locations, inventory_movements |
| BillingModule | الباقات، الاشتراكات، الأكواد، دفتر الاستخدام | plans, subscriptions, activation_codes, usage_ledger |
| NotificationsModule | إرسال FCM وسجل الإشعارات | notifications |
| AdminModule | الإحصاءات، الإعدادات، التدقيق | app_settings, audit_logs |
| DataSourcesModule | الاستيراد CSV، (لاحقاً) الموصلات | data_sources, import_jobs |

## 2. الطبقات داخل كل وحدة

```mermaid
flowchart LR
    C["Controller<br/>DTO + Validation"] --> G["Guards<br/>Auth + RBAC + Scope"]
    G --> S["Service<br/>منطق العمل + المعاملات"]
    S --> RP["Repository / Prisma"]
    S --> AD["Adapters<br/>Vision, R2, FCM"]
```

- **التحقق من المدخلات:** class-validator على كل DTO.
- **الصلاحيات:** `@Roles()` + حارس نطاق الصيدلية `PharmacyScopeGuard`.
- **Adapters:** كل خدمة خارجية خلف واجهة (مثل `OcrProvider`) لتسهيل استبدالها واختبارها.

## 3. منطق خصم الاستخدامات (Billing)

```text
BEGIN
  SELECT ... FROM usage_counters WHERE user_id=$1 AND day=$today FOR UPDATE
  if used >= daily_limit(user) -> ROLLBACK, 402
  INSERT usage_ledger(status='RESERVED')
  UPDATE usage_counters SET used = used + 1
COMMIT
-- تنفيذ OCR
on success: UPDATE usage_ledger SET status='COMMITTED'
on failure: BEGIN; UPDATE usage_ledger SET status='REFUNDED'; UPDATE usage_counters SET used = used - 1; COMMIT
```

مهمة مجدولة كل 15 دقيقة تعيد أي حجز بقي RESERVED لأكثر من 10 دقائق.

## 4. واجهة مصادر البيانات القابلة للتوسع

```text
interface MedicineDataSource {
  key: string                      // 'manual' | 'csv' | 'company_x_api'
  fetch(since?: Date): AsyncIterable<RawMedicineRecord>
}
```

كل مصدر يكتب في جدول `medicine_staging` مع `data_source_id`، ثم يمر بطابور المراجعة قبل النسخ إلى `medicines`. إضافة مصدر جديد = تنفيذ الواجهة دون تعديل بقية النظام.

## 5. المهام المجدولة

| المهمة | التوقيت (Asia/Aden) | الغرض |
|---|---|---|
| low-stock-alerts | يومياً 08:00 | تنبيه الصيدليات بالأصناف تحت الحد الأدنى |
| expiry-alerts | يومياً 08:05 | أصناف تنتهي خلال 60 يوماً |
| prescription-retention | يومياً 03:00 | حذف صور الروشتات بعد مدة الاحتفاظ (BR-63) |
| refund-stale-reservations | كل 15 دقيقة | إعادة الحجوزات المعلقة |
| expire-subscriptions | يومياً 00:05 | إنهاء الاشتراكات المنتهية |
| db-backup | يومياً 02:00 | pg_dump مشفر إلى R2 |

## 6. معالجة الأخطاء والسجلات

- استجابات خطأ موحدة (انظر [نظرة عامة على API](../07-api-documentation/api-overview.md#4-صيغة-الأخطاء)).
- سجلات JSON عبر pino مع حذف الحقول الحساسة (التوكنات، نصوص الروشتات).

---

## الوثائق ذات الصلة

- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [التقنيات](../05-system-architecture/technology-stack.md)
- [مخطط المعمارية](../13-diagrams/system-architecture-diagram.md)
- [قاعدة البيانات](../06-database-design/database-design.md)
- [نظرة عامة على API](../07-api-documentation/api-overview.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
