# Proposal

## Why

The Garage Fridge & Temperature Grafana dashboard currently renders sub-freezing refrigerator temperatures (`< 32 °F`) in passive blue instead of alerting when fridge contents risk freezing, while the freezer warning thresholds (`12 °F` yellow / `18 °F` red) trigger later than desired. Updating both stat panels gives immediate yellow early-warning feedback near freezing (`31–34 °F`) for the fridge and `10–15 °F` for the freezer, with red critical alerting beyond those bounds.

## What Changes

- Update the **Fridge Temperature** stat panel (`id: 1`, `fahrenheit`) background color thresholds from `blue (< 32 °F) / green (32–40 °F) / yellow (40–45 °F) / red (≥ 45 °F)` to two-sided warning and critical bands: **red** (`< 31 °F`), **yellow** (`31 °F` to `< 34 °F`), **green** (`34 °F` to `< 40 °F`), **yellow** (`40 °F` to `< 45 °F`), and **red** (`≥ 45 °F`).
- Update the **Freezer Temperature** stat panel (`id: 2`, `fahrenheit`) background color thresholds from `green (< 12 °F) / yellow (12–18 °F) / red (≥ 18 °F)` to: **green** (`< 10 °F`), **yellow** (`10 °F` to `< 15 °F`), and **red** (`≥ 15 °F`).
- Preserve Fahrenheit (`°F`) units and leave the **Garage Ambient Temperature**, **Time Since Last Reading**, **Temperature History**, and **Recent Readings** panels unchanged.

## Capabilities

### New Capabilities
- `garage-fridge-dashboard`: Grafana dashboard stat-card threshold and status visualization behavior for garage refrigerator and freezer temperature monitoring.

### Modified Capabilities
<!-- None: no existing specs exist yet. -->

## Impact

- **Manifests**: `apps/home/garage-fridge/app/dashboard.yaml` (`ConfigMap` `grafana-dashboard-garage-fridge` in namespace `home`, embedded JSON `garage-fridge-temperature.json`).
- **Runtime / GitOps**: Flux Kustomization `garage-fridge` reconciles the updated `ConfigMap`, and Grafana's dashboard sidecar (`grafana_dashboard: "1"`) reloads the dashboard automatically; no database schema, datasource, or sensor changes.
