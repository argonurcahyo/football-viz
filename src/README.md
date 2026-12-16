# Source Workspace Guide

## Struktur

- `notebooks/football-analysis/`
  - `soc/` — notebook analisis football (event/stat data)
  - `data-viz/` — notebook visualisasi (heatmap, rolling xG, xG-xGA, lollipop)
  - `statsbomb.ipynb` — eksplorasi StatsBomb API
- `notebooks/scraping/`
  - scraper data football: fotmob (xG, shots, stat), whoscored, transfermarkt, WC, fcpy

## Konvensi Path

Semua path di notebook relatif terhadap folder notebook:
- `notebooks/scraping/*.ipynb` → prefix `../../../`
- `notebooks/football-analysis/*.ipynb` → prefix `../../../`
- `notebooks/football-analysis/soc/*.ipynb` dan `data-viz/*.ipynb` → prefix `../../../../`

Contoh:
- style: `../../../../assets/stylesheets/soc_base.mplstyle`
- data: `../../../../data/football/soc/<file>.csv`
- figure: `../../../../figures/soc/<file>.png`

## Penempatan

- Notebook baru football → `football-analysis/` (analisis) atau `scraping/` (akuisisi).
- Materi non-football tidak ditambahkan ke sini; gunakan `_to-relocate/`.
