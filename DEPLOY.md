# راهنمای انتشار سایت روی GitHub و Vercel

این راهنما گام‌به‌گام، از ساخت مخزن تا دامنهٔ اختصاصی، توضیح می‌دهد. دو مسیر مستقل دارید و **هر دو رایگان**‌اند:

| مسیر | چه‌وقت مناسب است | آدرس نهایی |
|---|---|---|
| **A. GitHub Pages** | فقط می‌خواهید سریع و بدون حساب اضافی آنلاین شود | `https://USER.github.io/REPO/` |
| **B. Vercel** | دامنهٔ تمیز، سرعت بالاتر (CDN جهانی)، پیش‌نمایش هر کامیت | `https://REPO.vercel.app` یا دامنهٔ خودتان |

پیشنهاد: مخزن را روی GitHub بگذارید و همان مخزن را به Vercel وصل کنید. این‌طور هم نسخه‌بندی گیت دارید، هم بهترین کیفیت سرو.

---

## ۰. آنچه باید آپلود شود

پوشهٔ آماده در `site/repo/` قرار دارد (خروجی بیلد + PDF). محتوای آن دقیقاً این است:

```
repo/
├── index.html                          ← کل سایت (۲۷۰ KB)
├── assets/
│   ├── peyda2/  Peyda-{Regular,Medium,SemiBold,Bold,ExtraBold}.woff2
│   ├── fig/     iau_crest.png  iau_crest_soft.png  iau_full.webp  og-cover.png
│   │            favicon.svg  icon-192.png  icon-512.png  apple-touch-icon.png
│   │            mdlf.webp  periodic.webp  micro1.webp  micro_twins.webp  …
│   └── field/   chamber_front.webp  chamber_check.webp  chambers_pair.webp  …
├── Thesis-Presentation-Inconel617.pdf   ← نسخهٔ چاپی ۳۰ صفحه‌ای
├── site.webmanifest                     ← آیکون/نصب روی موبایل
├── robots.txt
├── vercel.json                          ← کش ۱ساله روی assets + هدرهای امنیتی
├── README.md
├── .nojekyll                            ← لازم برای GitHub Pages (نباید حذف شود)
└── .gitignore
```

> **توجه:** فایل `index.html` در ریشه **باید** بماند. اگر آن را داخل پوشه‌ای مثل `dist/` بگذارید، باید در تنظیمات Pages آن پوشه را انتخاب کنید یا در Vercel مقدار *Root Directory* را عوض کنید.

---

## ۱. ساخت مخزن در GitHub (بدون خط فرمان — ساده‌ترین راه)

1. وارد <https://github.com> شوید → دکمهٔ **+** بالا-راست → **New repository**.
2. تنظیمات:
   - **Repository name**: `inconel617-creep-proposal` (هر نامی که خواستید، فقط انگلیسی و با خط تیره)
   - **Description**: `تخمین عمر خزشی Inconel 617 با SPT و بینایی ماشین — پیشنهادهٔ دکتری`
   - **Public** را انتخاب کنید (برای Pages رایگان الزامی است؛ با Private هم Vercel کار می‌کند)
   - گزینهٔ **Add a README file** را **تیک نزنید** (README خودمان را داریم)
3. **Create repository**.
4. در صفحهٔ بعد: **uploading an existing file** → همهٔ محتوای پوشهٔ `site/repo/` را با Drag & Drop بریزید.
   - نکته: پوشه‌های `assets/peyda2`، `assets/fig`، `assets/field` را کامل بکشید؛ گیت‌هاب ساختار پوشه را حفظ می‌کند.
   - فایل‌های نقطه‌دار (`.nojekyll`, `.gitignore`) در درگ‌اند‌دراپ گم می‌شوند. بعد از آپلود، در ریشهٔ مخزن **Add file → Create new file** بزنید، نام را `.nojekyll` بگذارید، محتوا را خالی رها کنید و **Commit** کنید. همین کار را برای `.gitignore` با این محتوا انجام دهید:

     ```
     .DS_Store
     Thumbs.db
     .vercel
     *.log
     ```
5. **Commit changes**.

---

## ۲. همان کار با خط فرمان (اگر Git نصب دارید)

```bash
cd path/to/site/repo

git init
git add .
git commit -m "docs: Inconel 617 creep-life proposal microsite"
git branch -M main
git remote add origin https://github.com/USERNAME/inconel617-creep-proposal.git
git push -u origin main
```

اگر قبلاً `origin` ست شده بود:

```bash
git remote set-url origin https://github.com/USERNAME/inconel617-creep-proposal.git
git push -u origin main
```

احراز هویت: گیت‌هاب رمز عبور را قبول نمی‌کند؛ به‌جای رمز از **Personal Access Token** استفاده کنید
(<https://github.com/settings/tokens> → *Generate new token (classic)* → دسترسی `repo`) یا GitHub Desktop / GitHub CLI (`gh auth login`).

---

## ۳. فعال‌سازی GitHub Pages

1. در مخزن: **Settings** → ستون چپ **Pages**.
2. **Source**: `Deploy from a branch`.
3. **Branch**: `main` و پوشه: `/ (root)` → **Save**.
4. ۱ تا ۳ دقیقه صبر کنید؛ آدرس در همان صفحه ظاهر می‌شود:

   ```
   https://USERNAME.github.io/inconel617-creep-proposal/
   ```

5. تست سریع: آدرس را باز کنید؛ باید هدر با نشان دانشگاه آزاد و پس‌زمینهٔ تیره بیاید. اگر ۴۰۴ دیدید، یک دقیقهٔ دیگر صبر کنید یا **Actions** را ببینید.

**نکات مخصوص Pages**

- همهٔ مسیرها **نسبی** هستند (`assets/…`)، پس سایت هم در ریشهٔ دامنه و هم در زیرمسیر `/REPO/` کار می‌کند — چیزی برای تغییر نیست.
- فایل `.nojekyll` را حذف نکنید؛ در غیر این صورت Jekyll فایل‌های شروع‌شده با `_` را نادیده می‌گیرد.
- Pages فشرده‌سازی Brotli ندارد؛ حجم کل سایت ≈ ۱.۱ MB است که هنوز سبک محسوب می‌شود.

---

## ۴. انتشار روی Vercel (روش پیشنهادی)

### ۴-۱. از طریق داشبورد (بدون نصب چیزی)

1. وارد <https://vercel.com/signup> شوید و **Continue with GitHub** را بزنید.
2. **Add New… → Project** → مخزن `inconel617-creep-proposal` را **Import** کنید.
3. در صفحهٔ تنظیمات، همه‌چیز را پیش‌فرض بگذارید:
   - **Framework Preset**: `Other`
   - **Root Directory**: `./` (خالی/پیش‌فرض)
   - **Build Command**: خالی
   - **Output Directory**: خالی
   - **Install Command**: خالی
4. **Deploy**. حدود ۱۰ ثانیه. آدرس نهایی:

   ```
   https://inconel617-creep-proposal.vercel.app
   ```

5. هر `git push` روی `main` به‌صورت خودکار Deploy می‌شود و هر Pull Request یک **Preview URL** جدا می‌گیرد.

### ۴-۲. از طریق خط فرمان

```bash
cd path/to/site/repo
npx vercel          # اولین اجرا: login + چند سؤال → پیش‌نمایش
npx vercel --prod   # انتشار روی دامنهٔ اصلی
```

پاسخ‌های پیشنهادی به سؤال‌ها:

| سؤال | پاسخ |
|---|---|
| Set up and deploy? | `Y` |
| Which scope? | حساب شخصی خودتان |
| Link to existing project? | `N` |
| Project name? | `inconel617-creep-proposal` |
| In which directory is your code located? | `./` |
| Want to modify these settings? | `N` |

---

## ۵. دامنهٔ اختصاصی

### روی Vercel (ساده‌تر)

1. **Project → Settings → Domains → Add**، مثلاً `creep.yourdomain.ir`.
2. Vercel رکورد DNS موردنیاز را نشان می‌دهد:
   - زیردامنه: رکورد `CNAME` با مقدار `cname.vercel-dns.com`
   - دامنهٔ اصلی: رکورد `A` با مقدار `76.76.21.21`
3. در پنل DNS دامنه رکورد را بسازید؛ معمولاً ۵–۳۰ دقیقه.
4. گواهی SSL خودکار صادر می‌شود (Let's Encrypt).

### روی GitHub Pages

1. **Settings → Pages → Custom domain** → دامنه را وارد و **Save** کنید.
2. در DNS: `CNAME` برای زیردامنه به `USERNAME.github.io` (یا چهار رکورد `A` به `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` برای دامنهٔ اصلی).
3. بعد از فعال‌شدن، گزینهٔ **Enforce HTTPS** را فعال کنید.

> پس از تعیین دامنهٔ نهایی، برای اینکه پیش‌نمایش شبکه‌های اجتماعی (تلگرام، واتساپ، لینکدین، X) تصویر و آدرس درست نشان دهد، یک بار بیلد را با آدرس مطلق اجرا کنید:
>
> ```bash
> python3 build.py --deploy --base https://your-domain.com
> ```
>
> این کار `<link rel="canonical">` و آدرس مطلق `og:image` را اضافه می‌کند.

---

## ۶. بازسازی سایت پس از هر ویرایش

منبع اصلی در پوشهٔ `site/src/` است، نه در `repo/`:

```bash
cd site

# ۱) نسخهٔ تک‌فایلِ آفلاین (برای ایمیل/فلش/پیوست)  → site/index.html
python3 build.py

# ۲) نسخهٔ وب (مستقیماً در پوشهٔ مخزن)        → site/repo/
python3 build.py --deploy --base https://your-domain.com

# ۳) بررسی سلامت جاوااسکریپت
node --check src/main.js
```

سپس در پوشهٔ `repo/`:

```bash
git add -A
git commit -m "content: update <section>"
git push
```

Vercel خودش Deploy می‌کند؛ برای Pages هم ۱–۲ دقیقه بعد به‌روز می‌شود.

---

## ۷. چک‌لیست پیش از انتشار

- [ ] `index.html` در ریشهٔ مخزن است و به `assets/…` اشاره می‌کند.
- [ ] `.nojekyll` در ریشه هست (برای Pages).
- [ ] پوشهٔ `assets/peyda2` همهٔ ۵ وزن را دارد؛ فونت روی موبایل هم Peyda دیده می‌شود.
- [ ] نشان دانشگاه در هدر بدون کادر و با درخشش دیده می‌شود (هم در دسکتاپ، هم ۳۹۰px).
- [ ] صفحه در ۳۲۰px اسکرول افقی ندارد.
- [ ] نسخهٔ PDF از لینک README باز می‌شود.
- [ ] آیکون تب مرورگر (favicon) نشان دانشگاه است.
- [ ] بعد از Deploy، آدرس را در حالت **ناشناس/Incognito** باز کنید تا کش قدیمی دخالت نکند.

---

## ۸. عیب‌یابی سریع

| نشانه | علت رایج | راه‌حل |
|---|---|---|
| صفحهٔ ۴۰۴ در Pages | شاخه/پوشهٔ اشتباه یا `index.html` در زیرپوشه | Settings → Pages → Branch `main`, folder `/ (root)` |
| سایت بدون استایل/فونت | آپلود نشدن `assets/` | ساختار پوشه را در گیت‌هاب چک کنید (باید `assets/fig/...` باشد) |
| فونت پیش‌فرض سیستم دیده می‌شود | مسیر فونت با حرف بزرگ/کوچک اشتباه | نام فایل‌ها دقیقاً `Peyda-Regular.woff2` با P بزرگ است |
| تصویری لود نمی‌شود | فایل `.webp` آپلود نشده | همهٔ فایل‌های `assets/` را دوباره آپلود کنید |
| Vercel «No Output Directory» | Root Directory اشتباه | Root Directory = `./` و Output Directory خالی |
| Vercel پس از push به‌روز نمی‌شود | Production Branch روی شاخهٔ دیگر است | Settings → Git → Production Branch = `main` |
| پیش‌نمایش لینک در شبکه‌های اجتماعی خالی است | آدرس مطلق `og:image` لازم است | `python3 build.py --deploy --base https://your-domain.com` |

---

## ۹. حجم و سرعت

| مورد | مقدار |
|---|---|
| `index.html` | ≈ ۲۷۰ KB (بدون فونت و عکس) |
| فونت‌ها (۵ وزن woff2) | ≈ ۱۹۰ KB — دو وزن اصلی `preload` شده |
| تصاویر (شکل‌های علمی + میدانی) | ≈ ۹۰۰ KB — همه `loading="lazy"` |
| **جمع در بدترین حالت** | ≈ ۱٫۳ MB — یک‌بار دانلود، بعد کش ۱ساله روی `assets/` |
| خروجی چاپی PDF | ۳۰ صفحه A4، ۷ MB |
| کتابخانهٔ خارجی | **صفر** (بدون React، بدون Tailwind، بدون CDN) |
