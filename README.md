# عمر خزشی Inconel 617 — پیشنهادهٔ رسالهٔ دکتری

سایت ارائهٔ پیشنهاده، تک‌صفحه‌ای و کاملاً ریسپانسیو؛ ساخته‌شده با HTML/CSS/JS خالص (بدون فریم‌ورک، بدون بیلد استپ در سمت هاست).

**[مشاهدهٔ آنلاین](https://inconel617.vercel.app)** · [نسخهٔ PDF](./Thesis-Presentation-Inconel617.pdf)

---

## محتوا

| بخش | توضیح |
|---|---|
| `index.html` | کل سایت (HTML + CSS + JS، با فونت‌ها و تصاویر خارجی برای بارگذاری سریع) |
| `assets/peyda2/` | فونت **Peyda** در ۵ وزن (400/500/600/700/800) — woff2 |
| `assets/fig/` | شکل‌های علمی + نشان دانشگاه (`iau_crest.png`) + آیکون‌ها و کاور OG |
| `assets/field/` | عکس‌های میدانی میکسینگ چمبر V94.2 |
| `Thesis-Presentation-Inconel617.pdf` | خروجی چاپی ۳۰ صفحه‌ای A4 از همان محتوا |
| `site.webmanifest` | مانیفست PWA (نصب روی موبایل، آیکون، رنگ تم) |
| `vercel.json` | کش طولانی‌مدت برای `assets/` + هدرهای امنیتی |

## استقرار

```bash
# GitHub Pages
git init && git add . && git commit -m "docs: Inconel 617 creep proposal microsite"
git branch -M main
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
# Settings → Pages → Branch: main / root
```

```bash
# Vercel
npx vercel            # پیش‌نمایش
npx vercel --prod     # انتشار نهایی
```

## بازسازی از منبع

این پوشه خروجی بیلد است. منبع اصلی در `../src/` (به‌همراه `../build.py`) نگه‌داری می‌شود:

```bash
python3 build.py            # خروجی تک‌فایل و آفلاین: index.html (۱.۷ MB)
python3 build.py --deploy   # خروجی وب: deploy/index.html + assets/
```

## دسترس‌پذیری و کیفیت

- RTL کامل، ناوبری با کیبورد، `aria-*` روی دیالوگ‌ها، احترام به `prefers-reduced-motion`
- تست‌شده در ۲۶ اندازهٔ نمایشگر از ۲۸۰×۶۵۳ تا ۳۴۴۰×۱۴۴۰ بدون سرریز افقی و بدون خطای کنسول
- تصاویر `loading="lazy"`، فونت `font-display:swap`، دو وزن اصلی فونت `preload` شده

## ارجاع

رضوانی کته شمشیر، الیاس. *تخمین عمر خزشی سوپرآلیاژ Inconel 617 با آزمون پانچ کوچک و بینایی ماشین.* پیشنهادهٔ رسالهٔ دکتری تخصصی، مهندسی مکانیک — طراحی کاربردی، دانشگاه آزاد اسلامی واحد تهران جنوب، ۱۴۰۵.
