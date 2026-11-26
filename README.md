# Yurak xotiralari

Android uchun o‘rnatiladigan, telefonda ishlaydigan kichik xotiralar ilovasi.

## Bo‘limlar

- Suratlar va videolar: qurilmadan tanlanadi va brauzer xotirasida saqlanadi.
- Yozuvlar va esdalik xabarlari: ilovada yozilib, shu qurilmada saqlanadi.
- Offline ochilish: birinchi marta internet orqali ochilgach, asosiy sahifalar keshlanadi.

SMSlar telefondan avtomatik o‘qilmaydi va yuborilmaydi; kerakli xabarni ilovaga qo‘lda ko‘chirish mumkin.

## Androidga o‘rnatish

PWA o‘rnatilishi uchun sayt HTTPS orqali berilishi kerak. `index.html`, `manifest.webmanifest`, `sw.js` va `icon.svg` fayllarini HTTPS hostingga joylang. Android Chrome’da havolani ochib, menyudan **Add to Home screen / Bosh ekranga qo‘shish** ni tanlang.

`file://` orqali ochilgan HTML sahifada o‘rnatish va offline rejim ishlamaydi. Hozircha bu Android APK emas, brauzer orqali o‘rnatiladigan ilova.
