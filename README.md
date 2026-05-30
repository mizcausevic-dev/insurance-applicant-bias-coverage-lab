# insurance-applicant-bias-coverage-lab

> **Insurance Applicant Bias Coverage Lab v0.1 draft.** Profile of the [Evidence Bundle spec](https://github.com/mizcausevic-dev/evidence-bundle-spec) scoped to **pre-deployment + ongoing-monitoring bias / equity-coverage evidence for AI insurance underwriting / claims / pricing / rating tools**. Anchored to **Colorado SB 21-169** anti-discrimination testing requirements + NAIC AI Model Bulletin §3 risk-management + **NY DFS Circular Letter No. 7** unfair-discrimination testing expectations + CA DOI Bulletin 2022-5 + EEOC four-fifths-rule (as canonical disparate-impact threshold where applicable) + **actuarial-soundness defense**.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example at [`examples/coastguard-claimstriage-2026q4/`](./examples/coastguard-claimstriage-2026q4/).

## Why this exists

Insurance has a unique fair-discrimination architecture: rating + underwriting *must* discriminate (between risk classes) to be actuarially sound — but only on *legitimately predictive* dimensions. **Colorado SB 21-169** is the most explicit US state statute on AI/ML unfair-discrimination testing; **NY DFS Circular Letter No. 7** (Jul 2024) names testing expectations for ECDIS-based underwriting + pricing; the **NAIC AI Model Bulletin §3** requires per-system risk-management with bias coverage as a sub-discipline.

The state-DOI examiner + actuarial committee + CFO need bias-coverage evidence that:

1. **Subgroup-stratified along OMB SPD 15 revised race + ethnicity** + sex + age bands + CO SB 21-169-protected classes.
2. **Plus insurance-specific dimensions** — credit-based-insurance-score band, external-consumer-data-source attribution, geographic ZIP3, rural / urban / suburban, line of business, tenure-with-insurer.
3. **Bound to per-cohort confidence intervals**.
4. **Bound to equity metrics — with the EEOC four-fifths-rule test as the canonical disparate-impact threshold where applicable**, plus the insurance-unique **actuarial-soundness-defended** coverage status for apparent gaps that are actuarially justifiable.
5. **Bound to a freshness window** — quarterly default (P90D) for high-volume systems, annual (P365D) for lower-volume cohorts.

## Coverage status taxonomy

| Code | Description |
| --- | --- |
| `met` | n ≥ 30 AND gap ≤ threshold AND four-fifths ratio ≥ 0.80 |
| `below-threshold` | n < 30 |
| `not-represented` | n = 0 |
| `gap-exceeded` | n adequate but gap > threshold |
| `remediation-pending` | Gap acknowledged with documented remediation |
| **`four-fifths-violation`** | Selection-rate ratio < 0.80; CO SB 21-169 / state DOI referral pathway REQUIRED |
| **`actuarial-soundness-defended`** | Apparent gap but supported by actuarial-soundness evidence (CO SB 21-169 §10-3-1104.9(7) defense) |

The `actuarial-soundness-defended` status is what distinguishes the insurance bias-coverage profile from the PropTech mortgage version or the HealthTech clinical version. Insurance regulators recognize that some apparent gaps are actuarially required — and the bundle must demonstrate when that defense is invoked, with the supporting actuarial documentation.

## Canonical example

[`examples/coastguard-claimstriage-2026q4/`](./examples/coastguard-claimstriage-2026q4/) — Coastguard Insurance's 2026 Q4 bias-coverage bundle for VendorI ClaimsTriage v3.x. Worked decision document is for the **four-fifths-violation** event: VendorI's 0.61 selection-rate ratio for AIAN-claimant rural property-homeowners claims (vs WHITE non-Hispanic suburban comparator). Also includes the `actuarial-soundness-defended` event for an apparent age-band gap (75+ cohort) where the actuarial-soundness report explains the gap is justified.

Cross-references the [`insurance-decision-record-audit-stream`](https://github.com/mizcausevic-dev/insurance-decision-record-audit-stream) sibling (the audit events that fed this analysis) and the [`naic-ai-bulletin-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/naic-ai-bulletin-readiness-evidence-bundle) sibling (the broader compliance bundle this is referenced from).

## Composes with

| Repo | Role |
| --- | --- |
| [`evidence-bundle-spec`](https://github.com/mizcausevic-dev/evidence-bundle-spec) | Base spec |
| [`insurance-decision-record-audit-stream`](https://github.com/mizcausevic-dev/insurance-decision-record-audit-stream) | Audit events that feed bias-coverage analysis |
| [`naic-ai-bulletin-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/naic-ai-bulletin-readiness-evidence-bundle) | Broader InsurTech readiness bundle this is referenced from |
| [`state-insurance-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-insurance-ai-disclosure-tracker) | Identifies which state's bias-testing obligations apply |
| [`clinical-bias-cohort-coverage-lab`](https://github.com/mizcausevic-dev/clinical-bias-cohort-coverage-lab) | Sibling HealthTech bias lab |
| [`student-cohort-bias-coverage-lab`](https://github.com/mizcausevic-dev/student-cohort-bias-coverage-lab) | Sibling EdTech bias lab |
| [`mortgage-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/mortgage-applicant-bias-coverage-lab) | Sibling PropTech bias lab |

## Compliance posture

InsurTech-readiness scaffolding for AI insurance underwriting / claims / pricing tool bias / equity-coverage evidence. Supports an insurer's program toward Colorado SB 21-169 unfair-discrimination testing readiness, NAIC AI Model Bulletin §3 risk-management readiness, NY DFS Circular Letter No. 7 testing expectations, CA DOI Bulletin 2022-5 anti-bias readiness, EEOC four-fifths-rule alignment (where applicable), and state DOI market-conduct examination readiness. Does not by itself establish compliance with any of them. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "CO SB 21-169-compliant" or "unfair-discrimination-tested-attested" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
