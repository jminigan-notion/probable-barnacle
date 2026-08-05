# Incident Alert Federation — Multi-site Fleet Dashboard

## Scope
Surface and route incident alerts from any site into the unified fleet dashboard view.

## Components (to be implemented)
- `AlertFeed` — live or polled list of active incidents across all sites, shown in the dashboard
- `IncidentBanner` — inline warning shown on a `SiteStatusCard` when that site has an active incident
- `GET /api/fleet/incidents` — backend endpoint returning active incidents across sites for an account

## Dependencies
- Requires aggregation API from `feature/fleet-dashboard-aggregation-api`
- Requires `IncidentEvent` data model from `feature/fleet-dashboard-data-model`

## PRD reference
[PRD: Multi-site operators lack a unified fleet visibility dashboard](https://app.dev.notion.com/p/aa8b90bbfd8c4705b715ca90ef098bdd)
