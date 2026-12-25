# بستهٔ اندروید Darkroom Pro

این پوشه شامل نسخهٔ اصلاح‌شدهٔ **Darkroom Pro** به همراه تنظیمات آماده برای **دو روش نصب روی اندروید** است:

## روش ۱: ساخت خودکار فایل APK (بدون نیاز به نصب Android Studio)
1. یک مخزن (Repository) جدید در **GitHub** بسازید.
2. تمام فایل‌ها و پوشه‌های داخل `Darkroom-Pro-Android` (شامل پوشهٔ مخفی `.github`) را در آن آپلود کنید.
3. وارد تب **Actions** در مخزن خود شوید.
4. ورک‌فلوی **Build Android APK** به‌صورت خودکار اجرا می‌شود (یا می‌توانید روی **Run workflow** بزنید).
5. بعد از پایان ساخت، از بخش **Artifacts** فایل **`Darkroom-Pro-APK`** (شامل `app-debug.apk`) را دانلود و روی گوشی نصب کنید.

> در تنظیمات برنامه، `androidScheme: "https"` فعال شده و مجوزهای دوربین، میکروفون و فلش به `AndroidManifest.xml` اضافه می‌شوند.

## روش ۲: نصب سریع به صورت PWA (از طریق کروم)
1. فقط محتویات پوشهٔ `www/` (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) را روی یک هاست HTTPS مثل **GitHub Pages**، **Netlify** یا **Cloudflare Pages** قرار دهید.
2. لینک را در کروم اندروید باز کنید.
3. از منوی کروم گزینهٔ **Add to Home screen / Install app** را بزنید تا اپ با آیکون و صفحهٔ تمام‌صفحه نصب شود.

## ساخت محلی با Android Studio (اختیاری)
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
سپس داخل Android Studio مجوزهای دوربین و میکروفون را در `AndroidManifest.xml` اضافه کرده و خروجی APK بگیرید.
