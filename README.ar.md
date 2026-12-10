# Cookmedical – Værktøjs status

صفحة ويب بسيطة تتحقق من حالة أي أداة (Værktøj): هل هي **SW Valid** وهل هي **Process Valid**، وتعرض صورتها إن وُجدت.

## طريقة الاستخدام

1. افتح `index.html` في المتصفح. لا يحتاج البرنامج إلى سيرفر أو إنترنت.
2. اكتب في حقل **Værktøjet nummer eller navn**:
   - **رقماً**، مثل `EQ00011597` أو `52580` أو `52580-C`، أو رقم Asset مثل `1006378`. تظهر النتيجة أثناء الكتابة.
   - **جزءاً من الاسم**، مثل `balloon` أو `ballonmaskine ø2`. تظهر اقتراحات بأسماء الأدوات. اختر اقتراحاً بالماوس، أو بالأسهم ثم Enter. وإذا ضغطت **Søg** دون اختيار، يُستخدم أول اقتراح.
3. **امسح باركود** فيه رقم Asset:
   - **ماسح يدوي (USB/Bluetooth):** المؤشر يكون في حقل البحث عند فتح الصفحة. امسح الباركود فيبدأ البحث مباشرة. بعد كل بحث يكون النص محدداً، فيحل المسح التالي محله.
   - **كاميرا الهاتف/التابلت:** اضغط **Scan** ووجّه الكاميرا نحو الباركود. يظهر الزر فقط على الهاتف والتابلت (iPhone و Android)، وليس على الكمبيوتر. يُستخدم قارئ الباركود الخاص بالمتصفح إن وُجد، وإلا مكتبة ZXing (`zxing.min.js`). الكاميرا تعمل فقط عند فتح الصفحة من سيرفر ويب عبر **https** (وليس كملف).
4. **الوضع الفاتح أو الداكن:** اضغط الزر أعلى اليمين (**☾ Mørk** / **☀ Lys**). يحفظ المتصفح اختيارك. في المرة الأولى تتبع الصفحة إعداد النظام.
5. **قطع الغيار (Reservedele):** اضغط زر **Reservedele** تحت **Søg**، فتُفتح صفحة `reservedele.html`. ابحث بحقل واحد أو أكثر من **Description** و **Bin** و **Part**. تظهر النتيجة أثناء الكتابة: **Description** و **Bin** و **Part** و **Store Quantity**. إذا ملأت أكثر من حقل، يجب أن تتطابق كلها. في Description يجب أن توجد كل الكلمات، بأي ترتيب. تظهر 100 نتيجة كحد أقصى في كل مرة. اضغط **← Værktøjs status** للرجوع.

## ماذا يعرض البرنامج

| النتيجة | المصدر |
|---|---|
| **Equipment name** | عمود **Description** في `ASSET_DATA` في `asset-data.js` (من værktøj.xlsx). إذا كان الرقم يشمل عدة صفوف، يظهر الاسم بدون "(...)" وبدون تكرار، مثل `Pulling machine - Nedtrækningsmaskine`. إذا لم يوجد الرقم هناك: الاسم من `SW_TOOL_DATA` |
| **SW Valid / Not SW Valid** | `SW_TOOL_DATA` في `data.js` (من D00174522-Rev105.xlsx) |
| `Active` ← "SW Valid" (أخضر) | |
| `Obsolete` ← "Not SW Valid" (أحمر) | |
| **Quality Risk Group** و **Status (værktøj)** و **Location** | `ASSET_DATA` في `asset-data.js` (من værktøj.xlsx) |
| **Process Valid / Not process Valid** | `PROCESS_TOOL_DATA` في `data.js` (من D00018073-Rev075.xlsx) |
| **Billede** (صورة الأداة) | مجلد `images/tools/` |

البحث بالرقم يستخدم هذه الأعمدة:

- في بيانات SW: `eq` (EQ-Number) و `dnum` (D-number) و `legacy` (Legacy number).
- في værktøj.xlsx: **Alias** و **Asset** و **Category** (رقم EQ). وإذا لم يوجد شيء، يُقارَن برقم Alias الذي قبل أول "-"، مثل `154071` يجد `154071-∞_ID3980`.

البحث بالاسم يستخدم عمود **Description** في værktøj.xlsx. يجب أن تكون كل الكلمات المكتوبة موجودة في الاسم، بأي ترتيب.

إذا لم يكن رقم Asset موجوداً في بيانات SW، يستخدم البرنامج رقم Alias ورقم EQ الخاصين بالأداة من værktøj.xlsx. وإذا كان رقم EQ يشمل عدة Assets، تظهر كل القيم المختلفة، مثل "Installed, Retired".

وإذا لم يوجد الرقم بعد ذلك، يبحث البرنامج بالرقم الذي قبل أول "-"، مثل `154426-1,30-∞_ID5247` ← `154426`. هذا يشمل حالة SW و Process Valid والصورة.

**عدة إصدارات:** إذا بحثت برقم بدون نهاية، مثل `154573`، ووُجدت له عدة إصدارات في D00174522 (`154573-A` و `154573-B`)، يظهر كل إصدار في سطر خاص مع **SW Valid / Not SW Valid** و **Process Valid / Not process Valid**. والأمر نفسه لرقم EQ يشمل عدة إصدارات. يكون الإصدار Process Valid إذا كان رقم Legacy أو D-number الخاص به موجوداً في D00018073، أو إذا كان الرقم الذي بحثت عنه نفسه موجوداً هناك.

البحث لا يفرّق بين الحروف الكبيرة والصغيرة.

إذا كانت الأداة موجودة في værktøj.xlsx فقط، يظهر Equipment name مع رسالة "Værktøjet ikke på SW Valid list". وإذا لم يوجد الرقم أبداً تظهر رسالة: "Please check input or Værktøjet ikke på SW Valid list".

## الملفات

```
index.html        هيكل الصفحة
style.css         التصميم (والخط مضمَّن داخله)
script.js         منطق البحث وعرض النتائج والصور
common.js         التاريخ وزر الوضع الفاتح/الداكن (تستخدمه الصفحتان)
data.js           بيانات D00174522 و D00018073
asset-data.js     بيانات værktøj.xlsx
zxing.min.js      مكتبة ZXing 0.23.0 (رخصة Apache-2.0) لقراءة الباركود بالكاميرا
reservedele.html  صفحة قطع الغيار (Reservedele)
reservedele.js    البحث والعرض في صفحة Reservedele
reservedele-data.js  بيانات Reservedele.xlsx
images/           الشعار والأيقونات
images/tools/     صور الأدوات
```

## صور الأدوات

المتصفح لا يستطيع عرض محتوى مجلد، لذلك يجرّب البرنامج أسماء ملفات محتملة بالترتيب حتى يجد صورة. الامتدادات المدعومة: `png`, `jpg`, `jpeg`, `webp`, `gif`.

ترتيب البحث عن الصورة:

1. **الرقم الكامل** كما كُتب، ثم أرقام الأداة الأخرى من البيانات. مثال: `153916-A.jpg`
2. **الرقم بدون الحرف الأخير**، ثم **الرقم الذي قبل أول "-"**. مثال: `52827-A` ← `52827.jpg`، `153227-∞` ← `153227.jpg`. ثم **أرقام Asset** للأداة من værktøj.xlsx، مثل `1007404.jpg`
3. **اسم مستعار** من قائمة `NAME_IMAGE_ALIASES` في `script.js`. مثال: `Balloon Machine` ← `Ballonmaskine.jpg`
4. **اسم المعدّة من بيانات SW** (D00174522) بعدة صيغ. مثال: `Laser welder.jpg`
5. **Description من værktøj.xlsx**: النص كاملاً، ثم كل جزء حول " - "، ثم كل جزء بدون "(...)". مثال: `Laser welder - Lasersvejser` ← `Laser welder` ← الاسم المستعار `Lasersvejser.jpg`. الخطوتان 3 و 4 تُطبَّقان أيضاً على كل اسم من هذه الأسماء.

**لإضافة صورة:** ضع الملف في `images/tools/` باسم رقم الأداة، مثل `52580.jpg`.
وإذا كان اسم الملف مختلفاً عن اسم المعدّة، أضف سطراً إلى `NAME_IMAGE_ALIASES`:

```js
"balloon machine": "Ballonmaskine.jpg",
```

> ملاحظة: إذا وُجد ملفان بالاسم نفسه وامتدادين مختلفين، تظهر صورة `.png` لأن البرنامج يجرّبها قبل `.jpg`.

## تحديث البيانات

1. استبدل محتوى `SW_TOOL_DATA` أو `PROCESS_TOOL_DATA` في `data.js` بالبيانات الجديدة من ملفات Excel.
   لملف værktøj.xlsx: استبدل صفوف `ASSET_DATA` في `asset-data.js`. كل صف بهذا الترتيب: `[Category, Alias, Asset, Description, Status, Quality Risk Group, Location]`.
   لملف Reservedele.xlsx: استبدل صفوف `PARTS_DATA` في `reservedele-data.js`. كل صف بهذا الترتيب: `[Part, Description, Bin, Store Quantity]`.
2. حدّث أسماء الملفات (Rev) في الـ footer داخل `index.html` (و `reservedele.html`).
3. **كبّر رقم الإصدار** `?v=46` في `index.html` و `reservedele.html` (مثلاً إلى `?v=47`). بدون ذلك قد تبقى المتصفحات تعرض الملفات القديمة المحفوظة في الكاش.
