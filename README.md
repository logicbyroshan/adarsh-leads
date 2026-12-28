# Adarsh Leads — 2027 School Outreach Hub

Interactive CRM dashboard & ranked dataset for the **`for calling (2027)`** school leads list — cleaned, verified, enriched, and scored for calling and sample dispatch.

## What's Included

- **`index.html`** — Standalone, zero-dependency, 5-page web app (works on GitHub Pages, locally via `file://`, and on mobile phones)
- **`for_calling_2027.csv`** — Excel / Google Sheets export sorted by Call Rank `#1` → `#105`
- **`data/leads_2027.json`** — Structured JSON dataset of all 105 enriched school leads

## Key Features

- **Overview Dashboard:** Executive KPIs, pure-CSS funnel/bar charts (*Call Tiers*, *Sample Plan*, *Enrichment Before→After*, *Top Cities*), and **Top 14 Tier 1 Quick-Call Cards**
- **Ranked Call List (`#1` → `#105`):** Searchable, filterable, sortable table with `tel:`, `wa.me/`, and `mailto:` action buttons, copy-to-clipboard, **bulk copy emails / phone numbers**, and printable call sheet view (`Ctrl+P`)
- **Sample Dispatch Board (Kanban):** 5 columns (`Send Physical Sample`, `Follow Up 2025`, `Digital WA First`, `Hold Sample`, `Do Not Send`) with quick status updates
- **Cities & Regions Explorer:** Grouped by verified campus address (not misleading card titles) for planning field visits and bulk couriers
- **Data Cleanup Checklist:** Highlights the `4` Shipping City ≠ Title mismatches, `4` phone issues flagged in comments, `18` duplicate/overlap cards across other Trello lists, `18` still missing email, and `16` still missing website
- **Editable Message Templates:** Customize your WhatsApp & Email outreach templates with `{{school}}`, `{{city}}`, and `{{principal}}` placeholders
- **Local Progress Sync:** Call statuses & notes save automatically in `localStorage` with **Backup JSON Export / Import** to move progress between devices
- **Hash Routing & Shortcuts:** Shareable view URLs (`#overview`, `#leads`, `#samples`, `#regions`, `#cleanup`), `/` to search, `Esc` to close drawers

## Data Snapshot (105 Active Leads)

| Metric | Before Enrichment | After Enrichment |
|---|---:|---:|
| Mobile Numbers | 104 / 105 | **105 / 105** (0 missing) |
| Emails | 47 / 105 | **87 / 105** (+40 found) |
| Real Websites *(excl. Google/YouTube)* | 75 / 105 | **89 / 105** (+14 found) |
| Complete (Mobile + Email + Website) | 39 / 105 | **84 / 105** (+115%) |
| Tier 1 Verified Students | — | **~7,089+** *(12/14 indexed)* |

## Run Locally or on GitHub Pages

- **Locally:** Open `index.html` directly in any browser (no server or install required).
- **GitHub Pages:** Go to **Repository Settings → Pages → Deploy from a branch (`main` / `/root`)**.
