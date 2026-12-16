<div dir="rtl">

![مُدرِك: رصد المخلفات بالدرون وترتيبها حسب الخطر](docs/img/banner.jpg)

<p align="center">
<a href="https://itufi1.github.io/mudrik/"><img alt="Live demo" src="https://img.shields.io/badge/Live%20demo-itufi1.github.io%2Fmudrik-FF5A1F?style=for-the-badge"></a>
<img alt="YOLO11s" src="https://img.shields.io/badge/YOLO11s-mAP50%2073.2%25-1B3BE0?style=for-the-badge">
<img alt="ONNX in browser" src="https://img.shields.io/badge/ONNX-runs%20in%20browser-FFD23F?style=for-the-badge&labelColor=111318">
<img alt="Al Baha AI Hackathon 2026" src="https://img.shields.io/badge/Al%20Baha%20AI%20Hackathon-2026-111318?style=for-the-badge">
</p>

# مُدرِك · Mudrik

**مُدرِك** يحوّل فيديو الدرون إلى مهام تنظيف مرتّبة ومُثبتة بالصورة. نموذج YOLO11s يكتشف المخلفات في كل إطار، والنظام يرتّب البؤر بدرجة خطر، ويسندها لأقرب فريق ميداني، ثم يفحص صورة ما بعد التنظيف قبل إغلاق المهمة.

هاكاثون الباحة للذكاء الاصطناعي 2026 · مسار البيئة والاستدامة
الفريق: **طيف صالح الغامدي** · **شهد هلال الغامدي**

## المحتويات

- [جرّب النموذج الأولي](#جرّب-النموذج-الأولي)
- [فيديو العرض](#فيديو-العرض)
- [لقطات من المنصة](#لقطات-من-المنصة)
- [كيف يعمل](#كيف-يعمل)
- [النتائج](#النتائج)
- [التقنيات](#التقنيات)
- [هيكل المستودع](#هيكل-المستودع)
- [التشغيل محلياً](#التشغيل-محلياً)
- [الحدود الحالية والتطوير القادم](#الحدود-الحالية-والتطوير-القادم)
- [English summary](#english-summary)

## جرّب النموذج الأولي

يعمل من المتصفح مباشرة على الحاسب أو الجوال، بدون تثبيت.

| الصفحة | الرابط |
| --- | --- |
| الصفحة الرئيسية | [itufi1.github.io/mudrik](https://itufi1.github.io/mudrik/) |
| منصة المشرف | [#overview](https://itufi1.github.io/mudrik/#overview) |
| تطبيق الفرق الميدانية | [#mobile](https://itufi1.github.io/mudrik/#mobile) |
| تحليل صورة جديدة | [#analyze](https://itufi1.github.io/mudrik/#analyze) |
| مراقبة الرحلة والبث | [#live](https://itufi1.github.io/mudrik/#live) |

**خطوات مقترحة للمحكّمين:**

1. في لوحة المتابعة اضغط «اعتماد عالية الخطورة» ثم «إسناد المعتمدة لأقرب عامل».
2. افتح أي بؤرة من «البؤر المرصودة» لترى صورتها وحساب درجة الخطر والعمّال مرتّبين بالمسافة.
3. افتح تطبيق الفرق، وادخل بأي حساب (مثل سعيد W-104)، واقبل مهمة، ثم ارفع صورة بعد التنظيف.
4. من «تحليل صور جديدة» ارفع صورة جوية أو اختر إطاراً من رحلة الباحة.
5. من «مراقبة الرحلة» اختر «تسجيل الرحلة» لمشاهدة الكشف على فيديو الباحة.

لإرجاع البيانات لحالتها الأولى: الإعدادات ← «إعادة تعيين الحالة».

## فيديو العرض

جولة كاملة في المنصة والتطبيق (1:22 دقيقة): **[docs/mudrik-demo.mp4](docs/mudrik-demo.mp4)**

## لقطات من المنصة

<table>
<tr>
<td width="50%"><img src="docs/img/overview.jpg" alt="لوحة المتابعة"><br><b>لوحة المتابعة</b>: المؤشرات ومسار المعالجة وخريطة البؤر</td>
<td width="50%"><img src="docs/img/analyze.jpg" alt="تحليل صورة"><br><b>تحليل صورة</b>: 16 مخلفاً في إطار واحد، داخل المتصفح</td>
</tr>
<tr>
<td><img src="docs/img/live.jpg" alt="مراقبة الرحلة"><br><b>مراقبة الرحلة</b>: الكشف على فيديو الدرون أو البث المباشر</td>
<td><img src="docs/img/map.jpg" alt="الخريطة الحية"><br><b>الخريطة الحية</b>: البؤر حسب الخطورة ومواقع الفرق</td>
</tr>
<tr>
<td><img src="docs/img/incident.jpg" alt="تفاصيل البؤرة"><br><b>تفاصيل البؤرة</b>: درجة الخطر والإسناد والسجل</td>
<td><img src="docs/img/app.jpg" alt="تطبيق العامل"><br><b>تطبيق العامل</b>: الطلبات الجديدة والتوجيه للموقع</td>
</tr>
</table>

## كيف يعمل

```mermaid
flowchart LR
  A["الدرون<br/>فيديو مسجّل أو بث RTMP"] --> B["الكشف<br/>YOLO11s لكل إطار"]
  B --> C["التتبع<br/>ByteTrack"]
  C --> D["درجة الخطر<br/>وادٍ +3 · نباتات +2 · تجمّع +1"]
  D --> E["الإسناد<br/>أقرب عامل + العبء"]
  E --> F["التحقق<br/>صورة بعد التنظيف"]
  F -->|نظيف| G["إغلاق المهمة"]
  F -->|باقي مخلفات| E
```

1. **الالتقاط:** فيديو درون مسجّل أو بث RTMP مباشر.
2. **الكشف:** YOLO11s يحدد المخلفات في كل إطار.
3. **التتبع:** ByteTrack يربط البؤرة نفسها عبر الإطارات، وتُعتمد إذا ظهرت في 3 إطارات أو أكثر.
4. **الترتيب:** درجة خطر من 6. تكون عالية إذا بلغت نصف أعلى درجة، ومتوسطة من 30%. الأوزان قابلة للتعديل.
5. **الإسناد:** لأقرب عامل بالمسافة على الطريق (تقريباً 1.35 × الخط المستقيم)، مع إضافة 400 متر لكل مهمة مفتوحة عنده حتى يتوزع العبء.
6. **التحقق:** النموذج يفحص صورة ما بعد التنظيف، وإذا بقيت مخلفات ترجع المهمة للعامل.

## النتائج

**أداء النموذج** على 78 صورة اختبار ما شافها أثناء التدريب:

| المقياس | الإصدار الأول | بعد التدريب |
| --- | --- | --- |
| mAP50 | 58.8% | **73.2%** |
| Precision | 76.3% | **83.0%** |
| Recall | 53.0% | **68.1%** |

**من الاختبار الميداني:** إطارات حقيقية من رحلة الدرون في الباحة، قبل الكشف وبعده.

<table>
<tr>
<td width="33%"><img src="docs/img/field_raw.jpg" alt="إطار من رحلة الباحة قبل الكشف"><br><b>قبل:</b> إطار خام من فيديو الدرون</td>
<td width="33%"><img src="docs/img/field_detect_2.jpg" alt="كشف المخلفات على نفس الموقع"><br><b>بعد:</b> النموذج يحدد المخلفات في نفس الموقع</td>
<td width="33%"><img src="docs/img/field_detect_1.jpg" alt="كشف المخلفات في موقع آخر"><br><b>موقع ثاني:</b> مخلفات متفرقة حول تجمّع كبير</td>
</tr>
</table>

**الاختبار الميداني** على فيديو درون حقيقي صوّره الفريق في الباحة:

| المؤشر | القيمة |
| --- | --- |
| مدة الرحلة | 3:24 دقيقة |
| البؤر المرصودة | 152 |
| عالية الخطورة | 34 |
| زمن تحليل إطار واحد (16 مخلفاً) | 0.66 ثانية داخل المتصفح |

## التقنيات

| الجزء | التقنية |
| --- | --- |
| الكشف | YOLO11s (Ultralytics) مدرّب على UAVVaste، 772 صورة جوية |
| التشغيل | ONNX عبر onnxruntime-web داخل المتصفح |
| التتبع | ByteTrack |
| البث | MediaMTX (RTMP ← HLS) و hls.js |
| الخرائط | OpenStreetMap و OpenTopoMap |
| الواجهة | HTML و CSS و JavaScript على GitHub Pages |

## هيكل المستودع

</div>

```
mudrik/
├── index.html     # the whole app: landing page, supervisor platform, worker app
├── model/         # YOLO11s ONNX model, split into parts + manifest.json
├── ort/           # onnxruntime-web
├── vendor/        # hls.js for live streaming
├── data/          # basemap, Al Baha flight tracks, sample frames
├── brand/         # Mudrik logos and app icon
└── docs/          # demo video and screenshots
```

<div dir="rtl">

## التشغيل محلياً

</div>

```bash
git clone https://github.com/itufi1/mudrik.git
cd mudrik
python3 -m http.server 8080
# open http://localhost:8080
```

<div dir="rtl">

**البث المباشر (اختياري):** شغّل خادم MediaMTX على جهاز متصل بنفس الشبكة، وأرسل البث من الدرون أو من تطبيق Larix على الجوال إلى `rtmp://<عنوان الجهاز>:1935/live/drone`، ثم اختر «بث RTMP» في صفحة مراقبة الرحلة.

## الحدود الحالية والتطوير القادم

**الحدود الحالية:**

- إحداثيات البؤر تقديرية لأن الفيديو بدون بيانات GPS.
- النموذج يكتشف «مخلفات» كفئة واحدة، والمشرف يحدد النوع حالياً.
- دقة الكشف على فيديو الباحة نفسه ما انقاست بنسبة لعدم توفر صور موسومة منه.

**التطوير القادم:**

- [ ] إحداثيات دقيقة لكل إطار من ملف SRT الخاص بالدرون.
- [ ] تصنيف نوع المخلفات آلياً من تصنيفات المشرفين.
- [ ] طبقة أودية تلقائية من بيانات التضاريس.
- [ ] رحلات مجدولة والتوسع لمناطق ثانية.
- [ ] الربط مع أنظمة البلاغات في الأمانات.

## المراجع

- Kraft, M. et al. *Autonomous, onboard vision-based trash and litter detection in low altitude aerial images collected by an unmanned aerial vehicle* (UAVVaste). Remote Sensing, 2021.
- Jocher, G. et al. Ultralytics YOLO11, 2024.
- Zhang, Y. et al. *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*. ECCV, 2022.
- بيانات الخريطة © OpenStreetMap contributors، ونمط OpenTopoMap (CC-BY-SA).

</div>

---

## English summary

**Mudrik** turns drone video into ranked, photo-verified cleanup tasks. A YOLO11s model (trained on 772 UAVVaste aerial images; mAP50 73.2% on a held-out test set) detects waste in every frame. ByteTrack merges detections into hotspots, and a transparent rule-based score ranks them by risk (near a wadi +3, vegetation +2, cluster +1). The nearest available worker gets the task, and the model checks an after-cleanup photo before it closes. Everything runs in the browser via ONNX, and live RTMP streams are supported through MediaMTX.

On a real 3:24 drone flight over Al Baha, Mudrik found 152 hotspots, 34 of them high-risk.

**Try it:** https://itufi1.github.io/mudrik/ · **Demo video:** [docs/mudrik-demo.mp4](docs/mudrik-demo.mp4)

Built by Teef Saleh Alghamdi and Shahad Helal Alghamdi for the Al Baha University AI Hackathon 2026 (Environment & Sustainability track).
