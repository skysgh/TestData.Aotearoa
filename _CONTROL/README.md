# _CONTROL

Scripts and tooling for this repository.

Examples (as they are added):

- Generation helpers (sampling, CP-SAT cluster fitting).
- Validation scripts (slug uniqueness, reference integrity, schema conformance).
- Migration helpers (moving records between tiers/repos).

Scripts here must be idempotent and must not write outside `DATA/` and the
caller-specified output directory.
