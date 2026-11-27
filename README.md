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
      helm_dir: "./helm-chart/kubernetes-app-nginx"
```

2. for yaml helm and action linting
```bash
jobs:
  # ----------------------------------------------------------------
  # Job 0: Linting
  # ----------------------------------------------------------------
  docker-linting:
    needs: yaml-linting
    uses: admin/reusable-linting/.gitea/workflows/docker-lint.yaml@main
    with:
      app_dir: "app"
      go_ver: "1.26.2"  # check go.mod first
```