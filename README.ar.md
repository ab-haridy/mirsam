<div dir="rtl">

# مِرسم (mirsam)

**ارسم مجموعة أيقونات كاملة بأسلوب واحد، بمفتاحك أنت.**

أعطِ مِرسم قائمة كلمات بأي لغة، وصورة مرجعية واحدة. فيكتب ما يُرسم لكل كلمة، ويرسم كل أيقونة بأسلوب المرجع، ويقص كل واحدة في مربع شفاف بالمقاس والحجم الذي تحدده.

[English](README.md)

![عشر أيقونات رسمها مِرسم بأسلوب صورة مرجعية واحدة](examples/basic/preview.png)

- **مفتاحك وجهازك:** لا خادم ولا حساب. يقرأ مِرسم مفتاحك من متغيرات البيئة ويستدعي المزوّد مباشرة، فلا يمر شيء على أحد غيرك.
- **أسلوب واحد:** كل طلب يحمل صورتك المرجعية، فتبدو المجموعة عائلة واحدة.
- **جاهزة للاستعمال:** خلفية شفافة، مقصوصة ومحشوّة ومربعة، بصيغة WebP أو PNG، وتحت حد الحجم.
- **تدفع مرة لكل صورة:** الصور ذات الوصف الواحد تُرسم مرة. والرسم الخام محفوظ، فإعادة القص بلا تكلفة.
- **القرار لك:** الكلمات التي لا يرسمها الواصف (الأفعال والمعاني والأسماء) تُكتب لك لتقرر فيها. وصفحة المراجعة تعلّم فيها ما يُعاد رسمه.

## المزوّدون

| الدور | المزوّد | المفتاح |
| --- | --- | --- |
| يرسم | Google Gemini (افتراضيًا `gemini-3.1-flash-image`) | `GEMINI_API_KEY` |
| يرسم | Gemini على Google Cloud، المزوّد `vertex` (النماذج نفسها) | انظر [Gemini Enterprise](#gemini-enterprise-vertex-ai) |
| يرسم | OpenAI للصور (نموذج الواجهة الافتراضي ما لم تحدد غيره) | `OPENAI_API_KEY` |
| يصف | Google Gemini (`gemini-flash-latest`) | `GEMINI_API_KEY` |
| يصف | Gemini على Google Cloud، المزوّد `vertex` | انظر [Gemini Enterprise](#gemini-enterprise-vertex-ai) |
| يصف | OpenAI (`gpt-5.4-nano`) | `OPENAI_API_KEY` |
| يصف | Anthropic Claude (`claude-opus-5-5`) | `ANTHROPIC_API_KEY` |

Claude يكتب الأوصاف ولا يرسم. ويمكن تغيير أي نموذج بـ`--model` أو بحقل `"model"` في الإعداد. وأسماء النماذج تتغير مع الوقت، فإن رُفض نموذج افتراضي فراجع قائمة نماذج مزوّدك.

### Gemini Enterprise (Vertex AI)

المزوّد `vertex` يرسل الطلبات نفسها إلى Gemini على Google Cloud، فتُحسب التكلفة على مشروعك في Google Cloud وبشروطه. اكتب `"provider": "vertex"` (أو `--provider vertex`) وسجّل الدخول بإحدى هذه الطرق، تُجرَّب بهذا الترتيب:

| الدخول | ما تضبطه |
| --- | --- |
| مفتاح express mode | `GOOGLE_CLOUD_API_KEY` (بلا مشروع) |
| حساب خدمة | `GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json` |
| حسابك في Google أو حساب الشركة، **ومنه دخول SSO** | `gcloud auth application-default login` |
| دخولك في gcloud | `gcloud auth login` (يُستعمل عبر أمر `gcloud`) |

لا تحتاج مفتاحًا مع حساب الشركة: دخول `gcloud` يفتح صفحة SSO الخاصة بشركتك في المتصفح. وإن كانت شركتك تدخل عبر workforce identity federation فاستعمل ملف الدخول الذي يعطيك إياه المسؤول: `gcloud auth application-default login --login-config=/path/to/login-config.json`. ويحتاج حسابك دور Vertex AI User (`roles/aiplatform.user`) في المشروع، ويجب تفعيل Vertex AI API فيه؛ ومقعد Gemini Enterprise وحده لا يعطي صلاحية الوصول إلى الواجهة.

يحدد `GOOGLE_CLOUD_PROJECT` المشروع (وقد يكون في مفتاح حساب الخدمة أو دخول SSO أو إعداد gcloud)، ويحدد `GOOGLE_CLOUD_LOCATION` المنطقة (افتراضيًا `global`). ومن الكود: `vertex({ project, location, credentials, accessToken })`.

## البداية السريعة

يتطلب Node.js 20 أو أحدث.

```bash
npm install --save-dev mirsam
export GEMINI_API_KEY=...            # من https://aistudio.google.com/apikey

npx mirsam init                      # ينشئ icons.config.json، ويضيف .mirsam/ و.env إلى .gitignore
# ضع صورتك المرجعية بجانبه باسم reference.png

npx mirsam describe words.txt --language ar   # كلمة في كل سطر
npx mirsam draw --dry                         # ما سيُرسم، وكم طلبًا
npx mirsam draw
npx mirsam review                             # افتح .mirsam/review.html
npx mirsam check
```

لتستعمل Claude واصفًا، ثبّت حزمته أيضًا بـ`npm install --save-dev @anthropic-ai/sdk`، ثم شغّل `npx mirsam describe words.txt --provider anthropic`.

## ملف الإعداد

مثال الملف وجدول حقوله في [README.md](README.md#the-config-file). وأهم ما فيه:

- **`reference`:** الصورة المرجعية. **`out`:** مجلد الصور. **`size`:** طول ضلع المربع. **`format`:** `webp` أو `png`. **`maxKB`:** أقصى حجم.
- **`icons`:** كل صورة بمسارها. وفيها `draw` وصف إنجليزي لما يُرسم، أو `=مسار` لنسخ صورة أخرى. أما `word` فالكلمة نفسها، وهي لك أنت لا للنموذج.
- **`text`:** الكلمات التي تركها الواصف نصًّا. لا يرسمها مِرسم أبدًا، وإن أردت رسم كلمة منها فانقلها إلى `icons`.

المسارات كلها نسبية إلى ملف الإعداد.

## الأوامر

| الأمر | ما يفعله |
| --- | --- |
| `mirsam init` | ينشئ ملف الإعداد، ويستثني `.mirsam/` و`.env` من git. |
| `mirsam describe <words.txt>` | يسأل الواصف عن الكلمات الجديدة، فيضيف صورة لكل كلمة تُرسم، ويضع الباقي في `text`. |
| `mirsam draw` | يرسم الناقص فقط. `--dry` يعرض الخطة وعدد الطلبات دون رسم. `--only` لصور بعينها. `--force` لإعادة الرسم. `--from-raw` لإعادة القص دون أي طلب. |
| `mirsam review` | صفحة مراجعة تعلّم فيها كل صورة «سليمة» أو «تُعاد» مع ملاحظة، ولوحات مرقّمة للنظر السريع. |
| `mirsam check` | يتحقق أن كل صورة موجودة بمقاسها وصيغتها وحجمها، وينبّه إلى نسخة مصدرها بطاقة نصية. ويخرج برمز 1 عند وجود مشكلة، ليُستعمل في CI. |
| `mirsam prompts` | يطبع بصيغة JSON طلب الرسم الكامل لكل صورة ناقصة، ومسار ملف `raw` الذي يُحفظ فيه الرسم، لترسم بأداتك. ثم شغّل `mirsam draw --from-raw`. |
| `mirsam describe --answers answers.json` | يضيف أوصافًا كتبتها أنت أو وكيلك، بلا أي طلب. و`mirsam describe words.txt --instructions` يطبع قواعد الوصف. |
| `mirsam skill [--dir .agents/skills]` | يثبّت مهارة الوكيل الموصوفة أدناه. |
| `mirsam mcp` | يقدّم الأوامر لوكيل ذكاء اصطناعي أدواتِ MCP. انظر أدناه. |

## بلا مفتاح: وكيلك يرسم

إن كان وكيلك البرمجي يولّد الصور بنفسه (مثل Google Antigravity بحساب شركتك)، فيستطيع رسم المجموعة بلا أي مفتاح: مِرسم يكتب طلبات الرسم، والوكيل يرسم كل طلب بأداة الصور المدمجة فيه، ثم يقص مِرسم الصور ويراجعها ويفحصها. والوكيل يكتب الأوصاف بنفسه أيضًا.

```bash
npx mirsam skill                     # يكتب .agents/skills/mirsam/SKILL.md في هذا المشروع
```

ثم اطلب من الوكيل مثلًا: «ارسم أيقونات لهذه الكلمات بـmirsam: قطة، شمس، كتاب». وتمر به المهارة على `describe --answers` ثم `prompts` ثم `draw --from-raw` ثم `review` و`check`. واستعمل `--dir` لمجلد مهارات آخر (`.claude/skills` لـClaude Code، و`~/.gemini/config/skills` لكل مشاريع Antigravity).

ولا تتوحّد المجموعة إلا إذا قبلت أداة الصور عند الوكيل الصورة المرجعية؛ وإن لم تقبلها فالمهارة تطلب من الوكيل أن يخبرك، ويبقى `style` وحده ما يجمع المجموعة.

## من وكيل ذكاء اصطناعي (MCP)

`mirsam mcp` خادم MCP عبر stdio، فيستطيع وكيل مثل Google Antigravity أو Claude Code أو Cursor أن يصف ويرسم ويراجع ويفحص عنك. أضفه إلى إعداد MCP في الوكيل (في Antigravity: لوحة الوكيل، ثم MCP servers، ثم Manage، ثم View raw config):

```json
{
  "mcpServers": {
    "mirsam": {
      "command": "npx",
      "args": ["-y", "mirsam", "mcp"],
      "env": { "GOOGLE_CLOUD_API_KEY": "..." }
    }
  }
}
```

ضع مفتاح مزوّدك في `env` (هنا لـ`vertex`، أو `GEMINI_API_KEY` أو `OPENAI_API_KEY` أو `ANTHROPIC_API_KEY`). هذا الملف على جهازك خارج أي مستودع.

الأدوات: `mirsam_init` و`mirsam_describe` و`mirsam_draw` (مع `dry: true` لعدّ الطلبات أولًا) و`mirsam_review` (يعيد اللوحات صورًا ليراها الوكيل) و`mirsam_check`. وكل أداة تأخذ `config`: أعطها المسار الكامل، لأن الوكيل قد يشغّل الخادم من مجلد آخر. والخادم يطلب من الوكيل أن يعدّ الطلبات ويستأذنك قبل أي رسم مدفوع.

## نصائح لصور جيدة

- **المرجع يحدد الأسلوب** أكثر من أي وصف. اختر صورة واحدة واضحة وبسيطة على خلفية بيضاء، بالأسلوب الذي تريده.
- **صف الشيء ومعه تفصيلًا واحدًا يميّزه:** «a classic round soccer ball with black and white patches» أفضل من «a ball»، فقد ترجع الكلمة وحدها بنوع آخر من الكرات.
- **المعاني المجردة تخرج غامضة.** لا ترسمها إلا إذا وجدت شيئًا محسوسًا واحدًا يدل عليها.
- **انظر إلى المجموعة كاملة دائمًا** بأمر `mirsam review`. ثم أعد رسم ما يلزم بـ`mirsam draw --only path --force`، بعد تحسين وصفه إن احتاج.
- **إن كان الخلل في القص لا في الرسم،** فغيّر `padding` وشغّل `mirsam draw --from-raw --force`. ولن يكلفك ذلك شيئًا.

## التكلفة والأمان

- **التكلفة:** كل رسم طلب واحد، وكل دفعة وصف (40 كلمة) طلب واحد، والفاتورة على مفتاحك. شغّل `mirsam draw --dry` أولًا لتعرف العدد.
- **المفاتيح:** تُقرأ من متغيرات البيئة فقط. ولا يكتب مِرسم أي مفتاح ولا يطبعه، ولا يسجله في أي سجل. فلا تضع مفتاحًا في ملف الإعداد أبدًا.
- **سياسات المزوّدين:** أنت مسؤول عن الالتزام بسياسات الاستخدام عند كل مزوّد فيما ترسمه.

## الرخصة

[MIT](LICENSE)

</div>
