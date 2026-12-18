# data/legacy

Arsip data lama yang **tidak dipakai pipeline aktif**. Path notebook di `src/2-processing/rolling-xg/legacy/` sengaja tidak diperbaiki.

| File | Asal / alasan diarsipkan |
|---|---|
| `epl_xg_2020_2022.csv` | Dulu `data/1-raw/match-xg/epl_xg.csv`. Dataset multi-season 2020–2022 (827 match, 25 tim, long format + `score_for`/`score_ag`) dari scraper lama; sumber figure referensi `figures/rolling-xg/legacy/epl_xg_rolling.png`. Untuk pipeline baru gunakan file `<league>_<season>.csv` di `data/1-raw/match-xg/`. |
| `brighton_xg_soc_tutorial_06092022.csv` | Dataset tutorial wide (`home_team_xG`/`away_team_xG`) untuk notebook legacy Brighton; tidak dipakai viz aktif. |
| `teams/bundesliga_teams.csv`, `teams/epl_teams.csv`, `teams/eredivisie_teams.csv`, `teams/laliga_teams.csv`, `teams/ligue1_teams.csv`, `teams/serie_a_teams.csv` | Warna tim lama yang tidak lengkap/season-less (12–16 tim, sebagian warna kosong). Companion warna baru ada di `data/1-raw/teams/<slug>_<season>_teams.csv`. |
| `teams/whoscored_fotmob.csv` | Mapping id lama hanya berisi 1 baris (Manchester City), tidak direferensikan notebook mana pun. |

File duplikat/superseded yang dihapus (masih bisa dipulihkan dari git history) tercatat di `../README.md` bagian "Deduplikasi & pembersihan".
