# assets/fonts

Font **Premier Sans** (Premier League / Monotype) diunduh otomatis oleh notebook rolling-xg saat tema `pl` dipakai (lihat `ensure_pl_fonts()` di `src/2-processing/rolling-xg/xg_rolling.ipynb`).

- Sumber resmi (disajikan oleh situs premierleague.com):
  - `https://www.premierleague.com/resources/v1.60.4/fonts/PremierLeagueW01-Regular.ttf`
  - `https://www.premierleague.com/resources/v1.60.4/fonts/PremierLeagueW01-Bold.ttf`
- Disimpan lokal sebagai `PremierLeague.ttf` dan `PremierLeagueBold.ttf` (nama family di-patch agar terbaca matplotlib).
- File `*.ttf` **tidak di-commit** (lihat `.gitignore`) karena font proprietary Monotype; jangan redistribusikan file fontnya.
- Fallback bila unduhan gagal: Arial (`Adjusted Arial Fallback` di situs PL).
