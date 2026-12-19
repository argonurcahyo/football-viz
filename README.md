# Football Data Visualization & Acquisition Workspace

Workspace ini fokus pada dua hal:
- **akuisisi/scraping data football**
- **visualisasi data football**

Struktur folder mengikuti alur pipeline: **akuisisi → processing → output**, dengan nama jenis viz (`<slug>`) yang sama di tahap processing dan output. Peta lengkapnya ada di [`PIPELINE.md`](PIPELINE.md).

Materi di luar fungsi utama (komik, admin BPS, geospatial, pembelajaran Python, sandbox) diparkir di `_to-relocate/` — lihat `_to-relocate/README.md`.

## Struktur

```text
football-viz/
  PIPELINE.md                     # peta alur: akuisisi -> data -> processing -> output per jenis viz
  config/
    leagues.json                  # single source of truth liga & season (fotmob_id, nama, seasons, theme)
    themes.json                   # token desain per brand liga (pl-light/dark, laliga-light/dark, serie-a-light/dark, bundesliga-light/dark; base spacing/radius/tipografi)
  assets/
    fonts/README.md               # Premier Sans diunduh otomatis, *.ttf gitignored
    stylesheets/soc_base.mplstyle
    stylesheets/pl_base.mplstyle  # dokumentasi base tema PL
  data/
    README.md
    1-raw/
      match-xg/                   # xG long-format per liga-season (<slug>_<season>.csv)
      xg-comparison/              # data pendukung viz xg-comparison
      shots/                      # data shot-level (<slug>_shots_<season>.csv)
      events/                     # event/touch/pass
      teams/                      # warna klub (<slug>_<season>_teams.csv + epl_2021_2022_team_colors.csv)
      tables/                     # tabel FBREF (Real Madrid)
      world-cup/                  # world_cup_editions.xlsx + wc22_*.xlsx
    2-processed/
      wc22_squad_clean.xlsx
    legacy/                       # arsip data lama/tidak dipakai pipeline aktif (lihat README)
  figures/
    README.md
    shot-maps/  rolling-xg/  xg-comparison/  tables/  shot-timeline/  world-cup/
  src/
    README.md
    1-acquisition/                # scraper & API football
      fotmob_xg_scraper.ipynb     # config-driven, parameter cell (LEAGUES, SEASONS, OVERWRITE, DELAY, PROGRESS_EVERY)
      fotmob_shots_scraper.ipynb
      fotmob_stat.ipynb
      whoscored_events_scraper.ipynb
      transfermarkt_wc22.ipynb
      fcpy.scraper.transfermarkt.ipynb
      statsbomb.ipynb
    2-processing/                 # notebook per jenis viz (<slug>)
      shot-maps/  heatmaps/  rolling-xg/  xg-comparison/
      tables/     shot-timeline/  pass-solar/  world-cup/
      rolling-xg/
        xg_rolling.ipynb          # 1 liga x 1 season, parameter cell (LEAGUE, SEASON, WINDOW, NCOLS)
        legacy/                   # arsip 2 notebook lama
  _to-relocate/                   # materi non-football, siap dipindah
```

## Rolling xG: dinamis per liga & season

Tidak ada lagi comment/uncomment blok liga. Tambah liga di `config/leagues.json` (`"slug": {"fotmob_id": ...}`), lalu:

```bash
# dari src/1-acquisition
papermill fotmob_xg_scraper.ipynb out.ipynb -p LEAGUES '["serie-a"]' -p SEASONS '["2025/2026"]' --log-output
# dari src/2-processing/rolling-xg
papermill xg_rolling.ipynb out.ipynb -p LEAGUE serie-a -p SEASON 2025/2026
```

Di Jupyter/VSCode cukup ubah cell **Parameters** lalu *Run All*. `SEASONS = "auto"` di scraper akan mengambil season yang tersedia di FotMob dan belum punya file. Tambahkan `--log-output` saat menjalankan papermill di terminal untuk melihat progress scraping live (`PROGRESS_EVERY`, elapsed, ETA). Detail: `config/README.md` dan `PIPELINE.md`.

## Konvensi Path

Path di notebook selalu relatif terhadap **folder notebook**:

| Lokasi notebook | Prefix ke root |
|---|---|
| `src/1-acquisition/*.ipynb` | `../../` |
| `src/2-processing/<slug>/*.ipynb` | `../../../` |

Contoh dari `src/2-processing/rolling-xg/`:
- config: `../../../config/leagues.json`
- data: `../../../data/1-raw/match-xg/epl_2025_2026.csv`
- output: `../../../figures/rolling-xg/pl-light/per-season/epl_2025_2026.png`

## Catatan

- Notebook di `_to-relocate/` dan `src/2-processing/rolling-xg/legacy/` sengaja tidak diperbaiki path-nya (arsip).
- `src/1-acquisition/fotmob_xg_scraper.ipynb` sudah ditulis ulang tanpa Selenium (membaca `__NEXT_DATA__` halaman publik FotMob). Scraper lain (`fotmob_shots_scraper`, `fotmob_stat`) masih memakai selector/endpoint lama yang belum diperbarui.
- Tahap processing+output joyplot WC22 masih menyatu di `src/1-acquisition/transfermarkt_wc22.ipynb`.

## Workflow

1. Tambah/ubah liga di `config/leagues.json`.
2. Akuisisi di `src/1-acquisition/`, simpan data mentah ke `data/1-raw/<bucket>/` sesuai konvensi `<slug>_<season>` (`2025_2026`).
3. Olah di `src/2-processing/<slug>/`; data olahan lintas-tahap ke `data/2-processed/`.
4. Simpan figure ke `figures/<slug>/`.
5. Jenis viz baru: buat folder `<slug>` di `2-processing/` dan `figures/`, lalu tambahkan baris di `PIPELINE.md`.
6. Jangan menambah file non-football di pohon utama; letakkan di `_to-relocate/`.
