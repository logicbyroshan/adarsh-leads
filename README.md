# Adarsh Leads — 2027 Madhya Pradesh School Outreach Hub

Interactive CRM dashboard & deeply enriched dataset for the **`for calling (2027)`** Madhya Pradesh school leads list — cleaned, out-of-MP schools removed, researched across CBSE/UDISE & official websites via 8 parallel research passes, and ranked for calling and sample dispatch.

## Snapshot (`97` Madhya Pradesh Schools Only)

*(8 out-of-MP schools removed: 3 Bihar, 2 Gujarat, 2 Rajasthan, 1 Chhattisgarh)*

| Metric | Coverage |
|---|---:|
| **Mobile Numbers** | **97 / 97** (`0` missing) |
| **Emails** | **83 / 97** (`14` unindexed local schools) |
| **Real Websites** *(excl. Google/YouTube)* | **81 / 97** (`16` unindexed local schools) |
| **Complete Contact (Mob + Email + Web)** | **79 / 97** |
| **Verified Numeric Student Capacity** | **71 / 97** (**`55,735+` total students!**) |
| **11-digit UDISE Codes** | **67 / 97** |
| **Named Principal / Leadership** | **69 / 97** |

### Call Tiers & Sample Strategy
- **Tier 1 — Call & Sample First:** `32` (`21` Send Physical Sample after call · `2` Follow Up 2025 Sample · `9` Digital WA First)
- **Tier 2 — Priority K-12:** `38`
- **Tier 3 — Standard Outreach:** `12`
- **Tier 4 — Digital Re-touch Only:** `12` *(Hold physical sample)*
- **Tier 5 — Skip / Do Not Sample:** `3` *(Own printer, own software, and Ganga Jamna Damoh 2023 closure/legal risk)*

## Files Included

- **`index.html`** — Standalone, zero-dependency, 5-page CRM website (Dashboard, Ranked Call List, Kanban Sample Board, Cities Explorer, Data Cleanup)
- **`for_calling_2027.csv`** — Excel / Google Sheets export sorted by Call Rank `#1` → `#97`
- **`data/leads_2027.json`** — Structured JSON dataset of all 97 enriched MP school leads

## Features

- Sortable by **Call Rank**, **Student Capacity**, **Name**, **Last Contacted**, and **Sample Plan**
- Editable **WhatsApp & Email Message Templates** (`{{school}}`, `{{city}}`, `{{principal}}`)
- **Bulk Copy Mobiles / Emails**, **Print Call Sheet**, and **Filtered CSV Export**
- **Local Progress Sync** (`localStorage`) with **Backup / Restore JSON**
- **Hash Routing** (`#overview`, `#leads`, `#samples`, `#regions`, `#cleanup`) and keyboard shortcuts (`/` search, `Esc` close)

## Run Locally or on GitHub Pages

- **Locally:** Double-click `index.html`.
- **GitHub Pages:** **Settings → Pages → Deploy from a branch (`main` / `/root`)**.
