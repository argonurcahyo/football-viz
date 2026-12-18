# Source Workspace Guide

`src/` mengikuti tahap pipeline (lihat `../PIPELINE.md`):

- `1-acquisition/` — scraper & API football (fotmob, whoscored, transfermarkt, fcpy, statsbomb). Output ke `data/1-raw/` (dan sebagian `data/2-processed/`).
  - `fotmob_xg_scraper.ipynb` — config-driven (`config/leagues.json`), cell **Parameters**: `LEAGUES`, `SEASONS`, `OVERWRITE`, `DELAY`.
- `2-processing/<slug>/` — notebook pengolahan data → satu jenis viz. `<slug>` sama dengan folder di `figures/<slug>/`:
  - `shot-maps/`, `heatmaps/`, `rolling-xg/`, `xg-comparison/`, `tables/`, `shot-timeline/`, `pass-solar/`, `world-cup/`.
  - `rolling-xg/xg_rolling.ipynb` — 1 liga × 1 season; cell **Parameters**: `LEAGUE`, `SEASON`, `WINDOW`, `NCOLS`, `AS_OF`, `ONGOING`, `OUTPUT_SUFFIX`, `THEME_OVERRIDE`. Tema brand dibaca dari `config/themes.json` (`epl` → `pl-light`; `THEME_OVERRIDE=pl-dark` + `OUTPUT_SUFFIX=_dark` untuk versi gelap).
  - `rolling-xg/xg_rolling_multiseason.ipynb` — gabungan multi-season (default EPL 2020/21–2026/27, 30 klub, gap promosi/degradasi, output IG story/post); cell **Parameters**: `LEAGUE`, `SEASONS`, `WINDOW`, `FORMATS`, `NCOLS`, `NROWS`, `AS_OF`, `THEME_OVERRIDE`, `OUTPUT_SUFFIX`. Memakai token tema yang sama (`pl-light` / `pl-dark`).
  - `rolling-xg/legacy/` berisi 2 notebook lama (arsip, path tidak diperbaiki).

## Konvensi Path

Semua path di notebook relatif terhadap folder notebook:
- `src/1-acquisition/*.ipynb` → prefix `../../`
- `src/2-processing/<slug>/*.ipynb` → prefix `../../../`

Contoh dari `src/2-processing/shot-maps/`:
- style: `../../../assets/stylesheets/soc_base.mplstyle`
- data: `../../../data/1-raw/shots/serie-a_shots_2021_2022.csv`
- figure: `../../../figures/shot-maps/<file>.png`

Contoh dari `src/2-processing/rolling-xg/`:
- data: `../../../data/1-raw/match-xg/epl_2025_2026.csv`
- output: `../../../figures/rolling-xg/pl-light/per-season/epl_2025_2026.png`
- output dark: `../../../figures/rolling-xg/pl-dark/per-season/epl_2025_2026.png`
- multiseason: `../../../figures/rolling-xg/pl-light/multiseason/`

## Penempatan

- Notebook akuisisi baru → `1-acquisition/`.
- Notebook viz baru → buat `2-processing/<slug>/` dan `figures/<slug>/` dengan nama sama, lalu tambahkan barisnya di `PIPELINE.md`.
- Notebook dengan parameter yang bisa diubah dari CLI memakai cell bertag `parameters` (kompatibel papermill).
- Materi non-football tidak ditambahkan ke sini; gunakan `_to-relocate/`.
