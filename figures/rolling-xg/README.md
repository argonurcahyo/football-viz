# figures/rolling-xg

Output rolling xG (tahap 3) dari notebook `src/2-processing/rolling-xg/`. Disusun per **tema** lalu per jenis output; nama file di `pl-light/` dan `pl-dark/` sama persis.

```text
figures/rolling-xg/
  pl-light/                         # tema Premier League light (config/themes.json → pl-light)
    per-season/
      epl_2020_2021.png … epl_2026_2027.png    # xg_rolling.ipynb (2026_2027 ongoing)
    multiseason/
      epl_multiseason_2020_2027_story_1.png    # 1080×1920 (IG story)
      epl_multiseason_2020_2027_story_2.png
      epl_multiseason_2020_2027_post_1.png     # 1080×1350 (IG post carousel)
      epl_multiseason_2020_2027_post_2.png
  pl-dark/                          # tema Premier League dark — struktur & nama file sama
    per-season/epl_2020_2021.png … epl_2026_2027.png
    multiseason/epl_multiseason_2020_2027_{story,post}_{1,2}.png
  legacy/                           # arsip multi-season/tutorial lama, tidak dipakai pipeline aktif
    brighton_rolling.png
    bundesliga_xg_rolling.png
    epl_xg_rolling.png
    eredivisie_xg_rolling.png
    laliga_xg_rolling.png
    ligue1_xg_rolling.png
    serie_a_xg_rolling.png
```

## Cara render

- Tema aktif EPL di `config/leagues.json` → `epl.theme = "pl-light"`; output masuk `pl-light/`.
- Varian dark: tambahkan `-p THEME_OVERRIDE pl-dark` → otomatis masuk `pl-dark/` (nama file tanpa sufiks).
- `OUTPUT_SUFFIX` (opsional) menambah sufiks nama file untuk percobaan/preview tanpa menimpa file utama.

```bash
# dari src/2-processing/rolling-xg
papermill xg_rolling.ipynb out.ipynb -p SEASON 2026/2027
papermill xg_rolling.ipynb out_dark.ipynb -p SEASON 2026/2027 -p THEME_OVERRIDE pl-dark
papermill xg_rolling_multiseason.ipynb out_ms.ipynb
papermill xg_rolling_multiseason.ipynb out_ms_dark.ipynb -p THEME_OVERRIDE pl-dark
```

## Isi visual

- **per-season**: rolling 10 gameweek, sumbu Y seragam 0–4, tick `GW` seragam untuk semua kartu (`GW1/GW19/GW38` untuk season 38 match, `GW1/GW8/GW15` untuk 2026/27 yang baru 15 match), shaded + garis putus-putus `partial avg`, pill `Ongoing season` + kalender progres untuk `2026_2027`, kartu `How to read` + `Source: FotMob match xG` di slot kosong.
- **multiseason**: 30 klub (2 halaman × 15 klub), rolling kontinu antar season berurutan, gap musim tanpa klub berlabel `relegated` / `not in PL`, rolling reset setelah gap; catatan `*26/27 ongoing`.
- Font Premier Sans diunduh otomatis ke `assets/fonts/` (gitignored); token warna/spacing ada di `config/themes.json`.
