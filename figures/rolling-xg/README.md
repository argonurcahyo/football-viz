# figures/rolling-xg

Output rolling xG (tahap 3) dari notebook `src/2-processing/rolling-xg/`. Disusun per **tema** lalu per jenis output; nama file di tema light dan dark sama persis.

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
  laliga-light/                     # tema LaLiga light (config/themes.json → laliga-light)
    per-season/
      laliga_2020_2021.png … laliga_2026_2027.png
    multiseason/
      laliga_multiseason_2020_2027_story_1.png
      laliga_multiseason_2020_2027_story_2.png
      laliga_multiseason_2020_2027_post_1.png
      laliga_multiseason_2020_2027_post_2.png
  laliga-dark/                      # tema LaLiga dark — struktur & nama file sama
    per-season/laliga_2020_2021.png … laliga_2026_2027.png
    multiseason/laliga_multiseason_2020_2027_{story,post}_{1,2}.png
  serie-a-light/                    # tema Serie A light (config/themes.json → serie-a-light)
    per-season/serie-a_2020_2021.png … serie-a_2026_2027.png
    multiseason/serie-a_multiseason_2020_2027_{story,post}_{1,2}.png
  serie-a-dark/                     # tema Serie A dark — struktur & nama file sama
    per-season/serie-a_2020_2021.png … serie-a_2026_2027.png
    multiseason/serie-a_multiseason_2020_2027_{story,post}_{1,2}.png
  bundesliga-light/                 # tema Bundesliga light (config/themes.json → bundesliga-light)
    per-season/bundesliga_2020_2021.png … bundesliga_2026_2027.png
    multiseason/bundesliga_multiseason_2020_2027_{story,post}_{1,2}.png
  bundesliga-dark/                  # tema Bundesliga dark — struktur & nama file sama
    per-season/bundesliga_2020_2021.png … bundesliga_2026_2027.png
    multiseason/bundesliga_multiseason_2020_2027_{story,post}_{1,2}.png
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

- Tema aktif liga di `config/leagues.json` → `theme` (`epl.theme = "pl-light"`, `laliga.theme = "laliga-light"`, `serie-a.theme = "serie-a-light"`, `bundesliga.theme = "bundesliga-light"`); output masuk folder tema tersebut.
- Varian dark: tambahkan `-p THEME_OVERRIDE <slug>-dark` (`pl-dark`, `laliga-dark`, `serie-a-dark`, `bundesliga-dark`) → otomatis masuk folder dark (nama file tanpa sufiks).
- `OUTPUT_SUFFIX` (opsional) menambah sufiks nama file untuk percobaan/preview tanpa menimpa file utama.
- Multiseason LaLiga memakai grid 3×6 (`-p NCOLS 3 -p NROWS 6`): 31 klub → 2 halaman (18 + 13 klub); lebar kolom sama dengan EPL agar label musim tidak sempit. EPL (30 klub), Serie A (29 klub), Bundesliga (27 klub) memakai default 3×5 → 2 halaman.

```bash
# dari src/2-processing/rolling-xg
papermill xg_rolling.ipynb out.ipynb -p LEAGUE laliga -p SEASON 2026/2027
papermill xg_rolling.ipynb out_dark.ipynb -p LEAGUE laliga -p SEASON 2026/2027 -p THEME_OVERRIDE laliga-dark
papermill xg_rolling_multiseason.ipynb out_ms.ipynb -p LEAGUE laliga -p NCOLS 3 -p NROWS 6
papermill xg_rolling_multiseason.ipynb out_ms_dark.ipynb -p LEAGUE laliga -p NCOLS 3 -p NROWS 6 -p THEME_OVERRIDE laliga-dark
```

## Isi visual

- **per-season**: rolling 10 gameweek, sumbu Y seragam 0–4, tick `GW` seragam untuk semua kartu (mis. `GW1/GW19/GW38` untuk 38 match per tim, `GW1/GW9/GW17` untuk 2026/27 yang sudah 16–17 match per tim), shaded + garis putus-putus `partial avg`, pill `Ongoing season` + kalender progres untuk `2026_2027`, kartu `How to read` + `Source: FotMob match xG` di slot kosong.
- **multiseason**: rolling kontinu antar season berurutan, gap musim tanpa klub berlabel `relegated` / `not in <liga>`, rolling reset setelah gap; catatan `*26/27 ongoing`.
- Font proprietary/open brand diunduh otomatis ke `assets/fonts/` (gitignored): Premier Sans (PL), LaLiga Text + LaLiga Headline, Poppins + Bai Jamjuree (Serie A), DFL Web + DFL Display (Bundesliga, WOFF dikonversi TTF). Token warna/spacing ada di `config/themes.json`.
