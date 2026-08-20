---
title: "R4 — Import/Export Feature"
status: proposed
date: 2026-08-20
deciders: [Shankara Selvanaidu]
---

# R4 — Import/Export Feature

## Context and Problem Statement

AllSafe accounts are stored as AES-256-GCM encrypted JSON embedded in a PNG
via LSB steganography. There is currently no way to move accounts between
safes, back them up outside the PNG, or migrate data to/from another password
manager. An import/export mechanism is needed.

## Decision Drivers

- Sensitive data: any exported format must either stay encrypted or carry an
  explicit plaintext warning.
- Portability: users may want to migrate to/from other managers (Bitwarden,
  1Password, etc.).
- Consistency: the app already handles encrypt/decrypt; export should reuse
  `CryptoService` and `Account.toJson`/`fromJson`.

## Considered Options

1. **Encrypted JSON archive** — a password-protected JSON blob (reuses
   `CryptoService`), AllSafe-specific format.
2. **Plain JSON / CSV** — decrypted flat list of accounts; portable to other
   managers; standard CSV matches Bitwarden/1Password export format.
3. **New safe PNG** — export embeds accounts into a second cover image,
   creating another AllSafe safe file.

## Decision Outcome

**Chosen: Option 2 — Plain JSON and/or standard CSV**, behind an explicit
"This file is unencrypted" warning dialog.

Rationale: portability is the primary use case. The encryption layer is the
safe PNG itself; a backup/migration file doesn't need a second crypto layer —
it just needs the user to understand it is plaintext. Import reads the same
format to populate accounts, then the user saves to their existing safe.

## Consequences

- **Good**: works with every major password manager's import; no bespoke
  format to maintain; reuses `Account.toJson`/`fromJson` already in place.
- **Bad**: exported file is sensitive plaintext — UX must block accidental
  leakage (modal warning, no auto-open after export).
- **Neutral**: Option 3 (safe-to-safe copy) remains a future possibility,
  unblocked by this decision.

## Confirmation

Implemented when: export dialog warns of plaintext, file round-trips cleanly
through `Account.fromJson(Account.toJson())`, and import merges without
duplicating existing accounts (matched by `Account.id`).

---

## Visualisation

See [R4-mock.html](R4-mock.html) for screen mockups and the full user flow.

The mockups cover:

1. **Entry point** — `⋮` overflow menu in `AccountListScreen` AppBar exposing Import / Export actions
2. **Export format picker** — dialog to choose JSON (AllSafe native) or CSV (Bitwarden / 1Password / LastPass compatible)
3. **Plaintext warning** — modal blocking accidental export without acknowledgement
4. **Import conflicts** — dialog shown when incoming account IDs clash with existing ones (Skip / Replace / Cancel)
5. **Post-action snackbar** — confirmation of how many accounts were exported or imported
