---
title: "سير العمل"
project: "Smart Pharmacy"
document_id: "SP-04-003"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# سير العمل

> **وصف الوثيقة:** تصف هذه الوثيقة سير العمل الرئيسي للنظام بخطوات واضحة، وتحيل إلى مخططات النشاط والتسلسل.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

## 1. سير عمل الطلب (حالات الطلب)

```mermaid
stateDiagram-v2
    [*] --> PENDING_REVIEW: طلب فيه صنف وصفة
    [*] --> PENDING: طلب بلا أصناف وصفة
    PENDING_REVIEW --> ACCEPTED: الصيدلي يعتمد الروشتة
    PENDING_REVIEW --> REJECTED: روشتة غير صالحة
    PENDING --> ACCEPTED: الصيدلي يقبل
    PENDING --> REJECTED: نفاد/خارج النطاق
    ACCEPTED --> PREPARING
    PREPARING --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    OUT_FOR_DELIVERY --> FAILED_DELIVERY
    PENDING --> CANCELLED: العميل يلغي
    PENDING_REVIEW --> CANCELLED: العميل يلغي
    ACCEPTED --> CANCELLED: العميل يلغي
    PREPARING --> CANCELLED: العميل يلغي
    DELIVERED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    FAILED_DELIVERY --> [*]
```

## 2. سير عمل مراجعة بيانات الدواء

```mermaid
stateDiagram-v2
    [*] --> DRAFT: إدخال يدوي أو استيراد CSV
    DRAFT --> IN_REVIEW: إرسال للمراجعة
    IN_REVIEW --> PUBLISHED: اعتماد المراجع
    IN_REVIEW --> DRAFT: إعادة مع ملاحظات
    PUBLISHED --> IN_REVIEW: تعديل جوهري
    PUBLISHED --> ARCHIVED: إيقاف التداول
```

## 3. سير عمل الاشتراكات والاستخدامات

المخطط الكامل في [مخططات النشاط](../13-diagrams/activity-diagrams.md#3-workflow-الاشتراكات-والاستخدامات).

## 4. سير عمل العمل دون إنترنت

المخطط الكامل في [مخططات النشاط](../13-diagrams/activity-diagrams.md#4-workflow-العمل-دون-إنترنت).

## 5. سير عمل فهرسة الرفوف

المخطط الكامل في [مخططات النشاط](../13-diagrams/activity-diagrams.md#5-pharmacy-shelf-mapping-workflow)، والتفاصيل في [فهرس الرفوف](../09-pharmacy-management/shelf-mapping.md).

## 6. سير عمل قراءة الروشتة والشراء

انظر [مخطط نشاط قراءة الروشتة](../13-diagrams/activity-diagrams.md#1-activity-diagram-قراءة-الروشتة) و[مخطط نشاط الشراء](../13-diagrams/activity-diagrams.md#2-activity-diagram-شراء-دواء).

---

## الوثائق ذات الصلة

- [المتطلبات الوظيفية](../03-requirements-analysis/functional-requirements.md)
- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [المخططات](../13-diagrams/context-diagram.md)
- [مخططات النشاط](../13-diagrams/activity-diagrams.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
