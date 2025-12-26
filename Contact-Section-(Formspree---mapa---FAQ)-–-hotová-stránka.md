# Contact Section

Sekcia Kontakt obsahuje:
- kontaktné karty + formulár
- mapu (Google Maps embed)
- FAQ (Bootstrap accordion)

---

## Adresa + mapa
Aktuálna adresa:
- Kežmarská cesta 63, 054 01 Levoča

Mapa:
- je vložená cez Google Maps embed `<iframe ...>` v sekcii Kontakt.
- pri zmene adresy sa vymení `iframe src`.

---

## Formulár – odosielanie cez Formspree
Používame Formspree endpoint:
- https://formspree.io/f/mlgedloy

Správanie:
- po submit: validácia, odoslanie cez fetch, success hláška, reset formulára
- error: zobrazí sa error hláška

Poznámka (Gmail):
- prvé maily môžu spadnúť do SPAMu → označiť “Not spam” + vytvoriť filter “Never send to spam”.

---

## FAQ – stabilita
Požiadavka:
- nesmie existovať stav “všetko zatvorené”, lebo potom sa hýbe layout.

Riešenie:
- JS blokuje zatvorenie poslednej otvorenej otázky (accordion ostane stabilný).
