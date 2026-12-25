# Testnet onboarding checklist

A short checklist I use when onboarding to a new public testnet, written
from my Seismic testnet notes (December 2026). It exists because the
first deploy is usually blocked by eligibility and documentation gaps,
not by code.

## Before writing code

- [ ] Read the official testnet page end to end: chain ID, RPC URL,
      explorer, faucet.
- [ ] Check faucet eligibility **before** authorizing any OAuth app:
      some faucets require a minimum GitHub follower count or a
      community role, and only reveal that after sign-in.
- [ ] Note the faucet reward token and cooldown exactly as shown on
      the live page; docs and live pages can disagree.
- [ ] Confirm which RPC the docs recommend today. If two official
      pages list different RPCs, ask in the project's issue tracker
      instead of guessing.
- [ ] Check explorer freshness (latest block age). A stale explorer
      cannot verify balances or transactions.

## First deploy

- [ ] Claim testnet funds only to a wallet you control, and verify the
      address character by character before submitting.
- [ ] Remember testnet balances are chain-specific: test ETH on one
      network cannot pay gas on another, and most testnets have no
      official bridge.
- [ ] Deploy the smallest official example first (for example a
      factory-created token) and record the contract address and
      transaction hash.
- [ ] If a step fails, record the exact error message and where it
      appeared; that is what maintainers need to fix onboarding.

## Reporting problems

- [ ] Search existing issues first to avoid duplicates.
- [ ] Report documentation/faucet/RPC inconsistencies together when
      they are all on the same onboarding path, with dates and URLs.
- [ ] Never include private keys, seed phrases, tokens, or codes in
      issues, commits, or chat.

## After onboarding

- [ ] Re-check the official docs for any announced points, token, or
      allocation program; do not assume one exists.
- [ ] Keep a daily log: balance, transactions, deploys, and what is
      blocking the next step.

— BosBa0 (GitHub CheynaX), Indonesia
