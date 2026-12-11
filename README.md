# 📢 منصة بلاغ · Balagh

> منصة ذكية لإدارة البلاغات والأزمات الحضرية. تربط المواطن بإمارة المنطقة والجهات الخدمية، وتؤتمت دورة حياة البلاغ كاملة وفق اتفاقيات مستوى الخدمة (SLA)، مع توجيه آلي بالذكاء الاصطناعي ووكيل تحليلي للقيادات.

> 🔒 **الكود المصدري خاص.** هذا المستودع يشرح المشروع تقنيًا فقط.

---

## 📌 المشكلة والحل

البلاغ الحضري (حفرة، تسرب مياه، إنارة معطلة، مخلفات...) عادة يمر بمسار يدوي طويل: يوصل للجهة الخطأ، أو يضيع بين جهتين، أو يتأخر بدون ما أحد يدري. منصة بلاغ تحل هذا على ثلاث طبقات:

1. **التوجيه الآلي:** النظام يقرأ البلاغ (النص والصورة) ويحدد بنفسه التصنيف والأولوية والجهة المسؤولة.
2. **محرك SLA:** كل بلاغ له مهلة تُحسب من تصنيفه وأولويته، والنظام يصعّد تلقائيًا كلما اقتربت المهلة من نهايتها.
3. **وكيل تحليلي:** القيادات تسأل بالعربي ("وش أكثر حي فيه بلاغات حرجة آخر 48 ساعة؟") وتحصل على رسم بياني وتحليل فوري.

---

## 🏗️ المعمارية

```
┌─────────────┐   ┌───────────────────┐   ┌──────────────────┐
│ تطبيق المواطن │   │ كونسول الإمارة/الجهات │   │  لوحة القيادة     │
│  (Flutter)  │   │  (React 19 / Vite)  │   │  + الوكيل الذكي    │
└──────┬──────┘   └─────────┬─────────┘   └────────┬─────────┘
       │ Supabase JWT       │ REST API v1          │
       ▼                    ▼                      ▼
┌──────────────────────── Django + DRF ─────────────────────────┐
│ accounts/  ── RBAC، الجهات، مصادقة Supabase                     │
│ reports/   ── classifier · ai_router (LangGraph) · services     │
│              (SLA، التصعيد، الانتقالات، الإرسال الخارجي) · geocode │
│ agent/     ── nlu · intents · analytics · graph (Text-to-SQL)   │
└───────┬───────────────────┬───────────────────┬───────────────┘
        ▼                   ▼                   ▼
  Supabase Postgres   Supabase Storage    LLM (قابل للتبديل)
  (+ قاعدة قراءة فقط)    (المرفقات)        DeepSeek / Claude / محلي
```

---

## 🧠 1) التصنيف والتوجيه الذكي

قلب المنصة، ومبني على **مسارين متكاملين**:

### المسار الذكي: `reports/ai_router.py` (LangGraph)
رسم حالة (State Graph) من ثلاث عقد:

```
load_context → analyze (LLM) → validate
```

- **`load_context`:** يبني سياق القرار من قاعدة البيانات نفسها:
  - كتالوج التصنيفات الفعلي (المعرّف، الاسم، الجهة الافتراضية، الأولوية الافتراضية).
  - الجهات المسجلة.
  - **السوابق:** أقرب بلاغات سابقة مشابهة وكيف وُجّهت فعليًا. يعني النموذج يتعلم من تاريخ المنصة، مو من كلمات مفتاحية ثابتة.
- **`analyze`:** النموذج يحلل نص البلاغ وصورته في ضوء هذا السياق، ويرجع JSON منظم.
- **`validate`:** يتحقق أن كل معرّف أرجعه النموذج موجود فعلًا في القاعدة، ويرفض أي "هلوسة".

### المسار القاعدي: `reports/classifier.py`
مصنّف محلي بالكامل يعتمد على الكلمات المفتاحية ونطاقات الاختصاص، ويشتغل **بدون أي اتصال خارجي** (تشغيل سيادي). يُستخدم كبديل تلقائي إذا تعطّل النموذج أو لم يُضبط. ويكشف **تداخل الاختصاص**: إذا كان البلاغ يخص أكثر من جهة (مثلًا تسرب مياه سبّب حفرة)، يُوجّه لعدة جهات في نفس الوقت.

### تحديد الموقع: `reports/geocode.py`
تحويل الإحداثيات إلى مدينة وحي وشارع ورقم مبنى (Reverse Geocoding). المزوّد قابل للتبديل، والافتراضي Nominatim، ويمكن استضافته داخليًا للخصوصية. إذا فشل يرجع قيم فاضية بدل ما يكسر تدفق البلاغ.

---

## ⏱️ 2) محرك دورة الحياة وSLA: `reports/services.py`

### الحالات والانتقالات
البلاغ يمر بحالات محددة، وكل انتقال له endpoint خاص وصلاحية محددة:

```
جديد → مُسند → قيد التنفيذ → تم الحل → مؤكَّد
                  ↘ متعثر (عند تجاوز المهلة)     ↘ مرفوض
```

`POST /api/v1/reports/{id}/{assign | start | resolve | confirm | reject | attach}/`

كل تغيير يُسجّل في جدول أحداث (`ReportEvent`): من سوّى إيش، ومتى، ومن أي حالة لأي حالة، مع ملاحظة. النتيجة **سجل تدقيق كامل** لكل بلاغ.

### حساب المهلة
`Category.sla_hours(priority)` يحسب المهلة من الأولوية، ويمكن تجاوزها لكل تصنيف (`sla_hours_override`).

### التصعيد المتدرج: أمر `scan_sla`
يشتغل كل دقيقة (Cron أو `pg_cron` في Supabase):

| نسبة المهلة المستهلكة | الإجراء |
|---|---|
| **50%** | تنبيه للجهة المنفذة |
| **80%** | تحذير |
| **100%+** | تصعيد تلقائي، والحالة تصير "متعثر"، وإنذار لقيادات الإمارة |

### طلبات التمديد
الجهة تقدر تطلب تمديد المهلة، والمشرف يعتمده (مع تحديد عدد الساعات) أو يرفضه.

### الإرسال للأنظمة الخارجية
كل جهة لها إعداد تكامل (`external_platform` و`external_endpoint`). عند التوجيه، النظام يرسل البلاغ تلقائيًا لنظام الجهة الخارجي بصيغة موحدة، ويسجل نتيجة الإرسال.

---

## 🤖 3) الوكيل التحليلي للقيادات: `agent/`

مصمم على ثلاث طبقات، كل وحدة أذكى وأبطأ من اللي قبلها:

### الطبقة 1: فهم اللغة (`nlu.py`) بقواعد فقط، بدون LLM
يستخرج من السؤال العربي: المدينة، الحي، الحالة، الأولوية، النطاق الزمني، التصنيف، الجهة، وبُعد التجميع والمقياس المطلوب. يطبّع النص العربي (الهمزات، التاء المربوطة...)، ويحفظ سياق المحادثة (`merge_context`) عشان سؤال المتابعة "وبالرياض؟" يُفهم صح.

### الطبقة 2: موجّه النوايا ومحرك التحليلات (`intents.py` + `analytics.py`)
إذا طابق السؤال نية معروفة، يُنفّذ تحليل جاهز فورًا عبر Django ORM:
- المشاكل غير المحلولة، وساعات الذروة، وأكثر الأحياء بلاغات، وأنواع البلاغات، والالتزام بـ SLA لكل جهة.
- **تحليل مرن** بأي فلاتر، و**مقارنة** بين فترتين أو جهتين، و**اتجاهات** زمنية.
- **تنبؤ** بالحجم القادم، و**كشف شذوذ** (أسابيع غير طبيعية)، و**خطة تحسين** مبنية على البيانات.

كل دالة ترجع شكل موحد جاهز للرسم: `{title, chart_type, labels, series, insight, table}`.

### الطبقة 3: Text-to-SQL عبر LangGraph (`graph.py`)
للأسئلة اللي ما تطابق أي نية:

```
understand → generate_sql → guard → execute → summarize
```

**مبادئ الأمان والخصوصية:**
- يشتغل على **اتصال قراءة فقط منفصل** (`AGENT_READONLY_DATABASE_URL`)، ويُفضّل أن يكون قاعدة داخلية On-Premise.
- **حارس SQL** يرفض أي استعلام غير `SELECT`، ويمنع الوصول للجداول الحساسة، ويفرض حد أعلى للصفوف.
- نقطة نهاية الـ LLM قابلة للتوجيه لنموذج محلي، فما تطلع البيانات خارج الجهة.

---

## 🔐 الأمان والصلاحيات

- **المصادقة:**
  - المواطن عبر **Supabase Auth**. Django يتحقق من توقيع JWT (HS256)، وينشئ أو يطابق مستخدم بدور "مواطن" عبر `supabase_uid`.
  - موظفو الإمارة والجهات بحسابات داخلية.
- **RBAC بخمسة أدوار:**
  - مواطن (`citizen`)
  - مشرف عام (`super_admin`)
  - قيادة (`executive`)
  - منسق جهة (`operator`)
  - فني ميداني (`field_tech`)
- **صلاحيات على مستوى الكائن:** المواطن يشوف بلاغاته بس (`IsCitizenOwnerOrStaff`)، والموظف يشوف بلاغات جهته.
- **الأسرار:** كلها في متغيرات البيئة، وما يُرفع منها شيء للمستودع.
- **المرفقات:** في Supabase Storage.

---

## 📱 الواجهات

| الواجهة | التقنية | المحتوى |
|---|---|---|
| **تطبيق المواطن** | Flutter | تسجيل الدخول، رفع بلاغ (نص وصورة وموقع)، بلاغاتي، تفاصيل البلاغ وحالته، الإشعارات |
| **كونسول الإمارة والجهات** | React 19 · Vite · shadcn/ui | لوحة مؤشرات، إدارة البلاغات، الإدارة، المساعد الذكي مع عرض الرسوم |
| **ثنائي اللغة** | i18n | عربي وإنجليزي مع RTL |

---

## 🛠️ التقنيات

| الطبقة | التقنيات |
|---|---|
| Backend | Python · Django · Django REST Framework |
| AI | LangGraph · DeepSeek (متوافق مع OpenAI API) · Claude · نموذج محلي اختياري |
| Database | Supabase PostgreSQL · اتصال قراءة فقط للوكيل · SQLite للتطوير |
| Auth & Storage | Supabase Auth (JWT) · Supabase Storage |
| Web | React 19 · Vite · TypeScript · Tailwind · shadcn/ui |
| Mobile | Flutter · Dart |
| Geo | Nominatim (قابل للاستضافة الذاتية) |
| DevOps | Docker Compose · Render · Vercel |

---

## 🇬🇧 English Summary

**Balagh** is a smart incident-reporting and urban crisis management platform.

**AI routing:** a LangGraph pipeline (`load_context → analyze → validate`) feeds the LLM the live category catalogue, the registered agencies and similar past reports with their actual routing, so it learns from history. Every ID the model returns is checked against the database. A fully offline keyword and jurisdiction classifier is the sovereign fallback, and it detects overlapping jurisdictions for multi-agency routing.

**Lifecycle and SLA:** explicit state transitions with a full event log. Per-category SLA hours are derived from priority. A `scan_sla` job runs every minute and escalates at 50%, 80% and 100%+ of the deadline. Extension requests need approval, and reports are dispatched automatically to each agency's external system.

**Leadership agent:**
- Layer 1 is a rule-based Arabic NLU that extracts entities and keeps conversational context.
- Layer 2 maps the question to an intent and runs a ready analysis: trends, comparisons, forecasts, anomalies or an improvement plan, returned as chart specs.
- Layer 3 is a LangGraph Text-to-SQL agent on a separate read-only connection, behind a SELECT-only SQL guard. The LLM endpoint can point to an on-premise model.

**Security:** Supabase JWT verification, 5-role RBAC, object-level permissions, and secrets kept only in environment variables.

**Stack:** Django · DRF · LangGraph · Supabase · React 19 · Flutter · Docker

---

👤 **Omar Alenezi** · [@omaralenezi52](https://github.com/omaralenezi52)
🔒 Source code is private. Contact me for a demo or code access.
