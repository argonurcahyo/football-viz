# Source Workspace Guide

Folder `src/` berisi notebook dan SQL, dibagi per tujuan agar lebih readable.

## Struktur

- `notebooks/football-analysis/`
	- notebook analisis football utama
	- termasuk subfolder `soc/` dan `data-viz/`
- `notebooks/scraping/`
	- notebook scraping untuk football, comics, dan eksperimen lain
- `notebooks/visualization-basics/`
	- notebook dasar visualisasi (matplotlib/plotly)
- `notebooks/learning/`
	- notebook pembelajaran Python/data analysis
- `notebooks/misc-experiments/`
	- eksperimen campuran (geo, diffusion, dll)
- `sql/`
	- query SQL terpisah dari notebook

## Konvensi Penempatan

- Notebook baru: simpan di kategori paling sesuai dalam `src/notebooks/`.
- Query SQL: simpan di `src/sql/`.
- Hindari menaruh file baru langsung di root `src/`.
