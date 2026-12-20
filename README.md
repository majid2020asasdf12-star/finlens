# FinLens: Transaction Intelligence

## About (English)

**The problem:** Finance teams need a quick way to see where money goes and which transactions need a second look.

**What I built:** A browser dashboard: import a CSV of transactions, filter by date, status and category, and see transactions flagged for review (high amount, failed, duplicate ID). Data never leaves the browser.

**Tools:** HTML, CSS, JavaScript

**Result:** CSV import and export work on phone and desktop. Demo data only.

**How to run:** Open `index.html` in a browser.

> Built with the help of AI tools. I reviewed the code, ran the tests and checked the numbers myself.

---

## Details

### FinLens — Transaction Intelligence

An Arabic-first, local-first financial transaction explorer and risk-review dashboard. Built with vanilla HTML, CSS and JavaScript; no dependencies or server required.

## Run
Open `index.html` in a modern browser, or publish this folder using GitHub Pages. No API key is required.

## Features
- 720 deterministic synthetic transactions, clearly identified as demonstration data.
- CSV / TSV import (UTF-8), column matching, validation, quality counters, and sample download.
- Date/status/category filters, transaction search, pagination and details.
- Financial metrics, temporal chart and category distribution.
- Configurable rule-based review for high absolute amounts, failed transactions and duplicate IDs.
- Filtered CSV export with protection for formula-like text fields.

## Data contract
Required fields: `date`, `amount`. Optional: `transaction_id`, `status`, `category`, `channel`, `customer_id`. Column matching is editable. Dates accept ISO, YYYY/MM/DD or DD/MM/YYYY. Amounts must represent SAR, with decimal dot and optional grouped thousands; no currency conversion. Known statuses map to completed, pending or failed; other statuses become unknown. Duplicate IDs are retained. Invalid date/amount or inconsistent-width rows are excluded and counted.

Net completed volume is the signed sum of completed amounts; the category chart uses absolute completed amounts. Success rate uses known statuses only. Review rules are heuristics, not fraud predictions or a verified compliance system.

Data remains in browser memory and resets on reload. No external network calls, no backend, no persistent storage. Use synthetic or appropriately anonymized data for portfolio publication. This prototype is not production banking software.
