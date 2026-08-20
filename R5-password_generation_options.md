---
title: "R5 — Password Generation Options"
status: proposed
date: 2026-08-20
deciders: [Shankara Selvanaidu]
---

# R5 — Password Generation Options

## Context and Problem Statement

AllSafe has no configurable password generation. Users cannot control character sets
(special characters, alphanumeric-only) or length, forcing them to either accept whatever
default is provided or manually craft passwords — undermining the utility of a password
manager.

## Decision Drivers

- Security: generated passwords should be strong by default; options should not allow
  trivially weak configurations without explicit user intent.
- Usability: most users only need a handful of knobs — character set and length.
- Consistency: password gen logic is self-contained; no dependency on external libs needed.

## Considered Options

1. **Checkboxes + length slider** — inline controls on the password field: checkboxes for
   uppercase, lowercase, digits, special characters; a length slider/input (8–64).
2. **Presets only** — weak/medium/strong preset buttons with fixed character sets and lengths.
3. **Full policy screen** — separate settings screen for password policy with per-account
   overrides.

## Decision Outcome

**Chosen: Option 1 — Checkboxes + length slider**, inline on the password generation UI.

Rationale: covers all common use cases with minimal surface area. Presets (Option 2) hide
control without meaningfully reducing complexity. A full policy screen (Option 3) is
speculative overhead — YAGNI until users ask for per-account policies.

## Consequences

- **Good**: direct user control over the two most-requested dimensions (character set,
  length); reuses the existing password generation function with a config parameter.
- **Bad**: defaults must be carefully chosen — all boxes checked, length 16 — so opt-out is
  safer than opt-in.
- **Neutral**: minimum-length validation (e.g. ≥ 8) needed to prevent trivially weak output.

## Confirmation

Implemented when: generated password respects all selected checkboxes and the chosen
length; at least one character class must remain checked (UI enforces this); round-trip
through account save preserves the password unchanged.

## Unit Tests

### `PasswordGenerator.generate(config)`
- `generate(length: 16, upper, lower, digits, special)` → result length == 16
- `generate(length: 8, ...)` → result length == 8
- `generate(upper: true, lower: false, digits: false, special: false)` → all chars in `A–Z`
- `generate(special: false)` → result contains no characters from special-char set
- `generate(upper, lower, digits, special all true)` → result contains ≥ 1 char from each set
- Two calls with identical config → results differ (randomness)
- `generate(length: 16, upper: false, lower: false, digits: false, special: false)` → throws `ArgumentError` (zero sets)

---

## Visualisation

See [R5-mock.html](R5-mock.html) for screen mockups and the full user flow.

The mockups cover:

1. **Account edit — before** — password field with `✦` generate button
2. **Options sheet** — checkboxes (Uppercase, Lowercase, Digits, Special) + length slider
3. **Password generated** — filled field + confirmation snackbar
4. **Validation guard** — all types unchecked triggers inline error; GENERATE button disabled
