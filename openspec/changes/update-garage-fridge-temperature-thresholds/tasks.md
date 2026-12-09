# Tasks

## 1. Dashboard Threshold Configuration

- [x] 1.1 Update the "Fridge Temperature" stat panel (`id: 1`) `fieldConfig.defaults.thresholds.steps` in `apps/home/garage-fridge/app/dashboard.yaml` to `[{color: "red", value: null}, {color: "yellow", value: 31}, {color: "green", value: 34}, {color: "yellow", value: 40}, {color: "red", value: 45}]` and verify all five ascending steps match the `garage-fridge-dashboard` spec.
- [x] 1.2 Update the "Freezer Temperature" stat panel (`id: 2`) `fieldConfig.defaults.thresholds.steps` in `apps/home/garage-fridge/app/dashboard.yaml` to `[{color: "green", value: null}, {color: "yellow", value: 10}, {color: "red", value: 15}]`, increment the embedded dashboard JSON `"version"` from `4` to `5`, and verify all three ascending steps match the `garage-fridge-dashboard` spec.

## 2. Manifest & JSON Validation

- [x] 2.1 Validate `apps/home/garage-fridge/app/dashboard.yaml` outer YAML syntax, embedded `garage-fridge-temperature.json` JSON syntax, and Kustomize build output (`kubectl kustomize apps/home/garage-fridge/app`), verifying zero parse errors and confirming Panels `3`, `4`, `5`, and `6` are unchanged.

## Workflow follow-up

- Commit and push `apps/home/garage-fridge/app/dashboard.yaml`, run `flux reconcile kustomization garage-fridge --with-source`, and verify the updated Fridge and Freezer stat card colors in Grafana.
- Archive the completed OpenSpec change with `openspec archive update-garage-fridge-temperature-thresholds`.
