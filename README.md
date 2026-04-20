# Multi-Domain Data Visualization Workspace

Project ini awalnya fokus ke football visualization, tetapi sekarang isinya juga mencakup:
- scraping data football dan non-football
- eksplorasi data geospasial
- dataset dan notebook komik
- notebook pembelajaran Python/visualisasi
- file SQL dan data operasional/admin

Tujuan reorganisasi ini adalah membuat struktur lebih jelas: file mana untuk apa, dan area mana yang aman dipakai ulang.

## Struktur Utama

```text
football-viz/
  assets/                 # style assets (matplotlib style, dll)
  data/                   # seluruh dataset (sudah dipisah per domain)
    football/             # dataset football
      soc/                # event/stat football umum
      shots/              # data shot-level
      teams/              # metadata tim
      xg/                 # dataset xG lintas liga
    comics/               # dataset komik
    geospatial/           # data geografi (geojson, kab_kota)
    world-cup/            # dataset World Cup
    ops-admin/            # file operasional/admin (insert/update/history)
    xxx/                  # sandbox data mentah sementara
  figures/                # output visualisasi
    soc/
    xg_rolling/
    misc/                 # output non-kategori (mis. output.png)
  src/                    # notebook dan query SQL
    notebooks/
      football-analysis/  # notebook analisis football (soc, data-viz, statsbomb)
      scraping/           # notebook scraping (football, comics, lainnya)
      visualization-basics/ # notebook matplotlib/plotly basic
      learning/           # notebook pembelajaran Python
      misc-experiments/   # eksperimen terpisah (geo, diffusion, dsb)
    sql/
      update_btp.sql      # query SQL yang sebelumnya ada di src root
```

## Mapping Lokasi Lama -> Baru

### Notebook dan SQL
- `src/soc/*` -> `src/notebooks/football-analysis/soc/*`
- `src/data-viz/*` -> `src/notebooks/football-analysis/data-viz/*`
- `src/statsbomb.ipynb` -> `src/notebooks/football-analysis/statsbomb.ipynb`
- `src/tbtp.ipynb` -> `src/notebooks/football-analysis/tbtp.ipynb`
- `src/plotly/*` -> `src/notebooks/visualization-basics/plotly/*`
- `src/matplotlib.ipynb` -> `src/notebooks/visualization-basics/matplotlib.ipynb`
- `src/py-beginner/*` -> `src/notebooks/learning/py-beginner/*`
- `src/scraper/*` -> `src/notebooks/scraping/scraper/*`
- `src/id_geo.ipynb` -> `src/notebooks/misc-experiments/id_geo.ipynb`
- `src/stablediffusion.ipynb` -> `src/notebooks/misc-experiments/stablediffusion.ipynb`
- `src/update btp.sql` -> `src/sql/update_btp.sql`

### Data
- `data/soc/*` -> `data/football/soc/*`
- `data/shots/*` -> `data/football/shots/*`
- `data/teams/*` -> `data/football/teams/*`
- `data/xg/*` -> `data/football/xg/*`
- `data/epl_2223.csv` -> `data/football/epl_2223.csv`
- `data/epl_matches_2223.csv` -> `data/football/epl_matches_2223.csv`
- `data/geojson/*` -> `data/geospatial/geojson/*`
- `data/kab_kota.xlsx` -> `data/geospatial/kab_kota.xlsx`
- `data/WC.xlsx` + `data/wc22_*.xlsx` -> `data/world-cup/*`
- file admin/insert/update/history (`insert_*.txt`, `tbtp*.xlsx`, dll) -> `data/ops-admin/*`

## Catatan Penting
- Banyak notebook lama kemungkinan masih memakai path relatif lama. Jika ada error file not found, update path ke struktur baru di atas.
- Folder `data/xxx` tetap dibiarkan sebagai area eksperimen/sandbox.
- Untuk output visualisasi baru, disarankan simpan di `figures/<domain>/` agar rapi.

## Rekomendasi Workflow
1. Simpan data mentah ke `data/<domain>/`.
2. Kerjakan analisis di `src/notebooks/<kategori>/`.
3. Simpan figure final ke `figures/<kategori>/`.
4. Simpan query SQL di `src/sql/`.

## Quick Start (opsional)
- Buka notebook dari folder `src/notebooks/` sesuai domain.
- Pastikan dependency notebook terpasang (pandas, matplotlib, seaborn, plotly, dll).
- Jalankan notebook dan sesuaikan path data jika masih ada referensi lama.
