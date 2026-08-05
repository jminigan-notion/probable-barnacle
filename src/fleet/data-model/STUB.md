# Data Model — Multi-site Fleet Dashboard

## Scope
Implement the cross-site data schema needed to support unified fleet visibility.

## New entities / tables
- `Site` — registry of all warehouse/port sites for an operator account
- `FleetStatusSnapshot` — aggregated fleet status per site at a point in time
- `CrossSiteFleetView` — materialized or computed roll-up across all sites for an account
- `IncidentEvent` — incident event type with site reference, used by alert federation

## Key fields (to be finalized in PR)
- `site_id`, `account_id`, `location_label`, `timezone`
- `snapshot_at`, `total_units`, `active_units`, `idle_units`, `error_units`
- `incident_id`, `severity`, `site_id`, `triggered_at`, `resolved_at`

## PRD reference
[PRD: Multi-site operators lack a unified fleet visibility dashboard](https://app.dev.notion.com/p/aa8b90bbfd8c4705b715ca90ef098bdd)
