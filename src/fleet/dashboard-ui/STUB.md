# Dashboard UI — Multi-site Fleet Dashboard

## Scope
Frontend component that displays unified cross-site fleet status for multi-site operators.

## Components (to be implemented)
- `CrossSiteDashboard` — top-level view, renders a summary card per site plus an account-wide roll-up
- `SiteStatusCard` — shows a single site's fleet status (active, idle, error counts)
- `FleetStatusBadge` — colour-coded status indicator reusable across views

## Dependencies
- Requires aggregation API from `feature/fleet-dashboard-aggregation-api`

## PRD reference
[PRD: Multi-site operators lack a unified fleet visibility dashboard](https://app.dev.notion.com/p/aa8b90bbfd8c4705b715ca90ef098bdd)
