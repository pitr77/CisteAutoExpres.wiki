
---

# 3) Project Structure

```md
# Project Structure

## Dôležité súbory
- `index.html` – hlavná stránka
- `assets/css/cisteautoexpres.css` – hlavné custom štýly
- `assets/js/cisteautoexpres.js` – hlavná logika (form, FAQ, drobné UI)
- `assets/images/` – obrázky
- `vendor/` – knižnice (Bootstrap, pluginy)

## Pravidlo
Ak robíš zmenu v konkrétnej sekcii, snaž sa držať:
- HTML: iba tam kde treba
- CSS: scope cez `#idSekcie` alebo `.cae-*`
- JS: čo najviac izolované na konkrétne `id` / triedy
