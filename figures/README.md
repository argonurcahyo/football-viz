# Figures Directory Guide

Output visualisasi (tahap 3), satu folder per jenis viz — namanya sama dengan `src/2-processing/<slug>/`:

- `shot-maps/` — 5 figure (hexbin shot map per pemain, shot locations)
- `rolling-xg/` — output rolling xG, disusun per **tema** lalu jenis output (lihat `rolling-xg/README.md`):
  - `pl-light/` — tema Premier League light (`config/themes.json` → `pl-light`, font Premier Sans, kartu putih rounded, canvas `#FAF9FA`)
    - `per-season/epl_<season>.png` — 2020/21–2026/27 dari `xg_rolling.ipynb` (season `2026_2027` ongoing: pill `Ongoing season`, tanggal data, kalender progres, Y seragam 0–4, tick `GW`, `partial avg`, kartu `How to read` + sumber data)
    - `multiseason/epl_multiseason_2020_2027_{story,post}_{1,2}.png` — 4 gambar IG (1080×1920 story / 1080×1350 post) dari `xg_rolling_multiseason.ipynb`
  - `pl-dark/` — struktur & nama file sama persis dengan `pl-light/`, tema PL dark (`pl-dark`: canvas `#1E0021`, kartu `#28002B`, panel grafik `#37003C`, data pink `#FF2882` vs lilac `#B388FF`, logo/crest di chip putih)
  - `laliga-light/` — tema LaLiga light hasil adopsi token resmi laliga.com (`laliga-light`: canvas `#FAFAFA`, kartu putih `#FFFFFF`, ink navy `#00001B`, xG for `#FF4B44`, xG against `#0077C8`, font LaLiga Text + LaLiga Headline); `per-season/laliga_<season>.png` (2020/21–2026/27) + `multiseason/laliga_multiseason_2020_2027_{story,post}_{1,2}.png`
  - `laliga-dark/` — struktur & nama file sama dengan `laliga-light/`, tema LaLiga dark dari token ocean/gray situs (`laliga-dark`: canvas `#00000A`, kartu `#00001B`, panel grafik `#0C1B23`, xG for `#FF4B44`, xG against `#84D4FA`, accent gradient resmi, logo/crest di chip putih)
  - `legacy/` — 7 arsip lama multi-season/tutorial (`epl_xg_rolling.png`, `serie_a_xg_rolling.png`, `bundesliga_xg_rolling.png`, `laliga_xg_rolling.png`, `ligue1_xg_rolling.png`, `eredivisie_xg_rolling.png`, `brighton_rolling.png`); tidak dipakai pipeline aktif
  - Semua figure EPL dan LaLiga tersedia dalam tema light & dark dengan nama file sama (tanpa sufiks `_dark`). Render via `THEME_OVERRIDE`/`theme` di config; `OUTPUT_SUFFIX` tetap tersedia untuk file preview tambahan.
- `xg-comparison/` — 3 figure (`epl_predictable`, `league_one`, `league_two_xG`)
- `tables/` — 5 figure (tabel pemain/playing time)
- `shot-timeline/` — 1 figure (`ligue1_round1.png`)
- `world-cup/` — 1 figure (`wc22_players_market_value.png`, joyplot dari `transfermarkt_wc22.ipynb`)

Belum ada figure tersimpan untuk `heatmaps` dan `pass-solar` (notebook processing-nya ada, belum menyimpan output).

Peta lengkap akuisisi → data → processing → output: `../PIPELINE.md`.
