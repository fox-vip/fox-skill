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
