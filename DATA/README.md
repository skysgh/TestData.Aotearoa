# DATA

The synthetic data for this repository.

Layout:

```
DATA/
  ReferenceData/         One file per distribution or taxonomy.
  {Schema}/              One folder per schema/table.
    {record-slug}.yml    One file per record.
```

Schemas expected in this national overlay (added as records are migrated):

- `ReferenceData/` — NZ-specific pools (e.g. `RF_NamesMaori.yml`) and
  NZ-specific mixtures (e.g. `RF_PersonNameMix_NZ.yml`).
- `Places/` — NZ regions, districts, settlements, sites.
- `Establishments/` — NZ-specific establishment records (if any remain
  national rather than domain-specific).

Records in this repo may reference records in `TestData.Base` by slug.
`TestData.Base` must never reference records in this repo.
