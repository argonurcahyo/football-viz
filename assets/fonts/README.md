# assets/fonts

Font brand diunduh otomatis oleh notebook rolling-xg saat tema liga dipakai. File font proprietary **tidak di-commit** (lihat `.gitignore`).

## Premier League (`font_source: "pl"`)

Font **Premier Sans** (Premier League / Monotype) diunduh otomatis oleh tema `pl-light` / `pl-dark`:

- `https://www.premierleague.com/resources/v1.60.4/fonts/PremierLeagueW01-Regular.ttf`
- `https://www.premierleague.com/resources/v1.60.4/fonts/PremierLeagueW01-Bold.ttf`

Disimpan lokal sebagai `PremierLeague.ttf` dan `PremierLeagueBold.ttf` (nama family di-patch agar terbaca matplotlib).

## LaLiga (`font_source: "laliga"`)

Font resmi **LaLiga Text** & **LaLiga Headline** diunduh otomatis oleh tema `laliga-light` / `laliga-dark` dari `https://assets.laliga.com/assets/public/fonts/`:

- `LALIGAText-Regular.otf` → `LaLigaText-Regular.otf` (family `LaLiga Text`)
- `LALIGAText-Bold.otf` → `LaLigaText-Bold.otf` (family `LaLiga Text Bold`)
- `LALIGAHeadlineVF.ttf` → `LaLigaHeadline.ttf` (variable font di-instance ke `wght=700`, family `LaLiga Headline`)

Font diunduh lokal saat pertama kali dipakai, lalu didaftarkan ke matplotlib. Jangan redistribusikan file fontnya.
