# Data Directory Guide

`data/` hanya berisi dataset football:

- `football/` — seluruh data football
  - `soc/` — event/stat umum (touches, shots, xg, warna tim, dll)
  - `shots/` — data shot-level
  - `teams/` — metadata & warna tim
  - `xg/` — dataset xG lintas liga per musim
  - `world-cup/` — data Piala Dunia (`WC.xlsx`, `wc22_*.xlsx`)
  - `epl_2223.csv`, `epl_matches_2223.csv`

Catatan:
- Hindari menaruh file baru langsung di root `data/`; pilih subfolder `football/` yang sesuai.
- Data non-football ada di `_to-relocate/<domain>/data/`.
