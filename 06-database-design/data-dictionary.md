---
title: "قاموس البيانات"
project: "Smart Pharmacy"
document_id: "SP-06-003"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# قاموس البيانات

> **وصف الوثيقة:** يوثق هذا القاموس جميع الجداول والأعمدة وأنواعها وقيودها كما في مخطط ERD.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. اصطلاحات

كل جدول يحتوي `id uuid PK` و`created_at`/`updated_at` ما لم يُذكر غير ذلك. الأعمدة الموحدة مذكورة في أول جدول فقط ومحذوفة من البقية لتجنب التكرار، باستثناء ما يلزم.

## 2. الجداول

### users

المستخدمون المرتبطون بهوية Firebase.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| firebase_uid | varchar(128) | UNIQUE NOT NULL | معرف Firebase |
| email | varchar(255) | UNIQUE | البريد |
| email_verified | boolean | NOT NULL DEFAULT false | حالة التحقق |
| phone | varchar(20) | NULL | اختياري |
| status | enum(ACTIVE,SUSPENDED,DELETED) | NOT NULL | الحالة |
| locale | varchar(5) | DEFAULT 'ar' | اللغة |
| deleted_at | timestamptz | NULL | حذف منطقي |
| created_at | timestamptz | NOT NULL | وقت الإنشاء |
| updated_at | timestamptz | NOT NULL | وقت التحديث |

### user_roles

أدوار المستخدم العامة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| user_id | uuid | FK users, PK مركب | المستخدم |
| role | enum(CUSTOMER,DATA_REVIEWER,ADMIN,DOCTOR,COURIER) | PK مركب | الدور |

### user_profiles

الملف الشخصي.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| user_id | uuid | PK, FK users | المستخدم |
| full_name | varchar(120) | NOT NULL | الاسم |
| birth_year | smallint | NULL | اختياري |
| gender | enum | NULL | اختياري |

### addresses

عناوين التوصيل.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| user_id | uuid | FK users | المالك |
| label | varchar(50) |  | مثل: المنزل |
| city | varchar(80) | NOT NULL | المدينة |
| details | text | NOT NULL | الوصف |
| lat | numeric(9,6) | NULL | خط العرض |
| lng | numeric(9,6) | NULL | خط الطول |
| is_default | boolean | DEFAULT false | افتراضي |

### device_tokens

رموز FCM.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| user_id | uuid | FK users | المستخدم |
| token | text | UNIQUE NOT NULL | رمز FCM |
| platform | enum(ANDROID,IOS,WEB) | NOT NULL | المنصة |
| last_seen_at | timestamptz |  | آخر استخدام |

### manufacturers

الشركات المصنعة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| name_ar | varchar(150) |  | الاسم العربي |
| name_en | varchar(150) | NOT NULL | الاسم الإنجليزي |
| country | varchar(80) |  | بلد المنشأ |

### dosage_forms

الأشكال الدوائية.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| name_ar | varchar(80) | NOT NULL | مثل: أقراص |
| name_en | varchar(80) | NOT NULL | Tablet |
| code | varchar(20) | UNIQUE | TAB |

### categories

أقسام العرض.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| name_ar | varchar(100) | NOT NULL |  |
| name_en | varchar(100) |  |  |
| sort_order | int | DEFAULT 0 |  |

### therapeutic_classes

التصنيف الدوائي الهرمي.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| parent_id | uuid | FK self NULL | الأب |
| name_ar | varchar(150) | NOT NULL |  |
| name_en | varchar(150) |  |  |
| atc_code | varchar(10) | NULL | للمواءمة مع ATC لاحقاً |

### indications

دواعي الاستخدام.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| name_ar | varchar(150) | NOT NULL |  |
| name_en | varchar(150) |  |  |

### active_ingredients

المواد الفعالة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| name_en | varchar(150) | UNIQUE NOT NULL | الاسم العلمي |
| name_ar | varchar(150) |  |  |

### medicines

الأدوية.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| trade_name_ar | varchar(200) |  | الاسم التجاري بالعربية |
| trade_name_en | varchar(200) | NOT NULL | الاسم التجاري |
| manufacturer_id | uuid | FK | الشركة |
| dosage_form_id | uuid | FK | الشكل |
| category_id | uuid | FK | القسم |
| therapeutic_class_id | uuid | FK NULL | التصنيف |
| strength_text | varchar(100) |  | التركيز كما في العبوة |
| pack_size | varchar(100) |  | حجم العبوة |
| usage_text | text | NULL | الاستخدامات |
| warnings_text | text | NULL | التحذيرات (بمصدر) |
| contraindications_text | text | NULL | موانع الاستخدام (بمصدر) |
| content_source_id | uuid | FK data_sources NULL | مصدر المحتوى الطبي |
| requires_prescription | boolean | NOT NULL DEFAULT true | يحتاج وصفة (افتراض آمن) |
| controlled | boolean | NOT NULL DEFAULT false | مقيد لا يباع (BR-21) |
| image_key | varchar(255) | NULL | مفتاح الصورة في R2 |
| status | enum(DRAFT,IN_REVIEW,PUBLISHED,ARCHIVED) | NOT NULL | حالة النشر |
| reviewed_by | uuid | FK users NULL | المراجع |
| reviewed_at | timestamptz | NULL |  |
| search_text | text |  | نص مطبّع للبحث |
| search_vector | tsvector |  | للبحث الكامل |
| deleted_at | timestamptz | NULL |  |

### medicine_ingredients

مكونات الدواء.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| medicine_id | uuid | PK مركب FK |  |
| ingredient_id | uuid | PK مركب FK |  |
| strength_value | numeric(10,3) | NULL | القيمة |
| strength_unit | varchar(20) | NULL | mg, ml, … |

### medicine_indications

ربط الدواء بالدواعي.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| medicine_id | uuid | PK مركب FK |  |
| indication_id | uuid | PK مركب FK |  |

### medicine_alternatives

البدائل المراجعة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| medicine_id | uuid | PK مركب FK |  |
| alternative_id | uuid | PK مركب FK |  |
| basis | enum(SAME_INGREDIENT_STRENGTH_FORM,SAME_INGREDIENT,SIMILAR) | NOT NULL | أساس التشابه |
| approved_by | uuid | FK users NOT NULL | BR-15 |
| approved_at | timestamptz | NOT NULL |  |

### data_sources

مصادر البيانات.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| name | varchar(150) | NOT NULL | مثل: التسعيرة الرسمية، شركة X |
| type | enum(OFFICIAL,MANUFACTURER,PHARMACY,REFERENCE,MANUAL) | NOT NULL |  |
| url | text | NULL |  |
| accessed_at | date | NULL | تاريخ الاطلاع |

### medicine_prices

الأسعار بمصادرها.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| medicine_id | uuid | FK |  |
| price | numeric(12,2) | NOT NULL |  |
| currency | char(3) | DEFAULT 'YER' |  |
| data_source_id | uuid | FK NOT NULL | BR-16 |
| effective_date | date | NOT NULL | تاريخ السعر |
| is_current | boolean | DEFAULT true |  |

### medicine_staging

سجلات مستوردة قبل المراجعة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| data_source_id | uuid | FK |  |
| import_job_id | uuid | FK |  |
| raw | jsonb | NOT NULL | البيانات الخام |
| status | enum(PENDING,MERGED,REJECTED) |  |  |
| error | text | NULL |  |

### import_jobs

مهام الاستيراد.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| type | enum(MEDICINES_CSV,INVENTORY_CSV) |  |  |
| pharmacy_id | uuid | FK NULL | للمخزون |
| total | int |  |  |
| succeeded | int |  |  |
| failed | int |  |  |
| report_key | varchar(255) |  | تقرير الأخطاء في R2 |

### pharmacies

الصيدليات الشريكة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| name | varchar(150) | NOT NULL |  |
| license_number | varchar(80) | NOT NULL | رقم الترخيص |
| license_verified_at | timestamptz | NULL | تحقق المسؤول |
| phone | varchar(20) |  |  |
| city | varchar(80) |  |  |
| address | text |  |  |
| lat | numeric(9,6) |  |  |
| lng | numeric(9,6) |  |  |
| delivery_radius_km | numeric(5,2) | DEFAULT 5 | BR-22 |
| show_location_to_customers | boolean | DEFAULT false | إظهار رمز الموقع للعملاء |
| status | enum(PENDING,ACTIVE,SUSPENDED) |  |  |
| deleted_at | timestamptz | NULL |  |

### pharmacy_staff

موظفو الصيدلية.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| pharmacy_id | uuid | PK مركب FK |  |
| user_id | uuid | PK مركب FK |  |
| role | enum(PHARMACIST,PHARMACY_MANAGER) | NOT NULL |  |

### pharmacy_hours

ساعات العمل.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| pharmacy_id | uuid | FK |  |
| weekday | smallint | 0-6 |  |
| opens_at | time |  |  |
| closes_at | time |  |  |

### storage_locations

مواقع التخزين الهرمية.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| pharmacy_id | uuid | FK |  |
| parent_id | uuid | FK self NULL |  |
| type | enum(SECTION,SHELF,CABINET,FRIDGE,DRAWER,BIN) | NOT NULL |  |
| code | varchar(20) | UNIQUE(pharmacy_id,code) | مثل A-03-2 |
| name | varchar(100) |  | وصف |
| is_active | boolean | DEFAULT true |  |

### inventory_items

أرصدة المخزون.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| pharmacy_id | uuid | FK |  |
| medicine_id | uuid | FK |  |
| location_id | uuid | FK storage_locations NULL | BR-40 |
| batch_number | varchar(50) | NULL |  |
| expiry_date | date | NULL | للتنبيه |
| quantity | int | CHECK >= 0 |  |
| reserved_quantity | int | DEFAULT 0 | محجوز للطلبات |
| min_quantity | int | DEFAULT 0 | حد التنبيه |
| selling_price | numeric(12,2) | NULL | سعر الصيدلية |

### inventory_movements

حركات المخزون.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| inventory_item_id | uuid | FK |  |
| type | enum(RECEIVE,SELL,ADJUST,TRANSFER_OUT,TRANSFER_IN,RESERVE,RELEASE,EXPIRE) |  |  |
| quantity | int | NOT NULL |  |
| from_location_id | uuid | NULL |  |
| to_location_id | uuid | NULL |  |
| order_id | uuid | FK NULL |  |
| reason | varchar(200) |  |  |
| performed_by | uuid | FK users | BR-41 |

### prescriptions

الروشتات.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| user_id | uuid | FK |  |
| image_key | varchar(255) | NULL بعد الحذف | مفتاح R2 خاص |
| status | enum(UPLOADED,PROCESSING,PROCESSED,FAILED,DELETED) |  |  |
| raw_text | text | NULL | النص المستخرج (مشفر على مستوى التطبيق) |
| ocr_provider | varchar(30) |  | google_vision |
| processed_at | timestamptz |  |  |
| image_deleted_at | timestamptz | NULL | BR-63 |

### prescription_items

أسطر الروشتة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| prescription_id | uuid | FK |  |
| line_text | text | NOT NULL | السطر كما قُرئ |
| matched_medicine_id | uuid | FK NULL | أفضل مطابقة |
| candidates | jsonb |  | أفضل 3 مرشحين |
| confidence | numeric(3,2) | CHECK 0..1 |  |
| state | enum(CONFIRMED,UNCERTAIN,UNKNOWN,USER_EDITED) |  | BR-02 |
| strength_text | varchar(50) | NULL | فقط إن قُرئ نصاً (BR-01) |
| form_text | varchar(50) | NULL | فقط إن قُرئ نصاً |

### orders

الطلبات.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| order_number | varchar(20) | UNIQUE | رقم مقروء |
| customer_id | uuid | FK users |  |
| pharmacy_id | uuid | FK |  |
| address_id | uuid | FK |  |
| prescription_id | uuid | FK NULL |  |
| status | enum(PENDING,PENDING_REVIEW,ACCEPTED,PREPARING,OUT_FOR_DELIVERY,DELIVERED,FAILED_DELIVERY,REJECTED,CANCELLED) |  |  |
| subtotal | numeric(12,2) |  |  |
| delivery_fee | numeric(12,2) |  |  |
| total | numeric(12,2) |  |  |
| payment_method | enum(CASH_ON_DELIVERY) |  | MVP |
| notes | text |  |  |
| rejection_reason | text | NULL |  |

### order_items

أصناف الطلب.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| order_id | uuid | FK |  |
| medicine_id | uuid | FK |  |
| inventory_item_id | uuid | FK NULL | المصدر المحجوز |
| quantity | int | CHECK > 0 |  |
| unit_price | numeric(12,2) |  | وقت الطلب |

### order_status_history

تاريخ الحالات.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| order_id | uuid | FK |  |
| from_status | varchar(30) |  |  |
| to_status | varchar(30) |  |  |
| changed_by | uuid | FK users |  |
| note | text |  |  |

### plans

الباقات.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| code | varchar(30) | UNIQUE | FREE, MONTHLY |
| name_ar | varchar(80) |  |  |
| daily_limit | int | NOT NULL | 5 للمجانية |
| duration_days | int | NULL | NULL للمجانية |
| reference_price | numeric(12,2) |  |  |
| is_active | boolean |  |  |

### subscriptions

اشتراكات المستخدمين.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| user_id | uuid | FK |  |
| plan_id | uuid | FK |  |
| activation_code_id | uuid | FK UNIQUE NULL |  |
| starts_at | timestamptz |  |  |
| ends_at | timestamptz |  |  |
| status | enum(ACTIVE,EXPIRED,REVOKED) |  |  |

### activation_codes

أكواد التفعيل.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| code_hash | char(64) | UNIQUE | SHA-256 للكود |
| batch_id | uuid |  | الدفعة |
| plan_id | uuid | FK |  |
| expires_at | timestamptz |  | انتهاء صلاحية الكود |
| status | enum(UNUSED,USED,DISABLED) |  |  |
| used_by | uuid | FK users NULL |  |
| used_at | timestamptz | NULL |  |

### usage_counters

العداد اليومي.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| user_id | uuid | UNIQUE(user_id,day) |  |
| day | date |  | بتوقيت Asia/Aden |
| used | int | DEFAULT 0 |  |

### usage_ledger

دفتر الاستخدام.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| user_id | uuid | FK |  |
| service | enum(PRESCRIPTION_OCR,SMART_DOCTOR,IMAGE_SEARCH) |  | BR-10 |
| status | enum(RESERVED,COMMITTED,REFUNDED) |  |  |
| reference_id | uuid |  | مثل prescription_id |

### favorites

المفضلة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| user_id | uuid | PK مركب |  |
| medicine_id | uuid | PK مركب |  |

### notifications

الإشعارات المرسلة.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| user_id | uuid | FK |  |
| type | varchar(40) |  | ORDER_STATUS, NEW_ORDER, LOW_STOCK, … |
| title | varchar(150) |  |  |
| body | text |  |  |
| data | jsonb |  |  |
| read_at | timestamptz | NULL |  |

### app_settings

إعدادات قابلة للضبط.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| key | varchar(80) | PK | مثل ocr.uncertain_threshold |
| value | jsonb |  |  |
| updated_by | uuid |  |  |

### audit_logs

سجل التدقيق.

| العمود | النوع | القيود | الوصف |
|---|---|---|---|
| id | uuid | PK | المعرف |
| actor_id | uuid |  |  |
| action | varchar(80) |  | مثل PRESCRIPTION_VIEW |
| entity | varchar(50) |  |  |
| entity_id | uuid |  |  |
| ip | inet |  |  |
| meta | jsonb |  |  |

---

## الوثائق ذات الصلة

- [تصميم قاعدة البيانات](../06-database-design/database-design.md)
- [الكيانات والعلاقات](../06-database-design/entities-and-relationships.md)
- [قاموس البيانات](../06-database-design/data-dictionary.md)
- [مخطط ERD](../13-diagrams/erd-diagram.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
