# Data Directory Guide

`data/` hanya berisi dataset football, dipisah berdasarkan tahap pipeline (lihat `../PIPELINE.md`).

## Konvensi nama

- `<slug>_<season>.csv` — slug liga mengikuti `config/leagues.json` (`epl`, `serie-a`, `bundesliga`, `laliga`, `ligue-1`, `eredivisie`); season `YYYY_YYYY` (mis. `2025_2026`).
- Warna klub pendamping: `teams/<slug>_<season>_teams.csv` (`team_id,team_name,color1,color2`).
- File lama yang belum mengikuti slug config (`liga-portugal`) tetap ditandai di README ini.

## Struktur

- `1-raw/`
  - `match-xg/` — xG match-level long format (`match_id,date,variable,value,venue,team_id,team_name,...`; 4 baris per match: `xG_for`/`xG_ag` venue `H`/`A`)
    - Baru (scraper `fotmob_xg_scraper`, 0 null): `epl_2020_2021.csv`, `epl_2021_2022.csv`, `epl_2022_2023.csv`, `epl_2023_2024.csv`, `epl_2024_2025.csv`, `epl_2025_2026.csv` (masing-masing lengkap 380 match); `epl_2026_2027.csv` — season berjalan, 150 match / matchweek 15 per 17 Dec 2026 (snapshot, bisa di-resume dengan scraper)
    - Baru (scraper `fotmob_xg_scraper`, 0 null): `laliga_2022_2023.csv`, `laliga_2024_2025.csv`, `laliga_2025_2026.csv` (masing-masing lengkap 380 match), `laliga_2023_2024.csv` (379 match; 1 match tanpa stat xG dilewati); `laliga_2026_2027.csv` — season berjalan, 162 match per 18 Dec 2026 (snapshot, bisa di-resume dengan scraper)
    - Baru (scraper `fotmob_xg_scraper`, 0 null): `serie-a_2022_2023.csv`, `serie-a_2023_2024.csv`, `serie-a_2024_2025.csv`, `serie-a_2025_2026.csv` (masing-masing lengkap 380 match); `serie-a_2026_2027.csv` — season berjalan, 152 match per 19 Dec 2026 (snapshot, bisa di-resume dengan scraper). `serie-a_2022_2023.csv` tidak memasukkan relegation playoff Verona–Spezia (round `final`) agar konsisten 380 match liga reguler; scraper memfilter fixture dengan round non-numerik.
    - Baru (scraper `fotmob_xg_scraper`, 0 null): `bundesliga_2022_2023.csv`, `bundesliga_2023_2024.csv`, `bundesliga_2024_2025.csv`, `bundesliga_2025_2026.csv` (masing-masing lengkap 306 match, 34 round); `bundesliga_2026_2027.csv` — season berjalan, 118 match per 19 Dec 2026 (snapshot, bisa di-resume dengan scraper)
    - Lama (scraper lama 2020–2023, sebagian season masih parsial): `serie-a_2020_2021.csv` … `serie-a_2021_2022.csv`, `bundesliga_2020_2021.csv` … `bundesliga_2021_2022.csv`, `laliga_2020_2021.csv` … `laliga_2021_2022.csv`, `ligue-1_2020_2021.csv` … `ligue-1_2022_2023.csv`, `eredivisie_2020_2021.csv` … `eredivisie_2022_2023.csv`, `liga-portugal_2022_2023.csv`
    - Catatan kualitas data lama: `bundesliga_2020_2021.csv` sudah dibersihkan dari 9 match tanpa nilai xG (tersisa 297 match); `ligue-1_2021_2022.csv` dibersihkan dari 2 match non-Ligue 1 (Amiens/Auxerre/Bastia/Nimes, tersisa 378 match). File lama umumnya belum punya kolom `league_name`/`round`.
  - `xg-comparison/` — data pendukung notebook `2-processing/xg-comparison/`:
    - `epl_2021_2022_brier_score.csv` (probabilitas hasil vs skor aktual, EPL 2021/22)
    - `expected_points_2022_2023.csv` (prediksi 5 liga top Eropa, FiveThirtyEight, awal 2022/23)
    - `league_one_2022_2023_xg_xgot.csv` (match-level wide, League One awal 2022/23)
    - `league_two_2022_2023_xg.csv` (long format, League Two awal 2022/23)
  - `shots/` — data shot-level
    - `epl_shots_2022_2023.csv`, `serie-a_shots_2021_2022.csv`, `serie-a_shots_2022_2023.csv`, `ligue-1_shots_2022_2023_round1.csv`, `liga-mx_shots.csv`, `belgian_pro_league_shots.csv`, `efl_championship_shots.csv` (multi-season 2020–2022)
  - `events/` — event/touch/pass
    - `brighton_vs_leicester_2022_09_04.json`, `fa_cup_solar_2023_01_27.csv`, `serie-a_touches_2021_2022.csv`, `epl_long_balls.csv`, `man_derby_touches.csv`
  - `teams/`
    - `<slug>_<season>_teams.csv` — companion warna klub untuk 7 season EPL (`epl_2020_2021_teams.csv` … `epl_2026_2027_teams.csv`) dan 7 season LaLiga (`laliga_2020_2021_teams.csv` … `laliga_2026_2027_teams.csv`), dan 7 season Serie A (`serie-a_2020_2021_teams.csv` … `serie-a_2026_2027_teams.csv`), dan 5 season Bundesliga (`bundesliga_2022_2023_teams.csv` … `bundesliga_2026_2027_teams.csv`)
    - `epl_2021_2022_team_colors.csv` — mapping `team_name,color` untuk notebook `soc.epl.predict`
  - `tables/` — tabel FBref Real Madrid: `real-madrid_2020_2021.csv`, `real-madrid_2021_2022.csv` (yang 2021/22 belum direferensikan notebook)
  - `world-cup/` — `world_cup_editions.xlsx` (sheet `WC2006`…`WC2022`), `wc22_team.xlsx`, `wc22_squad.xlsx`, `wc22_club.xlsx`
- `2-processed/`
  - `wc22_squad_clean.xlsx` — gabungan squad + club, output `transfermarkt_wc22`, dipakai joyplot WC22
- `legacy/` — arsip data lama yang tidak dipakai pipeline aktif; lihat `legacy/README.md`

## Deduplikasi & pembersihan

- EPL 2022/23 sebelumnya ada 4 versi: `epl_2223.csv` (partial 300 match, 736 null), `2-processed/epl_2223.csv` (salinan dengan 896 null), `epl_xg_2223.csv` (wide 87 match), dan `epl_2022_2023.csv` (baru, lengkap 380 match, 0 null). Tiga versi lama dihapus; semua notebook diarahkan ke `epl_2022_2023.csv`.
- `ligue1_2021x.csv` adalah subset identik dari `ligue-1_2020_2021.csv` (280 baris tersisa dengan nilai sama) → dihapus.
- `epl_matches_2223.csv` berisi 340 baris tetapi hanya 10 `matchId` unik (hasil scrape rusak/duplikat) → dihapus; daftar match kini diambil dari `epl_2022_2023.csv`.
- File lama yang hanya dipakai notebook legacy / arsip figure lama dipindahkan ke `legacy/` (tidak dihapus), termasuk dataset multi-season `epl_xg_2020_2022.csv` dan file tim lama.

Jangan menaruh file baru langsung di root `data/`; pilih bucket di `1-raw/` atau `2-processed/`. Data non-football ada di `_to-relocate/<domain>/data/`.
