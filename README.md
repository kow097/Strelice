# CubeAway 3D

Igra-slagalica: izvuci sve strelice s kocke. PWA, radi offline, bez ovisnosti.

**Igraj:** https://kow097.github.io/Strelice/

## Pokretanje lokalno
    python3 -m http.server 8000
Otvori http://localhost:8000

## GitHub Pages
Settings → Pages → Deploy from branch → `main` / root.
Igra je zatim dostupna na `https://<korisnik>.github.io/<repo>/`, a u pregledniku na mobitelu odaberi "Dodaj na početni zaslon".

## Nova verzija
Promijeni `CACHE` u `sw.js` (npr. `cubeaway-v2`) pri svakoj izmjeni da se korisnicima osvježi cache.
