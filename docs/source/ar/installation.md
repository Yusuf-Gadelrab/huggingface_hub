<!--⚠️ يحتوي هذا الملف على صياغة خاصة بمنشئ الوثائق (تشبه MDX) وقد لا تظهر على نحو صحيح في عارض Markdown.
هذا المحتوى باللغة العربية ويُعرض من اليمين إلى اليسار عند دعم منشئ الوثائق للغة `ar`.
-->

# التثبيت

قبل البدء، يلزم إعداد بيئتك بتثبيت الحزم المناسبة.

تُختبر `huggingface_hub` على **Python 3.10 أو أحدث**.

## التثبيت باستخدام pip

يوصى بشدة بتثبيت `huggingface_hub` في [بيئة افتراضية](https://docs.python.org/3/library/venv.html).
إذا لم تكن معتادًا على البيئات الافتراضية في Python، فاطلع على هذا
[الدليل](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/).
تسهّل البيئة الافتراضية إدارة المشاريع المختلفة وتجنّب مشكلات توافق الاعتماديات.

ابدأ بإنشاء بيئة افتراضية في دليل مشروعك:

```bash
python -m venv .venv
```

فعّل البيئة الافتراضية. على Linux وmacOS:

```bash
source .venv/bin/activate
```

ولتنشيط البيئة الافتراضية على Windows:

```bash
.venv/Scripts/activate
```

أنت الآن جاهز لتثبيت `huggingface_hub` [من سجل PyPI](https://pypi.org/project/huggingface-hub/):

```bash
pip install --upgrade huggingface_hub
```

بعد الانتهاء، [تحقق من التثبيت](#check-installation) للتأكد من أنه يعمل على نحو صحيح.

### تثبيت الاعتماديات الاختيارية

بعض اعتماديات `huggingface_hub` [اختيارية](https://setuptools.pypa.io/en/latest/userguide/dependency_management.html#optional-dependencies) لأنها ليست مطلوبة لتشغيل الميزات الأساسية في `huggingface_hub`. لكن قد لا تتوفر بعض ميزات `huggingface_hub` إذا لم تثبّت الاعتماديات الاختيارية.

يمكنك تثبيت الاعتماديات الاختيارية عبر `pip`:
```bash
# ثبّت اعتماديات الميزات الخاصة بـ torch وميزات MCP معًا.
pip install 'huggingface_hub[mcp,torch]'
```

فيما يلي قائمة بالاعتماديات الاختيارية في `huggingface_hub`:
- `fastai` و`torch`: اعتماديات لتشغيل الميزات الخاصة بأطر العمل.
- `dev`: اعتماديات للمساهمة في المكتبة. تشمل `testing` (لتشغيل الاختبارات) و`typing` (لتشغيل فاحص الأنواع) و`quality` (لتشغيل أدوات الفحص).



### التثبيت من المصدر

قد يكون من المفيد في بعض الحالات تثبيت `huggingface_hub` مباشرةً من المصدر.
ويتيح لك ذلك استخدام إصدار `main` الأحدث بدلًا من أحدث إصدار مستقر.
ويفيد إصدار `main` للبقاء على اطلاع بأحدث التطورات، مثلًا إذا أُصلح خطأ بعد
آخر إصدار رسمي ولم يُصدر إصدار جديد بعد.

لكن يعني ذلك أن إصدار `main` قد لا يكون مستقرًا دائمًا. نسعى إلى إبقاء إصدار
`main` قابلًا للتشغيل، وتُحل معظم المشكلات عادةً خلال ساعات أو يوم. إذا واجهت
مشكلة، فافتح Issue لكي نصلحها بسرعة أكبر.

```bash
pip install git+https://github.com/huggingface/huggingface_hub
```

عند التثبيت من المصدر، يمكنك أيضًا تحديد فرع بعينه. ويفيد ذلك إذا أردت اختبار
ميزة جديدة أو إصلاح خطأ لم يُدمج بعد:

```bash
pip install git+https://github.com/huggingface/huggingface_hub@my-feature-branch
```

بعد الانتهاء، [تحقق من التثبيت](#check-installation) للتأكد من أنه يعمل على نحو صحيح.

### تثبيت قابل للتحرير

يتيح لك التثبيت من المصدر إعداد [تثبيت قابل للتحرير](https://pip.pypa.io/en/stable/topics/local-project-installs/#editable-installs).
وهذا تثبيت متقدم إذا كنت تخطط للمساهمة في `huggingface_hub` وتحتاج إلى اختبار تغييرات في الشيفرة. يلزمك استنساخ نسخة محلية من `huggingface_hub` على جهازك.

```bash
# أولًا، استنسخ المستودع محليًا
git clone https://github.com/huggingface/huggingface_hub.git

# ثم ثبّت باستخدام العلامة -e
cd huggingface_hub
pip install -e .
```

تربط هذه الأوامر المجلد الذي استنسخته بمسارات مكتبة Python. وسيبحث Python الآن
داخل المجلد الذي استنسخته بالإضافة إلى مسارات مكتبة Python المعتادة.
فعلى سبيل المثال، إذا كانت حزم Python تُثبت عادةً في
`./.venv/lib/python3.13/site-packages/`، فسيبحث Python أيضًا في المجلد
`./huggingface_hub/` الذي استنسخته.

## تثبيت واجهة سطر أوامر Hugging Face

استخدم أدوات التثبيت ذات الأمر الواحد لإعداد واجهة سطر أوامر `hf` من دون المساس ببيئة Python:

على macOS وLinux:

```bash
curl -LsSf https://hf.co/cli/install.sh | bash
```

على Windows:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://hf.co/cli/install.ps1 | iex"
```

لترقية تثبيت موجود، نفّذ `hf update`؛ إذ يكتشف طريقة تثبيت `hf` (أداة التثبيت المستقلة أو Homebrew أو pip) ويشغّل الأمر الموافق.

## التثبيت باستخدام conda

إذا كنت أكثر ألفة بها، يمكنك تثبيت `huggingface_hub` باستخدام [قناة conda-forge](https://anaconda.org/conda-forge/huggingface_hub):


```bash
conda install -c conda-forge huggingface_hub
```

بعد الانتهاء، [تحقق من التثبيت](#check-installation) للتأكد من أنه يعمل على نحو صحيح.

## التحقق من التثبيت

بعد التثبيت، تحقق من أن `huggingface_hub` يعمل كما ينبغي بتنفيذ الأمر الآتي:

```bash
python -c "from huggingface_hub import model_info; print(model_info('gpt2'))"
```

يجلب هذا الأمر معلومات من Hub عن نموذج [gpt2](https://huggingface.co/gpt2).
ويجب أن يشبه الخرج ما يلي:

```text
Model Name: gpt2
Tags: ['pytorch', 'tf', 'jax', 'tflite', 'rust', 'safetensors', 'gpt2', 'text-generation', 'en', 'doi:10.57967/hf/0039', 'transformers', 'exbert', 'license:mit', 'has_space']
Task: text-generation
```

## قيود Windows

بهدف إتاحة تعلّم الآلة الجيد في كل مكان، صُممت `huggingface_hub` لتعمل على
أنظمة متعددة، وخصوصًا على الأنظمة المبنية على Unix وWindows. لكن توجد بعض
الحالات التي تواجه فيها `huggingface_hub` قيودًا عند تشغيلها على Windows.
فيما يلي قائمة شاملة بالمشكلات المعروفة. أخبرنا من فضلك إذا واجهت مشكلة غير
موثقة بفتح [Issue على GitHub](https://github.com/huggingface/huggingface_hub/issues/new/choose).

- يعتمد نظام ذاكرة التخزين المؤقت في `huggingface_hub` على الروابط الرمزية لتخزين الملفات التي تُنزّل من Hub بكفاءة. في Windows، يجب تفعيل وضع المطور أو تشغيل النص البرمجي كمسؤول لتمكين الروابط الرمزية. وإذا لم تكن مفعلة، فسيظل نظام التخزين المؤقت يعمل، لكن بطريقة غير محسّنة. اقرأ قسم [قيود ذاكرة التخزين المؤقت](./guides/manage-cache#limitations) لمزيد من التفاصيل.
- قد تحتوي مسارات الملفات على Hub على محارف خاصة (مثل `"path/to?/my/file"`). ويفرض Windows قيودًا أشد على [المحارف الخاصة](https://learn.microsoft.com/en-us/windows/win32/intl/character-sets-used-in-file-names)، مما يجعل تنزيل هذه الملفات على Windows مستحيلًا. نأمل أن تكون هذه حالة نادرة. تواصل مع مالك المستودع إذا ظننت أن هذا خطأ أو معنا لمعرفة الحل.


## الخطوات التالية

بعد تثبيت `huggingface_hub` على جهازك بشكل صحيح، قد ترغب في
[إعداد متغيرات البيئة](package_reference/environment_variables) أو الاطلاع على
أحد [الأدلة](guides/overview) للبدء.
