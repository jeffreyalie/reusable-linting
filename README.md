# Usage

## On client repo

1. for go linting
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

2. for yaml helm and action linting
```bash
jobs:
  # ----------------------------------------------------------------
  # Job 0: Linting
  # ----------------------------------------------------------------
  go-linting:
    needs: yaml-linting
    uses: admin/reusable-linting/.gitea/workflows/docker-lint.yaml@main
    with:
      APP_DIR:
      GO_VER: "1.26.2"  # check go.mod first
```