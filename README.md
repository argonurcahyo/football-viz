# ⚽ Football Data Visualization & Acquisition

Workspace untuk **scrape data football → olah → bikin visualisasi siap posting**. Fokus utamanya adalah **rolling xG per klub** untuk liga top Eropa dengan tema brand resmi masing-masing liga (light & dark), ditambah beberapa jenis visualisasi football lain.

> Snapshot data & figure: **19 Desember 2026**

## Preview: Rolling xG

### Per-season — light & dark

<img src="figures/rolling-xg/pl-light/per-season/epl_2026_2027.png" width="360" alt="Rolling xG EPL 2026/27 light"> <img src="figures/rolling-xg/pl-dark/per-season/epl_2026_2027.png" width="360" alt="Rolling xG EPL 2026/27 dark">

Rolling 10 game untuk semua klub dalam satu liga-season: **xG for vs xG against**, area gradasi = selisih rolling xG, sumbu Y seragam 0–4, tick `GW`, area `partial avg` untuk awal window, plus kalender progres untuk season yang masih berjalan. Tersedia untuk **EPL, LaLiga, Serie A, dan Bundesliga** season **2020/2021–2026/2027**.

### Multiseason — siap IG story & post

<table>
<tr>
<td align="center" width="25%"><img src="figures/rolling-xg/pl-light/multiseason/epl_multiseason_2020_2027_post_1.png" width="190" alt="EPL multiseason"><br><sub><b>Premier League</b></sub></td>
<td align="center" width="25%"><img src="figures/rolling-xg/laliga-light/multiseason/laliga_multiseason_2020_2027_post_1.png" width="190" alt="LaLiga multiseason"><br><sub><b>LaLiga</b></sub></td>
<td align="center" width="25%"><img src="figures/rolling-xg/serie-a-light/multiseason/serie-a_multiseason_2020_2027_post_1.png" width="190" alt="Serie A multiseason"><br><sub><b>Serie A</b></sub></td>
<td align="center" width="25%"><img src="figures/rolling-xg/bundesliga-light/multiseason/bundesliga_multiseason_2020_2027_post_1.png" width="190" alt="Bundesliga multiseason"><br><sub><b>Bundesliga</b></sub></td>
</tr>
</table>

Rolling 10 match kontinu lintas season untuk semua klub dalam rentang 2020/21–2026/27. Klub yang promosi/degradasi mendapat **gap kosong** berlabel `relegated` / `not in <liga>` dan rolling di-reset setelah gap. Output tersedia dalam dua ukuran sosmed:

- **Story** 1080×1920
- **Post/carousel** 1080×1350
- 2 halaman per liga (kecuali LaLiga pakai grid 3×6: 18 + 13 klub)

### Liga & tema

| Liga | Season rolling xG | Tema light / dark | Font brand | Folder output |
|---|---|---|---|---|
| Premier League | 2020/21–2026/27 | `pl-light` / `pl-dark` | Premier Sans | `figures/rolling-xg/pl-{light,dark}/` |
| LaLiga | 2020/21–2026/27 | `laliga-light` / `laliga-dark` | LaLiga Text, LaLiga Headline | `figures/rolling-xg/laliga-{light,dark}/` |
| Serie A | 2020/21–2026/27 | `serie-a-light` / `serie-a-dark` | Poppins, Bai Jamjuree | `figures/rolling-xg/serie-a-{light,dark}/` |
| Bundesliga | 2020/21–2026/27 | `bundesliga-light` / `bundesliga-dark` | DFL Web, DFL Display | `figures/rolling-xg/bundesliga-{light,dark}/` |

Tema light/dark diadopsi dari token warna & font resmi masing-masing liga (`config/themes.json`). Font proprietary/open brand diunduh otomatis ke `assets/fonts/` (gitignored). Detail isi folder: [`figures/rolling-xg/README.md`](figures/rolling-xg/README.md).

## Jenis visualisasi lain

<table>
<tr>
<td align="center" width="33%"><img src="figures/shot-maps/epl_shots_2223.png" width="260" alt="Shot maps"><br><b>Shot maps</b><br><sub>Hexbin shot map per pemain / lokasi tembakan (EPL, Serie A, Liga MX, Jupiler)</sub></td>
<td align="center" width="33%"><img src="figures/xg-comparison/epl_predictable.png" width="260" alt="xG comparison"><br><b>xG comparison</b><br><sub>xG vs hasil aktual, prediksi, League One/Two</sub></td>
<td align="center" width="33%"><img src="figures/tables/real-madrid-most-playing-21-22.png" width="260" alt="Tables"><br><b>Tables & playing time</b><br><sub>Tabel klasemen / menit bermain Real Madrid</sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="figures/shot-timeline/ligue1_round1.png" width="260" alt="Shot timeline"><br><b>Shot timeline</b><br><sub>Lollipop chart shot per match (Ligue 1 round 1)</sub></td>
<td align="center" width="33%"><img src="figures/world-cup/wc22_players_market_value.png" width="260" alt="World Cup 2022"><br><b>World Cup 2022</b><br><sub>Joyplot market value pemain squad WC22</sub></td>
<td align="center" width="33%"><img src="figures/xg-comparison/league_two_xG.png" width="260" alt="League Two xG"><br><b>League Two xG</b><br><sub>Perbandingan xG vs xGA League Two</sub></td>
</tr>
</table>

Jenis viz yang sudah punya notebook processing tetapi belum ada figure tersimpan: **heatmaps** (touch/event zones) dan **pass-solar** (diagram passing). Peta lengkap tiap jenis viz ada di [`PIPELINE.md`](PIPELINE.md); daftar file di [`figures/README.md`](figures/README.md).

## Data yang di-scrape

- **FotMob match xG** — scraper config-driven (`src/1-acquisition/fotmob_xg_scraper.ipynb`) membaca `__NEXT_DATA__` halaman publik, tanpa Selenium/API key. Output: `data/1-raw/match-xg/<slug>_<season>.csv` + `data/1-raw/teams/<slug>_<season>_teams.csv`.
- Liga tersedia di [`config/leagues.json`](config/leagues.json): `epl`, `serie-a`, `bundesliga`, `laliga`, `ligue-1`, `eredivisie`.
- Snapshot season berjalan per 19 Des 2026: EPL 150/380 match, LaLiga 162/380, Serie A 152/380, Bundesliga 118/306 — bisa di-resume dengan scraper.
- Dataset lain: shots FotMob/WhoScored, events/touches, tabel FBref, dan squad/market value World Cup 2022 via Transfermarkt. Detail & catatan kualitas data: [`data/README.md`](data/README.md).

## Alur pipeline

```text
config/leagues.json + config/themes.json
        │
        ▼
src/1-acquisition/ ──▶ data/1-raw/<bucket>/ ──▶ src/2-processing/<slug>/ ──▶ figures/<slug>/
        (scraper)              (data mentah)              (notebook viz)              (output)
```

- `src/1-acquisition/` — scraper & API football (`fotmob_xg_scraper.ipynb`, `fotmob_shots_scraper.ipynb`, `whoscored_events_scraper.ipynb`, `transfermarkt_wc22.ipynb`, dll).
- `data/1-raw/` — bucket `match-xg/`, `shots/`, `events/`, `teams/`, `xg-comparison/`, `tables/`, `world-cup/`.
- `src/2-processing/<slug>/` — notebook olah data per jenis viz; nama `<slug>` sama dengan folder output di `figures/`.
- `figures/<slug>/` — figure siap pakai; khusus `rolling-xg/` disusun per tema (`<theme>/per-season/`, `<theme>/multiseason/`).

## Cara run

Semua command dijalankan lewat papermill dari folder notebook masing-masing.

**1) Scrape / update data xG** — dari `src/1-acquisition/`:

```powershell
# semua season di config; progress tampil live di terminal
..\..\.venv\Scripts\python.exe -m papermill fotmob_xg_scraper.ipynb out.ipynb -p LEAGUES '["serie-a"]' --log-output

# season spesifik + overwrite
..\..\.venv\Scripts\python.exe -m papermill fotmob_xg_scraper.ipynb out.ipynb -p LEAGUES '["serie-a"]' -p SEASONS '["2022/2023"]' -p OVERWRITE True --log-output
```

`PROGRESS_EVERY=10` mengatur seberapa sering print progress/elapsed/ETA. `SEASONS="auto"` mengambil season yang tersedia di FotMob dan belum punya file.

**2) Render rolling xG per-season** — dari `src/2-processing/rolling-xg/`:

```powershell
# light (default theme dari config liga)
..\..\..\.venv\Scripts\python.exe -m papermill xg_rolling.ipynb out.ipynb -p LEAGUE serie-a -p SEASON 2026/2027

# dark override
..\..\..\.venv\Scripts\python.exe -m papermill xg_rolling.ipynb out_dark.ipynb -p LEAGUE serie-a -p SEASON 2026/2027 -p THEME_OVERRIDE serie-a-dark
```

**3) Render rolling xG multiseason**:

```powershell
..\..\..\.venv\Scripts\python.exe -m papermill xg_rolling_multiseason.ipynb out_ms.ipynb -p LEAGUE serie-a
..\..\..\.venv\Scripts\python.exe -m papermill xg_rolling_multiseason.ipynb out_ms_dark.ipynb -p LEAGUE serie-a -p THEME_OVERRIDE serie-a-dark
```

Untuk LaLiga tambahkan `-p NCOLS 3 -p NROWS 6`; EPL, Serie A, dan Bundesliga memakai default 3×5. Di Jupyter/VSCode cukup ubah cell **Parameters** lalu *Run All*. Output bisa diarahkan ke nama file lain untuk preview dengan `-p OUTPUT_SUFFIX _preview`.

**4) Tambah liga baru**: tambah entri di `config/leagues.json` (`"slug": {"fotmob_id": ...}`) + tema di `config/themes.json`; tidak perlu mengubah sel kode notebook. Langkah lengkap ada di [`PIPELINE.md`](PIPELINE.md#mekanisme-dinamis-rolling-xg) dan [`config/README.md`](config/README.md).

## Struktur repo (ringkas)

```text
football-viz/
  README.md                  # preview project ini
  PIPELINE.md                # peta lengkap akuisisi → data → processing → output
  config/
    leagues.json             # liga, season, fotmob_id, theme default
    themes.json              # token desain per brand liga (light & dark)
  assets/
    fonts/README.md          # font brand diunduh otomatis (gitignored)
    stylesheets/             # base style matplotlib
  data/
    README.md                # konvensi & status data
    1-raw/                   # match-xg, shots, events, teams, xg-comparison, tables, world-cup
    2-processed/             # data olahan lintas tahap (wc22_squad_clean.xlsx)
    legacy/                  # arsip data lama
  figures/
    README.md                # katalog figure
    rolling-xg/<theme>/{per-season,multiseason}/
    shot-maps/  xg-comparison/  tables/  shot-timeline/  world-cup/  legacy/
  src/
    1-acquisition/           # scraper & API football
    2-processing/<slug>/     # notebook olah data per jenis viz
  _to-relocate/              # materi non-football
```

## Dokumentasi lanjutan

- [`PIPELINE.md`](PIPELINE.md) — alur & peta lengkap tiap jenis viz
- [`config/README.md`](config/README.md) — schema config liga, tema, dan cara menambah liga
- [`data/README.md`](data/README.md) — isi, konvensi, dan catatan kualitas data
- [`figures/README.md`](figures/README.md) — katalog output figure
- [`figures/rolling-xg/README.md`](figures/rolling-xg/README.md) — struktur output & cara render rolling xG
- [`assets/fonts/README.md`](assets/fonts/README.md) — sumber font tiap tema
- [`src/README.md`](src/README.md) — panduan notebook akuisisi & processing

## Catatan

- Path di notebook relatif terhadap folder notebook: `src/1-acquisition/*` pakai `../../`, `src/2-processing/<slug>/*` pakai `../../../`.
- Notebook di `src/2-processing/rolling-xg/legacy/` dan `_to-relocate/` adalah arsip; path-nya sengaja tidak diperbarui.
- `fotmob_shots_scraper.ipynb` dan `fotmob_stat.ipynb` masih memakai selector/endpoint lama; scraper xG sudah versi `__NEXT_DATA__` tanpa Selenium.
- Playoff non-round numerik (mis. relegation playoff Serie A 2022/23) difilter scraper agar data match liga reguler konsisten.
