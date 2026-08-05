# Aggregation API — Multi-site Fleet Dashboard

## Scope
Backend API endpoints that fetch and aggregate fleet status across all sites for an account.

## Endpoints (to be implemented)
- `GET /api/fleet/cross-site-status` — returns aggregated status across all sites for the authenticated account
- `GET /api/fleet/sites` — returns list of sites for the account
- `GET /api/fleet/sites/:site_id/status` — returns fleet status for a single site (feeds drill-down)

## Dependencies
- Requires data model from `feature/fleet-dashboard-data-model`

## PRD reference
[PRD: Multi-site operators lack a unified fleet visibility dashboard](https://app.dev.notion.com/p/aa8b90bbfd8c4705b715ca90ef098bdd)
