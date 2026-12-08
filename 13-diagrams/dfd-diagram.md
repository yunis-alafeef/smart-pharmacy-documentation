---
title: "مخططات تدفق البيانات (DFD)"
project: "Smart Pharmacy"
document_id: "SP-13-003"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# مخططات تدفق البيانات (DFD)

> **وصف الوثيقة:** تعرض هذه الوثيقة مخطط تدفق البيانات بالمستوى 0 والمستوى 1 للعمليات الأساسية، متوافقة مع العمليات P1–P8 في تحليل النظام.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. DFD Level 0

```mermaid
flowchart LR
    CU["العميل"] -->|"طلبات بحث، صور، طلبات شراء"| P0(("0<br/>نظام Smart Pharmacy"))
    P0 -->|"نتائج، حالات، إشعارات"| CU
    PH["الصيدلية"] -->|"قرارات، مخزون"| P0
    P0 -->|"طلبات، تنبيهات"| PH
    AD["الإدارة"] -->|"كتالوج، إعدادات"| P0
    P0 -->|"تقارير"| AD
    P0 <-->|"صورة/نص"| GV["Google Vision"]
    P0 <-->|"هوية/إشعارات"| FB["Firebase"]
```

## 2. DFD Level 1

```mermaid
flowchart TB
    CU["العميل"]
    PH["الصيدلية"]
    AD["الإدارة"]
    GV["Google Vision"]
    FB["Firebase"]

    P1(("P1 إدارة الهوية"))
    P2(("P2 البحث والكتالوج"))
    P3(("P3 معالجة الروشتة"))
    P4(("P4 الطلبات"))
    P5(("P5 المخزون والمواقع"))
    P6(("P6 الاستخدامات والاشتراكات"))
    P7(("P7 الإشعارات"))
    P8(("P8 الإدارة والمراجعة"))

    D1[("D1 المستخدمون")]
    D2[("D2 الأدوية")]
    D3[("D3 الروشتات")]
    D4[("D4 الطلبات")]
    D5[("D5 المخزون")]
    D6[("D6 الاشتراكات")]

    CU -->|"توكن"| P1
    P1 <--> FB
    P1 <--> D1
    CU -->|"نص بحث"| P2
    P2 -->|"نتائج"| CU
    P2 <--> D2
    P2 -->|"توفر"| D5
    CU -->|"صورة"| P3
    P3 -->|"طلب وحدة"| P6
    P6 <--> D6
    P3 <--> GV
    P3 -->|"مطابقة"| D2
    P3 --> D3
    P3 -->|"أسطر"| CU
    CU -->|"سلة، عنوان"| P4
    P4 -->|"حجز"| P5
    P4 <--> D4
    P4 -->|"روشتة مرفقة"| D3
    PH -->|"قرار"| P4
    PH -->|"حركات"| P5
    P5 <--> D5
    P4 -->|"حدث"| P7
    P5 -->|"تنبيه مخزون"| P7
    P7 -->|"رموز الأجهزة"| D1
    P7 --> FB
    FB -->|"Push"| CU
    FB -->|"Push"| PH
    AD -->|"بيانات"| P8
    P8 --> D2
    AD -->|"باقات، أكواد"| P6
```

## 3. التوافق

كل مخزن بيانات يقابل مجموعة جداول في [قاموس البيانات](../06-database-design/data-dictionary.md)، وكل عملية تقابل وحدة في [معمارية Backend](../05-system-architecture/backend-architecture.md):

| العملية | الوحدة |
|---|---|
| P1 | AuthModule، UsersModule |
| P2 | CatalogModule، SearchModule |
| P3 | PrescriptionsModule |
| P4 | OrdersModule |
| P5 | InventoryModule، PharmaciesModule |
| P6 | BillingModule |
| P7 | NotificationsModule |
| P8 | AdminModule، DataSourcesModule |

---

## الوثائق ذات الصلة

- [تحليل النظام](../04-system-analysis/system-analysis.md)
- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [قاعدة البيانات](../06-database-design/database-design.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
