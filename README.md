# HarborMaster apps

The built-in app catalog source for
[HarborMaster](https://github.com/goharbormaster/harbormaster).

This repository is included as a git submodule at `scripts/apps` in the
HarborMaster checkout - `apps.yaml` there is the single source of truth for
the catalog entries (`apps/builtin/**` is generated from it and gitignored in
the main repository).

| File | Purpose |
|---|---|
| `apps.yaml` | Catalog entries: Helm apps, CNI/CRI/LB components, OIDC providers, each with fields, defaults, icon URL and README |
| `app_template.yaml` | Fully commented starting point for a new catalog entry |

## Generate the catalog

From a HarborMaster checkout (submodule initialized):

```bash
go run ./cmd/tools/makebuiltinapps          # apps/builtin/**
go run ./cmd/tools/makebuiltinapps -check   # fail on drift
```

## Validate

CI (`.github/workflows/validate.yml`) parses `apps.yaml` and fails on
duplicate or missing app ids/names. The full catalog validation runs in the
HarborMaster repository (`internal/apps/catalog_test.go`).

Licensed under Apache-2.0 - see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
