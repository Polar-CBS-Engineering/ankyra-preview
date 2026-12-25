# Pilot v2 fontları

- Kaynak: Google Fonts (`fonts.googleapis.com/css2` → `fonts.gstatic.com`), 2026-12-24, geliştirici onayıyla indirildi.
- Lisans: SIL Open Font License 1.1 (altı aile). Kendi sunucuda barındırılır (PERF-06, ADR-0005).
- Alt küme: her aile için `latin` + `latin-ext` (iki dosya birlikte ğ Ğ ş Ş ı İ ç Ç ö Ö ü Ü kapsar; doğrulandı).
- Aileler: Archivo (wdth 62–125, wght 100–900), Overpass (wght 100–900), Instrument Sans (wdth 75–100, wght 400–700),
  Newsreader (opsz 6–72, wght 200–800), Atkinson Hyperlegible Next (wght 200–800), Schibsted Grotesk (wght 400–900).
- `font-face.txt`: hazır `@font-face` kuralları. `liste.json`: dosya ↔ kaynak adresi.
- Ok işaretleri (← →) latin alt kümesinde yok; ok gerekiyorsa satır içi SVG kullanılır.
