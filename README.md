# Jinoyat

JK 15-moddasi bo‘yicha jinoyatlar tasnifi: testlar, umumiy test, ro‘yxat, Top 5 xato. Offline ishlaydi (PWA).

## GitHub Pages’ga joylash
1. GitHub’da yangi repo oching (masalan, `jinoyat`).
2. Shu papkadagi **hamma fayl va `icons` papkasini** repo ildiziga yuklang (Add file → Upload files).
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `(root)` → Save.
4. 1–2 daqiqadan so‘ng ilova `https://<username>.github.io/<repo>/` manzilida ochiladi.

## Telefonga o‘rnatish
- **Android (Chrome):** ilovani oching → ⋮ menyu → «Ilovani o‘rnatish» / «Bosh ekranga qo‘shish».
- **iPhone (Safari):** Ulashish tugmasi → «Bosh ekranga qo‘shish».

Bir marta internet bilan ochilgach, ilova internetsiz ishlaydi.

## Fayllar
- `index.html` — ilovaning o‘zi (barcha ma’lumot ichida)
- `sw.js` — offline uchun service worker
- `manifest.json` — ilova nomi va ikonkalari
- `icons/` — ikonkalar (oq fon, qora «A+»)
- `.nojekyll` — GitHub Pages uchun
