# Usage

## On client repo

1.  For yaml helm and action linting
```bash
jobs:
  # ----------------------------------------------------------------
  # Job 0.0: Linting
  # ----------------------------------------------------------------
  yaml-linting:
    uses: admin/reusable-linting/.gitea/workflows/lint.yaml@main
    with:
      HELM_CHART_PATH: "./helm-chart"
```

2. For go linting
```bash
jobs:
  # ----------------------------------------------------------------
  # Job 0: Linting
  # ----------------------------------------------------------------
  go-linting:
    needs: yaml-linting
    uses: admin/reusable-linting/.gitea/workflows/go_lint.yaml@main
    with:
      APP_DIR:
      GO_VER: "1.26.2"  # check go.mod first
```