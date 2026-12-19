# config/leagues.json

Single source of truth untuk liga football yang dipakai scraper xG (`src/1-acquisition/fotmob_xg_scraper.ipynb`) dan viz rolling xG (`src/2-processing/rolling-xg/xg_rolling.ipynb`).

## Field

| Field | Wajib | Keterangan |
|---|---|---|
| `fotmob_id` | ya | ID liga di FotMob (bagian `/leagues/<id>/...`) |
| `name` | tidak | Nama liga untuk judul figure; fallback: `details.name` dari FotMob |
| `matches_per_season` | tidak | Jumlah match per season (info saja) |
| `colors` | tidak | Palet viz rolling-xG: `[warna xG against, warna xG for]` (untuk EPL `["#37003C", "#EF297C"]`) |
| `seasons` | tidak | Daftar season default yang di-scrape saat `SEASONS = None` di notebook scraper |
| `theme` | tidak | Nama tema di `config/themes.json` (mis. `pl-light`/`pl-dark`, `laliga-light`/`laliga-dark`, `serie-a-light`/`serie-a-dark`, `bundesliga-light`/`bundesliga-dark`). Tanpa `theme`, notebook memakai gaya lama (`soc_base.mplstyle`). |

## Tema (`config/themes.json`)

Registry token desain per brand liga: `base` (spacing, radius, skala tipografi) + token warna/logo/font per tema. Tema `pl-light` dan `pl-dark` diambil dari token resmi premierleague.com (light & dark theme). Tema `laliga-light` dan `laliga-dark` diadopsi dari token desain resmi laliga.com: brand red `#FF4B44`, blue `#0077C8`, light blue `#84D4FA`, ink navy `#00001B`, netral `#FAFAFA`–`#00000A`, ocean dark `#0C1B23`/`#293D45`, accent gradient kuning/oranye/hijau/cyan/purple situs. Tema Serie A (`serie-a-light`/`serie-a-dark`) memakai token resmi en.legaseriea.it: navy `#02235C`, blue `#0D8EFE`, cyan `#00E8DA`, off-white `#F8F4F1`, dark `#09131A`/`#14242F`. Tema Bundesliga (`bundesliga-light`/`bundesliga-dark`) memakai token resmi bundesliga.com: red `#D20515`/`#EA0B18`, ink `#000E14`, grey `#64686C`, silver `#C9CCCF`. Notebook `xg_rolling.ipynb` membaca `cfg["theme"]`; bisa dioverride saat run untuk preview tanpa mengubah config:

```bash
papermill xg_rolling.ipynb out.ipynb -p SEASON 2026/2027 -p THEME_OVERRIDE pl-dark -p OUTPUT_SUFFIX _dark
```

Output tiap liga tersedia dalam tema light (utama) & dark: EPL `pl-light`/`pl-dark`, LaLiga `laliga-light`/`laliga-dark`, Serie A `serie-a-light`/`serie-a-dark`, Bundesliga `bundesliga-light`/`bundesliga-dark`. Token dark mencakup `plot_bg`, `tick`, `tick_bold`, `grid_lw`, `line_width`, `fill_alpha`, `badge_for_fg`/`badge_against_fg`, `logo_chip`/`club_logo_chip`, `gap_fill`.

Font Premier Sans diunduh otomatis ke `assets/fonts/` (gitignored, proprietary) oleh tema `"font_source": "pl"`; tema LaLiga memakai `"font_source": "laliga"` yang mengunduh LaLiga Text (regular/bold) dan LaLiga Headline (untuk judul) dari `assets.laliga.com` ke folder yang sama (gitignored). Tema Serie A (`"font_source": "serie-a"`) memakai Poppins + Bai Jamjuree, dan tema Bundesliga (`"font_source": "bundesliga"`) memakai DFL Web + DFL Display yang dikonversi dari WOFF.

## Konvensi turunan

- `season` pada nama file = `YYYY_YYYY` (mis. `2025/2026` → `2025_2026`)
- Data xG long-format: `data/1-raw/match-xg/<slug>_<season>.csv`
- Warna klub: `data/1-raw/teams/<slug>_<season>_teams.csv`
- Figure: `figures/rolling-xg/<theme>/per-season/<slug>_<season>.png` (mis. `figures/rolling-xg/pl-light/per-season/epl_2026_2027.png`); multiseason: `figures/rolling-xg/<theme>/multiseason/`

## Menambah liga

Cukup tambah satu entri, mis.:

```json
"mls": {"fotmob_id": 42}
```

Lalu di notebook scraping jalankan dengan `LEAGUES = ["mls"]`, `SEASONS = "auto"`; di notebook viz set `LEAGUE = "mls"`, `SEASON = "2025/2026"`. Tidak perlu mengubah sel kode.

## Update season baru

Jalankan scraper dengan `SEASONS = "auto"`: semua season di `allAvailableSeasons` FotMob yang belum punya file output akan di-scrape (file yang sudah ada dilewati, scrape bisa di-resume).

Parameter `LEAGUES` / `SEASONS` menerima list, string JSON (mis. `-p SEASONS '["2025/2026"]'`), atau satu nilai string (mis. `-p SEASONS 2022/2023`). Season yang tidak dikenal FotMob akan ditolak (validasi terhadap `selectedSeason` / `allAvailableSeasons`), tidak lagi diam-diam memakai season berjalan.

## Sumber data (FotMob)

Scraper membaca HTML halaman publik FotMob dan mengekstrak JSON `__NEXT_DATA__` (tanpa Selenium/API key):
- Daftar pertandingan: `https://www.fotmob.com/leagues/<fotmob_id>/matches/x/by-round?season=YYYY%2FYYYY` → `fixtures.allMatches`
- Detail match: `https://www.fotmob.com/match/<match_id>` → `content.stats.Periods.All.stats` (`key = expected_goals`), `general.teamColors`, `general.matchTimeUTCDate`, `general.coverageLevel`

Jika FotMob mengubah struktur halaman (mis. `__NEXT_DATA__` hilang atau key berubah), parser di notebook scraper perlu disesuaikan.
