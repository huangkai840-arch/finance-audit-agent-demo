# Finance Audit Agent Demo

A demo AI-agent workflow by **Kai Huang** that turns a messy expense spreadsheet into an audit dashboard.

## What it does

- 📥 Takes a messy 183-row expense spreadsheet (`messy_expenses_2026Q4.csv`) as input
- 🧹 Cleans and normalizes inconsistent entries (dates, amounts, categories, duplicates)
- 🚩 Flags anomalies — unusual amounts, duplicates, missing fields, and out-of-policy items
- 📊 Produces an audit dashboard summarizing findings for human review

## Design principles

- **Synthetic data only** — the dataset in this repo is fully synthetic; no real financial or personal data is used.
- **Anomaly flagging, not auto-judgment** — the agent surfaces items worth checking and explains why each was flagged.
- **Verification focus** — every flagged item is traceable back to its source row so a human reviewer can verify before acting.

## Dataset

`messy_expenses_2026Q4.csv` — 183 rows of synthetic Q4 2026 expense records with intentionally messy formatting and planted anomalies for testing the audit workflow.
