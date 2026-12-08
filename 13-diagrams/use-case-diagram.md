---
title: "مخطط حالات الاستخدام"
project: "Smart Pharmacy"
document_id: "SP-13-002"
version: "1.0"
status: "Draft"
language: "Arabic"
created_at: "2026-12-08"
last_updated: "2026-12-08"
prepared_by:
  - "المهندس يونس العفيف"
  - "المهندس محمد شريف"
---

# مخطط حالات الاستخدام

> **وصف الوثيقة:** يوضح هذا المخطط الفاعلين وحالات الاستخدام الرئيسية وعلاقاتها. يُرسم بـ flowchart لأن Mermaid لا يدعم مخطط UML Use Case أصلياً.
>
> **الإصدار:** 1.0 · **الحالة:** Draft · **تاريخ الإنشاء/التحديث:** 2026-12-08 · **إعداد:** المهندس يونس العفيف، المهندس محمد شريف

```mermaid
flowchart LR
    G["زائر"]
    C["عميل"]
    P["صيدلي"]
    M["مدير صيدلية"]
    R["مراجع بيانات"]
    A["مسؤول"]
    subgraph SYS["Smart Pharmacy"]
        UC1(["UC-02 البحث عن دواء"])
        UC0(["UC-01 تسجيل حساب"])
        UC3(["UC-03 قراءة روشتة"])
        UC4(["UC-04 إنشاء طلب"])
        UC6(["UC-06 تفعيل كود"])
        UC5(["UC-05 معالجة طلب"])
        UC7(["UC-07 نقل دواء بين المواقع"])
        UCI(["استيراد المخزون"])
        UC8(["UC-08 مراجعة ونشر دواء"])
        UC9(["UC-09 إنشاء أكواد"])
        UCQ(["التحقق من الرصيد"])
        UCX(["إرفاق روشتة"])
        UC10(["UC-10 الدكتور الذكي - لاحقاً"])
        UC11(["UC-11 حجز استشارة - لاحقاً"])
    end
    G --> UC1
    G --> UC0
    C --> UC1
    C --> UC3
    C --> UC4
    C --> UC6
    C -.-> UC10
    C -.-> UC11
    P --> UC1
    P --> UC5
    P --> UC7
    M --> UCI
    M --> UC5
    R --> UC8
    A --> UC9
    A --> UC8
    UC3 -. "include" .-> UCQ
    UC10 -. "include" .-> UCQ
    UC4 -. "extend" .-> UCX
```

| العلاقة | المعنى |
|---|---|
| UC-03 include التحقق من الرصيد | كل قراءة روشتة تتحقق من الرصيد (BR-10) |
| UC-04 extend إرفاق روشتة | تُستدعى عند وجود صنف يحتاج وصفة (BR-20) |
| مدير الصيدلية يرث صلاحيات الصيدلي | انظر [الأدوار](../04-system-analysis/user-roles.md) |

التفاصيل النصية في [حالات الاستخدام](../03-requirements-analysis/use-cases.md).

---

## الوثائق ذات الصلة

- [تحليل النظام](../04-system-analysis/system-analysis.md)
- [معمارية النظام](../05-system-architecture/system-architecture.md)
- [قاعدة البيانات](../06-database-design/database-design.md)
- [حالات الاستخدام](../03-requirements-analysis/use-cases.md)
- [العودة إلى الفهرس الرئيسي](../README.md)
