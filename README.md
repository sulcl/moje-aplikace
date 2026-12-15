# Moje aplikace — centrální seznam a rozcestník

Jeden seznam všech Luděkových aplikací, ze kterého čtou všechny aplikace
i stránka-rozcestník. Přidání nové aplikace = jeden záznam v `apps.json`,
ostatní aplikace ji ukážou samy, bez vlastní aktualizace.

- **Rozcestník:** https://sulcl.github.io/moje-aplikace/
- **Registr:** https://sulcl.github.io/moje-aplikace/apps.json

## Jak to funguje

- `apps.json` — centrální seznam (`verze`, `aktualizovano`, `aplikace[]`
  s poli `id`, `nazev`, `popis`, `url`, `emoji`, `barva`, `pozadi`).
- `index.html` — rozcestník; čte `apps.json`, má vestavěnou zálohu.
- `apps-snippet.js` — sdílený snippet vložený do každé aplikace
  (stejný vzor jako snippet v `~/workspace/kup-mi-kafe/`).

Každá aplikace si při spuštění seznam stáhne, vynechá sama sebe a vykreslí
ostatní pod „Kup mi kafe“ (Poslední kazeta a Čti a obleč uvnitř kávového
panelu). **Offline:** vestavěná kopie seznamu z doby vydání + poslední
stažená verze v `localStorage` (klíč `moje-aplikace-seznam-v1`); bez sítě
se zobrazí poslední známá, jinak vestavěná. Ikonky jsou jen emoji a barvy,
žádné externí obrázky. Nová aplikace se uživateli objeví při prvním
spuštění online — aktualizovat žádnou aplikaci nemusí.

## Přidání nové aplikace

1. Přidej záznam do `apps.json` a zvyš `verze`.
2. Publikuj toto repo (GitHub Pages).
3. Do nové aplikace vlož `apps-snippet.js` a zavolej
   `MojeAplikace.render(kontejner, {self:'id-nove-aplikace', theme:'light'|'dark'})`
   pod „Kup mi kafe“. Vestavěnou zálohu ve snippetu přitom aktualizuj,
   ať nová aplikace offline zná i ostatní.
4. Ostatní aplikace se o novince dozvědí samy při dalším spuštění online.

## Stav

Připraveno a ověřeno lokálně 2026-12-15, integrováno do všech šesti
aplikací (repo-upload balíčky). Publikování čeká na založení repa
`sulcl/moje-aplikace` a zapnutí GitHub Pages.
