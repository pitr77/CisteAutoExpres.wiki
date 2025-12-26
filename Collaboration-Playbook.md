# Collaboration Playbook (2+ ľudí paralelne)

Táto stránka popisuje dohodnutý spôsob práce, aby sme sa navzájom neblokovali a nezavadzali si zmenami.

---

## 1) Najprv návrh, potom kód
Pred tým, než sa začne písať kód:
- pošli screenshot + (ideálne) selektor / miesto z DevTools
- dohodneme sa na prístupe (A/B/C), aby sme nerobili pokus-omyl
- až potom sa robí implementácia

Cieľ: menej rollbackov, menej konfliktov v CSS.

---

## 2) Čo posielať na aktualizáciu “stavu kódu”
Aby sme nemuseli stále posielať všetko:

**Najlepšie:**
- commit hash / PR link (a čo sa menilo)

**Bežný sync (vizuál, HTML/CSS/JS):**
- `index.html`
- `assets/css/cisteautoexpres.css`
- `assets/js/cisteautoexpres.js`

**ZIP posielame iba keď:**
- mení sa veľa súborov naraz, alebo
- potrebujeme kompletný reset stavu

---

## 3) Čo musí byť vždy v odpovedi (dohoda)
Pri každej úprave:
- napísať, či máme niečo **zmazať** (aby tam neostával nefunkčný/mŕtvy kód)
- dodržať, že zásahy musia byť **scopované** a nesmú rozbiť kolegove časti
- keď ide o väčšiu zmenu: pripraviť texty pre commit/PR popis

---

## 4) Handoff pre kolegove ChatGPT (povinné pri väčších zmenách)
Po dokončení väčšieho bloku (napr. Kontakt):
- stručne popíš “čo sa zmenilo” + “kde (súbory/selektory)” + “na čo si dať pozor”
- cieľ: kolega vie pokračovať bez hľadania v kóde

---

## 5) Mural (spoločná tabuľa)
Používame Mural na zadania, poznámky a rozhodnutia:

```txt
https://app.mural.co/t/websolution8446/m/websolution8446/1766672875493/0bf6126e5437b368e6095fc0fc475dc04d832e55
