# full-stack-screenshot-testing

A skill for rendering frontend pages backed by a **real backend** (real DB, real business logic, zero mocks) and capturing screenshots from a single Go test.

## Install

```bash
npx skills add sunfmin/full-stack-screenshot-testing
```

## What it does

Your Go test becomes the sole orchestrator:

```
Go Test (single binary)
 ├── Real DB          ← testcontainers or local Postgres
 ├── Real API Server  ← httptest.Server with actual handlers
 ├── SPA File Server  ← serves pre-built frontend (console/dist/)
 └── Rod Browser      ← headless Chromium → screenshots to disk
```

No dev server startup. No MSW. No mocks. One command, real data, real screenshots.

## Iteration loop

```
1. Edit frontend code
2. pnpm build              (~1.5s)
3. go test -tags screenshot (~27s for 6 pages)
4. Review screenshots
5. goto 1
```

## Requirements

- Go 1.21+
- `github.com/go-rod/rod` (auto-downloads Chromium on first run)
- Pre-built frontend (`pnpm build`)
- PostgreSQL (local or testcontainers)

## License

MIT
