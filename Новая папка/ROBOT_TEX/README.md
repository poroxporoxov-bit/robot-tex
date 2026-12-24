# ROBOT TEX — ommaviy veb-sayt prototipi

Bu mustaqil ROBOT TEX loyihasi. TexnoRoboCAD loyihasiga bog‘liq emas.

## Tuzilishi
- `index.html` — ommaviy saytning bosh sahifasi.
- `electronics-lab.html` — 3D Electronics Lab prototipi (Three.js CDN orqali yuklanadi).

**3D CAD Studio bo‘limi kiritilmagan.** Saytning bosh sahifasida faqat Electronics Lab va AI Design yo‘nalishlari mavjud.

## Lokal ishga tushirish
Internetga ulangan holda `index.html` faylini brauzerda oching. 3D laboratoriyani `electronics-lab.html` orqali oching. Barqaror ishlashi uchun papkani VS Code Live Server orqali ishga tushirish tavsiya etiladi.

## Internetga ommaga chiqarish
Bu statik sayt. Uni Render Static Site, Netlify yoki Vercel kabi statik hostingga joylashtirish mumkin.

Render uchun:
1. GitHub’da `robot-tex` nomli yangi, **Public** repository yarating.
2. Ushbu ZIP ichidagi `index.html`, `electronics-lab.html` va `README.md` fayllarini repository ildiziga yuklang.
3. Render’da **New → Static Site** ni tanlab, shu repository’ni ulang.
4. Build command bo‘sh qoldiriladi (yoki `echo "Static site"`), Publish Directory: `.`.
5. Deploy tugagach, Render bergan `onrender.com` manzilini hammaga ulashishingiz mumkin.

## Hozirgi funksional holat
3D laboratoriyada komponentlarni joylashtirish, tanlash, o‘chirish, ko‘rinishni aylantirish/yaqinlashtirish va loyiha ma’lumotlarini JSON sifatida saqlash mavjud. Simulyatsiya tugmasi hozircha demo xabarini ko‘rsatadi. Haqiqiy sxema hisoblash, Arduino/ESP32 kod ijrosi, USB hardware ulanishi, server/database va AI 3D generatsiya hali ulanmagan.
