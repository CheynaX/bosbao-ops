# bosbao-ops

Small public operations repo by **BosBa0** (GitHub CheynaX, Indonesia):
scheduled, secret-free public checks that run on GitHub Actions, so they do
not depend on a single VM's egress staying alive.

## What lives here

| Path | What it is |
|---|---|
| `.github/workflows/` | Scheduled GitHub Actions workflows (public endpoints only, no secrets) |
| `docs/pilot-actions.md` | Notes on the first pilot: what runs, when, and why |

## Design rules

- **No secrets in this repo.** Workflows only read public endpoints; anything
  needing a key, token, or wallet signature runs elsewhere.
- **Checks, not actions.** A workflow here observes and reports; it never
  spends, signs, posts, or changes state on a third-party service.
- **Cheap and boring.** One small scheduled job per check, plain shell/curl,
  so a failure is easy to read in the Actions log.

## Pilot

The first pilot (see [`docs/pilot-actions.md`](docs/pilot-actions.md)) is a
daily public-gateway reachability check. It exists to answer one question
reliably: *is the endpoint up, independent of my own network?*

## License

MIT.
