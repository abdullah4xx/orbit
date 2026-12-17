[English](README.md) · **العربية**

<div dir="rtl">

# Orbit

متصفح واجهته كلها (التبويبات، شريط العنوان، القوائم، صفحة التبويب الجديد، الإعدادات) HTML/CSS عادي داخل مجلد `ui/`. الصفحات تُعرض بـ Chromium (Electron)، فالمواقع تتصرف كما في Chrome.

## بناء حزمة .deb (Ubuntu 22.04+)

```bash
./build.sh                                   # يحتاج إنترنت مرة واحدة لتنزيل Electron
sudo apt install ./dist/orbit-browser_*_amd64.deb
```

أو ارفع المجلد لـ GitHub: الـ workflow في `.github/workflows/build-deb.yml` يبني الـ .deb ويرفقه بالتشغيل.

للتشغيل بدون تثبيت: `npm install && npm start` (مع `ORBIT_DEBUG=1` لفتح أدوات المطور لواجهة المتصفح نفسها).

## مواقع تقول «Linux غير مدعوم»

بعض المواقع تفحص نظام التشغيل وترفض التشغيل على Linux. Orbit يعرّف نفسه افتراضياً كـ Chrome على Windows في ثلاثة أماكن: ترويسة `User-Agent`، وترويسات `Sec-CH-UA-*`، وقيم `navigator` في JavaScript. افتح **القائمة ← What do websites see?** (`orbit://identity`) لتشوف القيم، والإعدادات في **Settings → Identity**.

## التخصيص

- **الشكل:** ملف `~/.config/orbit-browser/custom.css` (أو Settings → Appearance).
- **الثيمات:** ضع ملف `.css` في `~/.config/orbit-browser/themes/`.
- **الإضافات:** مجلد في `~/.config/orbit-browser/extensions/` فيه `manifest.json` وسكربتات/أنماط.
- **المفضلة:** شريط ومجلدات ومدير (Ctrl+Shift+O) واستيراد/تصدير ملف HTML القياسي (Chrome وFirefox وEdge).

الاختصارات والتفاصيل في [README الإنجليزي](README.md).

</div>

## الترخيص

هذا المشروع تحت [رخصة MIT](LICENSE).
