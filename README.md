# employment-ai-incident-card-profile

> **Employment AI Incident Card Profile v0.1 draft.** Profile of the AI Incident Card spec scoped to **employment-AI consumer-harm events** — EEOC charge filings, state civil-rights agency filings, NYC LL 144 audit-failure findings, ADA accommodation-denial complaints, IL 820 ILCS 42 violations, MD HB 1202 facial-recognition violations, CO SB 24-205 consequential-decision violations, OFCCP federal-contractor findings, and class-action plaintiff filings. Provides the severity / event_type / regulator-referral / outside-counsel-engagement taxonomy an employer's General Counsel + Chief People Officer + outside employment counsel expect when an AI employment tool is implicated.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example at [`examples/momentumhr-female-senior-eng-incident.json`](./examples/momentumhr-female-senior-eng-incident.json).

## Event type taxonomy

13 event types covering federal EEO + ADA + state employment-AI + NYC LL 144 audit-failure + IL + MD + CO + OFCCP + EEOC charge + state civil-rights charge + class-action + third-party vendor control failure + data breach with AI component.

## Severity scale

| Code | Description |
| --- | --- |
| **S1-low** | Single-candidate single-issue; remediated within 30 days; no regulator notification |
| **S2-moderate** | Pattern < 100 OR single material economic impact; state civil-rights agency notification recommended |
| **S3-serious** | Pattern 100–1000 OR four-fifths violation OR NYC LL 144 audit failure OR ADA pattern; EEOC + state civil-rights agency notification REQUIRED |
| **S4-critical** | Pattern > 1000 OR cross-state OR class-action filed OR DOJ Civil Rights engagement; multi-agency referral evaluation REQUIRED |

## Regulator referral pathways

7 pathways with evaluation-state tracking (filed / scheduled / evaluation-pending / evaluated-not-applicable / evaluated-not-required): `eeoc-notification` · `state-civil-rights-agency-notification` · `nyc-dcwp-notification` · `ofccp-notification` · `doj-civil-rights-referral` · `ada-rehabilitation-act-503-doj-referral` · `ag-state-attorney-general-referral`. Each evaluation records destination + timestamp + reason (audit trail showing every pathway considered, none silently skipped).

## Canonical example

[`examples/momentumhr-female-senior-eng-incident.json`](./examples/momentumhr-female-senior-eng-incident.json) — MomentumHR Inc.'s S3-serious NYC LL 144 audit-failure: VendorE HireAssess v2.x four-fifths violation for female senior-engineering candidates (0.71 selection-rate ratio vs male 40+ comparator), 287 candidates affected across NY/CT/NJ. EEOC + 3 state civil-rights agencies + NYC DCWP notifications all filed. OFCCP evaluation pending federal-contractor-status determination. DOJ + state AGs evaluated and recorded as not-required with reasons. Outside counsel (Seyfarth Shaw LLP) engaged. Cross-references the [`employment-decision-record-audit-stream`](https://github.com/mizcausevic-dev/employment-decision-record-audit-stream) sibling AND the [`employment-candidate-bias-coverage-lab`](https://github.com/mizcausevic-dev/employment-candidate-bias-coverage-lab) sibling via shared bundle ID + NYC LL 144 audit ID.

## Composes with

| Repo | Role |
| --- | --- |
| [`employment-decision-record-audit-stream`](https://github.com/mizcausevic-dev/employment-decision-record-audit-stream) | Source of `linked_audit_stream_event_ids` |
| [`employment-candidate-bias-coverage-lab`](https://github.com/mizcausevic-dev/employment-candidate-bias-coverage-lab) | Source of `linked_bias_coverage_bundle_id` + `linked_nyc_ll_144_audit_id` |
| [`eeoc-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/eeoc-readiness-evidence-bundle) | Broader EEOC readiness bundle the incident becomes part of |
| [`state-employment-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-employment-ai-disclosure-tracker) | Determines which jurisdiction's referral pathway applies |
| [`medical-adverse-event-incident-card`](https://github.com/mizcausevic-dev/medical-adverse-event-incident-card) | Sibling HealthTech Incident Card |
| [`ai-student-record-incident-card-profile`](https://github.com/mizcausevic-dev/ai-student-record-incident-card-profile) | Sibling EdTech Incident Card |
| [`title-chain-evidence-incident-card-profile`](https://github.com/mizcausevic-dev/title-chain-evidence-incident-card-profile) | Sibling PropTech Incident Card |
| [`unfair-discrimination-incident-card-profile`](https://github.com/mizcausevic-dev/unfair-discrimination-incident-card-profile) | Sibling InsurTech Incident Card |

## Compliance posture

HR-Tech-readiness scaffolding for the Incident Card record an employer maintains for AI-implicating consumer-harm events. Supports an employer's program toward EEOC investigation readiness, NYC DCWP audit-failure response readiness, state civil-rights agency notification readiness, OFCCP federal-contractor finding readiness, and class-action defense preparation. Does not by itself establish compliance with any statute. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "EEOC-compliant" or "NYC-LL-144-attested" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
