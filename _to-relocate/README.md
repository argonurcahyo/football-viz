# _to-relocate

Materi di folder ini **di luar fungsi utama** workspace (football visualization & scraping) dan diparkir agar bisa dipindah utuh ke repo/folder lain. Masing-masing bundel self-contained: `data/` + `notebooks/` (+ `sql/` atau `.img/`).

**Path di notebook dalam bundel ini sengaja tidak diperbaiki** (masih relatif terhadap struktur sebelum reorganisasi) karena akan dipindah lagi. Perbaiki setelah tujuan akhirnya ditentukan.

## Inventaris

### `comics/`
- `data/` — 27 CSV dataset komik (Marvel/DC/Detective Conan/Bleach)
- `notebooks/` — 6 scraper komik (batman, bleach, comic, conan, manga, spiderman)
- `.img/` — cache cover (~290 gambar, ~163 MB, gitignored) — hasil generate ulang scraper, tidak ikut ter-commit

### `ops-admin/`
- `data/` — 11 file BPS/operasional (btp.xlsx, portal_*, insert_*.txt, history)
- `notebooks/` — `tbtp.ipynb`, `portalpub.ipynb`, `kab_kota.ipynb`
- `sql/update_btp.sql` — query update lokasi

Catatan: `portalpub.ipynb` berisi kredensial plaintext (juga ada di riwayat git). Rotasi/hapus sebelum dibagikan. Data operasional di bundel ini juga sensitif — pertimbangkan sebelum memindahkannya ke repo publik.

### `geospatial/`
- `data/` — `kab_kota.xlsx`, `geojson/33.json`
- `notebooks/id_geo.ipynb`

### `learning/`
- `notebooks/py-beginner/` — `data.profiling.ipynb`, `ml.ipynb`, dataset (`datasetml.csv`, `online_retail.xlsx`)
- `notebooks/visualization-basics/` — `matplotlib.ipynb`, `plotly/plotly.ipynb`, `plotly/chloropleth.ipynb`

### `sandbox/`
- `data/` — 11 file eksperimen mentah (na*, fuf*, dogf, bb, zz10, mswap)
- `notebooks/xxx/` — 5 scraper eksperimen (bbros, dogf, fuf, na, zz)
- `notebooks/stablediffusion.ipynb`

## Dependensi lintas-bundel / ke repo utama

- `learning/notebooks/visualization-basics/plotly/plotly.ipynb` membaca `data/na.csv` & `na-actor-list.csv` (sekarang di `sandbox/data/`)
- `ops-admin/notebooks/kab_kota.ipynb` memakai data di `geospatial/data/` dan `ops-admin/data/`
- `notebooks` di bundel ini memakai style `assets/stylesheets/soc_base.mplstyle` yang tetap di repo utama
- Bundel tidak bergantung pada data notebook football di repo utama
