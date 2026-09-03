# Idrak — إدراك

**الوعي قبل الأزمة — awareness before the crisis.**

Idrak is an early-detection system for workplace burnout. It combines employee data, physiological signals, and self-assessment surveys, and uses an AI agent to produce early warnings, personalised recommendations, and an HR dashboard — so teams can support people *before* the problem compounds.

## The silent epidemic

| 48% | 81% | 53% |
|---|---|---|
| burnout among workers generally | burnout among physicians in Saudi Arabia | burnout among hospital staff |

Burnout is usually detected at the point of resignation or sick leave — which is to say, far too late. The signals that precede it (sleep debt, elevated resting heart rate, declining engagement) exist well before that, but nobody is looking at them together.

## Architecture

```
Physiological data (TERRA)  ┐
Self-assessment surveys     ├─→  Machine Learning  →  "Mudrik" agent (GPT-4)  ┐
Administrative data (JISR)  ┘                                                 │
                                                                              ├─→  HR dashboard
                                                                              ├─→  Recommendations & guidance
                                                                              └─→  Meeting scheduling & email
```

- **TERRA** supplies wearable/physiological signals
- **JISR** supplies administrative and HR data
- A machine learning layer fuses the sources into a burnout risk signal
- **مُدرك (Mudrik)**, a GPT-4 agent, sends alerts, schedules meetings, and provides an interactive chat for immediate support and suggestions

## Privacy stance

This is the part that decides whether a system like this is trusted or resented:

- Displaying your name is **optional**
- Identity is **hidden before analysis**
- The employee retains **full control over their own data**

Idrak is designed as a preventive partner, not a monitoring tool. A burnout detector that employees experience as surveillance will produce guarded self-reports and stop working — the privacy design is a correctness requirement, not a nicety.

## Impact

Early detection · comprehensive reports and analytics · alerts and immediate support · stronger communication

## Context

Built with **agentX** and **QABASTECH**. Strategic sponsor: Ministry of Communications and Information Technology. Platinum sponsors: Blue Arrow Events, HungerStation, Tawuniya, T2.

## About this repository

This repository documents the project — its purpose, method, architecture, and results.
The source code is private and is not published here.

---

<div dir="rtl">

## عن المشروع

**إدراك** نظام ذكي للكشف المبكر عن الاحتراق المهني داخل بيئة العمل، يجمع بين بيانات الموظف، المؤشرات الفسيولوجية، الاستبيانات، وتحليل الذكاء الاصطناعي لتقديم تنبيهات مبكرة، توصيات مخصصة، ولوحة تحكم تساعد فرق الموارد البشرية على دعم الموظفين قبل تفاقم المشكلة.

### ما يميز إدراك

- إظهار الاسم بشكل اختياري
- إخفاء الهوية قبل التحليل
- تحكّم كامل للموظف في بياناته

ليس مجرد أداة مراقبة… بل شريك وقائي ذكي يدعم استمرارية العمل.

</div>
