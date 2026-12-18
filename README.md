# Hry

Sbírka webových her. Hlavní stránka (`index.html`) je menu, ze kterého se vybírá, co hrát.

| # | Hra | Složka |
|---|-----|--------|
| 1 | OSYC IFO NIGHT – kvízový turnaj | [`1-ifo/`](1-ifo/) |
| 2 | Vánoční nadílka – jízda se Santovými saněmi | [`2-vanocni-nadilka/`](2-vanocni-nadilka/) |

## Přidání nové hry

1. Vytvoř složku s dalším číslem, např. `3-nazev-hry/`, a dej do ní `index.html` hry.
2. Do hry přidej odkaz zpět do menu: `<a href="../">← Zpět do menu</a>`.
3. V `index.html` (menu) přidej další kartu `<a class="game" href="3-nazev-hry/">` s `<div class="num">3</div>`.
4. Doplň řádek do tabulky výše.
