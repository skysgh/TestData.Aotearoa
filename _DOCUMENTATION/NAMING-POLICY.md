# Naming Policy — Deltas on Base

> **Status:** Phase 2B foundation. Test-data work is paused per ADR-017 §"Scope split and pause". This document records the model to use when work resumes; it does not need to be acted on now.

## Rule

`TestData.Base` owns **every** named cultural pool (Anglo, Chinese, Indian, Arabic, Spanish, French, Italian, Slavic, Vietnamese, Korean, Japanese, Māori, Samoan, Tongan, Yoruba, Akan, Amharic, Persian, Turkish, Greek, …) and a **default global mixture** that already includes a diaspora slice of each.

National/regional overlays — including this repo — own **delta weight vectors** that are applied on top of the Base mixture and renormalised. Overlays do **not** own pools.

## Why this replaces the earlier "tier owns the pool" idea

The earlier framing said Māori names lived here because Māori is single-nation-resident. That model has two problems:

1. It silently denies diaspora. Even a "cosmopolitan default" population should include a small Māori slice (and a small Yoruba slice, and so on) because diaspora is real.
2. It makes the question "which tier owns culture X" arbitrary at the boundary (Pasifika, Roma, Kurdish, …) — every such case becomes a judgement call.

Putting all pools in Base and letting overlays only adjust *weights* removes both problems. Base is always usable standalone; overlays compose; new cultures don't require migration.

## Pool granularity

One file per *pool* (or per pool × form, e.g. `anglo.given.female.yml`). Not one file per name entry. Realistic pool depths (~800–2,000 given names, ~2,000–8,000 surnames per culture) would create ~80k–240k tiny files across Base if authored per-entry; YAML structural overhead would dwarf the payload and review value would be near zero.

The "one file per record" rule continues to apply to *structured* records (Person, Persona, Profile, Relationship, Place, Group, Establishment, Enrolment) — those have per-record review value.

## Overlay shape (illustrative, for Phase 2B)

```yaml
# TestData.Aotearoa/DATA/Mixtures/aotearoa-overlay.yml
overlay:
  key: aotearoa
  title: Aotearoa New Zealand bias
  base-mixture-ref: base:default-global
  deltas:                       # added to base weights, then renormalised
    maori:    +0.16
    samoan:   +0.04
    tongan:   +0.02
    anglo:    +0.10             # NZ Anglo over-represented vs global default
  surname-frequency-ref: base:anglo-nz-frequency-table
```

## Composition

Scenarios choose Base alone, or Base + one or more overlays at configurable strengths:

- `base:default-global` — cosmopolitan default.
- `base:default-global + aotearoa:aotearoa @ 1.0` — NZ-shaped.
- `base:default-global + france:france @ 0.7 + france:maghrebi @ 0.3` — Paris-suburb-shaped.

Strength is a multiplier on the overlay's deltas, not a replacement of Base. Base is always present as the diaspora floor.

## Pasifika

In Phase 2B, Pasifika pools live in Base alongside every other pool. Aotearoa's overlay weights them up for the NZ context. If a future Pacific-focused consumer appears, it gets its own overlay file — no pool migration needed.

## What this repo owns when work resumes

- Delta weight vector(s) for NZ population shape.
- NZ place hierarchy (regions, districts, settlements, sites) as structured records.
- NZ-specific reference data that does not generalise (e.g. NZ ethnicity categorisation conventions, iwi affiliations).
- NZ-specific authored anchor records that the demo corpus references.

It does **not** own:

- Name pools of any kind (those live in Base).
- Domain-specific records (those live in Tier 3 overlays such as `TestData.Paideia`).
