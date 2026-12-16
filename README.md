# Football Data Visualization & Acquisition Workspace

Workspace ini fokus pada dua hal saja:
- **visualisasi data football** (notebook analisis di `src/notebooks/football-analysis/`)
- **akuisisi/scraping data football** (notebook scraper di `src/notebooks/scraping/`)

Materi di luar dua fungsi itu (komik, admin BPS, geospatial, pembelajaran Python, sandbox) sudah diparkir di `_to-relocate/` — lihat `_to-relocate/README.md`.

## Struktur

```text
football-viz/
  assets/
    stylesheets/soc_base.mplstyle   # style matplotlib untuk semua figure football
  data/
    README.md
    football/
      soc/          # data event/stat football umum (touches, xg, shots, dll)
      shots/        # data shot-level
      teams/        # metadata tim & warna
      xg/           # dataset xG lintas liga
      world-cup/    # data Piala Dunia (WC.xlsx, wc22_*.xlsx)
      epl_2223.csv
      epl_matches_2223.csv
  figures/
    soc/            # figure hasil notebook soc/data-viz
    xg_rolling/     # figure rolling xG
    world-cup/      # figure World Cup (wc22_players_market_value.png)
  src/
    README.md
    notebooks/
      football-analysis/
        soc/        # notebook analisis Socrated/event data
        data-viz/   # notebook heatmap, xG rolling, xG-xGA, lollipop
        statsbomb.ipynb
      scraping/     # scraper football (fotmob, whoscored, transfermarkt, WC, dll)
  _to-relocate/     # materi non-football, siap dipindah ke repo/folder lain
```

## Konvensi Path

Path di notebook selalu relatif terhadap **folder notebook itu sendiri**:

| Lokasi notebook | Prefix ke root repo |
|---|---|
| `src/notebooks/scraping/*.ipynb` | `../../../` |
| `src/notebooks/football-analysis/*.ipynb` | `../../../` |
| `src/notebooks/football-analysis/soc/*.ipynb` | `../../../../` |
| `src/notebooks/football-analysis/data-viz/*.ipynb` | `../../../../` |

Contoh: dari `soc/` membaca data `data/football/soc/epl_xg.csv` → `../../../../data/football/soc/epl_xg.csv`.
Jika notebook dipindah, sesuaikan prefix-nya.

## Mapping Lokasi Lama -> Baru

- `data/world-cup/*` → `data/football/world-cup/*`
- `figures/misc/output.png` → `figures/world-cup/wc22_players_market_value.png`
- `src/notebooks/scraping/scraper/football/*` → `src/notebooks/scraping/*`
- `src/notebooks/football-analysis/tbtp.ipynb` → `_to-relocate/ops-admin/notebooks/`
- `src/notebooks/scraping/scraper/kab_kota.ipynb` & `portalpub.ipynb` → `_to-relocate/ops-admin/notebooks/`
- `src/sql/update_btp.sql` → `_to-relocate/ops-admin/sql/`
- `data/{comics,ops-admin,geospatial,xxx}/*`, `figures/soc` tidak berubah; data non-football lainnya ikut ke `_to-relocate/`.

## Catatan

- Notebook di `_to-relocate/` **sengaja tidak diperbaiki path-nya** karena akan dipindah lagi.
- Sel scratch di `src/notebooks/scraping/fotmob_xg_scraper.ipynb` yang menulis ke `data/...csv` (hasil scrape satu kali) masih memakai path lama dan tidak diubah; arahkan ke `data/football/xg/` bila dipakai ulang.
- `src/notebooks/scraping/transfermarkt_wc22.ipynb` sebelumnya menyimpan JSON yang tidak valid (kutip tak ter-escape di beberapa sel); sudah diperbaiki saat reorganisasi.

## Workflow

1. Simpan data mentah football di `data/football/<kategori>/`.
2. Kerjakan analisis di `src/notebooks/football-analysis/`, scraping di `src/notebooks/scraping/`.
3. Simpan figure final ke `figures/<kategori>/`.
4. Jangan menambah file non-football di pohon utama; letakkan di `_to-relocate/` sampai dipindah.
