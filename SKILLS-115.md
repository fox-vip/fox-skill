# مهارات FOX — 115 مهارة


## 8-bit-game

---
name: 8-bit-game
description: "عالم لعبة قديم: شخصية تجري وتقفز، والنقاط بتزيد مع كل معلومة. استخدمها عندما يطلب المستخدم لعبة البكسل أو 8-bit Game."
---

# لعبة البكسل · 8-bit Game

عالم لعبة قديم: شخصية تجري وتقفز، والنقاط بتزيد مع كل معلومة.

## المدخلات
3 نقاط أو إنجازات تتحول لنقاط في اللعبة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
شبكة بكسل 8×8 وألوان محدودة وشخصية من اختراعك.

## خط الحركة
1. المشهد يتحرك في خطوات 10 إطارات
2. قفزة عند كل نقطة
3. النقاط وشريط الطاقة يزيدون

## تجنّب
- شخصيات ألعاب معروفة
- حواف ناعمة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#5AA9E6'); const p = 8, px = (x, y, w, h, f) => { c.fillStyle = f; c.fillRect(Math.round(x) * p, Math.round(y) * p, w * p, h * p); }, st = Math.floor(t * 10) / 10; [[8, 6], [40, 4], [62, 9]].forEach(([x, y]) => { const q = x - st; px(q, y, 9, 2, '#fff'); px(q + 2, y - 1, 5, 1, '#fff'); }); for (let i = 0; i < 12; i++) px(i * 14 - st * 3 % 14, 30 - i % 3 * 2, 10, 8 + i % 3 * 2, '#3C8D5A'); px(0, 37, 80, 2, '#7BD34E'); px(0, 39, 80, 8, '#9C5F32'); for (let i = 0; i < 26; i++) px(i * 6 - st * 10 % 6, 40 + i % 3, 2, 1, '#74431F');
  const jump = Math.max(0, Math.sin((t - 1.2) * PI / .8)) * (t > 1.2 && t < 2 || t > 2.8 && t < 3.6 ? 11 : 0), y = 27 - jump, f = Math.floor(t * 8) % 2; px(24, y, 6, 2, '#D7263D'); px(23, y + 2, 7, 3, '#F2C49B'); px(28, y + 2, 1, 1, '#222'); px(23, y + 5, 7, 3, '#2E4057'); px(f ? 23 : 25, y + 8, 2, 2, '#222'); px(f ? 28 : 26, y + 8, 2, 2, '#222'); [[1.6, 58], [3.2, 84]].forEach(([h, x]) => { const q = x - st * 11 - (h > 2 ? -8 : 0); if (t < h) { px(q + 6, 18, 4, 4, '#FFD23F'); px(q + 7, 19, 1, 2, '#fff'); } else if (t < h + .5) txt(c, '+100', 230, 120 - (t - h) * 70, 26, '#fff', { d: 'ltr', w: 900 }); }); const s = (t > 1.6 ? 100 : 0) + (t > 3.2 ? 100 : 0); box(c, 16, 14, 190, 36, 0, '#1b1b2f'); for (let i = 0; i < 8; i++) px(3 + i * 2.6, 3, 2, 1.6, i < 3 + s / 40 ? '#7BD34E' : '#444'); txt(c, 'المستوى ٢', 622, 34, 25, '#fff', { a: 'right', w: 900 }); txt(c, String(s).padStart(4, '0'), 320, 34, 26, '#FFD23F', { d: 'ltr', w: 900 });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## active-word-captions

---
name: active-word-captions
description: "كابشن عربي سليم يلوّن الكلمة اللي بتتقال دلوقتي. استخدمها عندما يطلب المستخدم كابشن الكلمة الحالية أو Active-Word Captions."
---

# كابشن الكلمة الحالية · Active-Word Captions

كابشن عربي سليم يلوّن الكلمة اللي بتتقال دلوقتي.

## المدخلات
فيديو، وكلمات بتوقيتها من Whisper. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
أربع كلمات في السطر، بخط عريض وحد داكن.

## خطوات العمل
1. فرّغ الصوت
2. راجع الإملاء
3. ولّد ملف ASS
4. احرقه على الفيديو

## تجنّب
- حرق الكابشن قبل مراجعة النص
- كابشن يغطي الوش

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `wordcap.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### wordcap.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash wordcap.sh input.mp4 words.json output.mp4
# words.json: [{"w":"اكتب","s":0.2,"e":0.6}, ...] من Whisper بتوقيت الكلمات، وبعد مراجعة الإملاء
set -euo pipefail
IN=$1 WORDS=$2 OUT=$3
export FONT=${FONT:-Rubik} N=${N:-4} HI=${HI:-3DC8FF}   # HI لون الكلمة الحالية بترتيب BGR
IFS=, read -r W H < <(ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 "$IN")
python3 - "$WORDS" "$W" "$H" > captions.ass <<'PY'
import json, os, sys
words, W, H = json.load(open(sys.argv[1], encoding='utf-8')), int(sys.argv[2]), int(sys.argv[3])
font, n, hi = os.environ['FONT'], int(os.environ['N']), os.environ['HI']
ts = lambda x: f'{int(x//3600)}:{int(x%3600//60):02}:{x%60:05.2f}'
size = round(min(W, H) * .085)
print(f'''[Script Info]
ScriptType: v4.00+
PlayResX: {W}
PlayResY: {H}
[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, OutlineColour, BackColour, Bold, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: C,{font},{size},&H00FFFFFF,&H00140A12,&H00000000,-1,1,{max(2, size//14)},0,2,60,60,{round(H*.12)},-1
[Events]
Format: Layer, Start, End, Style, Text''')
for g in range(0, len(words), n):
    line = words[g:g+n]
    for i, w in enumerate(line):
        end = line[i+1]['s'] if i + 1 < len(line) else w['e'] + .15
        t = ' '.join((r'{\c&H' + hi + '&}' + x['w'] + r'{\c&HFFFFFF&}') if j == i else x['w'] for j, x in enumerate(line))
        print(f"Dialogue: 0,{ts(w['s'])},{ts(end)},C,{t}")
PY
ffmpeg -y -v error -i "$IN" -vf "ass=captions.ass" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## agentic-awesome-skills

---
name: agentic-awesome-skills
description: "مكتبة مرجعية ضخمة للمهارات عند الحاجة فقط. أي حاجة تتاخد منها لازم فحص كامل بمهارة رقم واحد وبجميع أدوات الكوكتيل قبل الاستخدام، ومن غير نقاش."
---

# المكتبة الضخمة المرجعية · Agentic Awesome Skills

مكتبة مرجعية ضخمة للمهارات عند الحاجة فقط. أي حاجة تتاخد منها لازم فحص كامل بمهارة رقم واحد وبجميع أدوات الكوكتيل قبل الاستخدام، ومن غير نقاش.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## archify

---
name: archify
description: "رسوم وخرائط ومخططات تفاعلية تشرح الأنظمة والعمليات بصريًا."
---

# رسوم وخرائط تفاعلية · Archify

رسوم وخرائط ومخططات تفاعلية تشرح الأنظمة والعمليات بصريًا.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## awesome-gamedev

---
name: awesome-gamedev
description: "مهارات ألعاب لمحركات معروفة، واختيار المناسب حسب فكرة اللعبة والموبايل والمتصفح، بأبسط تقنية تحقق الجودة."
---

# صناعة الألعاب · Awesome Gamedev

مهارات ألعاب لمحركات معروفة، واختيار المناسب حسب فكرة اللعبة والموبايل والمتصفح، بأبسط تقنية تحقق الجودة.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## bar-chart-race

---
name: bar-chart-race
description: "أعمدة أفقية تتسابق وتبدّل ترتيبها مع مرور السنين. استخدمها عندما يطلب المستخدم سباق الأعمدة أو Bar Chart Race."
---

# سباق الأعمدة · Bar Chart Race

أعمدة أفقية تتسابق وتبدّل ترتيبها مع مرور السنين.

## المدخلات
جدول: الاسم والقيمة لكل سنة، ومصدر البيانات. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خلفية ورقية فاتحة، ولون ثابت لكل اسم طول الفيديو، والسنة كبيرة وباهتة.

## خط الحركة
1. الأعمدة تمتد من الصفر
2. القيم تتحرك باستمرار والترتيب يتبدّل بنعومة
3. السنة تعدّ مع القيم
4. توقف ثانية على النتيجة

## تجنّب
- تغيير لون الاسم أثناء السباق
- محور لا يبدأ من الصفر

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.2`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#FFFDF8'); const N = [['الرياض', '#0F7B6C', 40, 96], ['القاهرة', '#E4572E', 70, 88], ['دبي', '#2E5EAA', 52, 74], ['عمّان', '#F2B134', 60, 48], ['تونس', '#8E5BA6', 34, 41]], v = N.map((n, i) => n[2] + (n[3] - n[2]) * mv(t, .5 + i * .05, 3.6) + Math.sin(t * 1.4 + i * 2) * 3 * (1 - mv(t, 3, 1)));
  txt(c, 'سباق الأرقام', 612, 38, 30, '#1d1d1f', { a: 'right', w: 900 }); txt(c, String(2016 + Math.floor(mv(t, .5, 3.6) * 10)), 34, 316, 66, '#E7E1D5', { a: 'left', d: 'ltr', w: 900 });
  N.forEach((n, i) => { const rank = v.reduce((s, q, j) => s + clamp((q - v[i]) / 3 + (j === i ? 0 : .5)) * (j !== i), 0), y = 82 + rank * 53, w = 4.2 * v[i] * at(t, .1, .5); box(c, 520 - w, y, w, 40, 8, n[1]); txt(c, n[0], 610, y + 21, 21, '#1d1d1f', { a: 'right' }); txt(c, String(Math.round(v[i])), 520 - w + 12, y + 21, 19, '#fff', { a: 'left', d: 'ltr' }); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## beat-cut

---
name: beat-cut
description: "يقطع بين لقطاتك مع نبضات الموسيقى بالظبط. استخدمها عندما يطلب المستخدم المونتاج على الإيقاع أو Beat Cut."
---

# المونتاج على الإيقاع · Beat Cut

يقطع بين لقطاتك مع نبضات الموسيقى بالظبط.

## المدخلات
موسيقى مرخصة وسرعتها BPM، و3 لقطات أو أكثر. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
كل قطع على نبضة أو كل نبضتين.

## خطوات العمل
1. اعرف الـBPM
2. رتّب اللقطات
3. قطع كل نبضتين للبداية وكل نبضة للذروة

## تجنّب
- موسيقى بدون ترخيص
- BPM تقريبي

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `beat.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### beat.sh
```bash
#!/usr/bin/env bash
# الاستخدام: BPM=120 EVERY=2 bash beat.sh music.mp3 output.mp4 clip1.mp4 clip2.mp4 ...   (قطع كل EVERY نبضة)
set -euo pipefail
MUSIC=$1 OUT=$2; shift 2
L=$(python3 -c "print(round(60/${BPM:-120}*${EVERY:-2},4))"); N=${CUTS:-8}
IN=() F="" J=""
for ((i=0;i<N;i++)); do f=${!#}; k=$((i % $# + 1)); f=${!k}
  IN+=(-ss "$(python3 -c "print(round(($i//$#)*$L,3))")" -t "$L" -i "$f")
  F+="[$i:v]fps=30,scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,trim=duration=$L,setpts=PTS-STARTPTS[v$i];"; J+="[v$i]"; done
ffmpeg -y -v error "${IN[@]}" -i "$MUSIC" -filter_complex "$F${J}concat=n=$N:v=1:a=0[v]" -map "[v]" -map "$N:a" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -shortest "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## before-after-wipe

---
name: before-after-wipe
description: "خط أبيض يمشي بين نسختين من نفس اللقطة ويوضّح الفرق. استخدمها عندما يطلب المستخدم قبل وبعد أو Before / After Wipe."
---

# قبل وبعد · Before / After Wipe

خط أبيض يمشي بين نسختين من نفس اللقطة ويوضّح الفرق.

## المدخلات
لقطتين بنفس الكادر والمدة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
نفس الكادر بالظبط والفاصل خط واحد.

## خطوات العمل
1. طابق اللقطتين
2. الخط يروح ويرجع في 5 ث
3. سيب ثانية على كل ناحية

## تجنّب
- كادرين مختلفين
- مقارنة بإضاءة مختلفة تضلل

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `wipe.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### wipe.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash wipe.sh before.mp4 after.mp4 output.mp4   (PERIOD زمن الذهاب والعودة)
set -euo pipefail
A=$1 B=$2 OUT=$3 P=${PERIOD:-5}
X="(W/2+W*0.42*sin(2*PI*t/$P))"
ffmpeg -y -v error -i "$A" -i "$B" -f lavfi -i "color=white:s=8x1080:r=30" -filter_complex "
[0:v]fps=30,scale=1920:1080,setsar=1[a];[1:v]fps=30,scale=1920:1080,setsar=1[b];
color=black:s=1920x1080:r=30[k];color=white:s=1920x1080:r=30[w];[k][w]overlay=x='$X-W':shortest=0,format=gray[mask];
[a]format=yuva420p[af];[af][mask]alphamerge[left];[b][left]overlay=shortest=1[m];[m][2:v]overlay=x='$X-4':shortest=1[v]" -map "[v]" -map "1:a?" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy -shortest "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## blueprint-draw

---
name: blueprint-draw
description: "قلم يرسم مخطط أبيض على ورق أزرق، وبعده تظهر المقاسات. استخدمها عندما يطلب المستخدم المخطط الهندسي أو Blueprint Draw."
---

# المخطط الهندسي · Blueprint Draw

قلم يرسم مخطط أبيض على ورق أزرق، وبعده تظهر المقاسات.

## المدخلات
الشكل ومقاساته الحقيقية. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
شبكة زرقاء وخطوط بيضاء ومقاسات صفراء.

## خط الحركة
1. القلم يرسم خط بخط
2. المقاسات تمتد من المنتصف
3. جدول العنوان يظهر في الآخر

## تجنّب
- مقاسات مخترعة
- تلوين المساحات

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.5`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const wid = (c, s, size, w = 700, f = 'Rubik') => { c.font = `${w} ${size}px ${f}, Tajawal, sans-serif`; return c.measureText(s).width; };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#1D4E89'); for (let i = 0; i < 33; i++) line(c, [[i * 20, 0], [i * 20, H]], `rgba(255,255,255,${i % 5 ? .07 : .16})`, 1); for (let i = 0; i < 19; i++) line(c, [[0, i * 20], [W, i * 20]], `rgba(255,255,255,${i % 5 ? .07 : .16})`, 1); const L = [[200, 290, 460, 290], [460, 290, 460, 160], [460, 160, 330, 80], [330, 80, 200, 160], [200, 160, 200, 290], [200, 160, 460, 160], [300, 290, 300, 210], [300, 210, 356, 210], [356, 210, 356, 290], [226, 190, 272, 190], [272, 190, 272, 236], [272, 236, 226, 236], [226, 236, 226, 190], [390, 190, 436, 190], [436, 190, 436, 236], [436, 236, 390, 236], [390, 236, 390, 190]]; let pen; L.forEach(([x, y, a, b], i) => { const k = clamp((t - .1 - i * .17) / .2); if (k > 0) { line(c, [[x, y], [mix(x, a, k), mix(y, b, k)]], '#fff', 3); if (k < 1) pen = [mix(x, a, k), mix(y, b, k)]; } }); if (pen) { dot(c, ...pen, 5, '#FFD166'); line(c, [pen, [pen[0] + 32, pen[1] - 44]], '#FFD166', 6); }
  const D = (x, y, a, b, s, st, v) => { const k = at(t, st, .5); if (!k) return; const mx = (x + a) / 2, my = (y + b) / 2; line(c, [[mix(mx, x, k), mix(my, y, k)], [mix(mx, a, k), mix(my, b, k)]], '#FFD166', 2); if (v) [y, b].forEach(q => line(c, [[x - 7, q], [x + 7, q]], '#FFD166', 2)); else [x, a].forEach(q => line(c, [[q, y - 7], [q, y + 7]], '#FFD166', 2)); fade(c, k, () => { const w = wid(c, s, 19) + 14; c.fillStyle = '#1D4E89'; c.fillRect(mx - w / 2, my - 13, w, 26); txt(c, s, mx, my, 19, '#FFD166'); }); }; D(200, 322, 460, 322, '١٢ م', 3.2); D(506, 80, 506, 290, '٨ م', 3.5, 1); fade(c, at(t, 3.8), () => { box(c, 30, 34, 126, 62, 0, null, '#fff', 2); txt(c, 'بيت العيلة', 93, 54, 19, '#fff'); txt(c, 'مقياس ١:١٠٠', 93, 79, 14, '#cfe0f5', { w: 500 }); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## boomerang-loop

---
name: boomerang-loop
description: "لحظة قصيرة تروح وترجع في لوب ناعم. استخدمها عندما يطلب المستخدم البوميرانج أو Boomerang Loop."
---

# البوميرانج · Boomerang Loop

لحظة قصيرة تروح وترجع في لوب ناعم.

## المدخلات
لقطة حركة واضحة من نص ثانية لثانية. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
لوب بلا قطع محسوس وسرعة أعلى شوية.

## خطوات العمل
1. اختار ذروة الحركة
2. اعكس اللقطة
3. كرّر 3 مرات

## تجنّب
- لقطة فيها كلام
- كاميرا بتتحرك كتير

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `boomerang.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### boomerang.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash boomerang.sh input.mp4 output.mp4 1.0 0.8 3   (البداية، المدة، عدد التكرارات)
set -euo pipefail
IN=$1 OUT=$2 S=$3 D=$4 N=${5:-3}
ffmpeg -y -v error -ss "$S" -t "$D" -i "$IN" -filter_complex "[0:v]fps=30,setpts=(PTS-STARTPTS)/1.3,split[a][b];[b]reverse,setpts=PTS-STARTPTS[r];[a][r]concat=n=2:v=1,loop=loop=$((N-1)):size=32767:start=0,setpts=N/30/TB[v]" -map "[v]" -an -r 30 -c:v libx264 -crf 18 -pix_fmt yuv420p "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## camera-hud

---
name: camera-hud
description: "إطار كاميرا بعلامة تسجيل ووقت يعدّ، لمشاهد الكواليس. استخدمها عندما يطلب المستخدم شاشة التصوير أو Camera HUD."
---

# شاشة التصوير · Camera HUD

إطار كاميرا بعلامة تسجيل ووقت يعدّ، لمشاهد الكواليس.

## المدخلات
لقطة كواليس أو فلوج. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
زوايا بيضا ونقطة حمرا وعداد.

## خطوات العمل
1. حدد هل المشهد كواليس
2. شغّل السكريبت
3. شيل الإطار مع أول لقطة رسمية

## تجنّب
- وقت مزيف على أنه دليل حقيقي
- نصوص صغيرة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `rechud.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### rechud.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash rechud.sh input.mp4 output.mp4   (شاشة كاميرا تسجيل بوقت حقيقي)
set -euo pipefail
IN=$1 OUT=$2
F=${FONTFILE:-$(fc-match -f '%{file}' 'DejaVu Sans Mono:bold')}
B=""; for c in "40:36:90:6" "40:36:6:70" "iw-130:36:90:6" "iw-46:36:6:70" "40:ih-42:90:6" "40:ih-106:6:70" "iw-130:ih-42:90:6" "iw-46:ih-106:6:70"; do B="$B,drawbox=${c%%:*}:$(echo "$c"|cut -d: -f2):$(echo "$c"|cut -d: -f3):$(echo "$c"|cut -d: -f4):white:fill"; done
T="fontfile=$F:fontcolor=white:fontsize=h/20"
ffmpeg -y -v error -i "$IN" -vf "${B#,},drawtext=$T:text='REC':x=110:y=62,drawtext=fontfile=$F:fontcolor=red:fontsize=h/14:text='●':x=64:y=52:enable='lt(mod(t,1),0.6)',drawtext=$T:text='%{pts\:hms}':x=w-tw-70:y=62" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## canvas-design

---
name: canvas-design
description: "بوسترات وتصميم بصري جاهز للنشر بهوية FOX، من غير شكل تقليدي أو مكرر."
---

# بوسترات وتصميم بصري · canvas-design

بوسترات وتصميم بصري جاهز للنشر بهوية FOX، من غير شكل تقليدي أو مكرر.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## celebration-burst

---
name: celebration-burst
description: "أعلام زينة وكونفيتي وكلمة تهنئة كبيرة لأي مناسبة. استخدمها عندما يطلب المستخدم احتفال وتهنئة أو Celebration Burst."
---

# احتفال وتهنئة · Celebration Burst

أعلام زينة وكونفيتي وكلمة تهنئة كبيرة لأي مناسبة.

## المدخلات
كلمة التهنئة ولمين. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
أزرق مخضر وبرتقالي، وزينة على خيطين.

## خط الحركة
1. الأعلام تنزل
2. الكلمة تقفز
3. الكونفيتي من الناحيتين
4. سطر الإهداء

## تجنّب
- كونفيتي يغطي الكلمة
- ومضات سريعة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 2.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#0F4C5C'); for (let r = 0; r < 2; r++) { c.beginPath(); for (let i = 0; i <= 64; i++) c.lineTo(i * 10, 40 + r * 34 + Math.sin(i / 64 * PI * 3) * 22); c.strokeStyle = '#fff'; c.lineWidth = 2; c.stroke(); for (let i = 0; i < 16; i++) { const k = back(t, .1 + i * .05 + r * .2, .5), x = 20 + i * 40, y = 40 + r * 34 + Math.sin(x / 640 * PI * 3) * 22; c.save(); c.translate(x, y); c.rotate(Math.sin(t * 3 + i) * .12); c.scale(1, Math.max(0, k)); poly(c, [[-15, 0], [15, 0], [0, 36]], ['#FB8B24', '#E36414', '#F2E8CF', '#9A031E', '#5FA8D3'][(i + r * 2) % 5]); c.restore(); } } const T = [...'مبروك']; pop(c, 320, 206, back(t, .9, .6), () => { txt(c, 'مبروك!', 5, 6, 104, '#0a3540', { w: 900 }); txt(c, 'مبروك!', 0, 0, 104, '#F2E8CF', { w: 900 }); }); for (let i = 0; i < 70; i++) { const q = t - 1.3 - i % 5 * .1; if (q < 0) continue; const s = i % 2 ? 1 : -1, x = (s > 0 ? -10 : 650) + s * (90 + i * 6 % 260) * Math.min(q, 2.4) * .9, y = 350 - (330 + i * 13 % 190) * q + 170 * q * q; c.save(); c.translate(x, y); c.rotate(q * 5 + i); c.fillStyle = ['#FB8B24', '#F2E8CF', '#5FA8D3', '#E36414'][i % 4]; c.fillRect(-6, -3 * Math.cos(q * 8 + i), 12, 6 * Math.cos(q * 8 + i)); c.restore(); } fade(c, at(t, 1.8), () => txt(c, 'لكل اللي نجحوا النهارده', 320, 296, 27, '#F2E8CF'));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## chalkboard-lesson

---
name: chalkboard-lesson
description: "مسألة تتحل خطوة خطوة على سبورة خضراء مع الرسم. استخدمها عندما يطلب المستخدم سبورة الطباشير أو Chalkboard Lesson."
---

# سبورة الطباشير · Chalkboard Lesson

مسألة تتحل خطوة خطوة على سبورة خضراء مع الرسم.

## المدخلات
مسألة وحلها بخطوات مراجعة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
سبورة خضراء بإطار خشب، وطباشير أبيض وثلاثة ألوان للرموز.

## خط الحركة
1. العنوان ينكتب
2. الشكل يترسم ضلع ضلع
3. الرموز بألوانها
4. الحل سطر بسطر

## تجنّب
- كل الخطوات مرة واحدة
- لون الرمز يتغير في المعادلة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const wid = (c, s, size, w = 700, f = 'Rubik') => { c.font = `${w} ${size}px ${f}, Tajawal, sans-serif`; return c.measureText(s).width; };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#21463B'); for (let i = 0; i < 50; i++) box(c, (i * 149) % 640, (i * 67) % 360, 60, 3, 2, 'rgba(255,255,255,.025)'); box(c, 0, 0, W, H, 0, null, '#8A5A34', 18); const C = '#F3F1E6', wr = (s, x, y, z, st, d, f = C, o = {}) => { const w = wid(c, s, z, 700); c.save(); c.beginPath(); const k = clamp((t - st) / d); o.d === 'ltr' ? c.rect(x - w / 2 - 8, y - z, (w + 16) * k, z * 2) : c.rect(x + w / 2 + 8 - (w + 16) * k, y - z, (w + 16) * k, z * 2); c.clip(); txt(c, s, x, y, z, f, o); c.restore(); }; wr('مساحة المثلث', 460, 62, 34, .1, .7); const P = [[96, 270], [292, 270], [226, 112]]; [[0, 1], [1, 2], [2, 0]].forEach(([a, b], i) => { const k = clamp((t - .9 - i * .35) / .35); if (k > 0) line(c, [P[a], [mix(P[a][0], P[b][0], k), mix(P[a][1], P[b][1], k)]], C, 5); }); c.save(); c.setLineDash([7, 7]); const k = clamp((t - 2) / .4); if (k > 0) line(c, [[226, 112], [226, 112 + 158 * k]], '#FFD166', 4); c.restore(); if (t > 2) c.strokeStyle = '#FFD166', c.lineWidth = 3, c.strokeRect(226, 254, 16, 16); wr('ع = 6', 98, 168, 25, 2.2, .3, '#FFD166'); wr('ق = 10', 194, 300, 25, 2.5, .3, '#FF9B85'); wr('½ × 10 × 6', 456, 170, 44, 2.9, .7, C, { d: 'ltr' }); wr('= 30 سم²', 456, 248, 52, 3.8, .6, '#9BE28A');
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## chapters-bar

---
name: chapters-bar
description: "شريط تقدّم بفواصل، وعنوان لكل فصل، وفصول محفوظة داخل الملف. استخدمها عندما يطلب المستخدم الفصول وشريط التقدم أو Chapters Bar."
---

# الفصول وشريط التقدم · Chapters Bar

شريط تقدّم بفواصل، وعنوان لكل فصل، وفصول محفوظة داخل الملف.

## المدخلات
فيديو طويل، وقائمة فصول بتوقيتها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
شريط رفيع تحت بلون واحد وعنوان في الركن.

## خطوات العمل
1. اكتب الفصول من النص
2. ولّد الشريط والعناوين
3. انسخ التوقيتات لوصف يوتيوب

## تجنّب
- فصول أقل من 10 ثوانٍ
- عناوين أطول من 4 كلمات

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `chapters.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### chapters.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash chapters.sh input.mp4 output.mp4 chapters.txt   (كل سطر: 0|المقدمة ثم 95|الشرح ...)
set -euo pipefail
IN=$1 OUT=$2 LIST=$3 COL=${COL:-0xFF3D3D} FONT=${FONT:-Rubik}
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$IN")
IFS=, read -r W H < <(ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 "$IN")
python3 - "$LIST" "$D" "$W" "$H" "$FONT" <<'PY'
import sys
lst, d, W, H, font = sys.argv[1], float(sys.argv[2]), int(sys.argv[3]), int(sys.argv[4]), sys.argv[5]
ch = [l.strip().split('|', 1) for l in open(lst, encoding='utf-8') if '|' in l]
ch = [(float(a), b) for a, b in ch]; ts = lambda x: f'{int(x//3600)}:{int(x%3600//60):02}:{x%60:05.2f}'
meta, ev, ticks = ';FFMETADATA1\n', '', []
for i, (a, n) in enumerate(ch):
    b = ch[i+1][0] if i + 1 < len(ch) else d
    meta += f'[CHAPTER]\nTIMEBASE=1/1000\nSTART={int(a*1000)}\nEND={int(b*1000)}\ntitle={n}\n'
    ev += f'Dialogue: 0,{ts(a)},{ts(min(b, a+3))},T,{{\\fad(200,300)}}{n}\n'
    if i: ticks.append(f'drawbox=x=iw-{a/d}*iw-3:y=ih-12:w=6:h=12:t=fill:c=white')
open('meta.txt', 'w', encoding='utf-8').write(meta)
open('ticks.txt', 'w').write(','.join(ticks) or 'null')
open('titles.ass', 'w', encoding='utf-8').write(f'''[Script Info]
ScriptType: v4.00+
PlayResX: {W}
PlayResY: {H}
[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, OutlineColour, BackColour, Bold, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: T,{font},{H//16},&H00FFFFFF,&H003D3DFF,&H003D3DFF,-1,3,{H//60},0,9,{W//30},{W//30},{H//20},-1
[Events]
Format: Layer, Start, End, Style, Text
{ev}''')
PY
ffmpeg -y -v error -i "$IN" -i meta.txt -f lavfi -i "color=$COL:s=${W}x12:r=30" -filter_complex "[0:v]drawbox=y=ih-12:w=iw:h=12:t=fill:c=white@0.3[b];[b][2:v]overlay=x='W-W*t/$D':y=H-12:shortest=1,$(cat ticks.txt),ass=titles.ass[v]" -map "[v]" -map "0:a?" -map_metadata 1 -map_chapters 1 -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy -t "$D" "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## chat-story

---
name: chat-story
description: "محادثة رأسية تظهر رسالة رسالة بمؤشر كتابة، وتنتهي بمفاجأة. استخدمها عندما يطلب المستخدم قصة الشات أو Chat Story."
---

# قصة الشات · Chat Story

محادثة رأسية تظهر رسالة رسالة بمؤشر كتابة، وتنتهي بمفاجأة.

## المدخلات
سيناريو من 6 إلى 12 رسالة، وأسماء مخترعة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
واجهة شات عامة بلا شعارات، وفقاعات كبيرة مقروءة على الموبايل.

## خط الحركة
1. مؤشر الكتابة نص ثانية قبل رسالة الطرف التاني
2. كل رسالة تقفز من ناحيتها
3. الشاشة تعتم وسؤال النهاية يظهر

## تجنّب
- تقليد تطبيق حقيقي أو محادثة حقيقية
- رسائل أطول من 6 كلمات

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const tall = (c, side, fn) => { fill(c, side); c.save(); c.beginPath(); c.rect(218, 0, 204, 360); c.clip(); c.translate(218, 0); c.scale(204 / 360, 204 / 360); fn(); c.restore(); c.strokeStyle = 'rgba(255,255,255,.14)'; c.lineWidth = 1.5; c.strokeRect(218, -4, 204, 368); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  tall(c, '#C9E4DE', () => { c.fillStyle = '#F6F1E7'; c.fillRect(0, 0, 360, 640); c.fillStyle = '#1F6F5C'; c.fillRect(0, 0, 360, 84); dot(c, 316, 46, 24, '#F4B942'); txt(c, 'سارة', 280, 38, 26, '#fff', { a: 'right' }); txt(c, 'متصلة الآن', 280, 64, 17, '#CDEBE2', { a: 'right', w: 500 });
    const M = [['وصلت؟', 0, .2, 120], ['لسه في الطريق', 1, 1.1, 200], ['الباب مفتوح', 0, 2, 180], ['أنا قافله بنفسي!', 1, 3.1, 226]]; let y = 118; M.forEach(([s, me, st, w]) => { const typing = t > st - .5 && t < st; if (typing && !me) { box(c, 330 - 84, y, 84, 46, 20, '#fff'); [0, 1, 2].forEach(i => dot(c, 330 - 58 + i * 16, y + 23 - 5 * Math.max(0, Math.sin(t * 9 - i)), 5, '#A9B5AF')); } const k = back(t, st, .3); pop(c, me ? 30 : 330, y + 30, k, () => { box(c, me ? 0 : -w, -30, w, 60, 22, me ? '#BDEBC9' : '#fff'); txt(c, s, me ? w / 2 : -w / 2, 1, 25, '#1d2b26', { w: 500 }); }); y += 82; }); if (t > 3.9) { fade(c, at(t, 3.9), () => { c.fillStyle = 'rgba(15,20,18,.78)'; c.fillRect(0, 470, 360, 170); txt(c, 'مين اللي جوّه؟', 180, 552, 44, '#fff', { w: 900 }); }); } });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## cinematic-grade

---
name: cinematic-grade
description: "أربع لوكات جاهزة: سينمائي ودافئ وبارد وأبيض وأسود، مع شريطين. استخدمها عندما يطلب المستخدم التلوين السينمائي أو Cinematic Grade."
---

# التلوين السينمائي · Cinematic Grade

أربع لوكات جاهزة: سينمائي ودافئ وبارد وأبيض وأسود، مع شريطين.

## المدخلات
لقطات متشابهة الإضاءة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ظلال مايلة للأزرق وإضاءات دافية وحواف أغمق.

## خطوات العمل
1. صحح الإضاءة الأول
2. طبّق اللوك
3. راجع لون البشرة
4. أضف الشريطين لو مناسبين

## تجنّب
- نفس اللوك على لقطات مختلفة بدون تصحيح
- شريطين فوق نصوص

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `grade.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### grade.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash grade.sh input.mp4 output.mp4   (LOOK=teal أو warm أو cold أو mono، BARS=1 للشريطين)
set -euo pipefail
IN=$1 OUT=$2 LOOK=${LOOK:-teal} BARS=${BARS:-1}
case $LOOK in
 teal) F="colorbalance=rs=-.12:gs=.02:bs=.14:rh=.08:gh=0:bh=-.05,eq=contrast=1.08:saturation=1.12";;
 warm) F="colortemperature=temperature=5200,eq=contrast=1.05:saturation=1.1:gamma=1.03";;
 cold) F="colortemperature=temperature=8200,eq=contrast=1.1:saturation=.88";;
 mono) F="hue=s=0,eq=contrast=1.22:gamma=.95";;
 *) echo "LOOK غير معروف" >&2; exit 1;;
esac
F="$F,curves=all='0/0.03 0.25/0.21 0.75/0.8 1/0.98',vignette=PI/5"
[ "$BARS" = 1 ] && F="$F,drawbox=y=0:w=iw:h=(ih-iw/2.39)/2:t=fill:c=black,drawbox=y=ih-(ih-iw/2.39)/2:w=iw:h=(ih-iw/2.39)/2:t=fill:c=black"
ffmpeg -y -v error -i "$IN" -vf "$F" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## claude-mem

---
name: claude-mem
description: "اللي يهم يتحفظ مكتوب وواضح ومنظم عشان ما يتنسيش، وما يتسجلش أو يتبعت حاجة خاصة من غير علم FOX."
---

# ذاكرة دائمة بروح آمنة · claude-mem

اللي يهم يتحفظ مكتوب وواضح ومنظم عشان ما يتنسيش، وما يتسجلش أو يتبعت حاجة خاصة من غير علم FOX.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## claude-youtube

---
name: claude-youtube
description: "تدقيق قناة من لينكها، أفكار فيديوهات، سكربتات وهوكات، عناوين ووصف ووسوم، بريف صورة مصغرة، تقويم محتوى، تحليل أرقام ومنافسين. المجاني فقط، والنشر والرفع بيد FOX وموافقته الصريحة."
---

# يوتيوب · claude-youtube

تدقيق قناة من لينكها، أفكار فيديوهات، سكربتات وهوكات، عناوين ووصف ووسوم، بريف صورة مصغرة، تقويم محتوى، تحليل أرقام ومنافسين. المجاني فقط، والنشر والرفع بيد FOX وموافقته الصريحة.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## cloudflare-skills

---
name: cloudflare-skills
description: "بناء ونشر على Cloudflare Workers عند الحاجة، بالمجاني فقط وبموافقة FOX الصريحة على النشر."
---

# بناء ونشر Workers · Cloudflare Skills

بناء ونشر على Cloudflare Workers عند الحاجة، بالمجاني فقط وبموافقة FOX الصريحة على النشر.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## code-typing

---
name: code-typing
description: "كود ينكتب حرف حرف بألوانه، وسطر مهم يتظلل بشرح عربي. استخدمها عندما يطلب المستخدم محرر الكود أو Code Typing."
---

# محرر الكود · Code Typing

كود ينكتب حرف حرف بألوانه، وسطر مهم يتظلل بشرح عربي.

## المدخلات
كود قصير يعمل، حتى 8 سطور. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
محرر داكن وأربعة ألوان للكود وشرح أصفر.

## خط الحركة
1. الكتابة بسرعة 38 حرف في الثانية
2. المؤشر يرمش
3. السطر المهم يتظلل
4. شرح عربي

## تجنّب
- كود ما اتجربش
- خط أصغر من ارتفاع 1/16

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#12263A'); shadow(c, 'rgba(0,0,0,.5)', 26, 14, () => box(c, 60, 36, 520, 288, 14, '#0B1724')); ['#FF6159', '#FFBD2E', '#28C941'].forEach((f, i) => dot(c, 82 + i * 18, 56, 5.5, f)); txt(c, 'render.py', 558, 57, 15, '#6F8CA8', { a: 'right', d: 'ltr', w: 500 }); const L = [[['def ', '#FF8FA3'], ['make_video', '#7CD5FF'], ['(idea):', '#DDE7F0']], [['    scenes ', '#DDE7F0'], ['= ', '#FF8FA3'], ['plan(idea)', '#7CD5FF']], [['    for ', '#FF8FA3'], ['s ', '#DDE7F0'], ['in ', '#FF8FA3'], ['scenes:', '#DDE7F0']], [['        draw(s, fps=', '#DDE7F0'], ['30', '#FFD166'], [')', '#DDE7F0']], [['    return ', '#FF8FA3'], ['"video.mp4"', '#9BE28A']]]; let n = Math.floor(Math.max(0, t - .3) * 38); if (t > 3.2) box(c, 62, 200, 516, 36, 0, `rgba(255,209,102,${.2 * at(t, 3.2)})`); c.save(); L.forEach((ln, i) => { let x = 108; const y = 102 + i * 39; txt(c, String(i + 1), 88, y, 17, '#3E5873', { d: 'ltr', a: 'right', w: 500, f: '"Courier New"' }); ln.forEach(([s, f]) => { const q = s.slice(0, Math.max(0, n)); n -= s.length; if (!q) return; txt(c, q, x, y, 22, f, { a: 'left', d: 'ltr', w: 700, f: '"Courier New"' }); x += c.measureText(q.replace(/ /g, '\u00a0')).width; if (n < 0 && n > -s.length && Math.floor(t * 4) % 2) { c.fillStyle = '#fff'; c.fillRect(x + 2, y - 13, 10, 25); } }); }); c.restore(); pop(c, 470, 292, back(t, 3.5), () => { box(c, -104, -23, 208, 46, 12, '#FFD166'); txt(c, '٣٠ إطار في الثانية', 0, 1, 20, '#12263A', { w: 800 }); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## color-pop

---
name: color-pop
description: "كل حاجة أبيض وأسود ما عدا لون واحد تختاره. استخدمها عندما يطلب المستخدم لون واحد أو Color Pop."
---

# لون واحد · Color Pop

كل حاجة أبيض وأسود ما عدا لون واحد تختاره.

## المدخلات
لقطة فيها عنصر بلون واضح. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
رمادي نضيف ولون واحد مشبع.

## خطوات العمل
1. خد كود اللون من الإطار
2. ظبط درجة القرب
3. راجع البشرة

## تجنّب
- لون قريب من البشرة
- أكثر من عنصر بنفس اللون

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `colorpop.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### colorpop.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash colorpop.sh input.mp4 output.mp4   (KEY اللون الباقي، وSIM درجة القرب منه)
set -euo pipefail
IN=$1 OUT=$2 KEY=${KEY:-0xF25C54} SIM=${SIM:-0.18}
ffmpeg -y -v error -i "$IN" -vf "colorhold=color=$KEY:similarity=$SIM:blend=0.08,format=yuv420p" -c:v libx264 -crf 18 -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## corner-presenter

---
name: corner-presenter
description: "يحط المتحدث في دائرة في ركن تسجيل الشاشة بإطار ملون. استخدمها عندما يطلب المستخدم المتحدث في الركن أو Corner Presenter."
---

# المتحدث في الركن · Corner Presenter

يحط المتحدث في دائرة في ركن تسجيل الشاشة بإطار ملون.

## المدخلات
تسجيل شاشة وفيديو الوش بنفس التوقيت. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
دائرة قطرها 15٪ من العرض وإطار بلون واحد.

## خطوات العمل
1. زامن الملفين
2. قص الوش مربع
3. حط الدائرة بعيد عن الأزرار

## تجنّب
- تغطية جزء مهم من الشاشة
- إطار بأكثر من لون

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `pip.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### pip.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash pip.sh screen.mp4 face.mp4 output.mp4   (الصوت من ملف الوجه، POS=right أو left)
set -euo pipefail
BG=$1 FACE=$2 OUT=$3 D=${D:-300} M=${M:-48} POS=${POS:-right}
[ "$POS" = left ] && X=$M || X="W-w-$M"
ffmpeg -y -v error -i "$BG" -i "$FACE" -filter_complex "
color=white:s=${D}x${D}:r=30,geq=lum='if(lte(hypot(X-W/2,Y-H/2),W/2-1),255,0)':cb=128:cr=128,format=gray[ring];
color=black:s=${D}x${D}:r=30,geq=lum='if(lte(hypot(X-W/2,Y-H/2),W/2-9),255,0)':cb=128:cr=128,format=gray[mask];
color=0x4ADEDE:s=${D}x${D}:r=30[c];[c][ring]alphamerge[frame];
[1:v]crop='min(iw,ih)':'min(iw,ih)',scale=$D:$D,format=yuva420p[f];[f][mask]alphamerge[face];
[0:v][frame]overlay=$X:H-h-$M:shortest=1[t];[t][face]overlay=$X:H-h-$M:shortest=1[v]" -map "[v]" -map "1:a?" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -shortest "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## countdown-list

---
name: countdown-list
description: "قائمة أفضل النصايح برقم ضخم ولون جديد لكل بند. استخدمها عندما يطلب المستخدم العدّ التنازلي أو Countdown List."
---

# العدّ التنازلي · Countdown List

قائمة أفضل النصايح برقم ضخم ولون جديد لكل بند.

## المدخلات
من 3 إلى 5 بنود، كل بند 2 لـ4 كلمات. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
رقم يملأ نص الشاشة على لون مسطح.

## خط الحركة
1. مسحة مائلة باللون الجديد
2. الرقم يقفز
3. النص يطلع من قناع
4. خط أصفر تحته

## تجنّب
- بنود طويلة
- نفس اللون لبندين ورا بعض

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 2.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  const S = [['٣', 'ابدأ بالسؤال', '#6C3BD1'], ['٢', 'قلّل الكلام', '#E63E6D'], ['١', 'اختم بفعل', '#0A9B8E']], i = Math.min(2, Math.floor(t / 1.6)), q = t - i * 1.6, k = mv(q, 0, .35); if (i) fill(c, S[i - 1][2]); c.save(); if (i) { c.beginPath(); c.moveTo(W, -10); c.lineTo(W - 900 * k, -10); c.lineTo(W - 760 * k, 380); c.lineTo(W, 380); c.clip(); } fill(c, S[i][2]); for (let j = 0; j < 9; j++) line(c, [[j * 90 - 60, 380], [j * 90 + 80, -20]], 'rgba(255,255,255,.07)', 26); c.restore(); pop(c, 480, 176, back(q, .15, .4), () => { txt(c, S[i][0], 8, 14, 300, 'rgba(0,0,0,.22)', { w: 900 }); txt(c, S[i][0], 0, 6, 300, '#fff', { w: 900 }); }); c.save(); c.beginPath(); c.rect(0, 120, 360, 130); c.clip(); txt(c, S[i][1], 210, 186 + 120 * (1 - at(q, .35, .4)), 46, '#fff', { w: 900 }); c.restore(); box(c, 340 - 260 * at(q, .55, .5), 232, 260 * at(q, .55, .5), 9, 4, '#FFE14A'); [0, 1, 2].forEach(j => box(c, 60 + j * 44, 318, 36, 10, 5, j <= i ? '#fff' : 'rgba(255,255,255,.3)'));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## day-to-night

---
name: day-to-night
description: "يوم كامل يعدّي على مدينة: الشمس والقمر والشبابيك والساعة. استخدمها عندما يطلب المستخدم من الفجر لليل أو Day to Night."
---

# من الفجر لليل · Day to Night

يوم كامل يعدّي على مدينة: الشمس والقمر والشبابيك والساعة.

## المدخلات
بداية ونهاية اليوم وأي أحداث بأوقاتها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
لوحة سما تتغير 4 مرات ومباني ثابتة.

## خط الحركة
1. الشمس في قوس كامل
2. الشبابيك تنوّر مع الغروب
3. الساعة تعدّ معاها

## تجنّب
- نقلة لون مفاجئة
- ساعة لا تطابق الضوء

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const lg = (c, x0, y0, x1, y1, ...s) => { const g = c.createLinearGradient(x0, y0, x1, y1); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
const mixC = u => u < .1 ? '#1c2747' : u < .6 ? '#3d5a80' : u < .8 ? '#4a3b5c' : '#141c3a';
function scene(c, t) {
  const u = t / 5, S = [['#1B2A52', '#E58A6B'], ['#58B4E8', '#DDF3FF'], ['#F08A4B', '#FFD79A'], ['#0B1238', '#2C3E7A']], i = Math.min(2, Math.floor(u * 3.2)), k = clamp(u * 3.2 - i); [0, 1].forEach(q => fade(c, q ? k : 1, () => fill(c, lg(c, 0, 0, 0, 260, ...S[i + q])))); const nt = clamp((u - .72) / .2) + clamp((.12 - u) / .12); if (nt > 0) fade(c, clamp(nt), () => { for (let j = 0; j < 46; j++) dot(c, (j * 131) % 640, (j * 57) % 190, j % 3 * .6 + .7, '#fff'); }); const A = (p, f) => { const a = PI * (1 + p); f(320 + Math.cos(a) * 280, 250 + Math.sin(a) * 205); }; A(clamp(u / .75), (x, y) => { if (u < .76) dot(c, x, y, 30, '#FFE48A'); }); if (u > .74) A((u - .74) / .5, (x, y) => { dot(c, x, y, 24, '#F4F1DE'); }); c.fillStyle = '#26324f'; [[40, 120], [104, 80], [170, 150], [250, 100], [330, 170], [410, 90], [480, 140], [560, 110]].forEach(([x, h], j) => { c.fillStyle = mixC(u); c.fillRect(x, 300 - h, 58, h + 60); for (let r = 0; r < h / 26 - 1; r++) for (let q = 0; q < 2; q++) { c.fillStyle = (j * 3 + r * 5 + q) % 10 / 10 < clamp((u - .6) * 3) || u < .1 ? '#FFD166' : 'rgba(255,255,255,.18)'; c.fillRect(x + 10 + q * 22, 312 - h + r * 26, 14, 14); } }); c.fillStyle = 'rgba(10,14,34,.55)'; c.fillRect(0, 300, W, 60); const m = Math.floor(u * 1080) + 330; txt(c, `${String(Math.floor(m / 60) % 24).padStart(2, '0')}:${String(m % 60).padStart(2, '0')}`, 320, 331, 38, '#fff', { d: 'ltr', w: 900 });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## day-trader

---
name: day-trader
description: "انضباط ومخاطر ومحاكاة قبل المخاطرة: تداول ورقي افتراضيًا، وقف خسارة إلزامي، أقصى خسارة للصفقة ولليوم، حجم صفقة محسوب، وموافقة صريحة قبل أي تنفيذ حقيقي. مش نصيحة مالية، والتحقق من السعر عند الوسيط قبل أي تصرف."
---

# التداول وإدارة المخاطر · Day Trader

انضباط ومخاطر ومحاكاة قبل المخاطرة: تداول ورقي افتراضيًا، وقف خسارة إلزامي، أقصى خسارة للصفقة ولليوم، حجم صفقة محسوب، وموافقة صريحة قبل أي تنفيذ حقيقي. مش نصيحة مالية، والتحقق من السعر عند الوسيط قبل أي تصرف.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## deep-research

---
name: deep-research
description: "بحث عميق وتحقق مضاد من المصادر باستشهادات ودرجات ثقة، قبل كتابة محتوى أو اتخاذ قرار. ما تخترعش معلومات، وفرّق بين المؤكد والمختلف عليه."
---

# البحث والتحقق · Deep Research

بحث عميق وتحقق مضاد من المصادر باستشهادات ودرجات ثقة، قبل كتابة محتوى أو اتخاذ قرار. ما تخترعش معلومات، وفرّق بين المؤكد والمختلف عليه.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## document-skills

---
name: document-skills
description: "إنشاء وتعديل مستندات Word وPDF بتنسيق احترافي، للتقارير والعروض المكتوبة وحسابات القسايم."
---

# مستندات Word وPDF · Document Skills

إنشاء وتعديل مستندات Word وPDF بتنسيق احترافي، للتقارير والعروض المكتوبة وحسابات القسايم.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## donut-breakdown

---
name: donut-breakdown
description: "دائرة تتقسّم لنسب، وكل جزء يبرز مع اسمه ورقمه. استخدمها عندما يطلب المستخدم الدائرة المقسّمة أو Donut Breakdown."
---

# الدائرة المقسّمة · Donut Breakdown

دائرة تتقسّم لنسب، وكل جزء يبرز مع اسمه ورقمه.

## المدخلات
من جزأين إلى أربعة مجموعهم 100٪، والمصدر. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خلفية هادية، وألوان متباعدة، والمجموع في مركز الدائرة.

## خط الحركة
1. الدائرة تكتمل في 1.6 ث
2. كل جزء يخرج لبره عند ذكره
3. الاسم والنسبة يظهران مع شريط صغير

## تجنّب
- أكثر من أربعة أجزاء
- نسب مجموعها غير 100

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#F4F0FF'); const D = [[.46, '#5B3DF5', 'فيديو'], [.3, '#FF7A59', 'صور'], [.24, '#22B8A6', 'نص']], k = mv(t, .3, 1.6); let a = -PI / 2; D.forEach(([p, f, n], i) => { const e = a + p * 2 * PI * k, out2 = back(t, 2.1 + i * .3) * 0 + 8 * at(t, 2 + i * .7, .2) * (1 - at(t, 2.6 + i * .7, .2)), m = (a + e) / 2; c.beginPath(); c.arc(190 + Math.cos(m) * out2, 184 + Math.sin(m) * out2, 98, a, e - .03); c.strokeStyle = f; c.lineWidth = 46; c.stroke(); a = e; const y = 126 + i * 70; fade(c, at(t, 1.6 + i * .3), () => { box(c, 566, y - 17, 34, 34, 10, f); txt(c, n, 548, y + 1, 27, '#241a4d', { a: 'right', w: 800 }); txt(c, Math.round(p * 100 * at(t, 1.6 + i * .3, .8)) + '٪', 376, y + 1, 32, f, { a: 'left', w: 900 }); box(c, 376, y + 24, 224, 4, 2, '#E2D9FF'); box(c, 600 - 224 * p * at(t, 1.7 + i * .3, .8), y + 24, 224 * p * at(t, 1.7 + i * .3, .8), 4, 2, f); }); }); txt(c, Math.round(100 * k) + '٪', 190, 186, 40, '#241a4d', { w: 900 }); txt(c, 'المحتوى بيتوزّع إزاي؟', 600, 52, 28, '#241a4d', { a: 'right', w: 800 }); txt(c, 'بيانات توضيحية', 40, 336, 14, '#7b70a8', { a: 'left', w: 500 });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## embroidery-stitch

---
name: embroidery-stitch
description: "إبرة تطرّز زهرة وكلمة غرزة غرزة على قماش كتان. استخدمها عندما يطلب المستخدم التطريز أو Embroidery Stitch."
---

# التطريز · Embroidery Stitch

إبرة تطرّز زهرة وكلمة غرزة غرزة على قماش كتان.

## المدخلات
رسمة بسيطة وكلمة أو كلمتين. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
قماش كتان وخيوط بخمس ألوان وظل تحت كل غرزة.

## خط الحركة
1. الإبرة تسبق الخيط
2. الرسمة من بره لجوه
3. الكلمة تظهر في الآخر

## تجنّب
- خطوط متصلة بدل الغرز
- تفاصيل أصغر من الغرزة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#E9DDC9'); c.fillStyle = 'rgba(120,90,50,.09)'; for (let x = 0; x < W; x += 6) c.fillRect(x, 0, 2, H); for (let y = 0; y < H; y += 6) c.fillRect(0, y, W, 2); const st = (x, y, a, f) => { c.save(); c.translate(x, y); c.rotate(a); box(c, -7, -2.2, 14, 5, 2.4, 'rgba(60,30,10,.25)'); box(c, -7, -3, 14, 4.6, 2.3, f); box(c, -5, -2.4, 10, 1.2, .6, 'rgba(255,255,255,.4)'); c.restore(); }; let n = Math.floor(t * 46), last; const P = []; for (let i = 0; i < 5; i++) for (let j = 0; j < 14; j++) { const a = i * 2 * PI / 5 - PI / 2, u = j / 14 * 2 * PI; P.push([320 + Math.cos(a) * 62 + Math.cos(u) * 40, 128 + Math.sin(a) * 62 + Math.sin(u) * 40, u + PI / 2, ['#C2324B', '#D9576C'][i % 2]]); } for (let j = 0; j < 18; j++) { const u = j / 18 * 2 * PI; P.push([320 + Math.cos(u) * 22, 128 + Math.sin(u) * 22, u, '#E9A93A']); } for (let i = 0; i < 42; i++) P.push([70 + i * 12.2, 252 + Math.sin(i * .5) * 7, .3 * Math.cos(i * .5), '#3F7D4E']); for (let i = 0; i < 42; i++) P.push([570 - i * 12.2, 334, 0, '#2F4B7C']); P.slice(0, n).forEach(p => { st(...p); last = p; }); if (last && n < P.length) { const [x, y] = last; line(c, [[x, y], [x + 30, y - 40]], '#C2324B', 1.5); line(c, [[x + 4, y - 4], [x + 46, y - 54]], '#8d949c', 4); } c.save(); c.beginPath(); c.rect(560 - 480 * mv(t, 2.6, 1.6), 270, 500, 54); c.clip(); txt(c, 'شغل إيدين', 320, 297, 42, '#2F4B7C', { w: 900 }); c.restore();
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## export-pack

---
name: export-pack
description: "من ملف واحد: نسخة يوتيوب ونسخة ريلز ومنشور مربع وصورة غلاف. استخدمها عندما يطلب المستخدم نسخ كل المنصات أو Export Pack."
---

# نسخ كل المنصات · Export Pack

من ملف واحد: نسخة يوتيوب ونسخة ريلز ومنشور مربع وصورة غلاف.

## المدخلات
الفيديو النهائي بأعلى جودة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
كل نسخة بمقاسها وبمستوى صوت واحد.

## خطوات العمل
1. يوتيوب 16:9
2. ريلز 9:16
3. منشور 1:1
4. غلاف من الثانية اللي تختارها

## تجنّب
- رفع نسخة مضغوطة مرتين
- نصوص قريبة من الحواف

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `exports.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### exports.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash exports.sh master.mp4 name   ينتج name-youtube وname-reels وname-post وصورة غلاف
set -euo pipefail
IN=$1 N=$2 T=${COVER:-1}
A=(-af "loudnorm=I=-14:TP=-1.5:LRA=11,aresample=48000" -c:a aac -b:a 192k -movflags +faststart)
fit(){ echo "split[a][b];[a]scale=$1:$2:force_original_aspect_ratio=increase,crop=$1:$2,gblur=sigma=24[g];[b]scale=$1:$2:force_original_aspect_ratio=decrease[f];[g][f]overlay=(W-w)/2:(H-h)/2,setsar=1"; }
ffmpeg -y -v error -i "$IN" -vf "$(fit 1920 1080)" -c:v libx264 -crf 17 -preset slow -pix_fmt yuv420p "${A[@]}" "$N-youtube.mp4"
ffmpeg -y -v error -i "$IN" -vf "$(fit 1080 1920)" -c:v libx264 -crf 20 -maxrate 10M -bufsize 20M -pix_fmt yuv420p "${A[@]}" "$N-reels.mp4"
ffmpeg -y -v error -i "$IN" -vf "$(fit 1080 1080)" -c:v libx264 -crf 20 -pix_fmt yuv420p "${A[@]}" "$N-post.mp4"
ffmpeg -y -v error -ss "$T" -i "$IN" -frames:v 1 -q:v 2 "$N-cover.jpg"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## find-skills

---
name: find-skills
description: "أي أداة أو نموذج أو موقع محتاجه: دور في موقع FOX VIP الأول، وبره بس لو ملقيتش المناسب جواه. قبل تثبيت أي مهارة خارجية اقرأ مصدرها وافحصها بمهارة رقم واحد."
---

# موقع FOX أولًا + بحث المهارات · find-skills

أي أداة أو نموذج أو موقع محتاجه: دور في موقع FOX VIP الأول، وبره بس لو ملقيتش المناسب جواه. قبل تثبيت أي مهارة خارجية اقرأ مصدرها وافحصها بمهارة رقم واحد.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## firebase-skills

---
name: firebase-skills
description: "Firebase وFirestore وAuth وHosting وقواعد أمان، وهي بنية FOX VIP نفسها. المجاني فقط، والنشر بموافقة FOX الصريحة."
---

# Firebase وFirestore · Firebase Skills

Firebase وFirestore وAuth وHosting وقواعد أمان، وهي بنية FOX VIP نفسها. المجاني فقط، والنشر بموافقة FOX الصريحة.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## fox-site-review

---
name: fox-site-review
description: "قواعد موقع FOX الثابتة: ما تشيلش حاجة من الموقع أو اللوحة، تحسين وإضافة وتوضيح بس، والزيادة تتبلغ لFOX يقرر. الهيدر الحالي يفضل زي ما هو بقرار FOX، والترس الصغير ما يتلمسش. موبايل وكمبيوتر بنفس الوضوح، وحكم شاشة FOX نهائي، وبعد النشر اختبار كل نقطة على الحي وبلاغ بنتيجة الاختبار حرفيًا."
---

# مراجعة موقع FOX وقواعده · FOX Site Review

قواعد موقع FOX الثابتة: ما تشيلش حاجة من الموقع أو اللوحة، تحسين وإضافة وتوضيح بس، والزيادة تتبلغ لFOX يقرر. الهيدر الحالي يفضل زي ما هو بقرار FOX، والترس الصغير ما يتلمسش. موبايل وكمبيوتر بنفس الوضوح، وحكم شاشة FOX نهائي، وبعد النشر اختبار كل نقطة على الحي وبلاغ بنتيجة الاختبار حرفيًا.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## fox

---
name: fox
description: "المهارة الجامعة والراوتر: اقرأ الوثيقة التأسيسية كاملة سطر سطر، حدد المجال، افتح مهارة المجال المناسبة من الـ108 واستخدمها فعليًا واثبت ده بنتيجة واختبار، واذكر استخدمت إيه فعلًا وما تدّعيش استخدام مهارة ما استخدمتهاش. كل التعامل مجاني فقط، عامية مصرية 100%، والردود برسالة صوتية والكتابة للروابط والملفات بس."
---

# مهارة FOX الجامعة · FOX

المهارة الجامعة والراوتر: اقرأ الوثيقة التأسيسية كاملة سطر سطر، حدد المجال، افتح مهارة المجال المناسبة من الـ108 واستخدمها فعليًا واثبت ده بنتيجة واختبار، واذكر استخدمت إيه فعلًا وما تدّعيش استخدام مهارة ما استخدمتهاش. كل التعامل مجاني فقط، عامية مصرية 100%، والردود برسالة صوتية والكتابة للروابط والملفات بس.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## freeze-intro

---
name: freeze-intro
description: "اللقطة تقف، والخلفية تهدى، واسم الشخص أو الشيء يظهر كبير. استخدمها عندما يطلب المستخدم تجميد وتعريف أو Freeze Intro."
---

# تجميد وتعريف · Freeze Intro

اللقطة تقف، والخلفية تهدى، واسم الشخص أو الشيء يظهر كبير.

## المدخلات
لقطة وفيها لحظة واضحة، والاسم. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
لقطة ثابتة معتمة وملصق أصفر مايل.

## خطوات العمل
1. ومضة قصيرة
2. الصورة تثبت وتعتم
3. الاسم يقفز
4. الحركة تكمل

## تجنّب
- تجميد إطار مهزوز
- الاسم فوق الوش

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `freeze.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### freeze.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash freeze.sh input.mp4 output.mp4 2.0 1.5 "القارب"   (لحظة التجميد، مدته، العنوان)
set -euo pipefail
IN=$1 OUT=$2 T=$3 HOLD=$4 TITLE=$5 FONT=${FONT:-Rubik}
IFS=, read -r W H < <(ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 "$IN")
cat > freeze.ass <<ASS
[Script Info]
ScriptType: v4.00+
PlayResX: $W
PlayResY: $H
[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, OutlineColour, BackColour, Bold, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: T,$FONT,$((H/7)),&H0046141E,&H004AE1FF,&H004AE1FF,-1,3,$((H/50)),0,5,0,0,0,-1
[Events]
Format: Layer, Start, End, Style, Text
Dialogue: 0,0:00:00.10,0:00:59.00,T,{\pos($((W*28/100)),$((H*36/100)))\frz3\fscx60\fscy60\t(0,160,\fscx108\fscy108)\t(160,260,\fscx100\fscy100)}$TITLE
ASS
E2=$(python3 -c "print($T+1/30)")
ffmpeg -y -v error -i "$IN" -filter_complex "
[0:v]fps=30,split=3[a][b][c];[a]trim=0:$T,setpts=PTS-STARTPTS[v1];
[b]trim=$T:$E2,setpts=PTS-STARTPTS,tpad=stop_mode=clone:stop_duration=$HOLD,trim=duration=$HOLD,eq=brightness=-0.2:saturation=.5,ass=freeze.ass,fade=in:st=0:d=0.12:color=white[v2];
[c]trim=$T,setpts=PTS-STARTPTS[v3];
[0:a]aresample=48000,asplit[x][y];[x]atrim=0:$T,asetpts=PTS-STARTPTS[a1];anullsrc=r=48000:cl=stereo,atrim=duration=$HOLD[a2];[y]atrim=$T,asetpts=PTS-STARTPTS[a3];
[v1][a1][v2][a2][v3][a3]concat=n=3:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## glitch-hit

---
name: glitch-hit
description: "انفصال ألوان 0.2 ثانية على ضربة موسيقى أو قطع. استخدمها عندما يطلب المستخدم ضربة الجليتش أو Glitch Hit."
---

# ضربة الجليتش · Glitch Hit

انفصال ألوان 0.2 ثانية على ضربة موسيقى أو قطع.

## المدخلات
فيديو ولحظات الضربات. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
انفصال أحمر وأزرق وحبيبات للحظة.

## خطوات العمل
1. حدد اللحظات من الموسيقى
2. ضربة واحدة لكل لحظة
3. راجع إنها مش متلاحقة

## تجنّب
- أكثر من 3 ومضات في الثانية
- جليتش على نصوص

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `rgbhit.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### rgbhit.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash rgbhit.sh input.mp4 output.mp4 "1.0 2.5 4.2"   (لحظات الضربة، كل واحدة 0.2 ثانية)
set -euo pipefail
IN=$1 OUT=$2 E=0
for t in $3; do E="$E+between(t,$t,$t+0.2)"; done
ffmpeg -y -v error -i "$IN" -vf "rgbashift=rh=-18:bh=18:gv=4:edge=wrap:enable='$E',eq=contrast=1.25:brightness=0.05:enable='$E',noise=alls=22:allf=t:enable='$E'" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## glitch-title

---
name: glitch-title
description: "عنوان ينكسر لألوان وشرائح لحظات قصيرة ويرجع ثابت. استخدمها عندما يطلب المستخدم الجليتش أو Glitch Title."
---

# الجليتش · Glitch Title

عنوان ينكسر لألوان وشرائح لحظات قصيرة ويرجع ثابت.

## المدخلات
عنوان من كلمتين وسطر واحد. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
أسود مع أحمر وسماوي منفصلين وخطوط مسح.

## خط الحركة
1. العنوان ثابت معظم الوقت
2. الكسر 0.28 ث بس وأربع مرات
3. السطر ينكتب حرف حرف

## تجنّب
- كسر مستمر يمنع القراءة
- ومضات بيضاء كاملة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#08090C'); const g = [.4, 1.5, 2.9, 4.2].some(s => t > s && t < s + .28), n = Math.floor(t * 24), o = g ? ((n * 7) % 23) - 11 : 1.5; c.save(); c.globalCompositeOperation = 'screen'; const T = (dx, f) => { txt(c, 'خارج السيطرة', 320 + dx, 160, 82, f, { w: 900 }); }; if (t > .3) { T(-o * 1.6, '#FF2A4D'); T(o * 1.6, '#17E8FF'); T(0, '#ddd'); } c.restore(); if (g) for (let i = 0; i < 7; i++) { const y = (n * 53 + i * 71) % 330, h = 6 + (n * 3 + i * 5) % 26; const cv = c.canvas, s = cv.width / W; c.drawImage(cv, 0, y * s, cv.width, h * s, ((n * 11 + i * 29) % 70) - 35, y, W, h); c.fillStyle = ['#FF2A4D', '#17E8FF', '#F6FF3C'][i % 3]; c.fillRect((n * 41 + i * 97) % 600, y, 46, 4); } for (let y = 0; y < H; y += 4) { c.fillStyle = 'rgba(0,0,0,.28)'; c.fillRect(0, y, W, 1.6); } const s = 'تم اختراق النظام', q = s.slice(0, Math.floor(Math.max(0, t - 1) * 12)); txt(c, q + (Math.floor(t * 3) % 2 ? ' ▌' : ''), 320, 246, 26, '#F6FF3C', { w: 500 }); line(c, [[40, 30], [40, 330]], '#17E8FF', 2); txt(c, `REC ${t.toFixed(2)}`, 600, 34, 18, '#FF2A4D', { a: 'right', d: 'ltr' });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## green-screen-key

---
name: green-screen-key
description: "يشيل الخلفية الخضراء، وينضّف الحواف، ويحط خلفية جديدة بعمق. استخدمها عندما يطلب المستخدم الشاشة الخضراء أو Green Screen Key."
---

# الشاشة الخضراء · Green Screen Key

يشيل الخلفية الخضراء، وينضّف الحواف، ويحط خلفية جديدة بعمق.

## المدخلات
لقطة شاشة خضراء بإضاءة متساوية وخلفية. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
حواف نضيفة وخلفية ضبابية بسيطة.

## خطوات العمل
1. خد لون الشاشة الفعلي
2. اضبط الحساسية
3. شيل الانعكاس الأخضر
4. غمّش الخلفية

## تجنّب
- هدوم خضرا
- حساسية عالية تاكل الشعر

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `chroma.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### chroma.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash chroma.sh green.mp4 background.mp4 output.mp4   (KEY لون الخلفية، SIM الحساسية، SOFT النعومة)
set -euo pipefail
FG=$1 BG=$2 OUT=$3 KEY=${KEY:-0x1FC44B} SIM=${SIM:-0.12} SOFT=${SOFT:-0.06}
IFS=, read -r W H < <(ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 "$FG")
ffmpeg -y -v error -i "$FG" -stream_loop -1 -i "$BG" -filter_complex "[1:v]scale=$W:$H:force_original_aspect_ratio=increase,crop=$W:$H,gblur=sigma=3[bg];[0:v]chromakey=$KEY:$SIM:$SOFT,despill=type=green:mix=0.5[fg];[bg][fg]overlay=shortest=1[v]" -map "[v]" -map "0:a?" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## grilling

---
name: grilling
description: "ارسم شجرة القرارات، واسأل الأسئلة الجاهزة في جولة واحدة مرقمة، واقترح إجابة لكل سؤال بحيث «أيوه» تعني الموافقة. الحقائق اللي تقدر تجيبها بنفسك ما تسألش FOX عنها."
---

# قبل التنفيذ — اسأل صح · Grilling

ارسم شجرة القرارات، واسأل الأسئلة الجاهزة في جولة واحدة مرقمة، واقترح إجابة لكل سؤال بحيث «أيوه» تعني الموافقة. الحقائق اللي تقدر تجيبها بنفسك ما تسألش FOX عنها.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## gsap-skills

---
name: gsap-skills
description: "أنيميشن وحركة موقع احترافية عند الحاجة، خفيفة وما تعطلش الاستخدام ولا الموبايل."
---

# أنيميشن وحركة مواقع · GSAP Skills

أنيميشن وحركة موقع احترافية عند الحاجة، خفيفة وما تعطلش الاستخدام ولا الموبايل.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## hallmark

---
name: hallmark
description: "افحص بعينك على الموقع الحي واجمع ملاحظاتك مع نقط FOX. عين الزائر الأول، وعين الأداة منفصلة. ضد شكل AI slop: تباين ومسافات وإيموجي زائد وكروت أطول من محتواها."
---

# مراجعة تصميم ضد شكل AI · Hallmark

افحص بعينك على الموقع الحي واجمع ملاحظاتك مع نقط FOX. عين الزائر الأول، وعين الأداة منفصلة. ضد شكل AI slop: تباين ومسافات وإيموجي زائد وكروت أطول من محتواها.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## handoff

---
name: handoff
description: "عند نقل الشغل: ورقة فيها إيه اتعمل والحالة والخطوة الجاية، من غير أسرار، وتتحفظ في مكان دائم منظم. رسائل الإصلاح قصيرة منظمة مرقمة، مكتوب فيها «فوكس»، وتتقرأ بصوت كاملة قبل ما FOX يبعتها."
---

# ورقة تسليم · Handoff

عند نقل الشغل: ورقة فيها إيه اتعمل والحالة والخطوة الجاية، من غير أسرار، وتتحفظ في مكان دائم منظم. رسائل الإصلاح قصيرة منظمة مرقمة، مكتوب فيها «فوكس»، وتتقرأ بصوت كاملة قبل ما FOX يبعتها.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## hide-area

---
name: hide-area
description: "يبكسل لوحة عربية أو رقم أو وش في وقت محدد. استخدمها عندما يطلب المستخدم إخفاء منطقة أو Hide Area."
---

# إخفاء منطقة · Hide Area

يبكسل لوحة عربية أو رقم أو وش في وقت محدد.

## المدخلات
فيديو، ومكان المنطقة ووقتها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
مربعات كبيرة لا يمكن قراءة اللي وراها.

## خطوات العمل
1. حدد المستطيل بهامش زيادة
2. راجع كل إطار
3. شيل المعلومة من الصوت كمان

## تجنّب
- ضباب خفيف ممكن يتقرا
- إهمال الحركة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `hidearea.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### hidearea.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash hidearea.sh input.mp4 output.mp4 "x:y:w:h:from:to" ["..."]   (المقاسات بالبكسل والوقت بالثواني)
set -euo pipefail
IN=$1 OUT=$2; shift 2
F="" L="0:v" i=0
for a in "$@"; do IFS=: read -r x y w h s e <<<"$a"
  F+="[$L]split[a$i][b$i];[b$i]crop=$w:$h:$x:$y,scale=$((w/24+1)):$((h/24+1)):flags=area,scale=$w:$h:flags=neighbor[m$i];[a$i][m$i]overlay=$x:$y:enable='between(t,$s,$e)'[o$i];"; L="o$i"; i=$((i+1)); done
ffmpeg -y -v error -i "$IN" -filter_complex "${F%;}" -map "[$L]" -map "0:a?" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## history-timeline

---
name: history-timeline
description: "كاميرا تمشي على خط زمني وتقف عند كل حدث ببطاقته وأيقونته. استخدمها عندما يطلب المستخدم الخط الزمني أو History Timeline."
---

# الخط الزمني · History Timeline

كاميرا تمشي على خط زمني وتقف عند كل حدث ببطاقته وأيقونته.

## المدخلات
من 3 إلى 6 أحداث بتواريخها ومصادرها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خط أفقي واحد، وبطاقة ملوّنة وأيقونة بيضاء لكل حدث.

## خط الحركة
1. الكاميرا تتحرك في 0.6 ث وتقف
2. النقطة ثم البطاقة ثم السنة
3. شريط تقدم تحت

## تجنّب
- تواريخ بدون مراجعة
- بطاقتين في نفس الوقت

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#F7EFE2'); const cam = [0, 1, 2].reduce((s, i) => s + mv(t, .9 + i * 1.2, .6), 0) * 330; c.save(); c.translate(cam, 0); line(c, [[-1100, 212], [700, 212]], '#2D3142', 5); [['٧٦٢', 'تأسيس المدينة', '#EF8354'], ['٨٣٠', 'عصر الترجمة', '#4F9D8A'], ['١٠٢٥', 'كتب الطب', '#4F5D95'], ['١٢٠٦', 'آلات هندسية', '#C8553D']].forEach(([y, s, f], i) => { const x = 320 - i * 330, k = i ? back(t, .9 + (i - 1) * 1.2 + .35) : back(t, .1); dot(c, x, 212, 13, '#2D3142'); dot(c, x, 212, 7, f); pop(c, x, 212, k, () => { line(c, [[0, -14], [0, -36]], '#2D3142', 3); box(c, -120, -166, 240, 130, 16, f);
      c.save(); c.translate(0, -112); c.strokeStyle = c.fillStyle = '#fff'; c.lineWidth = 5; if (i === 0) { c.strokeRect(-42, -8, 84, 32); c.beginPath(); c.arc(0, -8, 24, PI, 0); c.fill(); } if (i === 1) { c.beginPath(); c.moveTo(0, 26); c.quadraticCurveTo(-26, 8, -50, 18); c.lineTo(-50, -22); c.quadraticCurveTo(-26, -32, 0, -14); c.quadraticCurveTo(26, -32, 50, -22); c.lineTo(50, 18); c.quadraticCurveTo(26, 8, 0, 26); c.stroke(); line(c, [[0, -14], [0, 26]], '#fff', 5); } if (i === 2) { c.fillRect(-9, -28, 18, 54); c.fillRect(-27, -10, 54, 18); } if (i === 3) { c.rotate(t); for (let j = 0; j < 8; j++) { c.rotate(PI / 4); c.fillRect(-6, -32, 12, 14); } c.beginPath(); c.arc(0, 0, 20, 0, 2 * PI); c.stroke(); } c.restore(); txt(c, s, 0, -58, 23, '#fff', { w: 800 }); }); fade(c, clamp(k), () => txt(c, y + 'م', x, 262, 46, '#2D3142', { w: 900 })); }); c.restore(); box(c, 60, 330, 520, 6, 3, '#E2D3BC'); box(c, 580 - 520 * (cam / 990), 330, 520 * (cam / 990), 6, 3, '#C8553D');
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## how-its-made

# How It's Made — كيف صُنعت (هندسة الأنيميشن)

أسلوب «كيف صُنعت» الهندسي: شرح بصري متحرك يفكك طريقة صناعة الشيء خطوة خطوة، كأنك داخل مصنع أو مختبر.

## القواعد الأساسية

- كل شيء متزامن مع التعليق الصوتي لحظة بلحظة؛ لا مشهد يسبق الكلام أو يتأخر عنه.
- لا مشاهد متكررة: كل جملة لها بناء بصري جديد.
- الانتقالات بحركة كاميرا داخل عالم واحد متصل، لا قطع مفاجئ بين شرائح.
- عناصر بمظهر ثلاثي الأبعاد: عمق، ظلال، انعكاسات، وحواف ناعمة بدون بكسلات.
- شعارات وصور حقيقية يتم البحث عنها واستخدامها بجودة عالية.
- الحلقة السابقة أو أي مثال يُعرض داخل مشغّل يوتيوب أو كمنشور سوشيال ميديا مع عدّاد مشاهدات يعدّ تصاعدياً.
- مؤثرات صوتية من مكتبات مجانية لكل حركة، تحت التعليق الصوتي.
- الإخراج Native 4K بجودة كاملة.

## سير العمل

1. قسّم التعليق الصوتي إلى جمل وحدّد لكل جملة خطوة التصنيع المقابلة.
2. ابنِ العنصر تدريجياً أمام الكاميرا: أجزاء تُركّب، قياسات تظهر، وعدّادات تعمل.
3. حرّك الكاميرا بين الخطوات بدل القطع.
4. أضف المؤثرات الصوتية متزامنة مع كل حركة ميكانيكية.


## hyperframes

---
name: hyperframes
description: "فيديو بالكود HTML/CSS وحركة وكابشن عربي وموسيقى يطلع MP4 قابل للتعديل. الفيديو على حسب طلب FOX بالظبط من غير تحديد نوع أو مدة مسبقًا، ووش حقيقي ثابت يعني صورة حقيقية أولًا ومراجعة كل مشهد قبل التسليم."
---

# فيديو بالكود · HyperFrames

فيديو بالكود HTML/CSS وحركة وكابشن عربي وموسيقى يطلع MP4 قابل للتعديل. الفيديو على حسب طلب FOX بالظبط من غير تحديد نوع أو مدة مسبقًا، ووش حقيقي ثابت يعني صورة حقيقية أولًا ومراجعة كل مشهد قبل التسليم.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## impeccable

---
name: impeccable
description: "أوامر وخطوات صقل التصميم: مسافات، تباين، تسلسل بصري، وحالات تفاعل، لحد ما الواجهة تبقى نضيفة ومريحة."
---

# صقل التصميم · Impeccable

أوامر وخطوات صقل التصميم: مسافات، تباين، تسلسل بصري، وحالات تفاعل، لحد ما الواجهة تبقى نضيفة ومريحة.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## ink-calligraphy

---
name: ink-calligraphy
description: "فرشة تمسح الورق فتطلع كلمة عربية بحبر أسود ورذاذ. استخدمها عندما يطلب المستخدم حبر الخط العربي أو Ink Calligraphy."
---

# حبر الخط العربي · Ink Calligraphy

فرشة تمسح الورق فتطلع كلمة عربية بحبر أسود ورذاذ.

## المدخلات
كلمة واحدة أو تصميم خط SVG، ومعناها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ورق دافئ وحبر أسود وختم أحمر صغير.

## خط الحركة
1. الفرشة تمشي من اليمين
2. الكلمة تنكشف بحافة متعرجة
3. الرذاذ
4. الختم والمعنى

## تجنّب
- تفكيك الحروف المتصلة
- أكثر من كلمة رئيسية

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const lg = (c, x0, y0, x1, y1, ...s) => { const g = c.createLinearGradient(x0, y0, x1, y1); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#F3EADB'); for (let i = 0; i < 40; i++) dot(c, (i * 211) % 640, (i * 89) % 360, 12 + i % 5 * 8, 'rgba(160,120,70,.035)'); const w = 'صبر', k = mv(t, .3, 2.2), e = 560 - 480 * k; c.save(); c.beginPath(); c.moveTo(700, -20); for (let y = -20; y <= 380; y += 14) c.lineTo(e + Math.sin(y * .11) * 14 + Math.sin(y * .37) * 7, y); c.lineTo(700, 380); c.clip(); txt(c, w, 320, 158, 220, '#1B1714', { f: 'Amiri', w: 700 }); c.restore(); if (k > 0 && k < 1) { c.save(); c.translate(e + 6, 150 + Math.sin(t * 7) * 46); c.rotate(.6); poly(c, [[-9, 0], [9, 0], [7, -34], [-7, -34]], '#1B1714'); box(c, -8, -190, 16, 158, 6, lg(c, -8, 0, 8, 0, '#B07A45', '#7A4C24')); c.restore(); } [[96, 90, 9], [120, 118, 5], [540, 276, 7], [70, 250, 4]].forEach(([x, y, r], i) => dot(c, x, y, r * back(t, 1 + i * .4), '#1B1714')); pop(c, 548, 90, back(t, 2.8, .3), () => { box(c, -28, -28, 56, 56, 6, '#B3261E'); txt(c, 'خط', 0, -2, 28, '#F3EADB', { f: 'Amiri' }); }, .08); fade(c, at(t, 3.1, .6), () => txt(c, 'الصبر مفتاح الفرج', 320, 314, 32, '#6B4A2B', { f: 'Amiri', w: 400 }));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## islamic-geometry

---
name: islamic-geometry
description: "نجوم ثمانية تترسم وتتشابك حوالين تهنئة أو عنوان. استخدمها عندما يطلب المستخدم الزخرفة الإسلامية أو Islamic Geometry."
---

# الزخرفة الإسلامية · Islamic Geometry

نجوم ثمانية تترسم وتتشابك حوالين تهنئة أو عنوان.

## المدخلات
تهنئة أو عنوان من سطرين. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
أخضر عميق وذهبي وخط نسخ، والنمط من مربعين متراكبين.

## خط الحركة
1. النمط ينتشر من المركز
2. النجمة الكبيرة تترسم
3. نقاط ذهبية
4. النص يظهر بهدوء

## تجنّب
- حركة سريعة
- آية أو حديث بدون مراجعة النص

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const rg = (c, x, y, r, ...s) => { const g = c.createRadialGradient(x, y, 0, x, y, r); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#0C3B3A'); const G = '#E9C46A', star = (x, y, r, rot, k) => { c.save(); c.translate(x, y); c.rotate(rot); [0, PI / 4].forEach(a => { c.save(); c.rotate(a); c.setLineDash([r * 5.7 * k, r * 6]); c.strokeRect(-r * .71, -r * .71, r * 1.42, r * 1.42); c.restore(); }); c.restore(); }; c.strokeStyle = G; c.lineWidth = 2; for (let x = 0; x < 6; x++) for (let y = 0; y < 4; y++) { const d = Math.hypot(x - 2.5, y - 1.5); fade(c, .34, () => star(x * 128, y * 120, 60, 0, at(t, .1 + d * .22, .9))); } c.fillStyle = rg(c, 320, 180, 250, '#0C3B3A', 'rgba(12,59,58,.85)', 'rgba(12,59,58,0)'); c.fillRect(0, 0, W, H); c.strokeStyle = G; c.lineWidth = 5; star(320, 180, 158, t * .06, mv(t, .8, 1.4)); c.lineWidth = 2; star(320, 180, 142, t * .06, mv(t, 1.2, 1.4)); for (let i = 0; i < 16; i++) { const a = i * PI / 8 + t * .06, k = back(t, 2 + i * .04); dot(c, 320 + Math.cos(a) * 168, 180 + Math.sin(a) * 168, 5 * k, G); } fade(c, at(t, 2.3, .7), () => { txt(c, 'كل عام', 320, 150, 46, '#FFF6DE', { f: 'Amiri' }); txt(c, 'وأنتم بخير', 320, 208, 46, G, { f: 'Amiri' }); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## isometric-build

---
name: isometric-build
description: "مكعبات أيزومترية تنبني قطعة قطعة وبينها حركة، لشرح الأنظمة والعمليات. استخدمها عندما يطلب المستخدم المدينة الأيزومترية أو Isometric Build."
---

# المدينة الأيزومترية · Isometric Build

مكعبات أيزومترية تنبني قطعة قطعة وبينها حركة، لشرح الأنظمة والعمليات.

## المدخلات
اسم النظام وأجزاؤه من 3 إلى 6. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
منظور أيزومتري ثابت، ولكل مكعب ثلاث درجات من لون واحد.

## خط الحركة
1. الشبكة ظاهرة من البداية
2. كل مكعب يرتفع من الأرض بارتداد خفيف
3. نقاط متحركة توضّح التدفق بعد اكتمال البناء

## تجنّب
- تغيير زاوية المنظور في نص المشهد
- أكثر من ستة مكعبات

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#2A2F6B'); const P = (x, y, z = 0) => [320 + (x - y) * 46, 226 + (x + y) * 22 - z], cube = (x, y, w, h, col) => { const a = P(x, y, h), b = P(x + w, y, h), d = P(x + w, y + w, h), e = P(x, y + w, h); poly(c, [e, d, P(x + w, y + w), P(x, y + w)], col[1]); poly(c, [d, b, P(x + w, y), P(x + w, y + w)], col[2]); poly(c, [a, b, d, e], col[0]); };
  poly(c, [P(-3, -3), P(3, -3), P(3, 3), P(-3, 3)], '#3A4190'); for (let i = -3; i <= 3; i++) { line(c, [P(i, -3), P(i, 3)], '#4C55B0', 1.5); line(c, [P(-3, i), P(3, i)], '#4C55B0', 1.5); }
  const u = (t * .5) % 1; if (t > 2) { const a = P(-.45, -3 + 6 * u, 4); dot(c, ...a, 8, '#fff'); const b = P(-3 + 6 * u, -.35, 4); dot(c, ...b, 8, '#FFD166'); }
  const C = [['#FFD166', '#E5A92E', '#C98A12'], ['#5EE6C5', '#2FBE9B', '#17967A'], ['#FF8FA3', '#EA5F78', '#C43F59'], ['#A9B8FF', '#7488EE', '#4F63CC']]; [[-2.5, -2.5, 62, 0], [.2, -2.4, 44, 1], [-2.4, .3, 52, 2], [.4, .4, 84, 3]].forEach(([x, y, h, i]) => { const k = back(t, .3 + i * .45, .5); if (k > 0) { cube(x, y, 1.7, h * k, C[i]); for (let r = 0; r < 3; r++) if (k > .9) { const a = P(x + .3 + r * .45, y + 1.7, h * .55); poly(c, [a, [a[0] + 11, a[1] + 6], [a[0] + 11, a[1] + 24], [a[0], a[1] + 18]], 'rgba(255,255,255,.55)'); } } });
  fade(c, at(t, 2.2), () => txt(c, 'المدينة بتشتغل إزاي؟', 320, 28, 27, '#fff', { w: 800 }));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## ken-burns-photos

---
name: ken-burns-photos
description: "يحوّل صور ثابتة لفيديو بزووم وحركة ناعمة وذوبان. استخدمها عندما يطلب المستخدم حركة الصور أو Ken Burns Photos."
---

# حركة الصور · Ken Burns Photos

يحوّل صور ثابتة لفيديو بزووم وحركة ناعمة وذوبان.

## المدخلات
من 3 إلى 20 صورة عالية الدقة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
حركة بطيئة واتجاه يتبدل مع كل صورة.

## خطوات العمل
1. رتّب الصور كقصة
2. 4 ثوانٍ لكل صورة
3. زووم للداخل ثم للخارج
4. ذوبان بينهم

## تجنّب
- صور أصغر من 1920 بكسل
- زووم أكثر من 15٪

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `kenburns.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### kenburns.sh
```bash
#!/usr/bin/env bash
# الاستخدام: SEC=4 bash kenburns.sh output.mp4 1.jpg 2.jpg 3.jpg
set -euo pipefail
OUT=$1; shift; S=${SEC:-4} X=${FADE:-0.7} N=$#; FR=$(python3 -c "print(round(($S+$X)*30))")
IN=() F="" i=0
for p in "$@"; do IN+=(-i "$p"); [ $((i%2)) = 0 ] && Z="1+0.12*on/$FR" PX="(iw-iw/zoom)*on/$FR" || { Z="1.12-0.12*on/$FR"; PX="(iw-iw/zoom)*(1-on/$FR)"; }
  F+="[$i:v]scale=3840:2160:force_original_aspect_ratio=increase,crop=3840:2160,setsar=1,zoompan=z='$Z':x='$PX':y='(ih-ih/zoom)/2':d=$FR:s=1920x1080:fps=30,format=yuv420p,settb=AVTB[s$i];"; i=$((i+1)); done
L="s0"; for ((k=1;k<N;k++)); do F+="[$L][s$k]xfade=transition=fade:duration=$X:offset=$(python3 -c "print(round($k*$S,3))")[x$k];"; L="x$k"; done
ffmpeg -y -v error "${IN[@]}" -filter_complex "${F%;}" -map "[$L]" -c:v libx264 -crf 18 -pix_fmt yuv420p "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## kinetic-type

---
name: kinetic-type
description: "كلمات ضخمة تملأ الشاشة وتضرب مع الصوت، ولون الخلفية يتغير مع كل كلمة. استخدمها عندما يطلب المستخدم التايبوجرافي الحركي أو Kinetic Type."
---

# التايبوجرافي الحركي · Kinetic Type

كلمات ضخمة تملأ الشاشة وتضرب مع الصوت، ولون الخلفية يتغير مع كل كلمة.

## المدخلات
تعليق صوتي قصير أو جملة من 4 إلى 8 كلمات. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
كلمة واحدة في اللقطة على لون مسطح صريح، بخط عريض جدًا يصل لحافة الشاشة.

## خط الحركة
1. الكلمة تدخل بحجم كبير وتستقر في 0.2 ث
2. كلمة تتكرر في صفوف متعاكسة
3. كلمة تتراكم رأسيًا بشفافية
4. الجملة تنتهي بخط أسفلها

## تجنّب
- أكثر من ثلاث كلمات في اللقطة
- ظلال أو تدرجات على الحروف

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3.9`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  const S = [['قولها', '#FF4B2B', '#fff'], ['بصوت', '#111', '#FFE14A'], ['أعلى', '#FFE14A', '#111'], ['من الصورة', '#fff', '#FF4B2B']], i = Math.min(3, Math.floor(t / 1.1)), q = t - i * 1.1;
  fill(c, S[i][1]); const k = 1 + 1.6 * (1 - at(q, 0, .22)); if (i === 1) { for (let j = 0; j < 5; j++) fade(c, j === 2 ? 1 : .22, () => txt(c, S[i][0], 320 + (j % 2 ? 1 : -1) * (1 - at(q, 0, .5)) * 300, 36 + j * 76, 92, S[i][2], { w: 900 })); }
  else if (i === 2) { c.save(); c.translate(320, 360); [...'321'].forEach((_, j) => fade(c, 1 - j * .32, () => txt(c, S[i][0], 0, -150 - 90 * at(q, .1 + j * .08) + j * 74, 170, S[i][2], { w: 900 }))); c.restore(); }
  else pop(c, 320, 176, k, () => txt(c, S[i][0], 0, 0, i ? 116 : 168, S[i][2], { w: 900 }), (1 - at(q, 0, .3)) * -.12);
  if (i === 3) box(c, 110, 262, 420 * at(q, .4, .5), 16, 0, '#111');
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## light-leak

---
name: light-leak
description: "ضوء برتقالي دافي يعدّي على اللقطة زي أفلام الكاميرات القديمة. استخدمها عندما يطلب المستخدم تسريب الضوء أو Light Leak."
---

# تسريب الضوء · Light Leak

ضوء برتقالي دافي يعدّي على اللقطة زي أفلام الكاميرات القديمة.

## المدخلات
لقطة هادية أو ذكريات. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
وهج برتقالي وأصفر بس وبيتحرك ببطء.

## خطوات العمل
1. القوة 0.5 للوجوه و0.8 للانتقالات
2. حطه عند تغيير المشهد

## تجنّب
- تغطية الوش بالكامل
- استخدامه في كل لقطة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `leak.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### leak.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash leak.sh input.mp4 output.mp4   (POWER قوة التسريب من 0 إلى 1)
set -euo pipefail
IN=$1 OUT=$2 P=${POWER:-0.7}
IFS=, read -r W H < <(ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 "$IN")
ffmpeg -y -v error -i "$IN" -f lavfi -i "color=black:s=160x90:r=30" -filter_complex "[1:v]format=gbrp,geq=r='255*min(1,exp(-((X-80-70*sin(T*0.9))^2+(Y-30)^2)/1400)+exp(-((X-80+70*sin(T*0.7+1))^2+(Y-60)^2)/1100))':g='min(255,80*exp(-((X-80-70*sin(T*0.9))^2+(Y-30)^2)/1400)+185*exp(-((X-80+70*sin(T*0.7+1))^2+(Y-60)^2)/1100))':b='min(255,40*exp(-((X-80-70*sin(T*0.9))^2+(Y-30)^2)/1400)+50*exp(-((X-80+70*sin(T*0.7+1))^2+(Y-60)^2)/1100))',scale=$W:$H:flags=bicubic,format=gbrp[l];[0:v]fps=30,format=gbrp[v0];[v0][l]blend=all_mode=screen:all_opacity=$P:shortest=1,format=yuv420p[v]" -map "[v]" -map "0:a?" -c:v libx264 -crf 18 -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## line-story

---
name: line-story
description: "خط بياني يترسم مع التعليق ويقف عند اللحظة المهمة ويسمّيها. استخدمها عندما يطلب المستخدم قصة الخط البياني أو Line Story."
---

# قصة الخط البياني · Line Story

خط بياني يترسم مع التعليق ويقف عند اللحظة المهمة ويسمّيها.

## المدخلات
سلسلة أرقام مع تواريخ، واللحظة الأهم، والمصدر. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خلفية داكنة، وخط واحد مضيء، وتعليق واحد أحمر على نقطة التحول.

## خط الحركة
1. الخط يترسم بسرعة ثابتة
2. فقاعة تظهر عند نقطة التحول
3. الرقم الختامي يقفز كبير

## تجنّب
- أكثر من خطين
- تسمية كل النقط

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const mix = (a, b, k) => a + (b - a) * k;
const lg = (c, x0, y0, x1, y1, ...s) => { const g = c.createLinearGradient(x0, y0, x1, y1); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#0E2A2B'); for (let i = 0; i < 5; i++) { line(c, [[60, 90 + i * 50], [600, 90 + i * 50]], 'rgba(255,255,255,.1)', 1); } const V = [60, 72, 66, 90, 84, 30, 44, 78, 120, 168, 190], X = i => 70 + i * 52, Y = i => 296 - V[i], k = mv(t, .3, 3.4) * 10; c.save(); c.beginPath(); c.moveTo(X(0), Y(0)); let ex = X(0), ey = Y(0); for (let q = 0; q <= k; q += .05) { const i = Math.min(9, Math.floor(q)), f = io(q - i); ex = mix(X(i), X(i + 1), q - i); ey = mix(Y(i), Y(i + 1), f); c.lineTo(ex, ey); } c.strokeStyle = '#7CF29A'; c.lineWidth = 5; c.lineJoin = 'round'; c.stroke(); c.lineTo(ex, 300); c.lineTo(X(0), 300); c.fillStyle = lg(c, 0, 100, 0, 300, 'rgba(124,242,154,.4)', 'rgba(124,242,154,0)'); c.fill(); c.restore(); dot(c, ex, ey, 9, '#fff');
  pop(c, X(5), 224, back(t, 2.1), () => { box(c, -66, -22, 132, 40, 10, '#FF6B5E'); poly(c, [[-8, 17], [8, 17], [0, 30]], '#FF6B5E'); txt(c, 'لحظة الهبوط', 0, -1, 19, '#fff'); }); pop(c, 505, 60, back(t, 3.6), () => txt(c, '٣ أضعاف', 0, 0, 46, '#7CF29A', { w: 900 })); txt(c, 'الرقم له قصة', 60, 46, 28, '#fff', { a: 'left', w: 800 }); fade(c, .7, () => txt(c, 'بيانات توضيحية', 600, 330, 14, '#fff', { a: 'right', w: 500 }));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## liquid-shapes

---
name: liquid-shapes
description: "أشكال عضوية ملوّنة تتموّج وتلتف حوالين العنوان، مناسبة للافتتاحيات المرحة. استخدمها عندما يطلب المستخدم الأشكال السائلة أو Liquid Shapes."
---

# الأشكال السائلة · Liquid Shapes

أشكال عضوية ملوّنة تتموّج وتلتف حوالين العنوان، مناسبة للافتتاحيات المرحة.

## المدخلات
عنوان قصير وسطر فرعي. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
كتل عضوية بألوان مشبعة على خلفية فاتحة، والعنوان أبيض فوقها.

## خط الحركة
1. الكتل تنمو بالتتابع بفارق 0.12 ث
2. الحواف تتموّج باستمرار بموجتين مختلفتين
3. العنوان يقفز بعد 0.8 ث
4. السطر الفرعي يظهر في كبسولة داكنة

## تجنّب
- عنوان فاتح فوق كتلة فاتحة
- حركة أسرع من دورة كل 4 ثوانٍ

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#FFD9C7'); const B = [['#FF5A5F', 200, 150, 120], ['#7B5CFF', 440, 210, 130], ['#FFB400', 330, 90, 80], ['#00B8A9', 120, 290, 90], ['#FF8FB1', 560, 80, 74]];
  B.forEach(([f, x, y, r], i) => { c.beginPath(); for (let a = 0; a <= 60; a++) { const g = a / 60 * 2 * PI, q = r * back(t, i * .12, .7) * (1 + .13 * Math.sin(3 * g + t * 1.6 + i) + .08 * Math.cos(5 * g - t * 1.2)); c.lineTo(x + Math.cos(t + i) * 16 + Math.cos(g) * q, y + Math.sin(t * .9 + i) * 14 + Math.sin(g) * q); } c.closePath(); c.fillStyle = f; c.fill(); });
  pop(c, 320, 170, back(t, .8), () => txt(c, 'شكل يتحوّل', 0, 0, 72, '#fff', { w: 900 })); pop(c, 320, 240, back(t, 1.2), () => { box(c, -120, -22, 240, 44, 22, '#2B1B3D'); txt(c, 'والفكرة ثابتة', 0, 1, 23, '#fff'); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## logo-reveal

---
name: logo-reveal
description: "خطوط إنشائية ترسم أساس الشعار، وبعدها الشكل يتجمّع والاسم يطلع. استخدمها عندما يطلب المستخدم كشف الشعار أو Logo Reveal."
---

# كشف الشعار · Logo Reveal

خطوط إنشائية ترسم أساس الشعار، وبعدها الشكل يتجمّع والاسم يطلع.

## المدخلات
شعارك بصيغة SVG، واسم العلامة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خلفية داكنة، وخطوط إرشاد رفيعة، والشعار هو اللون الوحيد.

## خط الحركة
1. الدوائر والخطوط تترسم في ثانية
2. أجزاء الشعار تدور وتستقر
3. موجة ضوء واحدة
4. الاسم يطلع من تحت قناع

## تجنّب
- تشويه نسب الشعار
- أكثر من موجة ضوء

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#101418'); const k = at(t, 2.6, .4); c.save(); c.globalAlpha = 1 - k; for (let i = 0; i < 3; i++) { c.beginPath(); c.arc(320, 150, 44 + i * 26, -PI / 2, -PI / 2 + 2 * PI * mv(t, .1 + i * .2, .9)); c.strokeStyle = 'rgba(255,255,255,.35)'; c.lineWidth = 1.5; c.stroke(); } [[180, 150, 460, 150], [320, 40, 320, 260], [226, 56, 414, 244], [414, 56, 226, 244]].forEach(([x, y, a, b], i) => { const q = mv(t, .3 + i * .12, .7); line(c, [[x, y], [mix(x, a, q), mix(y, b, q)]], 'rgba(255,255,255,.22)', 1.2); }); c.restore();
  const q = mv(t, 1.3, .9); c.save(); c.translate(320, 150); c.rotate((1 - q) * -1.6); [['#FFB703', 0], ['#FB5607', 1], ['#3A86FF', 2]].forEach(([f, i]) => { c.save(); c.rotate(i * 2 * PI / 3); const s = back(t, 1.3 + i * .15, .6); c.scale(s, s); c.beginPath(); c.moveTo(0, -6); c.bezierCurveTo(50, -26, 52, -78, 0, -96); c.bezierCurveTo(16, -62, 12, -30, 0, -6); c.fillStyle = f; c.fill(); c.beginPath(); c.moveTo(0, -6); c.bezierCurveTo(-34, -30, -30, -78, 0, -96); c.bezierCurveTo(16, -62, 12, -30, 0, -6); c.globalAlpha = .7; c.fill(); c.restore(); }); c.restore(); if (t > 2.5) { const r = at(t, 2.5, .8); c.beginPath(); c.arc(320, 150, 100 + 220 * r, 0, 2 * PI); c.strokeStyle = `rgba(255,255,255,${.6 * (1 - r)})`; c.lineWidth = 8 * (1 - r); c.stroke(); }
  c.save(); c.beginPath(); c.rect(0, 266, W, 70); c.clip(); txt(c, 'اسم علامتك', 320, 360 - 62 * at(t, 2.8, .6), 46, '#fff', { w: 900 }); c.restore();
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## lower-third

---
name: lower-third
description: "شريط اسم ووظيفة يدخل من اليمين ويخرج بهدوء، بالعربي السليم. استخدمها عندما يطلب المستخدم شريط الاسم أو Lower Third."
---

# شريط الاسم · Lower Third

شريط اسم ووظيفة يدخل من اليمين ويخرج بهدوء، بالعربي السليم.

## المدخلات
الاسم والوظيفة ووقت الظهور. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
سطرين أبيض وداكن وخط لون واحد.

## خطوات العمل
1. الخط الملون
2. الاسم ينكشف
3. الوظيفة بعده بـ0.15 ث
4. يفضل 4 ثوانٍ

## تجنّب
- إملاء اسم بدون مراجعة
- أقل من 3 ثوانٍ

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `lower.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### lower.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash lower.sh input.mp4 output.mp4 "ليلى حسن" "مصوّرة وثائقية" 1 5   (من الثانية 1 إلى 5)
set -euo pipefail
IN=$1 OUT=$2 NAME=$3 ROLE=$4 A=$5 B=$6 FONT=${FONT:-Rubik} BAR=${BAR:-365AFF}   # BAR بترتيب BGR
python3 - "$NAME" "$ROLE" "$A" "$B" "$FONT" "$BAR" > lower.ass <<'PY'
import sys
name, role, a, b, font, bar = sys.argv[1:]
ts = lambda x: f'0:{int(x//60):02}:{x%60:05.2f}'
a, b = float(a), float(b); s, e = ts(a), ts(b)
print(f'''[Script Info]
ScriptType: v4.00+
PlayResX: 1920
PlayResY: 1080
[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, OutlineColour, BackColour, Bold, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: N,{font},76,&H001D1816,&H00FFFFFF,&H00FFFFFF,-1,1,0,0,6,0,0,0,-1
Style: R,{font},44,&H00FFFFFF,&H00000000,&H00000000,0,1,0,0,6,0,0,0,-1
[Events]
Format: Layer, Start, End, Style, Text
Dialogue: 0,{s},{e},N,{{\\an7\\pos(1090,770)\\1c&HFFFFFF&\\clip(1800,0,1800,1080)\\t(0,350,\\clip(1090,0,1800,1080))\\fad(0,200)\\p1}}m 0 0 l 710 0 710 120 0 120
Dialogue: 0,{s},{e},N,{{\\an7\\pos(1230,890)\\1c&H1D1816&\\clip(1800,0,1800,1080)\\t(150,500,\\clip(1230,0,1800,1080))\\fad(0,200)\\p1}}m 0 0 l 570 0 570 80 0 80
Dialogue: 0,{s},{e},N,{{\\an7\\pos(1800,770)\\1c&H{bar}&\\fad(120,200)\\p1}}m 0 0 l 20 0 20 200 0 200
Dialogue: 1,{ts(a+.2)},{e},N,{{\\move(1840,828,1770,828,0,250)\\fad(200,200)}}{name}
Dialogue: 1,{ts(a+.35)},{e},R,{{\\move(1840,929,1770,929,0,250)\\fad(200,200)}}{role}''')
PY
ffmpeg -y -v error -i "$IN" -vf "ass=lower.ass" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## marketing-skills

---
name: marketing-skills
description: "كتابة محتوى واستراتيجية وسوشيال ميديا وSEO لقناة تيليجرام والمنصات والموقع، بالعامية المصرية وجاهز للنشر."
---

# التسويق والمحتوى وSEO · Marketing Skills

كتابة محتوى واستراتيجية وسوشيال ميديا وSEO لقناة تيليجرام والمنصات والموقع، بالعامية المصرية وجاهز للنشر.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## match-stats

---
name: match-stats
description: "نتيجة وإحصائيات فريقين تتقابل من نص الملعب. استخدمها عندما يطلب المستخدم لوحة المباراة أو Match Stats."
---

# لوحة المباراة · Match Stats

نتيجة وإحصائيات فريقين تتقابل من نص الملعب.

## المدخلات
اسما الفريقين والنتيجة والإحصائيات من مصدرها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ملعب أخضر وكحلي وأصفر، بأسماء من غير شعارات.

## خط الحركة
1. لوحة النتيجة تقفز
2. الهدف يطلع موجة
3. الأشرطة تمتد من النص والأرقام تعدّ

## تجنّب
- شعارات أندية بدون إذن
- أرقام من الذاكرة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.2`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#0B6E3B'); for (let i = 0; i < 8; i += 2) { c.fillStyle = '#0D7A42'; c.fillRect(i * 80, 0, 80, H); } line(c, [[320, 0], [320, H]], 'rgba(255,255,255,.3)', 3); c.beginPath(); c.arc(320, 180, 74, 0, 2 * PI); c.stroke(); const k = back(t, .1, .5); pop(c, 320, 66, k, () => { box(c, -232, -36, 464, 72, 14, '#0A1B2E'); box(c, -58, -36, 116, 72, 0, '#F4D03F'); const g = t > 1.3 ? 2 : 1; txt(c, `1 - ${g}`, 0, 2, 40, '#0A1B2E', { w: 900, d: 'ltr' }); txt(c, 'الصقور', 142, 1, 27, '#fff', { w: 800 }); txt(c, 'النجوم', -142, 1, 27, '#fff', { w: 800 }); }); if (t > 1.3 && t < 1.8) { const r = at(t, 1.3, .5); c.beginPath(); c.arc(320, 66, 60 + 140 * r, 0, 2 * PI); c.strokeStyle = `rgba(244,208,63,${1 - r})`; c.lineWidth = 8; c.stroke(); } [['الاستحواذ', 58, 42], ['التسديدات', 14, 9], ['التمريرات', 72, 61]].forEach(([n, a, b], i) => { const y = 154 + i * 66, q = at(t, 1.7 + i * .35, .8), s = 230 / (a + b); fade(c, clamp(q * 3), () => { txt(c, n, 320, y, 22, '#fff', { w: 800 }); box(c, 330, y + 16, 230 * q * a / Math.max(a, b), 16, 8, '#F4D03F'); const w = 230 * q * b / Math.max(a, b); box(c, 310 - w, y + 16, w, 16, 8, '#fff'); txt(c, String(Math.round(a * q)), 590, y + 25, 25, '#F4D03F', { w: 900, d: 'ltr' }); txt(c, String(Math.round(b * q)), 50, y + 25, 25, '#fff', { w: 900, d: 'ltr' }); }); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## matt-pocock-skills

---
name: matt-pocock-skills
description: "مهارات هندسية صغيرة عملية لطريقة الشغل اليومية: أسئلة قبل التنفيذ، تسليم واضح، وتقسيم الشغل لخطوات صغيرة قابلة للاختبار."
---

# مهارات هندسية صغيرة · Matt Pocock Skills

مهارات هندسية صغيرة عملية لطريقة الشغل اليومية: أسئلة قبل التنفيذ، تسليم واضح، وتقسيم الشغل لخطوات صغيرة قابلة للاختبار.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## maze-solver

---
name: maze-solver
description: "خط أحمر يلاقي طريقه في متاهة ويوصل لنجمة، لفكرة حل المشكلات. استخدمها عندما يطلب المستخدم المتاهة أو Maze Solver."
---

# المتاهة · Maze Solver

خط أحمر يلاقي طريقه في متاهة ويوصل لنجمة، لفكرة حل المشكلات.

## المدخلات
المشكلة والهدف. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
متاهة بلون واحد وخط واحد ونجمة.

## خط الحركة
1. الخط يمشي بسرعة ثابتة
2. الهدف ينبض
3. النجمة تفتح عند الوصول

## تجنّب
- خط يعدّي من الحيطة
- متاهة معقدة على الموبايل

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#FFF1D0'); const G = ['111111111111111', '100000100000001', '101110101111101', '101000100000101', '101011111110101', '001010000010100', '111010111011101', '100010001000001', '101111101111101', '100000000000001', '111111111111111'], s = 26, ox = 125, oy = 52; G.forEach((r, y) => [...r].forEach((q, x) => { if (q === '1') box(c, ox + x * s, oy + y * s, s + .5, s + .5, 0, '#084C61'); })); const P = [[0, 5], [1, 5], [1, 1], [5, 1], [5, 3], [3, 3], [3, 7], [1, 7], [1, 9], [13, 9], [13, 7], [9, 7], [9, 5], [10, 5]].map(([x, y]) => [ox + x * s + 13, oy + y * s + 13]); const X = [[0, 5], [1, 5], [1, 9], [13, 9], [13, 7], [13, 5], [14, 5]]; const Q = [[0, 5], [1, 5], [1, 1], [5, 1], [5, 3], [3, 3], [3, 7], [5, 7], [5, 9], [13, 9], [13, 7], [11, 7]].map(([x, y]) => [ox + x * s + 13, oy + y * s + 13]); let d = mv(t, .3, 3.4) * Q.slice(1).reduce((a, p, i) => a + Math.hypot(p[0] - Q[i][0], p[1] - Q[i][1]), 0), h = Q[0]; c.beginPath(); c.moveTo(...h); for (let i = 1; i < Q.length && d > 0; i++) { const l = Math.hypot(Q[i][0] - Q[i - 1][0], Q[i][1] - Q[i - 1][1]), u = Math.min(1, d / l); h = [mix(Q[i - 1][0], Q[i][0], u), mix(Q[i - 1][1], Q[i][1], u)]; c.lineTo(...h); d -= l; } c.strokeStyle = '#DB3A34'; c.lineWidth = 9; c.lineJoin = c.lineCap = 'round'; c.stroke(); const g = Q[Q.length - 1]; dot(c, ...g, 15 + Math.sin(t * 5) * 2, '#FFC857'); dot(c, ...h, 11, '#DB3A34'); txt(c, 'كل مشكلة ليها طريق', 320, 28, 25, '#084C61', { w: 900 }); pop(c, ...g, back(t, 3.75), () => { c.beginPath(); for (let i = 0; i < 10; i++) { const a = i * PI / 5 - PI / 2, r = i % 2 ? 13 : 30; c.lineTo(Math.cos(a) * r, Math.sin(a) * r); } c.closePath(); c.fillStyle = '#FFC857'; c.fill(); c.strokeStyle = '#084C61'; c.lineWidth = 3; c.stroke(); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## mcp-builder

---
name: mcp-builder
description: "بناء ربط الوكيل بأي خدمة أو API بشكل آمن، من غير مفاتيح في كود عام ومن غير دفع."
---

# ربط الوكيل بأي خدمة · mcp-builder

بناء ربط الوكيل بأي خدمة أو API بشكل آمن، من غير مفاتيح في كود عام ومن غير دفع.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## metro-map

---
name: metro-map
description: "خطوات أي مشروع كمحطات على خطوط مترو ملوّنة، وقطر يمشي بينها. استخدمها عندما يطلب المستخدم خريطة المترو أو Metro Map."
---

# خريطة المترو · Metro Map

خطوات أي مشروع كمحطات على خطوط مترو ملوّنة، وقطر يمشي بينها.

## المدخلات
من 4 إلى 7 مراحل، وأي مسارات متوازية. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خلفية بيضا وخطوط سميكة بزوايا 45 درجة ومحطات دائرية.

## خط الحركة
1. الخطوط تترسم بالتتابع
2. المحطات تقفز بأسمائها
3. القطر يوصل للمرحلة الحالية

## تجنّب
- تقليد خريطة مترو حقيقية
- أسماء محطات طويلة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#FFFFFF'); const L = [['#E4002B', [[40, 250], [180, 250], [260, 170], [600, 170]]], ['#0057B8', [[120, 40], [120, 170], [200, 250], [420, 250], [500, 330], [600, 330]]], ['#00A651', [[600, 60], [430, 60], [340, 150], [340, 330]]]]; L.forEach(([col, p], i) => { let k = mv(t, .1 + i * .5, 1.6) * p.slice(1).reduce((s, q, j) => s + Math.hypot(q[0] - p[j][0], q[1] - p[j][1]), 0); c.beginPath(); c.moveTo(...p[0]); for (let j = 1; j < p.length && k > 0; j++) { const d = Math.hypot(p[j][0] - p[j - 1][0], p[j][1] - p[j - 1][1]), u = Math.min(1, k / d); c.lineTo(mix(p[j - 1][0], p[j][0], u), mix(p[j - 1][1], p[j][1], u)); k -= d; } c.strokeStyle = col; c.lineWidth = 13; c.lineJoin = c.lineCap = 'round'; c.stroke(); });
  [[120, 170, 'البداية', 62, 0], [260, 170, 'الفكرة', 0, -30], [340, 170, 'السكريبت', 62, 30], [340, 250, 'التصوير', -58, 28], [500, 170, 'المونتاج', 0, -30], [500, 330, 'النشر', 50, -26]].forEach(([x, y, s, dx, dy], i) => pop(c, x, y, back(t, 1.2 + i * .35, .3), () => { dot(c, 0, 0, 13, '#1A1A1A'); dot(c, 0, 0, 8, '#fff'); txt(c, s, dx, dy, 21, '#1A1A1A', { w: 800 }); })); const u = clamp((t - 3) / 1.8); if (t > 2.6) { const x = mix(260, 600, io(u)); box(c, x - 24, 159, 48, 22, 8, '#1A1A1A'); [-14, 0, 14].forEach(d => box(c, x + d - 5, 164, 10, 8, 2, '#FFE14A')); }
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## mirror-kaleidoscope

---
name: mirror-kaleidoscope
description: "يحوّل أي لقطة لنمط متماثل يدور، لفواصل وأغاني. استخدمها عندما يطلب المستخدم المرايا أو Mirror Kaleidoscope."
---

# المرايا · Mirror Kaleidoscope

يحوّل أي لقطة لنمط متماثل يدور، لفواصل وأغاني.

## المدخلات
لقطة فيها ألوان أو أضواء. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
تماثل رباعي ودوران بطيء.

## خطوات العمل
1. اختار لقطة بتفاصيل
2. شغّل المرآة
3. استخدمها 2 لـ4 ثوانٍ

## تجنّب
- لقطات وشوش
- استخدام طويل

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `kaleido.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### kaleido.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash kaleido.sh input.mp4 output.mp4   (مرآة رباعية متماثلة)
set -euo pipefail
IN=$1 OUT=$2
ffmpeg -y -v error -i "$IN" -filter_complex "[0:v]scale=960:540:force_original_aspect_ratio=increase,crop=960:540,setsar=1,rotate='0.25*sin(t*0.6)':ow=iw:oh=ih,crop=620:349,scale=960:540,split[a][b];[b]hflip[c];[a][c]hstack,split[d][e];[e]vflip[f];[d][f]vstack[v]" -map "[v]" -map "0:a?" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## music-ducking

---
name: music-ducking
description: "الموسيقى تنزل لوحدها لما حد يتكلم وترجع في السكوت، ومستوى الصوت قريب من ‎-14 LUFS. استخدمها عندما يطلب المستخدم خفض الموسيقى وقت الكلام أو Music Ducking."
---

# خفض الموسيقى وقت الكلام · Music Ducking

الموسيقى تنزل لوحدها لما حد يتكلم وترجع في السكوت، ومستوى الصوت قريب من ‎-14 LUFS.

## المدخلات
فيديو فيه كلام، وموسيقى مرخصة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
الكلام واضح دايمًا والموسيقى محسوسة.

## خطوات العمل
1. تنضيف صوت الكلام
2. ضغط الموسيقى بإشارة الكلام
3. دخول وخروج ناعم
4. ضبط المستوى النهائي

## تجنّب
- موسيقى فيها غناء تحت الكلام
- الاعتماد على السماعات بس

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `duck.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### duck.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash duck.sh video.mp4 music.mp3 output.mp4   (VOL مستوى الموسيقى، والناتج مضبوط على ‎-14 LUFS)
set -euo pipefail
IN=$1 MUSIC=$2 OUT=$3 VOL=${VOL:-0.35}
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$IN"); F=$(python3 -c "print(max(0,$D-1.5))")
ffmpeg -y -v error -i "$IN" -stream_loop -1 -i "$MUSIC" -filter_complex "
[0:a]aresample=48000,highpass=f=80,asplit[voice][key];
[1:a]aresample=48000,volume=$VOL,afade=t=in:d=1,afade=t=out:st=$F:d=1.5[m];
[m][key]sidechaincompress=threshold=0.03:ratio=10:attack=40:release=450[bed];
[voice][bed]amix=inputs=2:duration=first:normalize=0,loudnorm=I=-14:TP=-1.5:LRA=11,aresample=48000[a]" -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -t "$D" "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## neon-sign

---
name: neon-sign
description: "لافتة ترعش وتنوّر على حيطة طوب، للسهرات والعروض والافتتاحيات. استخدمها عندما يطلب المستخدم لافتة النيون أو Neon Sign."
---

# لافتة النيون · Neon Sign

لافتة ترعش وتنوّر على حيطة طوب، للسهرات والعروض والافتتاحيات.

## المدخلات
اسم المكان أو العرض، وكلمة حالة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
حيطة طوب داكنة، ولونين نيون بس، ووهج حوالين الحروف.

## خط الحركة
1. الأنابيب مطفية
2. الإطار يرعش وينوّر
3. العنوان ثم السطر الثاني
4. سهم يشير

## تجنّب
- أكثر من ثلاثة ألوان نيون
- ومضات سريعة متكررة تؤذي العين

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.2`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const rg = (c, x, y, r, ...s) => { const g = c.createRadialGradient(x, y, 0, x, y, r); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#241019'); for (let y = 0; y < 13; y++) for (let x = -1; x < 11; x++) box(c, x * 66 + (y % 2) * 33 + 2, y * 29 + 2, 62, 25, 2, ['#3A1A26', '#42202D', '#351723'][(x * 3 + y * 7 + 9) % 3]); const on = s => t > s && !(t < s + .5 && Math.sin(t * 60) > .2), G = (col, b, fn) => { c.save(); c.strokeStyle = b ? '#fff' : '#5a3b46'; if (b) { c.shadowColor = col; c.shadowBlur = 26; } c.lineWidth = 7; c.lineCap = c.lineJoin = 'round'; fn(); if (b) { c.strokeStyle = col; c.globalAlpha = .55; fn(); } c.restore(); }; if (on(.8)) { c.fillStyle = rg(c, 320, 170, 330, 'rgba(255,60,140,.3)', 'rgba(255,60,140,0)'); c.fillRect(0, 0, W, H); } G('#FF3C8E', on(.8), () => { c.beginPath(); c.roundRect(120, 62, 400, 204, 40); c.stroke(); });
  const T = (s, y, z, col, b) => { c.save(); if (b) { c.shadowColor = col; c.shadowBlur = 24; } txt(c, s, 320, y, z, b ? '#fff' : '#5a3b46', { w: 800 }); if (b) { c.globalAlpha = .4; txt(c, s, 320, y, z, col, { w: 800 }); } c.restore(); }; T('سهرة الليلة', 140, 66, '#FFB13C', on(1.5)); T('مفتوح', 218, 44, '#3CF2FF', on(2.3) && (t < 3.4 || Math.floor(t * 4) % 2)); G('#3CF2FF', on(2.3), () => { c.beginPath(); c.moveTo(196, 316); c.lineTo(440, 316); c.moveTo(214, 302); c.lineTo(196, 316); c.lineTo(214, 330); c.stroke(); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## notion-plugin

---
name: notion-plugin
description: "تخطيط شغل وتتبع مهام وملخص تقدم، بصلاحيات محسوبة وموافقة FOX."
---

# إدارة مشاريع ومهام · Notion Plugin

تخطيط شغل وتتبع مهام وملخص تقدم، بصلاحيات محسوبة وموافقة FOX.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## orbit-system

---
name: orbit-system
description: "أجسام تدور حوالين مركز بعمق حقيقي، للفضاء أو لأي فكرة حوالين محور. استخدمها عندما يطلب المستخدم المدارات أو Orbit System."
---

# المدارات · Orbit System

أجسام تدور حوالين مركز بعمق حقيقي، للفضاء أو لأي فكرة حوالين محور.

## المدخلات
المركز والعناصر من 3 إلى 6. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
فضاء داكن ومركز مضيء ومدارات بيضاوية رفيعة.

## خط الحركة
1. المدارات تترسم
2. الأجسام تظهر بالتتابع
3. كل واحد بسرعته ويمر قدام المركز ووراه
4. الأسماء تظهر

## تجنّب
- كل الأجسام بنفس السرعة
- ادعاء أن الأحجام بمقياس حقيقي

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 2.8`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const rg = (c, x, y, r, ...s) => { const g = c.createRadialGradient(x, y, 0, x, y, r); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#0A0718'); for (let i = 0; i < 90; i++) dot(c, (i * 173) % 640, (i * 97) % 360, i % 5 * .3 + .4, `rgba(255,255,255,${.3 + i % 4 * .2})`); c.fillStyle = rg(c, 320, 180, 190, 'rgba(255,180,60,.5)', 'rgba(255,120,30,0)'); c.fillRect(0, 0, W, H); const R = [[92, 11, '#C9B29B', 1.6, 'عطارد'], [142, 17, '#E8A657', 1.15, 'الزهرة'], [204, 19, '#4D9DE0', .8, 'الأرض'], [268, 14, '#D1603D', .6, 'المريخ']], pl = R.map(([r, s, f, v, n], i) => { const a = t * v + i * 1.9; return [320 + Math.cos(a) * r, 180 + Math.sin(a) * r * .42, s, f, n, Math.sin(a), i]; }); R.forEach(([r], i) => { c.beginPath(); c.ellipse(320, 180, r, r * .42, 0, 0, 2 * PI * mv(t, .1 + i * .15, .8)); c.strokeStyle = 'rgba(255,255,255,.22)'; c.lineWidth = 1.5; c.stroke(); }); const P = ([x, y, s, f, n, z, i]) => { const q = s * (1 + z * .25) * back(t, .4 + i * .2); if (q <= 0) return; dot(c, x, y, q, f); c.save(); c.beginPath(); c.arc(x, y, q, 0, 2 * PI); c.clip(); dot(c, x + (x - 320) * .06, y + 3, q * 1.02, 'rgba(0,0,0,.38)'); c.restore(); fade(c, at(t, 1.4 + i * .3), () => txt(c, n, x, y - q - 14, 17, '#fff')); }; pl.filter(p => p[5] < 0).forEach(P); const g = c.createRadialGradient(306, 164, 4, 320, 180, 48); g.addColorStop(0, '#FFF6C8'); g.addColorStop(.5, '#FFC23C'); g.addColorStop(1, '#F27A1A'); dot(c, 320, 180, 46 + Math.sin(t * 3), g); pl.filter(p => p[5] >= 0).forEach(P);
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## origami-fold

---
name: origami-fold
description: "ورقة مربعة تتطوي خطوة خطوة وتتحول لطائر يرفرف. استخدمها عندما يطلب المستخدم الأوريجامي أو Origami Fold."
---

# الأوريجامي · Origami Fold

ورقة مربعة تتطوي خطوة خطوة وتتحول لطائر يرفرف.

## المدخلات
الشكل النهائي ورسالة قصيرة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ورق بلون واحد ودرجتين ظل، وخلفية هادية.

## خط الحركة
1. كل طية 0.6 ث
2. اسم الخطوة يظهر معاها
3. الشكل يرفرف في الآخر

## تجنّب
- طيات مستحيلة هندسيًا
- ألوان كتير

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#DCEBE4'); const k = [0, 1, 2, 3].map(i => mv(t, .4 + i * .7, .6)), f = Math.sin(t * 2.4) * (t > 3.2 ? 14 : 0); c.save(); c.translate(320, 176 + (t > 3.2 ? Math.sin(t * 2.4) * 6 : 0)); shadow(c, 'rgba(30,70,60,.35)', 16, 14, () => poly(c, [[-mix(110, 26, k[0]), -mix(110, 10, k[0])], [mix(110, 34, k[0]), -mix(110, 18, k[0])], [mix(110, 30, k[1]), mix(110, 52, k[1])], [-mix(110, 34, k[1]), mix(110, 46, k[1])]], '#E85D4A')); if (k[0] > 0) { poly(c, [[-10, 10], [-10 - 116 * k[0], -96 * k[0] - f], [44 * k[0], -14]], '#F4806F'); poly(c, [[10, 6], [16 + 70 * k[0], -112 * k[0] - f], [52 * k[0], 12]], '#C9402E'); } if (k[2] > 0) { poly(c, [[-26, 34], [-150 * k[2], 4 - 40 * k[2]], [-20, 12]], '#D94E3B'); poly(c, [[26, 30], [126 * k[2], -20 - 52 * k[3]], [30, 8]], '#F4806F'); } if (k[3] > 0) poly(c, [[122, -70], [122 + 34 * k[3], -50], [114, -52]], '#B53626'); c.restore(); fade(c, at(t, 3.4), () => txt(c, 'من ورقة لطائر', 320, 322, 32, '#1F4A3F', { w: 800 })); ['تطبيق', 'أجنحة', 'ذيل', 'رأس'].forEach((s, i) => fade(c, at(t, .5 + i * .7, .2) * (1 - at(t, 1 + i * .7, .2)), () => txt(c, s, 320, 40, 26, '#1F4A3F')));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## overhead-recipe

---
name: overhead-recipe
description: "طبق من فوق والمكونات تقع عليه مع كل خطوة. استخدمها عندما يطلب المستخدم الوصفة من فوق أو Overhead Recipe."
---

# الوصفة من فوق · Overhead Recipe

طبق من فوق والمكونات تقع عليه مع كل خطوة.

## المدخلات
وصفة مجرّبة من 3 إلى 6 خطوات. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
مفرش مربعات وطبق كبير وبطاقات خطوات.

## خط الحركة
1. المكونات تقع بالتتابع
2. بطاقة الخطوة تظهر معاها
3. لقطة أخيرة للطبق

## تجنّب
- خطوات ناقصة
- إهمال تحذيرات الحساسية

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#C75C3A'); for (let x = 0; x < 9; x++) for (let y = 0; y < 5; y++) if ((x + y) % 2) box(c, x * 80, y * 80, 80, 80, 0, '#BC5230'); c.save(); c.translate(230, 184); shadow(c, 'rgba(60,15,0,.45)', 24, 14, () => dot(c, 0, 0, 142, '#FBF7EF')); dot(c, 0, 0, 112, '#EFE7D6'); pop(c, 0, 0, back(t, .5, .5), () => dot(c, 0, 0, 98, '#E8B34B')); const R = (st, n, f) => { for (let i = 0; i < n; i++) { const k = at(t, st + i * .05, .3); if (k) { const a = i * 2.4, r = 14 + (i * 29) % 70; c.save(); c.translate(Math.cos(a) * r, Math.sin(a) * r - 260 * (1 - k)); c.rotate(a); f(i); c.restore(); } } }; R(1.3, 9, () => { dot(c, 0, 0, 15, '#C1121F'); dot(c, 0, 0, 11, '#E5383B'); [0, 2, 4].forEach(a => dot(c, Math.cos(a) * 5, Math.sin(a) * 5, 2.4, '#FFE5B4')); }); R(2.1, 12, () => { c.beginPath(); c.ellipse(0, 0, 13, 6, 0, 0, 2 * PI); c.fillStyle = '#386641'; c.fill(); line(c, [[-11, 0], [11, 0]], '#6A994E', 1.5); }); R(2.9, 26, () => box(c, -3, -2, 7, 5, 1, '#fff')); c.restore(); ['عجينة مفرودة', 'طماطم طازة', 'ريحان', 'جبنة مبشورة'].forEach((s, i) => { const k = at(t, .5 + i * .8, .3); fade(c, k, () => { box(c, 408 + 20 * (1 - k), 78 + i * 56, 210, 44, 22, '#FBF7EF'); dot(c, 594 + 20 * (1 - k), 100 + i * 56, 15, '#C75C3A'); txt(c, '١٢٣٤'[i], 594 + 20 * (1 - k), 101 + i * 56, 18, '#fff'); txt(c, s, 570 + 20 * (1 - k), 101 + i * 56, 20, '#4a1c0d', { a: 'right' }); }); }); txt(c, 'بيتزا في ٤ خطوات', 612, 42, 29, '#FBF7EF', { a: 'right', w: 900 });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## paper-theatre

---
name: paper-theatre
description: "طبقات ورق مقصوص بظلال حقيقية تتحرك بعمق، للحكايات والأطفال. استخدمها عندما يطلب المستخدم مسرح الورق أو Paper Theatre."
---

# مسرح الورق · Paper Theatre

طبقات ورق مقصوص بظلال حقيقية تتحرك بعمق، للحكايات والأطفال.

## المدخلات
حكاية قصيرة وبطل واحد. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
طبقات ورق بدرجات غروب، وظل ناعم تحت كل طبقة.

## خط الحركة
1. الطبقات ترتفع من الخلف للأمام
2. كل طبقة تتحرك بسرعة مختلفة
3. البطل يتمايل
4. العنوان على الطبقة الأمامية

## تجنّب
- ملمس لامع
- ظلال في اتجاهات مختلفة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#FCE6C9'); dot(c, 430, 120, 52, '#F4845F'); const S = (d, col, f) => shadow(c, 'rgba(70,30,20,.45)', 12, 6, () => { c.beginPath(); c.moveTo(-60, 420); for (let x = -60; x <= 700; x += 10) c.lineTo(x, f(x) + (1 - back(t, d, .8)) * 240); c.lineTo(700, 420); c.fillStyle = col; c.fill(); }); S(.1, '#F7B267', x => 196 + 34 * Math.sin(x / 90 + t * .15)); S(.3, '#F25C54', x => 236 + 28 * Math.sin(x / 70 + 1 + t * .25)); S(.5, '#A23B5C', x => 276 + 22 * Math.sin(x / 80 + 3 + t * .35)); const d = Math.sin(t * 1.4) * .05, k = back(t, .9, .6); pop(c, 250 + t * 12, 272, k, () => shadow(c, 'rgba(70,30,20,.5)', 10, 6, () => { poly(c, [[-64, 0], [64, 0], [42, 34], [-42, 34]], '#fff'); poly(c, [[0, -8], [0, -112], [62, -20]], '#FFF3DC'); poly(c, [[-6, -8], [-6, -92], [-48, -18]], '#F4D9B0'); }), d); S(.7, '#5B2A54', x => 316 + 16 * Math.sin(x / 60 + 5 + t * .5)); [[120, 86, .8], [520, 60, 1]].forEach(([x, y, s], i) => pop(c, x + Math.sin(t + i) * 8, y, s * back(t, 1.1 + i * .2), () => shadow(c, 'rgba(70,30,20,.35)', 9, 5, () => { box(c, -56, -12, 112, 30, 15, '#fff'); dot(c, -16, -14, 22, '#fff'); dot(c, 14, -10, 17, '#fff'); }))); fade(c, at(t, 1.8), () => txt(c, 'حكاية من ورق', 320, 338, 27, '#FCE6C9', { w: 800 }));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## particle-word

---
name: particle-word
description: "آلاف النقاط الملونة تتجمّع وتكتب كلمة، وبعدها تتبعثر. استخدمها عندما يطلب المستخدم كلمة من جزيئات أو Particle Word."
---

# كلمة من جزيئات · Particle Word

آلاف النقاط الملونة تتجمّع وتكتب كلمة، وبعدها تتبعثر.

## المدخلات
كلمة عربية واحدة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خلفية ليلية وأربعة ألوان مضيئة.

## خط الحركة
1. النقاط تدور بحرية
2. تتجمع في 1.5 ث
3. الكلمة تثبت للقراءة
4. تتبعثر

## تجنّب
- كلمة أطول من 6 حروف
- نقاط كبيرة تضيّع شكل الحرف

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#0B0F2A'); const M = scene; if (!M.p) { const o = document.createElement('canvas'); o.width = 320; o.height = 180; const g = o.getContext('2d', { willReadFrequently: true }); txt(g, 'فكرة', 160, 92, 104, '#fff', { w: 900 }); const d = g.getImageData(0, 0, 320, 180).data; M.p = []; for (let y = 0; y < 180; y += 3) for (let x = 0; x < 320; x += 3) if (d[(y * 320 + x) * 4 + 3] > 120) M.p.push([x * 2, y * 2]); } M.p.forEach(([x, y], i) => { const a = i * 2.399, r = 130 + (i * 37) % 260, k = mv(t, .4 + (i % 50) / 90, 1.5) * (1 - mv(t, 4.1 + (i % 40) / 120, .7)), sx = 320 + Math.cos(a + t * .5) * r, sy = 180 + Math.sin(a + t * .5) * r * .6; c.fillStyle = ['#7DF9FF', '#FF7AD9', '#FFE66D', '#fff'][i % 4]; const s = 2.2 + 2.6 * k; c.fillRect(mix(sx, x, k), mix(sy, y, k), s, s); }); fade(c, at(t, 2.4) * (1 - at(t, 4.1)), () => txt(c, 'من الفوضى للشكل', 320, 312, 24, '#C8CEF5', { w: 500 }));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## penaltyblog

---
name: penaltyblog
description: "نماذج احتمالات قبل الماتش وتصنيف قوة فرق وفهم أودز ببيانات مجانية. مش لايف أثناء اللعب، واحتمالات مش نتائج مضمونة."
---

# تحليل ماتشات الكورة · penaltyblog

نماذج احتمالات قبل الماتش وتصنيف قوة فرق وفهم أودز ببيانات مجانية. مش لايف أثناء اللعب، واحتمالات مش نتائج مضمونة.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## pencil-sketch

---
name: pencil-sketch
description: "يحوّل اللقطة لرسم خطوط متحركة بإيقاع رسوم اليد. استخدمها عندما يطلب المستخدم رسم رصاص أو Pencil Sketch."
---

# رسم رصاص · Pencil Sketch

يحوّل اللقطة لرسم خطوط متحركة بإيقاع رسوم اليد.

## المدخلات
لقطة بإضاءة وحدود واضحة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خطوط غامقة على ورق و12 إطار في الثانية.

## خطوات العمل
1. اختار أبيض وأسود أو ألوان خفيفة
2. قلل التفاصيل
3. استخدمه لفلاش باك أو مقدمة

## تجنّب
- لقطات مظلمة
- نصوص صغيرة على الشاشة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `sketch.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### sketch.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash sketch.sh input.mp4 output.mp4   (رسم رصاص، وINK=1 لألوان خفيفة تحت الخط)
set -euo pipefail
IN=$1 OUT=$2 INK=${INK:-0}
[ "$INK" = 1 ] && BASE="eq=saturation=.55:brightness=.18:contrast=.8" || BASE="hue=s=0,eq=brightness=.32:contrast=.45"
ffmpeg -y -v error -i "$IN" -filter_complex "[0:v]fps=12,split[a][b];[a]gblur=sigma=1.2,edgedetect=low=0.06:high=0.16:mode=wires,negate,format=gbrp[e];[b]$BASE,format=gbrp[c];[c][e]blend=all_mode=multiply,noise=alls=9:allf=t,fps=25,format=yuv420p[v]" -map "[v]" -map "0:a?" -c:v libx264 -crf 19 -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## playwright-cli

---
name: playwright-cli
description: "أتمتة متصفح حقيقي للاختبار الحي والتقاط الصور، على بروفايل اختبار مش المتصفح الشخصي."
---

# أتمتة متصفح واختبار حي · Playwright CLI

أتمتة متصفح حقيقي للاختبار الحي والتقاط الصور، على بروفايل اختبار مش المتصفح الشخصي.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## podcast-audiogram

---
name: podcast-audiogram
description: "يحوّل مقطع صوت وصورة غلاف لفيديو بموجة صوت. استخدمها عندما يطلب المستخدم موجة البودكاست أو Podcast Audiogram."
---

# موجة البودكاست · Podcast Audiogram

يحوّل مقطع صوت وصورة غلاف لفيديو بموجة صوت.

## المدخلات
ملف صوت وصورة غلاف. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
غلاف في النص وخلفية منه وموجة بلون هويتك.

## خطوات العمل
1. اختار 30 لـ60 ثانية
2. ظبط اللون والمقاس
3. أضف كابشن من مهارة الكابشن

## تجنّب
- مقطع يبدأ من نص جملة
- موجة فوق الوش

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `audiogram2.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### audiogram2.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash audiogram2.sh audio.mp3 cover.jpg output.mp4   (COL لون الموجة، وSIZE مثل 1080x1080)
set -euo pipefail
A=$1 IMG=$2 OUT=$3 COL=${COL:-0xF55D3E} S=${SIZE:-1080x1080}; W=${S%x*} H=${S#*x}
ffmpeg -y -v error -loop 1 -framerate 30 -i "$IMG" -i "$A" -filter_complex "[0:v]scale=$W:$H:force_original_aspect_ratio=increase,crop=$W:$H,gblur=sigma=30,eq=brightness=-0.25[bg];[0:v]scale=$((W*6/10)):$((W*6/10)):force_original_aspect_ratio=increase,crop=$((W*6/10)):$((W*6/10))[c];[1:a]aformat=channel_layouts=mono,showwaves=s=$((W*8/10))x$((H/6)):mode=cline:rate=30:colors=$COL:scale=sqrt:draw=full,format=rgba[w];[bg][c]overlay=(W-w)/2:H*0.1[x];[x][w]overlay=(W-w)/2:H*0.76:shortest=1,format=yuv420p[v]" -map "[v]" -map 1:a -c:v libx264 -crf 19 -c:a aac -b:a 192k -shortest "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## ponytail

---
name: ponytail
description: "قبل أي كود أو أداة: هل لازم تتعمل أصلًا؟ موجودة؟ سطر واحد يكفي؟ أبسط تقنية تحقق الجودة، والمجاني فقط."
---

# أبسط حل يخلّص · Ponytail

قبل أي كود أو أداة: هل لازم تتعمل أصلًا؟ موجودة؟ سطر واحد يكفي؟ أبسط تقنية تحقق الجودة، والمجاني فقط.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## pop-up-book

---
name: pop-up-book
description: "كتاب يتفتح وتقف منه قلعة وشجر وسحاب من ورق. استخدمها عندما يطلب المستخدم الكتاب المجسم أو Pop-up Book."
---

# الكتاب المجسم · Pop-up Book

كتاب يتفتح وتقف منه قلعة وشجر وسحاب من ورق.

## المدخلات
مشهد واحد فيه من 3 إلى 5 عناصر. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
كتاب على خلفية ليلية وورق بألوان دافية.

## خط الحركة
1. الكتاب يتفتح
2. العناصر تقف بارتداد
3. العلم والسحاب يظهروا في الآخر

## تجنّب
- عناصر أكبر من الصفحة
- أكثر من مشهد في الفتحة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#2E4057'); const o = mv(t, .2, 1), u = back(t, 1.1, .8); c.save(); c.translate(320, 290); poly(c, [[0, 0], [-250 * o, -26], [-250 * o, 40], [0, 66]], '#F7EBD3'); poly(c, [[0, 0], [250, -26], [250, 40], [0, 66]], '#FFF7E6'); if (o < 1) poly(c, [[0, 0], [250 * (1 - o), -26 - 80 * Math.sin(o * PI)], [250 * (1 - o), 40 - 80 * Math.sin(o * PI)], [0, 66]], '#B23A48'); line(c, [[0, 0], [0, 66]], '#cdbb95', 3); c.save(); c.scale(1, Math.max(.001, u)); poly(c, [[-190, 6], [-190, -92], [-140, -140], [-90, -92], [-90, 14]], '#8FB996'); poly(c, [[90, 14], [90, -110], [140, -164], [190, -110], [190, 6]], '#6A994E'); box(c, -74, -150, 148, 172, 0, '#F2CC8F'); [-74, -24, 26].forEach(x => box(c, x, -172, 48, 26, 0, '#E07A5F')); poly(c, [[-74, 22], [-74, -150], [-60, -156], [-60, 16]], 'rgba(0,0,0,.12)'); box(c, -26, -52, 52, 76, [26, 26, 0, 0], '#81432B'); [-50, 30].forEach(x => box(c, x, -118, 20, 34, 10, '#3D405B')); c.restore(); pop(c, 0, -196, back(t, 1.9, .4), () => { line(c, [[0, 26], [0, -34]], '#fff', 4); poly(c, [[2, -34], [46 + Math.sin(t * 6) * 5, -20], [2, -6]], '#E07A5F'); }); [[-150, -196, .9], [160, -214, 1.1]].forEach(([x, y, s], i) => pop(c, x, y, s * back(t, 2.1 + i * .2), () => { line(c, [[0, 0], [0, 120]], 'rgba(255,255,255,.35)', 1.5); box(c, -34, -8, 68, 20, 10, '#fff'); dot(c, -8, -10, 15, '#fff'); })); c.restore(); fade(c, at(t, 2.6), () => txt(c, 'افتح الكتاب، تطلع القصة', 320, 24, 24, '#FFF7E6', { w: 800 }));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## product-spin

---
name: product-spin
description: "منتجك يقع في النص ويلف، والمميزات تطلع بخطوط منه. استخدمها عندما يطلب المستخدم بطاقة المنتج أو Product Spin."
---

# بطاقة المنتج · Product Spin

منتجك يقع في النص ويلف، والمميزات تطلع بخطوط منه.

## المدخلات
صورة أو وصف المنتج و3 مميزات حقيقية. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
لون خلفية من روح المنتج، وضوء من الشمال وظل على الأرض.

## خط الحركة
1. المنتج ينزل بارتداد
2. اللاصق يلف
3. كل ميزة نقطة ثم خط ثم اسم

## تجنّب
- مميزات غير حقيقية
- أكثر من ثلاث مميزات

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.2`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const mix = (a, b, k) => a + (b - a) * k;
const lg = (c, x0, y0, x1, y1, ...s) => { const g = c.createLinearGradient(x0, y0, x1, y1); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const wid = (c, s, size, w = 700, f = 'Rubik') => { c.font = `${w} ${size}px ${f}, Tajawal, sans-serif`; return c.measureText(s).width; };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, lg(c, 0, 0, W, H, '#F3C5B4', '#E58F7B')); c.fillStyle = 'rgba(255,255,255,.22)'; c.beginPath(); c.arc(320, 176, 150, 0, 2 * PI); c.fill(); c.beginPath(); c.ellipse(320, 318, 116, 16, 0, 0, 2 * PI); c.fillStyle = 'rgba(110,40,30,.3)'; c.fill(); const y = -260 * (1 - back(t, .1, .8)) + Math.sin(t * 1.6) * 4; c.save(); c.translate(320, 176 + y); const a = t * 1.2; shadow(c, 'rgba(110,40,30,.35)', 24, 14, () => box(c, -58, -52, 116, 184, 26, lg(c, -58, 0, 58, 0, '#1F4D47', '#3E8A7E', '#2A655C', '#16403A'))); box(c, -24, -78, 48, 30, 6, lg(c, -24, 0, 24, 0, '#C9A25A', '#F4DDA2', '#9A7433')); box(c, -33, -118, 66, 44, 9, lg(c, -33, 0, 33, 0, '#C9A25A', '#F7E4B4', '#9A7433')); c.save(); c.beginPath(); c.roundRect(-58, -52, 116, 184, 26); c.clip(); [0, 1, 2].forEach(i => { const s = Math.sin(a + i * 2.1), z = Math.cos(a + i * 2.1); if (z > 0) { c.save(); c.translate(s * 58, 42); c.scale(Math.max(.05, z), 1); box(c, -40, -40, 80, 80, 6, '#FFF3E3'); txt(c, 'ورد', 0, -8, 30, '#1F4D47', { f: 'Amiri' }); box(c, -20, 16, 40, 3, 0, '#C9A25A'); c.restore(); } }); box(c, -44, -44, 12, 168, 6, 'rgba(255,255,255,.28)'); c.restore(); c.restore(); [['خلاصة طبيعية', 512, 92, 366, 140, 1.3], ['١٠٠ مل', 118, 140, 266, 190, 2], ['زجاج معاد تدويره', 520, 258, 376, 262, 2.7]].forEach(([s, x, q, tx, ty, st]) => { const k = at(t, st, .4); if (!k) return; dot(c, tx, ty, 6, '#fff'); line(c, [[tx, ty], [mix(tx, x, k), mix(ty, q, k)]], '#fff', 2.5); fade(c, at(t, st + .25), () => { const w = wid(c, s, 20) / 2 + 16; box(c, x - w, q - 20, 2 * w, 40, 20, '#fff'); txt(c, s, x, q + 1, 20, '#5b2a20'); }); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## punch-in-zoom

---
name: punch-in-zoom
description: "زووم مفاجئ على وش المتحدث في الجملة المهمة، من غير كاميرا تانية. استخدمها عندما يطلب المستخدم البانش إن أو Punch-in Zoom."
---

# البانش إن · Punch-in Zoom

زووم مفاجئ على وش المتحدث في الجملة المهمة، من غير كاميرا تانية.

## المدخلات
فيديو متحدث، والأوقات المهمة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
زووم من 115٪ لـ150٪ ومركزه الوش.

## خطوات العمل
1. حدد الجمل المهمة من النص
2. زووم خفيف للتأكيد وقوي للمفاجأة
3. رجوع مع بداية جملة جديدة

## تجنّب
- زووم كل ثانيتين
- تكبير لقطة دقتها قليلة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `punch.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### punch.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash punch.sh input.mp4 output.mp4 "1.2-2.4:1.25 3.4-5:1.5"   (من-إلى:التكبير)
set -euo pipefail
IN=$1 OUT=$2 CUTS=$3 CY=${CY:-0.42}   # CY ارتفاع الوجه من 0 إلى 1
IFS=, read -r W H R < <(ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate -of csv=p=0 "$IN")
Z=1; for c in $CUTS; do r=${c%%:*}; z=${c##*:}; Z="$Z+($z-1)*between(in_time,${r%-*},${r#*-})"; done
ffmpeg -y -v error -i "$IN" -vf "scale=$((W*2)):$((H*2)):flags=lanczos,zoompan=z='$Z':x='(iw-iw/zoom)/2':y='(ih-ih/zoom)*$CY':d=1:s=${W}x${H}:fps=$R" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## qa-skills

---
name: qa-skills
description: "اختبار موبايل ومتصفح وأداء ووصولية بتقارير أدلة قبل النشر، على جميع مقاسات وأشكال شاشات الموبايل قبل الشاشة الكبيرة. ما تعلنش نجاح اختبار متنفذش."
---

# الاختبار والجودة · QA Skills

اختبار موبايل ومتصفح وأداء ووصولية بتقارير أدلة قبل النشر، على جميع مقاسات وأشكال شاشات الموبايل قبل الشاشة الكبيرة. ما تعلنش نجاح اختبار متنفذش.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## quiz-show

---
name: quiz-show
description: "سؤال بأربع إجابات وعدّاد وقت، وبعده الإجابة الصح باحتفال. استخدمها عندما يطلب المستخدم سؤال المسابقة أو Quiz Show."
---

# سؤال المسابقة · Quiz Show

سؤال بأربع إجابات وعدّاد وقت، وبعده الإجابة الصح باحتفال.

## المدخلات
سؤال و4 إجابات ومصدر الإجابة الصحيحة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ألوان برامج المسابقات، وكل إجابة بلون.

## خط الحركة
1. السؤال ثم الإجابات بالتتابع
2. الوقت ينقص ثانيتين على الأقل
3. الغلط يبهت والصح يكبر

## تجنّب
- إجابة بدون مراجعة
- وقت أقل من ثانيتين

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.2`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#5A2A9D'); for (let i = 0; i < 14; i++) { c.save(); c.translate(320, 180); c.rotate(i * PI / 7 + t * .08); poly(c, [[0, 0], [600, -60], [600, 60]], i % 2 ? '#6534AE' : '#5A2A9D'); c.restore(); } pop(c, 320, 66, back(t, .1, .5), () => { box(c, -280, -40, 560, 80, 22, '#fff'); txt(c, 'أكبر كوكب في المجموعة الشمسية؟', 0, 2, 30, '#34145F', { w: 800 }); }); const A = ['المريخ', 'المشتري', 'الأرض', 'زحل'], C = ['#FF5D5D', '#2BB673', '#2D8CFF', '#FFB02E'], done = t > 3.4; A.forEach((s, i) => { const x = i % 2 ? 175 : 465, y = 186 + (i > 1) * 74, ok = i === 1; pop(c, x, y, back(t, .6 + i * .2, .4) * (done && ok ? 1.06 : 1), () => fade(c, done && !ok ? .35 : 1, () => { box(c, -132, -30, 264, 60, 16, C[i]); txt(c, s, 0, 2, 28, '#fff', { w: 800 }); if (done && ok) { dot(c, -104, 0, 17, '#fff'); line(c, [[-112, 0], [-106, 7], [-96, -7]], '#2BB673', 5); } })); }); const k = clamp((t - 1.4) / 2); if (!done) { box(c, 60, 324, 520, 14, 7, 'rgba(255,255,255,.25)'); box(c, 60, 324, 520 * (1 - k), 14, 7, k > .7 ? '#FF5D5D' : '#FFE14A'); } else for (let i = 0; i < 40; i++) { const q = t - 3.4, a = i * 2.4, v = 150 + i % 7 * 40; c.fillStyle = C[i % 4]; c.fillRect(175 + Math.cos(a) * v * q, 186 + Math.sin(a) * v * q + 190 * q * q, 9, 6); }
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## receipt-print

---
name: receipt-print
description: "طابعة تطبع فاتورة بالأرقام سطر سطر وتنتهي بإجمالي. استخدمها عندما يطلب المستخدم فاتورة الأرقام أو Receipt Print."
---

# فاتورة الأرقام · Receipt Print

طابعة تطبع فاتورة بالأرقام سطر سطر وتنتهي بإجمالي.

## المدخلات
من 3 إلى 6 بنود بقيمها، ومجموع صحيح. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ورق أبيض بحافة مسننة على لون واحد قوي.

## خط الحركة
1. الورق يطلع على دفعات
2. الإجمالي بلون مختلف
3. ختم في الآخر

## تجنّب
- مجموع لا يطابق البنود
- تقليد فاتورة شركة حقيقية

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#F9C74F'); const L = [['فكرة', '٣ ساعات'], ['كتابة', '٥ ساعات'], ['تصوير', '٨ ساعات'], ['مونتاج', '١٢ ساعة']], n = Math.min(300, Math.max(0, (Math.floor((t - .3) * 9) / 9) * 100)); box(c, 170, 20, 300, 34, 10, '#2b2d42'); c.save(); c.beginPath(); c.rect(150, 44, 340, 330); c.clip(); c.translate(0, n - 300); shadow(c, 'rgba(110,70,0,.4)', 14, 6, () => { c.beginPath(); c.moveTo(196, 30); c.lineTo(444, 30); c.lineTo(444, 334); for (let i = 0; i < 12; i++) c.lineTo(444 - (i + .5) * 20.6, i % 2 ? 334 : 344); c.lineTo(196, 334); c.closePath(); c.fillStyle = '#fff'; c.fill(); }); txt(c, 'فاتورة فيديو', 320, 72, 26, '#1d1d1d', { w: 900 }); c.save(); c.setLineDash([5, 5]); line(c, [[212, 96], [428, 96]], '#999', 2); line(c, [[212, 250], [428, 250]], '#999', 2); c.restore(); L.forEach(([a, b], i) => { txt(c, a, 426, 120 + i * 35, 20, '#1d1d1d', { a: 'right', w: 500 }); txt(c, b, 214, 120 + i * 35, 19, '#1d1d1d', { a: 'left', w: 500 }); }); txt(c, 'الإجمالي', 426, 280, 24, '#1d1d1d', { a: 'right', w: 900 }); txt(c, '٢٨ ساعة', 214, 280, 24, '#D62839', { a: 'left', w: 900 }); for (let i = 0; i < 34; i++) { c.fillStyle = '#1d1d1d'; c.fillRect(222 + i * 6, 304, 1 + (i * 7) % 4, 22); } c.restore(); box(c, 180, 44, 280, 7, 3, '#0f1020'); pop(c, 524, 220, back(t, 3.8, .3), () => { box(c, -66, -28, 132, 56, 10, '#D62839'); txt(c, 'مدفوعة بالجهد', 0, 1, 18, '#fff', { w: 800 }); }, -.2);
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## retro-tv-ident

---
name: retro-tv-ident
description: "تلفزيون خشب ينوّر، وتشويش، وبعده فاصل قناة بأقواس ملوّنة. استخدمها عندما يطلب المستخدم التلفزيون القديم أو Retro TV Ident."
---

# التلفزيون القديم · Retro TV Ident

تلفزيون خشب ينوّر، وتشويش، وبعده فاصل قناة بأقواس ملوّنة.

## المدخلات
اسم القناة أو البرنامج وجملة ترحيب. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خشب وشاشة مقوّسة وخطوط مسح وألوان السبعينات.

## خط الحركة
1. الشاشة تفتح من خط
2. تشويش أقل من ثانية
3. الأقواس ترتفع
4. الاسم يقفز

## تجنّب
- شعار قناة حقيقية
- تشويش طويل ومزعج

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const lg = (c, x0, y0, x1, y1, ...s) => { const g = c.createLinearGradient(x0, y0, x1, y1); s.forEach((v, i) => g.addColorStop(i / (s.length - 1), v)); return g; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#3b2b20'); box(c, 100, 14, 440, 326, 34, lg(c, 0, 14, 0, 340, '#8b5e3c', '#5c3b24')); box(c, 122, 34, 324, 286, 40, '#17120f'); [0, 1].forEach(i => { dot(c, 494, 90 + i * 74, 25, '#2a1d14'); c.save(); c.translate(494, 90 + i * 74); c.rotate(i ? .6 : t * .4); box(c, -3, -23, 6, 24, 2, '#d8c3a5'); c.restore(); }); for (let i = 0; i < 6; i++) box(c, 470, 228 + i * 13, 50, 5, 2, '#2a1d14'); c.save(); c.beginPath(); c.roundRect(136, 48, 296, 258, 46); c.clip(); const on = at(t, .25, .35), n = Math.floor(t * 20); fill(c, '#0a0a0a'); if (t < .9) { c.fillStyle = '#fff'; c.fillRect(136 + 148 * (1 - on), 176 - 1 - 128 * at(t, .5, .3), 296 * on, 2 + 256 * at(t, .5, .3)); } else if (t < 1.6) for (let i = 0; i < 900; i++) { const g = Math.floor(Math.abs(Math.sin(i * 12.9898 + n * 78.233) * 43758.5) % 1 * 255); c.fillStyle = `rgb(${g},${g},${g})`; c.fillRect(136 + i % 30 * 10, 48 + Math.floor(i / 30) * 8.7, 10, 9); } else { ['#E63946', '#F4A261', '#E9C46A', '#2A9D8F', '#457B9D'].forEach((f, i) => { c.beginPath(); c.arc(284, 330, 250 - i * 34, PI, 0); c.fillStyle = f; if (t > 1.7 + i * .12) c.fill(); }); dot(c, 284, 330, 80, '#FFF3D6'); pop(c, 284, 112, back(t, 2.4), () => { txt(c, 'القناة الأولى', 3, 3, 44, '#1d1d1d', { w: 900 }); txt(c, 'القناة الأولى', 0, 0, 44, '#FFF3D6', { w: 900 }); }); fade(c, at(t, 3), () => txt(c, 'نبدأ البث بعد لحظات', 284, 284, 19, '#1d1d1d')); } for (let y = 48; y < 306; y += 4) { c.fillStyle = 'rgba(0,0,0,.22)'; c.fillRect(136, y, 296, 1.6); } c.fillStyle = 'rgba(255,255,255,.09)'; c.fillRect(136, 48 + (t * 90) % 300, 296, 26); c.restore(); c.beginPath(); c.ellipse(200, 84, 46, 18, -.5, 0, 2 * PI); c.fillStyle = 'rgba(255,255,255,.12)'; c.fill();
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## riso-print

---
name: riso-print
description: "أشكال هندسية بلونين متداخلين ونقاط طباعة، زي بوستر مهرجان. استخدمها عندما يطلب المستخدم طباعة الريزو أو Riso Print."
---

# طباعة الريزو · Riso Print

أشكال هندسية بلونين متداخلين ونقاط طباعة، زي بوستر مهرجان.

## المدخلات
اسم الحدث وسطر تفاصيل. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ورق كريمي وثلاثة أحبار تتضاعف عند التداخل.

## خط الحركة
1. الأشكال تتطبع واحد واحد
2. النقاط تنتشر
3. نجمة تدور
4. العنوان من ناحيتين

## تجنّب
- تدرجات ناعمة
- أكثر من ثلاثة أحبار

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const fade = (c, a, fn) => { if (a <= 0) return; c.save(); c.globalAlpha *= clamp(a); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#F5F0E3'); c.save(); c.globalCompositeOperation = 'multiply'; const R = '#FF5C5C', B = '#2A5CDB', Y = '#FFC62E', j = Math.floor(t * 8) % 2; pop(c, 230 + j, 190, back(t, .1, .6), () => dot(c, 0, 0, 128, R)); pop(c, 380, 170 + j, back(t, .5, .6), () => { box(c, -96, -106, 192, 226, 0, Y); }); c.fillStyle = B; const k = at(t, .9, 1.2); for (let y = 0; y < 24; y++) for (let x = 0; x < 30; x++) { const d = Math.hypot(x - 15, y - 12) / 16, r = 5.2 * (1 - d) * k; if (r > .4) { c.beginPath(); c.arc(170 + x * 10 + (y % 2) * 5, 76 + y * 9, r, 0, 2 * PI); c.fill(); } } pop(c, 470, 262, back(t, 1.5, .5), () => { c.rotate(t * .5); for (let i = 0; i < 10; i++) { c.rotate(PI / 5); poly(c, [[-9, 0], [0, -62], [9, 0]], B); } }); c.restore(); pop(c, 150, 64, back(t, 2), () => txt(c, 'مهرجان', 0, 0, 62, B, { w: 900 }), -.05); pop(c, 508, 78, back(t, 2.3), () => txt(c, 'الألوان', 0, 0, 62, R, { w: 900 }), .04); fade(c, at(t, 2.8), () => { c.fillStyle = B; c.fillRect(0, 322, W, 38); txt(c, 'طباعة لونين، وحركة بسيطة', 320, 342, 20, '#F5F0E3'); }); for (let i = 0; i < 90; i++) { c.fillStyle = 'rgba(60,40,20,.12)'; c.fillRect((i * 191 + j * 3) % 640, (i * 83) % 360, 2, 2); }
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## route-map

---
name: route-map
description: "مسار متقطع يترسم بين نقطتين وطائرة تمشي عليه، ومعاه المسافة. استخدمها عندما يطلب المستخدم خريطة الرحلة أو Route Map."
---

# خريطة الرحلة · Route Map

مسار متقطع يترسم بين نقطتين وطائرة تمشي عليه، ومعاه المسافة.

## المدخلات
نقطة البداية والوجهة والمسافة الصحيحة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خريطة مبسطة مسطحة بحدود بيضاء ودبابيس حمراء.

## خط الحركة
1. دبوس البداية
2. المسار يترسم والطائرة تتبعه
3. دبوس الوجهة
4. المسافة تعدّ

## تجنّب
- حدود سياسية من الذاكرة بدون مصدر
- دبابيس كتير

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const wid = (c, s, size, w = 700, f = 'Rubik') => { c.font = `${w} ${size}px ${f}, Tajawal, sans-serif`; return c.measureText(s).width; };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#BFE3EE'); [[[-20, 60], [120, 20], [210, 90], [170, 200], [60, 240], [-20, 200]], [[430, 160], [520, 110], [670, 130], [670, 340], [520, 330], [420, 260]], [[250, 270], [330, 250], [380, 320], [330, 380], [240, 370]]].forEach((p, i) => { c.beginPath(); p.forEach(([x, y], j) => { const n = p[(j + 1) % p.length]; j ? c.quadraticCurveTo(x, y, (x + n[0]) / 2, (y + n[1]) / 2) : c.moveTo((x + n[0]) / 2, (y + n[1]) / 2); }); const n = p[1]; c.quadraticCurveTo(p[0][0], p[0][1], (p[0][0] + n[0]) / 2, (p[0][1] + n[1]) / 2); c.fillStyle = ['#F6D88C', '#F2B880', '#A8D5A2'][i]; c.fill(); c.strokeStyle = '#fff'; c.lineWidth = 5; c.stroke(); });
  const A = [120, 130], B = [545, 215], q = u => [(1 - u) ** 2 * A[0] + 2 * u * (1 - u) * 320 + u * u * B[0], (1 - u) ** 2 * A[1] + 2 * u * (1 - u) * -40 + u * u * B[1]], k = mv(t, .8, 2.6); c.save(); c.setLineDash([12, 9]); c.beginPath(); for (let i = 0; i <= 60 * k; i++) c.lineTo(...q(i / 60)); c.strokeStyle = '#D7263D'; c.lineWidth = 5; c.stroke(); c.restore();
  const pin = (x, y, s, n) => pop(c, x, y, s, () => { c.beginPath(); c.arc(0, -34, 18, PI * .8, PI * .2); c.lineTo(0, 0); c.closePath(); c.fillStyle = '#D7263D'; c.fill(); dot(c, 0, -34, 7, '#fff'); const w = wid(c, n, 20) / 2 + 14; box(c, -w, 8, 2 * w, 34, 10, '#1B2A41'); txt(c, n, 0, 26, 20, '#fff'); }); pin(...A, back(t, .2), 'البداية'); pin(...B, back(t, 3.2), 'الوجهة'); const [x, y] = q(k), [x2, y2] = q(Math.min(1, k + .01)); if (t > 3.25) c.globalAlpha = 0; c.save(); c.translate(x, y); c.rotate(Math.atan2(y2 - y, x2 - x || 1)); poly(c, [[26, 0], [-4, -7], [-22, -26], [-14, -6], [-24, -14], [-20, 0], [-24, 14], [-14, 6], [-22, 26], [-4, 7]], '#1B2A41'); c.restore(); c.globalAlpha = 1; pop(c, 330, 316, back(t, 3.6), () => txt(c, `${Math.round(1420 * at(t, 3.6, .8))} كم`, 0, 0, 40, '#1B2A41', { w: 900 }));
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## security-audit

---
name: security-audit
description: "عند نشر مهم أو شك: تدقيق أعمق للأسرار والصلاحيات ومسار الهجوم والتأثير والإصلاح. ما تعرضش كلمات مرور أو مفاتيح أبدًا، وتقارير الثغرات خاصة."
---

# التدقيق الأمني · Security Audit

عند نشر مهم أو شك: تدقيق أعمق للأسرار والصلاحيات ومسار الهجوم والتأثير والإصلاح. ما تعرضش كلمات مرور أو مفاتيح أبدًا، وتقارير الثغرات خاصة.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## silence-cutter

---
name: silence-cutter
description: "يكتشف السكتات في الكلام ويقصها، ويسيب نفس طبيعي بين الجمل. استخدمها عندما يطلب المستخدم قص السكتات أو Silence Cutter."
---

# قص السكتات · Silence Cutter

يكتشف السكتات في الكلام ويقصها، ويسيب نفس طبيعي بين الجمل.

## المدخلات
فيديو متحدث بصوت واضح. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
الكلام متصل من غير ما يبان مبتور.

## خطوات العمل
1. القياس بالديسيبل
2. مسافة أمان قبل وبعد الكلام
3. الصورة والصوت يتقصوا مع بعض

## تجنّب
- حساسية عالية تاكل أواخر الكلام
- التطبيق على فيديو فيه موسيقى

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `silence.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### silence.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash silence.sh input.mp4 output.mp4   (اختياري: DB=-35 MIN=0.45 PAD=0.08)
set -euo pipefail
IN=$1 OUT=$2 DB=${DB:--35} MIN=${MIN:-0.45} PAD=${PAD:-0.08}
ffmpeg -hide_banner -nostats -i "$IN" -af "silencedetect=noise=${DB}dB:d=$MIN" -f null - 2> silence.log
DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$IN")
python3 - "$DUR" "$PAD" > keep.txt <<'PY'
import re, sys
dur, pad = float(sys.argv[1]), float(sys.argv[2])
log = open('silence.log', errors='ignore').read()
s = [float(x) for x in re.findall(r'silence_start: (-?[\d.]+)', log)]
e = [float(x) for x in re.findall(r'silence_end: ([\d.]+)', log)] + [dur]
keep, pos = [], 0.0
for a, b in zip(s, e):
    a, b = max(0, a) + pad, b - pad
    if b <= a: continue
    if a - pos > 0.05: keep.append((pos, a))
    pos = b
if dur - pos > 0.05: keep.append((pos, dur))
print('+'.join(f'between(t,{a:.3f},{b:.3f})' for a, b in keep) or '1')
PY
K=$(cat keep.txt)
ffmpeg -y -v error -i "$IN" -vf "select='$K',setpts=N/FRAME_RATE/TB" -af "aselect='$K',asetpts=N/SR/TB" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## size-comparison

---
name: size-comparison
description: "الكاميرا تبعد وتبعد وتكشف كل مرة حاجة أكبر بنفس المقياس. استخدمها عندما يطلب المستخدم مقارنة الأحجام أو Size Comparison."
---

# مقارنة الأحجام · Size Comparison

الكاميرا تبعد وتبعد وتكشف كل مرة حاجة أكبر بنفس المقياس.

## المدخلات
من 3 إلى 6 أشياء بأطوالها الحقيقية ومصدرها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
خط أرض واحد ومقياس واحد وأشكال بسيطة.

## خط الحركة
1. الأصغر الأول
2. الكاميرا تبعد عند كل عنصر
3. الاسم والطول يفضلوا مقروئين

## تجنّب
- عناصر بغير مقياسها
- أرقام من الذاكرة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 2.6`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#EAF4F4'); const z = 1 - .5 * mv(t, 1.5, .7) - .27 * mv(t, 3.2, .7); c.save(); c.translate(560, 290); c.scale(z, z); c.translate(-560, -300); line(c, [[-2600, 300], [700, 300]], '#2F3E46', 4 / z); const lab = (s, x, y) => { c.save(); c.translate(x, y); c.scale(1 / z, 1 / z); txt(c, s, 0, 0, 21, '#2F3E46', { w: 800 }); c.restore(); }; const p = (x, h, f) => { dot(c, x, 300 - h * .87, h * .13, f); box(c, x - h * .13, 300 - h * .72, h * .26, h * .4, h * .08, f); box(c, x - h * .11, 300 - h * .36, h * .09, h * .36, 2, f); box(c, x + h * .02, 300 - h * .36, h * .09, h * .36, 2, f); }; p(500, 170, '#E76F51'); lab('إنسان ١٫٧ م', 500, 300 + 30 / z); const gx = 230; c.fillStyle = '#E9A93A'; c.save(); c.translate(gx, 300); c.fillRect(-60, -200, 130, 70); [-54, -26, 36, 58].forEach(x => c.fillRect(x, -140, 12, 140)); poly(c, [[-60, -200], [-20, -200], [-52, -480], [-78, -480]], '#E9A93A'); box(c, -128, -505, 70, 34, 14, '#E9A93A'); for (let i = 0; i < 16; i++) dot(c, -46 + (i * 37) % 108, -192 + (i * 23) % 56, 8, '#A8631C'); c.restore(); lab('زرافة ٥٫٥ م', gx, 300 + (z < .4 ? 54 : 30) / z); const bx = -500; for (let i = 0; i < 6; i++) { box(c, bx - 170, 300 - (i + 1) * 178, 340, 172, 4, i % 2 ? '#52796F' : '#3F6259'); for (let j = 0; j < 4; j++) box(c, bx - 146 + j * 78, 300 - i * 178 - 130, 50, 76, 4, '#CAD2C5'); } lab('عمارة ١٢ م', bx, 300 + 30 / z); c.restore(); txt(c, 'مقارنة الأحجام', 616, 34, 27, '#2F3E46', { a: 'right', w: 900 });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## skill-creator

---
name: skill-creator
description: "مهارة جديدة من خطوات FOX: مقابلة عن الهدف، كتابة SKILL.md، حالات اختبار، مقارنة بمهارة ومن غيرها. كل مهارة جديدة باسم FOX وأسلوبه، وتتختبر وتتفحص بمهارة رقم واحد قبل ما تعتمد."
---

# صنع مهارات جديدة · Skill Creator

مهارة جديدة من خطوات FOX: مقابلة عن الهدف، كتابة SKILL.md، حالات اختبار، مقارنة بمهارة ومن غيرها. كل مهارة جديدة باسم FOX وأسلوبه، وتتختبر وتتفحص بمهارة رقم واحد قبل ما تعتمد.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## skillspector

---
name: skillspector
description: "قبل تثبيت أو استخدام أي مهارة: افحصها واكشف حقن الأوامر وتسريب البيانات والأنماط الخبيثة والسكربتات المشبوهة وطلبات الدفع أو الكريديت. ما تثبتش مهارة من مصدر مش موثوق، وأي مدفوع أو مشكوك يتشال."
---

# فحص المهارات قبل أي استخدام · SkillSpector

قبل تثبيت أو استخدام أي مهارة: افحصها واكشف حقن الأوامر وتسريب البيانات والأنماط الخبيثة والسكربتات المشبوهة وطلبات الدفع أو الكريديت. ما تثبتش مهارة من مصدر مش موثوق، وأي مدفوع أو مشكوك يتشال.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## smooth-timelapse

---
name: smooth-timelapse
description: "يسرّع لقطة طويلة ويدمج الإطارات فتبان الحركة ناعمة. استخدمها عندما يطلب المستخدم التايم لابس أو Smooth Timelapse."
---

# التايم لابس · Smooth Timelapse

يسرّع لقطة طويلة ويدمج الإطارات فتبان الحركة ناعمة.

## المدخلات
لقطة ثابتة طويلة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
حركة منسابة وذيل خفيف للأجسام.

## خطوات العمل
1. ثبّت اللقطة الأول
2. اختار سرعة 8 لـ30
3. اقطع قبل الملل

## تجنّب
- كاميرا مهزوزة
- سرعة تضيّع المعنى

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `timelapse.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### timelapse.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash timelapse.sh input.mp4 output.mp4 8   (X مرات التسريع، والدمج يعطي حركة ناعمة)
set -euo pipefail
IN=$1 OUT=$2 X=${3:-8}
B=$((X>10?10:X)); [ "$B" -lt 2 ] && B=2
ffmpeg -y -v error -i "$IN" -vf "tmix=frames=$B,setpts=PTS/$X,fps=30,eq=saturation=1.12:contrast=1.05" -an -c:v libx264 -crf 18 -pix_fmt yuv420p "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## speed-ramp

---
name: speed-ramp
description: "يسرّع اللقطة ويبطّئها عند اللحظة المهمة، والصوت متزامن. استخدمها عندما يطلب المستخدم تغيير السرعة أو Speed Ramp."
---

# تغيير السرعة · Speed Ramp

يسرّع اللقطة ويبطّئها عند اللحظة المهمة، والصوت متزامن.

## المدخلات
لقطة حركة، وبداية ونهاية اللحظة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
سريع قبل وبعد، وبطيء ناعم في النص.

## خطوات العمل
1. حدد اللحظة بالثانية
2. سرعة ×2 حواليها
3. نص السرعة فيها مع دمج إطارات

## تجنّب
- إبطاء لقطة كلام
- إبطاء أقل من ربع السرعة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `ramp.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### ramp.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash ramp.sh input.mp4 output.mp4 2.0 3.0   (بداية ونهاية الجزء البطيء)
set -euo pipefail
IN=$1 OUT=$2 A=$3 B=$4 FAST=${FAST:-2} SLOW=${SLOW:-0.5} FPS=${FPS:-30}
ffmpeg -y -v error -i "$IN" -filter_complex "
[0:v]trim=0:$A,setpts=(PTS-STARTPTS)/$FAST,fps=$FPS[v1];
[0:v]trim=$A:$B,setpts=(PTS-STARTPTS)/$SLOW,minterpolate=fps=$FPS:mi_mode=blend[v2];
[0:v]trim=$B,setpts=(PTS-STARTPTS)/$FAST,fps=$FPS[v3];
[0:a]atrim=0:$A,asetpts=PTS-STARTPTS,atempo=$FAST[a1];
[0:a]atrim=$A:$B,asetpts=PTS-STARTPTS,atempo=$SLOW[a2];
[0:a]atrim=$B,asetpts=PTS-STARTPTS,atempo=$FAST[a3];
[v1][a1][v2][a2][v3][a3]concat=n=3:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## spinning-paper

---
name: spinning-paper
description: "جريدة تلف وتقف، والعنوان يتظلل والخبر يتحوّط بقلم أحمر. استخدمها عندما يطلب المستخدم الجريدة الدوّارة أو Spinning Paper."
---

# الجريدة الدوّارة · Spinning Paper

جريدة تلف وتقف، والعنوان يتظلل والخبر يتحوّط بقلم أحمر.

## المدخلات
عنوان خيالي أو خبر بمصدره. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
ورق قديم وخط نسخ وصورة نقطية ولون أحمر واحد.

## خط الحركة
1. الجريدة تلف وتكبر في ثانية
2. الهايلايت يمشي على العنوان
3. دائرة حمراء
4. ختم

## تجنّب
- تقليد جريدة حقيقية
- أخبار مختلقة على أنها حقيقية

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4.4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const back = (t, s, d = .45) => { const x = clamp((t - s) / d), c = 1.7; return x <= 0 ? 0 : 1 + (c + 1) * (x - 1) ** 3 + c * (x - 1) ** 2; };
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const line = (c, p, s, lw = 2) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.strokeStyle = s; c.lineWidth = lw; c.stroke(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#C9B99A'); const k = mv(t, .1, 1), s = mix(.05, 1, k); c.save(); c.translate(320, 180); c.rotate((1 - k) * 9 - .04); c.scale(s, s); shadow(c, 'rgba(40,25,10,.5)', 26, 12, () => box(c, -230, -158, 460, 330, 2, '#F6F0E1')); const I = '#1f1b16'; txt(c, 'جريدة الصباح', 0, -126, 34, I, { f: 'Amiri' }); line(c, [[-210, -102], [210, -102]], I, 3); line(c, [[-210, -97], [210, -97]], I, 1); const h = at(t, 1.5, .4); c.fillStyle = '#FFE14A'; c.fillRect(206 - 412 * h, -84, 412 * h, 50); txt(c, 'اكتشاف يغيّر كل شيء', 0, -58, 41, I, { f: 'Amiri' }); box(c, -206, -20, 190, 118, 0, '#9f9788'); poly(c, [[-206, 98], [-150, 22], [-106, 66], [-66, 8], [-16, 98]], '#5f584c'); dot(c, -48, 4, 13, '#e9e2d0'); for (let y = -18; y < 98; y += 5) for (let x = -204; x < -18; x += 5) c.fillStyle = 'rgba(31,27,22,.16)', c.fillRect(x, y, 2, 2); for (let i = 0; i < 13; i++) { const w = i % 5 === 4 ? 120 : 200; box(c, 206 - w, -16 + i * 14, w, 4, 0, '#8d8574'); } for (let i = 0; i < 3; i++) box(c, -206, 110 + i * 14, 190, 4, 0, '#8d8574'); const r = at(t, 2.4, .7); c.beginPath(); c.ellipse(106, 40, 116, 36, -.03, -.4, -.4 + 2 * PI * 1.05 * r); c.strokeStyle = '#D0342C'; c.lineWidth = 5; if (r > 0) c.stroke(); c.restore(); pop(c, 520, 304, back(t, 3.4, .3), () => { c.strokeStyle = '#B3261E'; c.lineWidth = 5; c.strokeRect(-78, -28, 156, 56); txt(c, 'عاجل', 0, 1, 38, '#B3261E', { w: 900 }); }, -.16);
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## split-flap-board

---
name: split-flap-board
description: "حروف تقلب زي لوحات المطار القديمة وتستقر على الكلمات. استخدمها عندما يطلب المستخدم لوحة الإقلاع أو Split-Flap Board."
---

# لوحة الإقلاع · Split-Flap Board

حروف تقلب زي لوحات المطار القديمة وتستقر على الكلمات.

## المدخلات
من سطرين إلى أربعة، كلمة قصيرة ورقم. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
لوحة فحمية وحروف بيضاء وأرقام صفراء.

## خط الحركة
1. الخانات تقلب عشوائيًا
2. تستقر من اليمين للشمال
3. الرقم يظهر بعد الاسم

## تجنّب
- كلمات أطول من 5 حروف
- كلام لازم حروفه تتوصل

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 4`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#1B1C1E'); box(c, 40, 46, 560, 268, 18, '#2A2C30'); txt(c, 'المغادرون', 572, 80, 26, '#FFCB3D', { a: 'right', w: 800 }); const A = 'أبتجحدرزسشصطعفقكلمنهوي', R = [['مكة', '٠٧:٣٠'], ['دمشق', '٠٩:١٥'], ['فاس', '١١:٤٠']]; R.forEach(([n, h], r) => { const cells = [...n.padEnd(5, ' ')], y = 112 + r * 64; cells.forEach((ch, i) => { const st = .3 + r * .55 + i * .16, done = t > st + .7, roll = t > st, x = 562 - i * 54, s = done ? ch : roll ? A[Math.floor(t * 18 + i * 7) % A.length] : ' '; box(c, x - 24, y, 48, 54, 6, '#111214'); txt(c, s, x, y + 29, 32, '#fff', { w: 700 }); const f = roll && !done ? (t * 18) % 1 : 1; if (f < 1) { c.fillStyle = '#25272b'; c.fillRect(x - 24, y + 27 * f, 48, 27 * (1 - f)); } c.fillStyle = '#000'; c.fillRect(x - 24, y + 26, 48, 2); }); const st = 1.4 + r * .55; [...h].forEach((ch, i) => { const x = 74 + i * 42; box(c, x - 18, y, 36, 54, 6, '#111214'); txt(c, t > st + i * .1 ? ch : '–', x, y + 29, 28, '#FFCB3D', { d: 'ltr' }); c.fillStyle = '#000'; c.fillRect(x - 18, y + 26, 36, 2); }); });
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## split-screen

---
name: split-screen
description: "يعرض مقطعين أو أربعة جنب بعض بفواصل بيضاء وصوت المقطع الأول. استخدمها عندما يطلب المستخدم الشاشة المقسومة أو Split Screen."
---

# الشاشة المقسومة · Split Screen

يعرض مقطعين أو أربعة جنب بعض بفواصل بيضاء وصوت المقطع الأول.

## المدخلات
مقطعين أو أربعة بنفس المدة تقريبًا. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
مربعات متساوية وفاصل 8 بكسل.

## خطوات العمل
1. اختار 2 للمقارنة و4 للتجمع
2. الأهم على اليمين
3. صوت واحد بس

## تجنّب
- ثلاث أصوات فوق بعض
- وشوش مقصوصة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `splitscreen.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### splitscreen.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash splitscreen.sh output.mp4 a.mp4 b.mp4 [c.mp4 d.mp4]   (مقطعان أو أربعة، والصوت من الأول)
set -euo pipefail
OUT=$1; shift; N=$# G=8 IN=() F=""
[ "$N" = 2 ] && CH=1080 || CH=$(((1080-G)/2)); CW=$(((1920-G)/2))
[ "$N" = 2 ] || [ "$N" = 4 ] || { echo "مطلوب مقطعان أو أربعة" >&2; exit 1; }
i=0; for f in "$@"; do IN+=(-i "$f"); F+="[$i:v]fps=30,scale=$CW:$CH:force_original_aspect_ratio=increase,crop=$CW:$CH,setsar=1[c$i];"; i=$((i+1)); done
F+="color=white:s=1920x1080:r=30[z];[z][c0]overlay=W-w:0:shortest=1[y0];[y0][c1]overlay=0:0:shortest=1[y1]"
[ "$N" = 4 ] && F+=";[y1][c2]overlay=W-w:H-h:shortest=1[y2];[y2][c3]overlay=0:H-h:shortest=1[y3]"
ffmpeg -y -v error "${IN[@]}" -filter_complex "$F" -map "[y$((N-1))]" -map "0:a?" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -shortest "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## spreadsheet-presentation-skills

---
name: spreadsheet-presentation-skills
description: "إنشاء وتعديل جداول Excel بمعادلات مظبوطة وعروض PowerPoint منظمة، لحسابات القسايم التراكمية والتقارير."
---

# جداول وعروض Excel وPowerPoint · Spreadsheet & Presentation Skills

إنشاء وتعديل جداول Excel بمعادلات مظبوطة وعروض PowerPoint منظمة، لحسابات القسايم التراكمية والتقارير.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## stabilizer

---
name: stabilizer
description: "يهدّي اهتزاز الإيد في لقطات الموبايل على مرحلتين. استخدمها عندما يطلب المستخدم تثبيت الاهتزاز أو Stabilizer."
---

# تثبيت الاهتزاز · Stabilizer

يهدّي اهتزاز الإيد في لقطات الموبايل على مرحلتين.

## المدخلات
لقطة مهزوزة بدقة أعلى من المطلوب. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
حركة طبيعية هادية من غير ثبات صناعي.

## خطوات العمل
1. تحليل الحركة
2. تنعيم المسار
3. قص بسيط للحواف
4. حدّة خفيفة

## تجنّب
- لقطات ضبابية من الحركة
- تنعيم عالي يعمل تموّج

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `stabilize.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### stabilize.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash stabilize.sh input.mp4 output.mp4   (SMOOTH نعومة الحركة، الأعلى أهدأ)
set -euo pipefail
IN=$1 OUT=$2 S=${SMOOTH:-20}
if ffmpeg -hide_banner -filters 2>/dev/null | grep -q vidstabdetect; then
  ffmpeg -y -v error -i "$IN" -vf "vidstabdetect=shakiness=8:accuracy=15:result=shake.trf" -f null -
  F="vidstabtransform=input=shake.trf:smoothing=$S:optzoom=1:interpol=bicubic,unsharp=5:5:0.6"
else F="deshake=rx=48:ry=48:edge=mirror,scale=iw*1.08:-2,crop=iw/1.08:ih/1.08"; fi
ffmpeg -y -v error -i "$IN" -vf "$F" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## superpowers

---
name: superpowers
description: "منهجية تطوير كاملة: فهم، تخطيط، تنفيذ على مراحل، اختبار، ومراجعة قبل التسليم. افهم الهدف الحقيقي الأول وصنّف المشروع بنفسك."
---

# منهجية تطوير كاملة · Superpowers

منهجية تطوير كاملة: فهم، تخطيط، تنفيذ على مراحل، اختبار، ومراجعة قبل التسليم. افهم الهدف الحقيقي الأول وصنّف المشروع بنفسك.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## thumbnail-picker

---
name: thumbnail-picker
description: "يطلّع لوحة لقطات لكل الفيديو وأوضح 5 إطارات للغلاف. استخدمها عندما يطلب المستخدم اختيار الغلاف أو Thumbnail Picker."
---

# اختيار الغلاف · Thumbnail Picker

يطلّع لوحة لقطات لكل الفيديو وأوضح 5 إطارات للغلاف.

## المدخلات
الفيديو النهائي. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
لوحة 4 أعمدة وخمس صور بجودة عالية.

## خطوات العمل
1. ولّد اللوحة
2. راجع الوشوش والعيون
3. اختار إطار فيه مشاعر أو حركة

## تجنّب
- إطار مهزوز
- غلاف لا يمثّل الفيديو

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `sheet.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### sheet.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash sheet.sh input.mp4 out   (ينتج out-sheet.jpg لكل الفيديو وout-1..5.jpg أوضح إطارات للغلاف)
set -euo pipefail
IN=$1 O=$2 N=${N:-12}
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$IN")
ffmpeg -y -v error -i "$IN" -vf "fps=$N/$D,scale=480:-2,tile=4x$(((N+3)/4)):padding=8:margin=8:color=0x14161c" -frames:v 1 -update 1 "$O-sheet.jpg"
for i in 1 2 3 4 5; do S=$(python3 -c "print(round($D*($i-.5)/5*0.96,2))"); ffmpeg -y -v error -ss "$S" -i "$IN" -vf "thumbnail=20" -frames:v 1 -q:v 2 -update 1 "$O-$i.jpg"; done
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## tilt-shift-miniature

---
name: tilt-shift-miniature
description: "يخلّي لقطة من فوق تبان كأنها مجسم لعبة. استخدمها عندما يطلب المستخدم المدينة المصغّرة أو Tilt-Shift Miniature."
---

# المدينة المصغّرة · Tilt-Shift Miniature

يخلّي لقطة من فوق تبان كأنها مجسم لعبة.

## المدخلات
لقطة من ارتفاع لشارع أو مدينة. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
شريط واضح في النص وضباب فوق وتحت وألوان مشبعة.

## خطوات العمل
1. حدد المنطقة الواضحة
2. قلل الإطارات وسرّع
3. زوّد التشبع

## تجنّب
- لقطات قريبة لأشخاص
- ضباب يقطع مبنى في النص

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `miniature.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### miniature.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash miniature.sh input.mp4 output.mp4   (TOP وBOT حدود المنطقة الواضحة من 0 إلى 1)
set -euo pipefail
IN=$1 OUT=$2 T=${TOP:-0.38} B=${BOT:-0.72}
M="255*clip(max(($T-Y/H)/0.14,(Y/H-$B)/0.14),0,1)"
ffmpeg -y -v error -i "$IN" -filter_complex "[0:v]fps=15,setpts=PTS/1.5,eq=saturation=1.45:contrast=1.08,split=3[s][b][k];[b]gblur=sigma=14,format=yuva420p[bl];[k]trim=end_frame=1,format=gray,geq=lum='$M',loop=-1:1,setpts=N/15/TB[mask];[bl][mask]alphamerge[ba];[s][ba]overlay=shortest=1,fps=30[v]" -map "[v]" -an -c:v libx264 -crf 18 -pix_fmt yuv420p "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## transition-pack

---
name: transition-pack
description: "يربط مقاطعك بانتقالات انزلاق ودائرة وشرائح وغيرها، والصوت يذوب معاها. استخدمها عندما يطلب المستخدم الانتقالات أو Transition Pack."
---

# الانتقالات · Transition Pack

يربط مقاطعك بانتقالات انزلاق ودائرة وشرائح وغيرها، والصوت يذوب معاها.

## المدخلات
مقطعين أو أكثر فيهم صوت. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
انتقال نص ثانية له سبب في القصة.

## خطوات العمل
1. رتّب المقاطع
2. انزلاق للحركة ودائرة لمكان جديد وذوبان للوقت
3. راجع الصوت

## تجنّب
- انتقال مختلف كل مرة
- انتقال في نص جملة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `transitions.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### transitions.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash transitions.sh output.mp4 a.mp4 slideleft b.mp4 circleopen c.mp4   (D مدة الانتقال)
# من الأنواع: fade slideleft slideup circleopen hlslice wipeleft smoothleft pixelize radial zoomin
set -euo pipefail
OUT=$1; shift; D=${D:-0.5}
IN=(-i "$1") F="[0:v]fps=30,scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,settb=AVTB[p0];[0:a]aresample=48000[q0];"
L=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$1"); shift; i=1
while [ $# -ge 2 ]; do X=$1 C=$2; shift 2; IN+=(-i "$C")
  O=$(python3 -c "print(round($L-$D,3))")
  F+="[$i:v]fps=30,scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,settb=AVTB[n$i];[p$((i-1))][n$i]xfade=transition=$X:duration=$D:offset=$O[p$i];[$i:a]aresample=48000[m$i];[q$((i-1))][m$i]acrossfade=d=$D[q$i];"
  L=$(python3 -c "print($L-$D+$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$C"))"); i=$((i+1)); done
ffmpeg -y -v error "${IN[@]}" -filter_complex "${F%;}" -map "[p$((i-1))]" -map "[q$((i-1))]" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## ui-cursor-demo

---
name: ui-cursor-demo
description: "ماوس يتحرك داخل تطبيقك، والكاميرا تقرّب على الزرار لحظة الضغط. استخدمها عندما يطلب المستخدم ديمو الواجهة أو UI Cursor Demo."
---

# ديمو الواجهة · UI Cursor Demo

ماوس يتحرك داخل تطبيقك، والكاميرا تقرّب على الزرار لحظة الضغط.

## المدخلات
لقطات شاشة أو وصف الواجهة، والخطوة المطلوب شرحها. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
نافذة نظيفة على خلفية فاتحة، ولون واحد للفعل.

## خط الحركة
1. الماوس يمشي في قوس طبيعي
2. الكاميرا تقرّب قبل الضغطة بنص ثانية
3. الزرار ينضغط وتتغير النتيجة
4. الكاميرا ترجع

## تجنّب
- حركة ماوس في خط مستقيم
- أكثر من ضغطة في اللقطة

## طريقة العمل
1. احفظ الملفات الثلاثة التالية في مجلد واحد. المشهد دالة `scene(c, t)` ترسم الإطار عند الثانية `t` على مساحة 640×360 تتكبّر لأي دقة.
2. شغّل المشهد كما هو للتأكد من البيئة: `python3 render.py test.jpg --still 3`
3. غيّر النصوص والبيانات والألوان لمحتوى المستخدم. لفيديو أطول، اكتب دالة لكل مشهد واختر بينها حسب `t`.
4. لو فيه تعليق صوتي، خذ توقيت الكلمات من Whisper واجعل كل عنصر يبدأ مع كلمته.
5. اعرض صورة ثابتة من كل مشهد، وبعد الموافقة: `python3 render.py out.mp4 --sec 5 --size 1920x1080`
6. للفيديو الرأسي، أعد توزيع العناصر داخل `tall(c, لون, دالة)` بمساحة 360×640 إن كانت في kit.js، ولا تكتفِ بالقص.
7. أضف الصوت: `ffmpeg -i out.mp4 -i voice.wav -c:v copy -c:a aac -shortest final.mp4`

### kit.js
```js
const W = 640, H = 360, PI = Math.PI;
const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const out = x => 1 - (1 - x) ** 3;
const io = x => x < .5 ? 4 * x ** 3 : 1 - ((-2 * x + 2) ** 3) / 2;
const at = (t, s, d = .4) => out(clamp((t - s) / d));
const mv = (t, s, d = 1) => io(clamp((t - s) / d));
const mix = (a, b, k) => a + (b - a) * k;
const fill = (c, f) => { c.fillStyle = f; c.fillRect(-60, -60, W + 120, H + 120); };
const box = (c, x, y, w, h, r, f, s, lw = 2) => { c.beginPath(); c.roundRect(x, y, w, h, r); if (f) { c.fillStyle = f; c.fill(); } if (s) { c.strokeStyle = s; c.lineWidth = lw; c.stroke(); } };
const dot = (c, x, y, r, f) => { c.beginPath(); c.arc(x, y, Math.max(0, r), 0, 2 * PI); c.fillStyle = f; c.fill(); };
const poly = (c, p, f) => { c.beginPath(); p.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath(); c.fillStyle = f; c.fill(); };
const txt = (c, s, x, y, size, f, o = {}) => { c.font = `${o.w || 700} ${size}px ${o.f || 'Rubik'}, Tajawal, sans-serif`; c.textAlign = o.a || 'center'; c.textBaseline = 'middle'; c.direction = o.d || 'rtl'; c.fillStyle = f; c.fillText(s, x, y); };
const pop = (c, x, y, k, fn, r = 0) => { if (k <= 0) return; c.save(); c.translate(x, y); c.rotate(r); c.scale(k, k); fn(); c.restore(); };
const shadow = (c, col, b, y, fn) => { c.save(); c.shadowColor = col; c.shadowBlur = b; c.shadowOffsetY = y; fn(); c.restore(); };
const draw = (cv, fn, t) => { const c = cv.getContext('2d'), s = cv.width / W; c.setTransform(s, 0, 0, s, 0, 0); c.globalAlpha = 1; c.setLineDash([]); c.lineCap = 'butt'; c.lineJoin = 'miter'; c.clearRect(0, 0, W, H); c.save(); fn(c, t); c.restore(); };
```

### scene.js
```js
function scene(c, t) {
  fill(c, '#DDE7FF'); const z = 1 + .55 * mv(t, 1.7, .6) - .55 * mv(t, 4, .6); c.save(); c.translate(430, 236); c.scale(z, z); c.translate(-430, -236); shadow(c, 'rgba(30,50,120,.3)', 26, 14, () => box(c, 66, 38, 508, 290, 16, '#fff')); c.fillStyle = '#F2F5FF'; c.fillRect(66, 62, 508, 1); ['#FF6159', '#FFBD2E', '#28C941'].forEach((f, i) => dot(c, 84 + i * 15, 52, 4.5, f)); box(c, 456, 78, 104, 236, 10, '#F2F5FF'); for (let i = 0; i < 5; i++) box(c, 470, 94 + i * 34, 76 - i % 2 * 18, 12, 6, i ? '#C6D2F5' : '#3D5AFE');
  for (let i = 0; i < 3; i++) { box(c, 82 + i * 122, 78, 112, 72, 10, ['#FFE7D9', '#DFF7EC', '#E9E2FF'][i]); box(c, 94 + i * 122, 92, 50, 9, 4, '#9aa6cf'); txt(c, ['48', '12', '96'][i], 176 + i * 122, 126, 24, '#1c2557', { d: 'ltr', w: 900 }); } box(c, 82, 162, 356, 100, 10, '#F7F9FF'); for (let i = 0; i < 12; i++) { const h = 20 + 50 * Math.abs(Math.sin(i * 1.3)); box(c, 96 + i * 28, 252 - h, 16, h, 4, t > 2.5 ? '#3D5AFE' : '#C6D2F5'); }
  const cl = t > 2.3 && t < 2.5; pop(c, 376, 288, cl ? .92 : 1, () => { box(c, -62, -18, 124, 36, 10, t > 2.5 ? '#12B886' : '#3D5AFE'); txt(c, t > 2.5 ? 'تم' : 'حدّث البيانات', 0, 1, 16, '#fff'); }); const k = mv(t, .5, 1.6), x = mix(180, 392, k), y = mix(330, 296, k) - Math.sin(k * PI) * 60; if (t > 2.35 && t < 2.9) { const r = at(t, 2.35, .5); c.beginPath(); c.arc(x, y, 34 * r, 0, 2 * PI); c.strokeStyle = `rgba(61,90,254,${1 - r})`; c.lineWidth = 4; c.stroke(); } poly(c, [[x, y], [x, y + 25], [x + 6, y + 19], [x + 11, y + 29], [x + 16, y + 26], [x + 11, y + 17], [x + 19, y + 17]], '#111'); c.restore();
}
```

### render.py
```python
#!/usr/bin/env python3
"""python3 render.py out.mp4 [--sec 5] [--fps 30] [--size 1920x1080] [--still 2.5]
يحتاج: pip install playwright && playwright install chromium، وffmpeg. الملفات kit.js وscene.js بجانبه."""
import argparse, base64, pathlib, subprocess
from playwright.sync_api import sync_playwright
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--sec', type=float, default=5); a.add_argument('--fps', type=int, default=30); a.add_argument('--size', default='1920x1080'); a.add_argument('--still', type=float)
o = a.parse_args(); w, h = map(int, o.size.split('x')); here = pathlib.Path(__file__).parent
page_html = f'''<!-- خطوط محلية/نظامية فقط — من غير أي لينك خارجي --><canvas id="c" width="{w}" height="{h}"></canvas>
<p style="font:700 20px Rubik">أب</p><p style="font:700 20px Tajawal">أب</p><p style="font:700 20px Amiri">أب</p><script>{(here/'kit.js').read_text('utf-8')}</script><script>{(here/'scene.js').read_text('utf-8')}</script>'''
with sync_playwright() as p:
    b = p.chromium.launch(); g = b.new_page(); g.on('pageerror', lambda e: (_ for _ in ()).throw(SystemExit(f'خطأ في المشهد: {e}')))
    g.set_content(page_html, wait_until='load'); g.evaluate('document.fonts.ready.then(()=>1)')
    shot = lambda t: base64.b64decode(g.evaluate("t=>{draw(document.getElementById('c'),scene,t);return document.getElementById('c').toDataURL('image/jpeg',.95)}", t).split(',')[1])
    if o.still is not None: pathlib.Path(o.out).write_bytes(shot(o.still))
    else:
        f = subprocess.Popen(['ffmpeg', '-y', '-v', 'error', '-f', 'image2pipe', '-framerate', str(o.fps), '-i', '-', '-c:v', 'libx264', '-crf', '17', '-pix_fmt', 'yuv420p', o.out], stdin=subprocess.PIPE)
        for i in range(round(o.sec * o.fps)): f.stdin.write(shot(i / o.fps))
        f.stdin.close(); assert f.wait() == 0
    b.close()
```

## قبل التسليم
- النص يُقرأ بسهولة على الموبايل، ولا يلمس الحواف.
- الحروف العربية متصلة والاتجاه سليم والإملاء مراجَع.
- كل رقم له مصدر، والبيانات التجريبية مكتوب عليها أنها توضيحية.
- النهاية ثابتة ثانية على الأقل.


## ui-ux-pro-max

---
name: ui-ux-pro-max
description: "مرجع ألوان وخطوط وستايلات مع RTL والعربي، لاختيار هوية بصرية مناسبة قبل التنفيذ."
---

# ستايلات وألوان وخطوط وRTL · UI UX Pro Max

مرجع ألوان وخطوط وستايلات مع RTL والعربي، لاختيار هوية بصرية مناسبة قبل التنفيذ.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## unslop

---
name: unslop
description: "اكشف علامات الواجهة المصنوعة بسرعة واصلحها: تكرار، زحمة، نصوص عامة، وعناصر بلا وظيفة."
---

# إصلاح واجهة باين عليها AI · Unslop

اكشف علامات الواجهة المصنوعة بسرعة واصلحها: تكرار، زحمة، نصوص عامة، وعناصر بلا وظيفة.

## طريقة الاستخدام
1. افهم هدف FOX الحقيقي وحدد النتيجة المطلوبة قبل أي تنفيذ.
2. طبّق جوهر المهارة دي على الشغل الحالي بأبسط طريقة تحقق الجودة.
3. اختبر النتيجة فعليًا قبل إعلان النجاح، وقول بصراحة: تم التنفيذ / تم الاختبار بنجاح / يحتاج إلى اختبار / لم يتم التنفيذ / يحتاج إلى إعداد خارجي.

## قواعد FOX الثابتة
- كل التعامل مجاني فقط: أي حاجة مدفوعة أو بكريديت مدفوع ممنوعة، وأي مهارة فيها دفع أو شك تتشال.
- عامية مصرية 100%، والردود برسالة صوتية، والكتابة للروابط والملفات بس.
- مفيش حذف أو نشر أو صرف فلوس من غير موافقة FOX الصريحة.
- استخدم المهارة فعليًا واثبت ده بنتيجة، وما تدّعيش استخدام مهارة ما استخدمتهاش.


## vertical-reframe

---
name: vertical-reframe
description: "يحوّل الفيديو الأفقي لرأسي 9:16 بخلفية ضبابية أو قص ذكي. استخدمها عندما يطلب المستخدم تحويل لرأسي أو Vertical Reframe."
---

# تحويل لرأسي · Vertical Reframe

يحوّل الفيديو الأفقي لرأسي 9:16 بخلفية ضبابية أو قص ذكي.

## المدخلات
فيديو أفقي. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
المشهد كامل في النص وخلفيته منه نفسه.

## خطوات العمل
1. اختار ضبابي لو الشاشة كلها مهمة
2. اختار قص لو فيه شخص واحد
3. حدد مركز القص

## تجنّب
- قص نصوص على الأطراف
- مط الصورة

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `reframe.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### reframe.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash reframe.sh input.mp4 output.mp4   (MODE=blur خلفية ضبابية، MODE=crop قص، X=0.5 مركز القص)
set -euo pipefail
IN=$1 OUT=$2 MODE=${MODE:-blur} X=${X:-0.5}
if [ "$MODE" = crop ]; then F="scale=-2:1920,crop=1080:1920:(iw-1080)*$X:0,setsar=1[v]"
else F="split[a][b];[a]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,gblur=sigma=28,eq=brightness=-0.08[bg];[b]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,setsar=1[v]"; fi
ffmpeg -y -v error -i "$IN" -filter_complex "[0:v]$F" -map "[v]" -map "0:a?" -c:v libx264 -crf 19 -pix_fmt yuv420p -c:a copy "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.


## vintage-film

---
name: vintage-film
description: "شكل شريط قديم: 4:3 وحبيبات واهتزاز بسيط وألوان دافية وصوت ضيق. استخدمها عندما يطلب المستخدم الفيلم القديم أو Vintage Film."
---

# الفيلم القديم · Vintage Film

شكل شريط قديم: 4:3 وحبيبات واهتزاز بسيط وألوان دافية وصوت ضيق.

## المدخلات
لقطة ذكريات أو مشهد فلاش باك. لو ناقص شيء مهم، اسأل عنه مرة واحدة قبل البدء.

## شكل النتيجة
18 إطار وإطار 4:3 وحواف داكنة.

## خطوات العمل
1. تقليل الإطارات
2. ألوان بنية
3. حبيبات واهتزاز
4. صوت زي الراديو

## تجنّب
- استخدامه لإيهام الناس أن اللقطة تاريخية
- حبيبات تضيّع الوش

## التشغيل
يحتاج ffmpeg 6 أو أحدث، وPython 3. احفظ الكود باسم `vintage.sh`، واشتغل دائمًا على نسخة من ملف المستخدم.

### vintage.sh
```bash
#!/usr/bin/env bash
# الاستخدام: bash vintage.sh input.mp4 output.mp4   (GRAIN قوة الحبيبات من 0 إلى 40)
set -euo pipefail
IN=$1 OUT=$2 G=${GRAIN:-16}
ffmpeg -y -v error -i "$IN" -vf "fps=18,crop=ih*4/3:ih,gblur=sigma=0.8,colorchannelmixer=.55:.4:.1:0:.3:.55:.1:0:.2:.3:.35,curves=all='0/0.09 0.5/0.5 1/0.9',eq=gamma='1+0.05*sin(17*t)*sin(5*t)':eval=frame,crop=iw-8:ih-8:4+2*sin(n*2.3):4+3*sin(n*1.7),noise=alls=$G:allf=t+u,vignette=PI/3.6,scale=1440:1080,pad=1920:1080:(ow-iw)/2:0:black,setsar=1" -af "highpass=f=250,lowpass=f=4200,volume=0.9" -c:v libx264 -crf 19 -pix_fmt yuv420p -c:a aac "$OUT"
```

## قبل التسليم
- شاهد الناتج من أوله لآخره، أو استخرج منه 5 إطارات موزعة وافحصها.
- قارن مدة الصوت بمدة الصورة بـ ffprobe.
- راجع كل نص عربي ظاهر: الإملاء، واتصال الحروف، والاتجاه.
- قل للمستخدم ما الذي تغيّر، واترك ملفه الأصلي كما هو.

## fox-electronics-repair

# إلكترونيات وصيانة عملية

تشخيص أعطال موبايل وكمبيوتر وإلكترونيات خطوة خطوة: أعراض، قياس آمن، عزل العطل، قطع غيار، وإذن صاحب الجهاز قبل تغيير كلمات مرور أو فورمات. أمان كهربا أولًا، ومفيش تجاوز حدود جهاز أو أداة قياس.

## fox-arabic-writing

# ترجمة وتدقيق عربي ومصري

ترجمة للعربي بإعادة صياغة المعنى مش نقل حرفي، وتدقيق همزة وة/ه وى/ي واتفاق وأرقام وترقيم، مع الحفاظ على العامية المصرية لما FOX يطلبها. راجع النص قبل النشر واذكر التصحيحات المهمة.

## fox-telegram-publishing

# نشر قناة تيليجرام

تجهيز منشورات قناة FOX جاهزة للنشر بالعامية: هوك، متن قصير، روابط سليمة، ومراجعة قبل الإرسال. النشر الفعلي بموافقة FOX الصريحة بس، ومفيش توكنات أو أسرار في أي ملف عام.

## fox-budget-vouchers

# ميزانية وحسابات القسايم التراكمية

تتبع دخل ومصروف وقسايم تراكمية بجداول معادلاتها مظبوطة: تاريخ، نوع، قيمة، رصيد جارٍ، ومراجعة مجاميع قبل الاعتماد. أرقام FOX بس من مصدرها، ومفيش اختراع بيانات.

## fox-free-voice

# صوت وتعليق صوتي مجاني محلي

تعليق صوتي وقراءة نصوص بأدوات مجانية محلية فقط من غير كريديت أو API مدفوع، مع فحص ترخيص الصوت نفسه قبل أي استخدام تجاري. لو الصوت العربي ضعيف قول بصراحة وما تدّعيش جودة مش موجودة.

## fox-poster-design

# بوسترات وتصميم صور

بوسترات وصور نشر بهوية FOX من صوره الأصلية على موقعه، مش شخصية مخترعة: تكوين واضح، نص مقروء على الموبايل، تباين قوي، ومن غير شكل AI مكرر. راجع الصورة بعينك قبل التسليم.

## fox-store-selling

# بيع وتسويق المتجر

عرض منتجات وروابط متجر FOX: وصف صادق، سعر وحالة مجاني/جزئي/مدفوع بوضوح، ترتيب وأقسام مفهومة، ومن غير سلة تجمع كل حاجة وتبعتها بره. أي بيع أو دفع أو نشر بموافقة FOX الصريحة.
