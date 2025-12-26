# Styling Rules

Cieľ: úpravy jednej sekcie nesmú rozbiť ostatné sekcie – hlavne keď pracujú 2+ ľudia paralelne.

---

## 1) Scope pravidlo
Preferované:
- `#contact .cae-* { ... }`
- `#gallery .cae-* { ... }`

Vyhýbame sa:
- `.row .col-lg-6:last-child { ... }` (bez kontextu)
- prepisovanie Bootstrap tried globálne (napr. `.btn { ... }`)

---

## 2) Naming konvencia
Custom veci prefixujeme:
- `.cae-...`

Príklady:
- `.cae-contact-right`
- `.cae-form-success`
- `.cae-map-card`

---

## 3) Keď treba niečo zmazať
Každá zmena CSS/JS má mať informáciu:
- “pridaj X”
- “zmaž Y” (ak to už nie je potrebné)

Nechceme:
- duplicitné definície rovnakých class v rôznych častiach súboru
- mŕtvy kód (nepoužitý, ale ostal tam)

---

## 4) Quick sanity check pred PR
- desktop (≥ 1200px)
- mobil (~375px)
- či sa anchor menu skroluje správne
- či sa nič “nerozpadlo” v iných sekciách
