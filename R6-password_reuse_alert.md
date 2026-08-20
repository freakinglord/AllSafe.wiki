---
title: "R6 — Password Reuse Alert"
status: proposed
date: 2026-08-20
deciders: [Shankara Selvanaidu]
---

# R6 — Password Reuse Alert

## Context and Problem Statement

AllSafe stores multiple accounts but has no mechanism to detect when the same password
is used across different accounts. Password reuse is a primary attack vector (credential
stuffing); the app is in the best position to detect it because it holds all accounts
in memory when unlocked.

## Decision Drivers

- Security: surface reuse without waiting for a breach.
- Non-intrusive: an alert on every keystroke would be irritating; timing matters.
- Minimal scope: detection lives entirely in `SafeState` — no new service needed.

## Considered Options

1. **Alert on save** — when saving an account, compare its password against all other
   accounts; show a warning snackbar/dialog if a duplicate is found.
2. **Inline indicator** — passive icon on each account row in `AccountListScreen` when
   that account shares a password with another.
3. **Reuse report / scan** — dedicated screen listing all password groups with reuse.

## Decision Outcome

**Chosen: Option 2 — Inline indicator** on account rows in `AccountListScreen`.

Rationale: Option 1 interrupts the save flow and may be dismissed and forgotten. Option 3
requires a new screen — speculative overhead. An inline indicator (warning icon on the row)
is always visible while browsing accounts, non-blocking, and trivially implemented by a
`Set<String>` frequency scan over `SafeState.accounts` on every rebuild.

Option 1 (alert on save) is a natural complement and can be layered on later without
architectural change.

## Consequences

- **Good**: always-visible, zero-interaction signal; detection logic is a 3-line pass over
  `accounts` in `AccountListScreen`; no new state or service required.
- **Bad**: users may habituate and ignore the icon — pairing with a save-time nudge
  (Option 1) would reinforce it.
- **Neutral**: password comparison is plaintext equality on already-decrypted strings in
  memory; no additional crypto surface.

## Confirmation

Implemented when: an account row shows a warning indicator if and only if its password
matches at least one other account in the same safe; indicator disappears after the
password is changed to a unique value and the account is saved.

## Unit Tests

### `findReusedIds(accounts)`
- `findReusedIds([])` → empty set
- `findReusedIds([single account])` → empty set
- `findReusedIds([a, b])` where `a.password != b.password` → empty set
- `findReusedIds([a, b])` where `a.password == b.password` → `{a.id, b.id}`
- `findReusedIds([a, b, c])` where only `a.password == c.password` → `{a.id, c.id}`; `b.id` not included
- After updating `a.password` to a unique value → `a.id` no longer in result

---

## Visualisation

See [R6-mock.html](R6-mock.html) for screen mockups and the full user flow.

The mockups cover:

1. **Reuse indicators** — account list with amber `⚠` on rows sharing a password
2. **Detail warning** — amber banner "This password is also used in Netflix" on account detail
3. **Edit to fix** — inline amber note below password field prompting to generate a new one
4. **Reuse resolved** — list with no indicators after password changed; confirmation snackbar
