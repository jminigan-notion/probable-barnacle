# Site Drill-down — Multi-site Fleet Dashboard

## Scope
Navigation and detail view allowing users to drill down from the aggregated dashboard to a single site's fleet status.

## Components (to be implemented)
- `SiteDetailView` — full-page view for one site's fleet status, accessible from `CrossSiteDashboard`
- Routing: `/fleet/dashboard` → `/fleet/sites/:site_id`
- Back-navigation: breadcrumb or back button returning to the cross-site dashboard

## Dependencies
- Requires dashboard UI from `feature/fleet-dashboard-ui`
- Reuses site-level status endpoint from `feature/fleet-dashboard-aggregation-api`

## PRD reference
[PRD: Multi-site operators lack a unified fleet visibility dashboard](https://app.dev.notion.com/p/aa8b90bbfd8c4705b715ca90ef098bdd)
