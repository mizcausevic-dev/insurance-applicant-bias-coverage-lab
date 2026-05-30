# Changelog

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- 4 subgroup taxonomies (OMB SPD 15 race+ethnicity, sex, age band, CO SB 21-169 protected classes).
- 6 insurance-specific additional dimensions (credit-based-insurance-score band, ECDIS source attribution, ZIP3, rural/urban/suburban, line of business, tenure).
- 9 required metrics including the insurance-specific `actuarial-soundness-attestation-per-subgroup` + `ecdis-input-attribution-per-subgroup`.
- 7-status coverage taxonomy with both **four-fifths-violation** and **actuarial-soundness-defended** statuses — the latter is the insurance-unique state.
- Quarterly + annual freshness windows.
- Audit-stream emission conventions including `insurance_bias_coverage.actuarial_soundness_defended` event kind.
- Canonical example: Coastguard Insurance Q4 2026 — VendorI ClaimsTriage v3.x four-fifths-violation for AIAN-claimant rural property claims + actuarial-soundness-defended event for AGE_BAND:75+ cohort.

### Not yet

- Underwriting-only example (Q4 example is claims-triage).
- Pricing-only example.
- CO SB 21-169 §10-3-1104.9(7) actuarial-soundness-defense template (planned).
