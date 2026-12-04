# GitHub changed its installation tokens. What does that mean for AI coding agents?

Imagine a pull request arrives and a review bot goes quiet. The app is still installed. Its permissions look right. The failure turns out to be a field that stores only 40 characters. GitHub changed the shape of a credential, and a detail somebody once treated as a permanent rule has broken the workflow.

## What changed in 2026

An installation token lets a GitHub App act within a particular installation. On October 2, GitHub announced that its rollout of stateless tokens was complete. A newly issued token still begins with ghs_, but it is now roughly 520 characters long and contains a JSON Web Token (JWT). GitHub gives two reasons for the change: faster issuance and validation, and a more reliable API. The one-hour lifetime and the controls over permissions and repositories carry forward.

## Why the May instructions have an expiry date

During the transition, developers could send X-GitHub-Stateless-S2S-Token when requesting an installation token. The values enabled and disabled let teams compare the two formats. November 30 was the cutoff. A December test that sends disabled can appear to pass even though it exercised only the new format. To test legacy compatibility today, use a synthetic fixture.

## How a review agent gets access

Consider an app that summarizes a proposed change. Its backend authenticates as the app, identifies the installation, and requests a short-lived installation token through POST /app/installations/{installation_id}/access_tokens. It can narrow the request to the repository and permissions the job needs. A broker can use that token to retrieve the diff and give the model just the text it needs to summarize. Posting the result is a separate operation requiring the appropriate write permission. For a job that only produces a private summary, that permission adds nothing.

## Where AI changes the engineering decision

GitHub attributes the migration to API performance and reliability. AI enters the picture when a developer decides who controls the credential. A model reading a pull request also reads material supplied by its author. Keeping the token in the backend lets that backend decide which repository to read and whether a comment may be posted. The same design works when the model changes, when a task is retried, or when a reviewer decides to produce a summary without publishing it.

## A test worth running

Pass a long, synthetic token-shaped string through the same storage, proxy and HTTP-client path as the real credential. Compare the value at the receiving end inside the test without printing it. Trigger a controlled error and inspect the diagnostic output for fragments left behind by an old redaction rule. Then perform one permitted read in a test repository using a freshly issued credential. The first exercise checks preservation and masking. The second checks that the integration actually works.

---

# غيّر GitHub صيغة رموز التثبيت. ماذا يعني ذلك لوكلاء البرمجة بالذكاء الاصطناعي؟

تخيّل أن فريقك فتح طلب دمج، ثم توقف مساعد مراجعة الكود عن الرد. التطبيق ما زال مثبّتًا وصلاحياته تبدو سليمة. وبعد تتبّع الطلب يتضح أن أحد الحقول لا يتّسع إلا لأربعين محرفًا. تغيّرت صيغة بيانات الاعتماد، فتعطلت المراجعة بسبب افتراض قديم عن طول الرمز.

## ما الذي تغيّر في ٢٠٢٦؟

يتيح رمز التثبيت لتطبيق GitHub تنفيذ مهام ضمن تثبيت محدد. وفي ٢ أكتوبر أعلن GitHub اكتمال الانتقال إلى الصيغة الجديدة. ما زال الرمز يبدأ بالبادئة ghs_، لكنه أصبح بطول يقارب ٥٢٠ محرفًا ويتضمن رمزًا من نوع JWT. وعزا GitHub التغيير إلى تسريع إصدار الرموز والتحقق منها وتحسين موثوقية واجهة البرمجة. وتظل مدة الصلاحية ساعة واحدة، مع استمرار إمكانية تحديد المستودعات والأذونات.

## لماذا لم تعد تعليمات مايو صالحة للاختبار اليوم؟

خلال الفترة الانتقالية، استطاع المطورون إرسال الترويسة X-GitHub-Stateless-S2S-Token عند طلب رمز تثبيت، واختيار enabled أو disabled للمقارنة بين الصيغتين. انتهى العمل بهذا الخيار في ٣٠ نوفمبر. لذلك قد ينجح اختبار في ديسمبر عند إرسال disabled مع أنه لم يختبر سوى الصيغة الجديدة. وإذا احتجت إلى التحقق من التوافق مع الصيغة القديمة، فيمكنك استخدام قيمة اصطناعية تمثّلها في الاختبار.

## كيف يقرأ وكيل المراجعة التعديلات؟

لنفترض أنك تبني تطبيقًا يلخّص التعديلات المقترحة. تثبت خدمة التطبيق هويتها أولًا، وتحدّد التثبيت المقصود، ثم تطلب رمزًا قصير الأجل عبر POST /app/installations/{installation_id}/access_tokens. ويمكنها حصر الطلب في المستودع والأذونات اللازمة. تقرأ الخدمة الفروق بين نسختي الكود وترسل إلى النموذج النص المطلوب للتلخيص. أما نشر تعليق فيحتاج إلى إذن كتابة مناسب، ويمكن الاستغناء عنه تمامًا إذا كان الملخص مخصصًا للمراجعة الداخلية.

## أين يؤثر الذكاء الاصطناعي في القرار الهندسي؟

يربط GitHub تغيير الصيغة بأداء واجهة البرمجة وموثوقيتها. أما قرار مطوّر الوكيل فيتعلق بمن يتحكم في الرمز. فعندما يقرأ النموذج طلب دمج، يقرأ أيضًا نصًا كتبه صاحب الطلب. والاحتفاظ بالرمز في خدمة التطبيق يترك لهذه الخدمة قرار اختيار المستودع والسماح بالنشر. ويظل هذا الفصل مفيدًا عند تبديل النموذج، أو إعادة محاولة مهمة فشلت، أو الاكتفاء بعرض المسودة على مراجع بشري.

## اختبار عملي للفريق

مرّر قيمة اصطناعية طويلة تشبه الرمز عبر مسار التخزين والخادم الوسيط وعميل HTTP. قارن القيمة عند الاستلام داخل الاختبار من دون طباعتها. ثم افتعل خطأً مضبوطًا وافحص سجل التشخيص بحثًا عن أجزاء قد تفلت من قواعد الإخفاء القديمة. وأخيرًا نفّذ عملية قراءة واحدة مسموحًا بها في مستودع تجريبي باستخدام رمز حديث الإصدار. بهذه الخطوات تتحقق أولًا من وصول القيمة كاملة ومن إخفائها، ثم من قدرة التطبيق على إنجاز المهمة الفعلية.

https://github.blog/changelog/2026-05-15-github-app-installation-tokens-per-request-override-header/

https://github.blog/changelog/2026-10-02-stateless-github-app-installation-tokens-rolled-out/

https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app