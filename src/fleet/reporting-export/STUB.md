# Reporting & Export — Multi-site Fleet Dashboard

## Scope
Cross-site fleet status reports and CSV/PDF export for operations and leadership workflows.

## Features (to be implemented)
- `CrossSiteReportView` — UI for configuring and generating a cross-site fleet report
- Export formats: CSV (tabular fleet status per site), PDF (formatted summary report)
- `POST /api/fleet/reports/export` — backend endpoint that generates and returns the report file

## Dependencies
- Requires aggregation API from `feature/fleet-dashboard-aggregation-api`

## PRD reference
[PRD: Multi-site operators lack a unified fleet visibility dashboard](https://app.dev.notion.com/p/aa8b90bbfd8c4705b715ca90ef098bdd)
