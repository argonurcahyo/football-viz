# Pipeline Football: Akuisisi → Processing → Output

Alur kerja dibagi tiga tahap dengan nama folder yang sejajar:

```text
TAHAP 1: AKUISISI            TAHAP 2: PROCESSING            TAHAP 3: OUTPUT
  src/1-acquisition/    ──▶    src/2-processing/<slug>/  ──▶   figures/<slug>/
           │                          ▲
           ▼                          │ baca
   data/1-raw/<bucket>/  ──▶  data/2-processed/
           ▲
     config/leagues.json  (liga, season, warna fallback)
```

- `config/leagues.json` — single source of truth liga & season untuk scraper dan viz (lihat `config/README.md`).
- `src/1-acquisition/` — notebook scraper/API yang menghasilkan `data/1-raw/` (dan sebagian `data/2-processed/`).
- `data/1-raw/<bucket>/` — data mentah per jenis konten (`match-xg/`, `xg-comparison/`, `shots/`, `events/`, `teams/`, `tables/`, `world-cup/`); konvensi nama & deduplikasi dicatat di `data/README.md`.
- `data/2-processed/` — data hasil olahan lintas-tahap yang siap dipakai viz.
- `data/legacy/` — arsip data lama yang tidak dipakai pipeline aktif (`data/legacy/README.md`).
- `src/2-processing/<slug>/` — notebook yang mengolah data menjadi satu **jenis viz** (`<slug>`).
- `figures/<slug>/` — figure hasil jenis viz tersebut. Nama `<slug>` sama dengan folder processing-nya.

## Peta per jenis viz

| Jenis viz (`<slug>`) | 1. Akuisisi (`src/1-acquisition/`) | Data (`data/`) | 2. Processing (`src/2-processing/<slug>/`) | 3. Output (`figures/<slug>/`) |
|---|---|---|---|---|
| **shot-maps** | `fotmob_shots_scraper`, `whoscored_events_scraper` | `1-raw/shots/*` | `soc.fox.in.the.box`, `soc.jupiler.shot.locations`, `soc.shot.maps` | `epl_shots_2223.png`, `serie_a_shots_2122.png`, `serie_a_shots_2223.png`, `ligamx_shots.png`, `jupiler_shots.png` |
| **heatmaps** | `whoscored_events_scraper` | `1-raw/events/*` (`brighton_vs_leicester_2022_09_04.json`, `man_derby_touches.csv`, `serie-a_touches_2021_2022.csv`) | `soc.bri.lei.heatmap`, `heatmap`, `soc.contested.zones` | *belum ada figure tersimpan* |
| **rolling-xg** | `fotmob_xg_scraper` (config-driven) | `1-raw/match-xg/<slug>_<season>.csv`, `1-raw/teams/<slug>_<season>_teams.csv` | `xg_rolling.ipynb` (parameter cell: `LEAGUE`, `SEASON`, `WINDOW`, `NCOLS`, `AS_OF`, `ONGOING`, `OUTPUT_SUFFIX`, `THEME_OVERRIDE`); `xg_rolling_multiseason.ipynb` (gabungan 2020/21–2026/27, gap promosi/degradasi, output IG story & post); tema brand di `config/themes.json` (`pl-light`/`pl-dark` EPL, `laliga-light`/`laliga-dark` LaLiga, `serie-a-light`/`serie-a-dark` Serie A, `bundesliga-light`/`bundesliga-dark` Bundesliga) | `figures/rolling-xg/<theme>/per-season/<slug>_<season>.png` (EPL, LaLiga, Serie A & Bundesliga 2020/21–2026/27, tema light + dark; `2026_2027` ongoing dengan kalender progres, Y seragam 0–4, tick GW, `partial avg`, kartu `How to read`); `figures/rolling-xg/<theme>/multiseason/<slug>_multiseason_<tahun>_<tahun>_{story,post}_{N}.png` (1080×1920 / 1080×1350; EPL `pl-light` & `pl-dark`, LaLiga `laliga-light` & `laliga-dark`, Serie A `serie-a-light` & `serie-a-dark`, Bundesliga `bundesliga-light` & `bundesliga-dark`); arsip lama di `figures/rolling-xg/legacy/` |
| **xg-comparison** | `fotmob_xg_scraper`, `fotmob_stat` | `1-raw/match-xg/epl_2022_2023.csv`, `1-raw/xg-comparison/*` (`epl_2021_2022_brier_score`, `expected_points_2022_2023`, `league_one_2022_2023_xg_xgot`, `league_two_2022_2023_xg`), `1-raw/events/epl_long_balls.csv`, `1-raw/teams/epl_2021_2022_team_colors.csv` | `xg_xga`, `soc.league.two.xg`, `soc.league.one.xg.difference`, `soc.epl.qb`, `soc.epl.predict`, `soc.expected.points` | `epl_predictable.png`, `league_one.png`, `league_two_xG.png` |
| **tables** | — (data tabel eksternal) | `1-raw/tables/*` (`real-madrid_2020_2021.csv`, `real-madrid_2021_2022.csv`) | `soc.table.tutorial`, `soc.playing.time`, `soc.figuring.figures` | `final_table.png`, `first_useful_table.png`, `pretty_example.png`, `real-madrid-most-playing-20-21.png`, `real-madrid-most-playing-21-22.png` |
| **shot-timeline** | `fotmob_shots_scraper` | `1-raw/shots/ligue-1_shots_2022_2023_round1.csv`, `1-raw/shots/epl_shots_2022_2023.csv` | `soc.ligue1.lollipop.chart`, `lollipop_chart` | `ligue1_round1.png` |
| **pass-solar** | `whoscored_events_scraper` | `1-raw/events/fa_cup_solar_2023_01_27.csv` | `soc.pass.solars` | *belum ada figure tersimpan* |
| **world-cup** | `transfermarkt_wc22` | `1-raw/world-cup/world_cup_editions.xlsx`, `wc22_team.xlsx`, `wc22_squad.xlsx`, `wc22_club.xlsx`; `2-processed/wc22_squad_clean.xlsx` | `WC.ipynb` | `wc22_players_market_value.png` |

## Akuisisi → Data

| Notebook `src/1-acquisition/` | Menghasilkan / memakai |
|---|---|
| `fotmob_xg_scraper.ipynb` | config-driven, berbasis HTML `__NEXT_DATA__` (tanpa Selenium). Menghasilkan `data/1-raw/match-xg/<slug>_<season>.csv` + `data/1-raw/teams/<slug>_<season>_teams.csv` untuk semua liga/season di `config/leagues.json` |
| `fotmob_shots_scraper.ipynb` | `data/1-raw/shots/{filename}.csv`; membaca `match-xg/epl_2022_2023.csv`, `serie-a_2021_2022.csv`, `serie-a_2022_2023.csv` (selector lama, belum diperbarui) |
| `fotmob_stat.ipynb` | eksperimen endpoint API lama (404); membaca `data/1-raw/match-xg/epl_2022_2023.csv` |
| `whoscored_events_scraper.ipynb` | scraper event WhoScored (belum menulis file lokal di notebook) |
| `transfermarkt_wc22.ipynb` | `data/1-raw/world-cup/wc22_{team,squad,club}.xlsx` → `data/2-processed/wc22_squad_clean.xlsx`; sekaligus membuat figure `figures/world-cup/wc22_players_market_value.png` |
| `fcpy.scraper.transfermarkt.ipynb` | eksplorasi scraper Transfermarkt (tanpa output file) |
| `statsbomb.ipynb` | eksplorasi API StatsBomb via `statsbombpy` (tanpa output file lokal) |

## Mekanisme dinamis: rolling-xg

**Menambah liga** — tambahkan satu entri di `config/leagues.json`, mis. `"mls": {"fotmob_id": 42}`:

```bash
# 1) akuisisi (dari folder src/1-acquisition)
papermill fotmob_xg_scraper.ipynb out.ipynb -p LEAGUES '["mls"]' -p SEASONS '["2025/2026"]' --log-output
# 2) viz (dari folder src/2-processing/rolling-xg)
papermill xg_rolling.ipynb out.ipynb -p LEAGUE mls -p SEASON 2025/2026
```

Di terminal, tambahkan `--log-output` pada papermill agar print progress scraper (`PROGRESS_EVERY`, elapsed, ETA) tampil live. Atau lewat Jupyter/VSCode: ubah cell **Parameters** bertag `parameters` di kedua notebook lalu *Run All*.

**Update season baru** — jalankan scraper dengan `SEASONS = "auto"`: semua season di `allAvailableSeasons` FotMob yang belum punya file akan di-scrape; season yang sudah ada dilewati, dan scrape bisa di-resume jika terputus. Setelah itu jalankan notebook viz dengan `SEASON` baru.

## Bucket `data/1-raw/`

| Bucket | Isi | Dipakai oleh viz |
|---|---|---|
| `match-xg/` | xG long-format per liga-season: baru & lengkap EPL 2020/21–2025/26, LaLiga 2022/23–2025/26 (LaLiga 2023/24 379 match), Serie A 2022/23–2025/26, Bundesliga 2022/23–2025/26; snapshot season berjalan EPL 2026/27, LaLiga 2026/27, Serie A 2026/27, Bundesliga 2026/27; dataset lama 2020/21–2022/23 untuk Serie A 2020/21–2021/22, Bundesliga 2020/21–2021/22, Ligue 1, Eredivisie, Liga Portugal & LaLiga 2020/21–2021/22 | rolling-xg, xg-comparison |
| `xg-comparison/` | pendukung viz xg-comparison: `epl_2021_2022_brier_score`, `expected_points_2022_2023`, `league_one_2022_2023_xg_xgot`, `league_two_2022_2023_xg` | xg-comparison |
| `shots/` | shot-level per pemain/pertandingan: `epl_shots_2022_2023`, `serie-a_shots_2021_2022`, `serie-a_shots_2022_2023`, `ligue-1_shots_2022_2023_round1`, `liga-mx_shots`, `belgian_pro_league_shots`, `efl_championship_shots` | shot-maps, shot-timeline |
| `events/` | event/touch/pass: `brighton_vs_leicester_2022_09_04.json`, `fa_cup_solar_2023_01_27`, `man_derby_touches`, `serie-a_touches_2021_2022`, `epl_long_balls` | heatmaps, pass-solar, xg-comparison |
| `teams/` | companion warna klub `<slug>_<season>_teams.csv` (7 season EPL + 7 season LaLiga + 7 season Serie A + 5 season Bundesliga) + `epl_2021_2022_team_colors.csv` | rolling-xg, xg-comparison |
| `world-cup/` | `world_cup_editions.xlsx` (sheet per edisi), `wc22_team.xlsx`, `wc22_squad.xlsx`, `wc22_club.xlsx` | world-cup |
| `tables/` | tabel FBref Real Madrid `real-madrid_2020_2021.csv`, `real-madrid_2021_2022.csv` | tables |

`data/2-processed/`:

| File | Dibuat oleh | Dipakai oleh |
|---|---|---|
| `wc22_squad_clean.xlsx` | `transfermarkt_wc22` (gabungan squad + club) | world-cup (joyplot di `transfermarkt_wc22.ipynb`) |

## Pengecualian & catatan

- **world-cup**: tahap processing+output joyplot WC22 masih menyatu di `src/1-acquisition/transfermarkt_wc22.ipynb` (bukan di `2-processing/world-cup/`). `2-processing/world-cup/WC.ipynb` hanya menggabungkan sheet `world_cup_editions.xlsx`.
- **heatmaps** dan **pass-solar** sudah punya notebook processing tetapi belum ada figure yang disimpan ke `figures/`.
- `soc.figuring.figures.ipynb` tidak membaca file lokal; isinya eksperimen komponen figure (logo, teks, layout).
- `2-processing/rolling-xg/legacy/` berisi 2 notebook lama (1 tim & tutorial Brighton) yang tidak lagi bagian pipeline aktif.
- Data lama/arsip ada di `data/legacy/`; daftar duplikat yang dihapus ada di `data/README.md`.
- Path notebook relatif terhadap folder notebook: `1-acquisition/*.ipynb` memakai prefix `../../`, `2-processing/<slug>/*.ipynb` memakai prefix `../../../`.
