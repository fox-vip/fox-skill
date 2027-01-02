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
