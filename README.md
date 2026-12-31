# Thomas’ Skillbook

Private draft until owner approval. Static HTML/CSS/JavaScript, no build step.

- `data/content.json`: common bilingual portfolio data, research and public CV.
- Portfolios: id, name and description (en/fr), inception (YYYY-MM-DD), benchmark, return and benchmarkReturn (percentage values, e.g. 2.5), history [{date, portfolio, benchmark}] (same base), holdings [{name,weight}], reports.
- Research and reports: date, title, category, summary (en/fr), pdf {en,fr} relative paths. Newest first.
- Never upload the original CV, raw XML, private contact details or credentials.
- No analytics script until a real Umami site ID and privacy configuration are approved.
- HTML noindex is not access control and does not cover PDF files.
- Draft uses custom compact CSS and native SVG charts; Bootstrap and Chart.js are not currently installed.
- Before launch: confirm strategies, contents, public CV PDFs, dedicated contact address, methodology and privacy; enable Pages on main / root, HTTPS, and test.

## Private markets

The bilingual `#private-markets` route reads `privateMarkets` from `data/content.json`. Update `asOf` only after checking the data. Each region has a bilingual `name` and `indicators` array. Use `metric` = `pe` or `vc` for the two activity columns; multiple observations may appear in one cell. Separate `benchmarks` contain labelled market-wide reference indicators. Observations use numeric `value`, bilingual `unit` and `period`, `source` (`name`, original HTTPS `url`), `scope`, `decimals`, and optional `signed`, `change` and bilingual `changeBasis`. Keep reference periods and scopes explicit; use null for unavailable observations. `reports` and `analyses` use the existing research publication schema and relative PDF paths. Never publish placeholder PDF links or simulated results as actual fund performance.
