# Hry

Sbírka webových her. Hlavní stránka (`index.html`) je menu, ze kterého se vybírá, co hrát.

| # | Hra | Složka |
|---|-----|--------|
| 1 | OSYC IFO NIGHT – kvízový turnaj | [`1-ifo/`](1-ifo/) |
| 2 | Vánoční nadílka – jízda se Santovými saněmi | [`2-vanocni-nadilka/`](2-vanocni-nadilka/) |
| 3 | Santa Fight – stínová bojovka | [`3-santa-fight/`](3-santa-fight/) |

## Přidání nové hry

1. Vytvoř složku s dalším číslem, např. `4-nazev-hry/`, a dej do ní `index.html` hry.
2. Do hry přidej odkaz zpět do menu: `<a href="../index.html">← Zpět do menu</a>`.
3. V `index.html` (menu) přidej další kartu `<a class="game" href="4-nazev-hry/index.html">` s `<div class="num">4</div>`.
4. Doplň řádek do tabulky výše.
