# Timppavaksin koulu

Selainkauhupeli: piilota vihkosi, väistele vahtimestari Timppaa ja selviydy loppuun asti.

## Julkaisu GitHub Pagesiin
1. Luo uusi julkinen repo, esim. `timppavaksin-koulu`.
2. Lataa sinne `index.html`, `offline.js` ja kansio `musiikit`.
3. Settings > Pages > Deploy from a branch > main > / (root).

## Julkaisu itch.ioon
Pakkaa zipiksi `index.html`, `offline.js` ja `musiikit` niin, että `index.html` on zipin juuressa. Valitse projektin tyypiksi HTML.

## Palvelin
Peli käyttää aluksi Tiimilinnoituksen palvelinta (`areena.moninpeli.workers.dev`). Huoneiden nimiin lisätään etuliite `tk-`, joten ne eivät sekoitu Tiimilinnoituksen huoneisiin.

Oma palvelin:
1. `cd palvelin`
2. `npx wrangler deploy`
3. Vaihda komennon antama osoite `index.html`:n riville `const PROD_SERVER = "wss://..."`.

Jos muutat pelilogiikkaa, tee sama muutos tiedostoihin `offline.js` (yksinpeli) ja `palvelin/src/index.js` (verkkopeli).

## Kartan katselu
Lisää osoitteen loppuun `#kartta`. N = päivä/yö, L = lentotila.
