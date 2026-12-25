# A-Z Autó Pécs

Az [azautopecs.hu](https://azautopecs.hu/) gumiszervizt, autókozmetikát és
klímaszervizt bemutató weboldal. Az oldal elérhetőségeket, árlapokat,
fényképeket és térképet is tartalmaz.

Ez a külön mappában készülő, statikus Vercel-változat. HTML- és CSS-fájlokból
áll; PHP, adatbázis, buildelés és csomagkezelő nem szükséges. Az eredeti,
PHP-s változat az `uj-oldal` mappában változatlanul megmarad.

## Fájlok

- `index.html`: kezdőoldal, elérhetőségek és térkép.
- `gumi.html`, `kozmetika.html`, `klima.html`: szolgáltatások és árlapok.
- `galery.html`: fényképgaléria.
- `Assets/`: képek és a `pages/info.html` adatkezelési tájékoztató.
- `site.css`: a weboldal megjelenése.

Az oldal nem tölt be Google Tag Managert, mérési vagy marketingcímkéket, és nem
használ saját mérési célú sütiket. A beágyazott Google Térkép kapcsolatot létesít
a Google szolgáltatásával; részletek az
[`Assets/pages/info.html`](Assets/pages/info.html) tájékoztatóban találhatók.
Az árak a szolgáltatási HTML-oldalakon vannak, módosítás után Gitbe kell tenni
őket, hogy Vercel újratelepítse az oldalt. A mobilnavigáció JavaScript nélkül
működik.

## Helyi megtekintés

Futtasd a projekt mappájában:

```powershell
py -m http.server 8000
```

Ezután nyisd meg a `http://localhost:8000/` címet.

## Közzététel GitHubra és Vercelre

1. Importáld a GitHub-tárolót a Vercelbe.
2. Válaszd a statikus projektet. Build parancs és output könyvtár nem
   szükséges; a `index.html` a projekt gyökerében van.
3. A Vercel automatikusan újratelepíti az oldalt, amikor frissítés kerül a GitHubra.

Ellenőrizd az oldalakat és képeket mobilon és asztali nézetben. A Google
Térkép külső szolgáltatásként továbbra is betöltődik. A címek,
elérhetőségek, tájékoztató és árak érvényességét közzététel előtt ellenőrizd.

## Licenc

A projekt forráskódjának licencét a szülőmappában lévő `LICENSE` tartalmazza.

## Előzmények

A vállalkozás oldalának korábbi változatai: `HungaryBikers` (2022) és `AZMenu` (2022–2023).
