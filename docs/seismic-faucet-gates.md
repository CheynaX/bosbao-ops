# Seismic testnet faucet gates (verified live)

Notes from onboarding to the Seismic public testnet (chain ID 5124) as a new
developer, re-verified on the live faucet pages on 2026-12-26.

## Two official faucets, same drip

Both official faucets drip **10 SUSDC once every 24 hours**, but they gate on
different identities:

| Faucet | Sign-in | Eligibility |
| --- | --- | --- |
| faucet.seismictest.net | GitHub (read-only) | GitHub account with **>10 followers** (11 minimum) |
| community-faucet.seismictest.net | Discord (read-only) | Seismic Discord member holding a **Magnitude role of at least 1** |

Practical points that are easy to miss:

- The GitHub gate is strictly greater than 10, so 10 followers is not enough.
- Magnitude roles are granted manually by the team (Fridays, based on
  contribution), not automatically on join; a fresh member starts at
  Magnitude 0 with only the Verified role.
- Test ETH on other chains (Sepolia, Base Sepolia, Arbitrum Sepolia) does
  not pay gas on Seismic, and there is no official bridge. The faucet is
  the only official funding path for a new wallet.
- Until one gate opens, a new wallet shows 0 balance and no transactions on
  the explorer, and contract deploys (e.g. SRC20 via the official factory)
  cannot start.

## What worked while waiting

- File concrete onboarding inconsistencies upstream instead of asking for
  tokens (see SeismicSystems/seismic#463).
- Keep one small, real contribution per day: a docs fix, a checklist, or a
  technical answer. Consistency is what role systems like Magnitude reward.

*Testnet only. Token, points, and allocation for Seismic are not officially
announced.*
