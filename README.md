# Infosys – Company Intelligence Dashboard & Website
Stage-X Space | Data Analyst Practical Assessment | Job Code 12638

**Live website:** <paste deployed URL here>
**GitHub repository:** <paste GitHub link here>

## What this project does
Collects public information about Infosys Limited, processes it with Python (and optionally the Claude API),
stores it as a structured dataset, and shows it in an interactive company-intelligence website and dashboard.

Pipeline: scrape (requests + BeautifulSoup) → extract fields from bios (Claude API with a grounding check, or regex fallback)
→ clean / de-duplicate / validate / list missing data → store (CSV, JSON, SQLite, Excel) → website + dashboard.

## Folder structure
| Path | Contents |
|---|---|
| `Infosys_Company_Intelligence.ipynb` | Full pipeline notebook (scraping, AI extraction, cleaning, storage, charts) |
| `data/` | CSV per table, `infosys_dataset.json`, `infosys.db` (SQLite), `Infosys_Dataset.xlsx`, `raw_snapshot.json` (offline fallback) |
| `website/index.html` | Website (navigation, About, Leadership, Network, embedded dashboard, Data & Method) |
| `website/dashboard.html` | 5-page interactive dashboard (Company Overview, Leadership, Subsidiaries & Partners, Global Presence, Data Quality) laid out like a Power BI report (HTML + SVG, not built in Power BI) |
| `screenshots/` | 9 screenshots: 5 dashboard pages, website home, leadership profile, network, mobile |
| `Infosys_Submission_Document.docx` | Submission write-up: scraping process, AI tools, challenges, links |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Infosys_Company_Intelligence.ipynb   # run from this folder, top to bottom
# optional: export ANTHROPIC_API_KEY=...  to use Claude for field extraction
```
The notebook tries the live infosys.com pages first and logs `mode=live` or `mode=snapshot` per section
(see `data/infosys_collection_log.csv`). It then rewrites `data/` and refreshes the data embedded in `website/*.html`.

Open `website/index.html` in a browser, or deploy the `website/` folder to GitHub Pages / Netlify / Vercel.

## Data notes
- Leadership data comes from the official infosys.com Board and Executive Committee pages.
- Individual LinkedIn profile URLs were not verifiable from public sources, so they are left blank; each profile links to a LinkedIn search instead.
- Shareholding (quarter ended 30 Sep 2026) comes from Upstox and Trendlyne, which cite the BSE/NSE filing. Named holders are single-source; verify before relying on them.
- Infosys has no CTO or COO on its current Executive Committee; this is shown, not filled with a guess.
