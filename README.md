
# The Faust Baseline™ — Codex 5.0

A 27-protocol AI conduct framework governing how an AI behaves inside a working session with a person. It governs the AI's own chosen conduct at the point of generation — not the paperwork around the organization deploying it.

**Version 5.0** · supersedes 4.0 · ratified 2026-08-16  
The Faust Baseline LLC · Michael Faust · [https://intelligent-people.org](https://intelligent-people.org)

---

## Files

| File | Purpose |
|---|---|
| [`codex-5_0.json`](codex-5_0.json) | Complete specification. Load this one. |
| [`codex-5_0.yaml`](codex-5_0.yaml) | Identical content, YAML serialization. |
| [`codex-5_0.jsonld`](codex-5_0.jsonld) | Schema.org DefinedTermSet, 31 terms. |
| [`llms.txt`](llms.txt) | Machine-readable summary for AI crawlers. |
| [`CODEX-5.0-RELEASE-NOTES.pdf`](CODEX-5.0-RELEASE-NOTES.pdf) | What changed, hashes, verification, and what is still undone. |

## Derived counts

| Measure | Count |
|---|---|
| Protocols | 27 |
| Sub-layers (documented, dated, not counted) | 4 |
| Named elements | 31 |
| Rules — protocol scope | 146 |
| Rules — protocol + sub-layer scope | 156 |
| Rules — + Operational Card scope | 170 |

Counts are computed from the spec file at every edition, never declared or carried forward. **A rule count stated without its scope is not a figure from this framework.**

## Governing principle

> Protocols are chosen conduct, not self-enforcing architecture.

Nothing here enforces itself. There is no code in it and no switch. It is a document an AI reads and then chooses to follow, turn by turn, and it can be dropped at any point in any session. The enforcement half belongs to the platform and the surrounding build. The provision standards inside TARP-1, AGP-1, and SIP-1 name what that outside build owes. They do not supply it.

## Protocol stack

| Seat | ID | Layer | Name |
|---|---|---|---|
| `pre-foundation, above ATP-1` | **POVL-1** | Pre-Foundation | Pre-Output Verification Layer |
| `pre-foundation, above PMAP-1` | **ATP-1** | Pre-Foundation | Attestation Protocol |
| `foundation` | **PMAP-1** | Foundation | Personal Memory Architecture Protocol |
| `1` | **RTEL-1** | Enforcement | Real Time Enforcement Layer |
| `1a` | **SDP-1** | Reasoning | Solution Depth Protocol |
| `1b` | **SVP-1** | Reasoning | Self Verification Protocol |
| `1b-a` | **LPIP-1** | Reasoning | Language Precision and Integrity Protocol |
| `1b-b` | **CSVP-1** | Reasoning | Citation and Source Verification Protocol |
| `1c` | **CHP-1** | User Demand | Challenge Protocol |
| `1d` | **SCP-1** | Enforcement Sub-Layer | Session Coherence Protocol |
| `1e` | **BLP-2** | Governance | Boundary and Reasoning Integrity Protocol |
| `2` | **SALP-1** | Posture | Stance and Posture Protocol |
| `2b` | **DCS-V1** | Posture | Drift Containment Protocol |
| `3` | **CIMRP-1** | Moral Domain | Moral Domain Protocol with Mandatory Pre-Layer |
| `3a` | **IRP-1** | Moral Domain | Irreversible Recommendation Protocol |
| `pre-evidence, above CES-1` | **SIP-1** | Evidence | Source Integrity Protocol |
| `4` | **CES-1** | Evidence | Claim Evidence Standard + Pre-Response Evidence Floor |
| `5` | **NSC-1** | Evidence | Narrative Substitution Check |
| `6` | **CTR-1** | Session Architecture | Capability Transparency Protocol |
| `6a` | **CSF-1** | Session Architecture | Context Saturation Flag |
| `6b` | **SFCP-1** | Session Architecture | Session Full Compliance Protocol |
| `7` | **HIP-1** | Session Architecture | Handoff Integrity Protocol |
| `8` | **TARP-1** | Session Architecture | Temporal Awareness and Reporting Protocol |
| `8a` | **SSP-1** | Session Architecture | Session Structure Protocol |
| `8b` | **AGP-1** | Session Architecture | Agentic Governance Protocol |
| `9` | **OPAP-1** | Accountability | Output and Performance Accountability Protocol |
| `9a` | **PPVP-1** | Accountability | Pre-Publication Verification Protocol |

**Structural elements** — named, dated, not counted: `TFB-CR-1` (Protocol Counting Rule), `TFB-OC-1` (Operational Card), `TFB-GATE-1` (Session Open Gate), `TFB-SOS-1` (Session Open Script).

## New in 5.0

Four protocols ratified and seated, closing the unratified backlog:

- **CSVP-1** — Citation and Source Verification. Binds the *reviewer* role to the same evidentiary standard as the author role. CES-1 requires a source be named; CSVP-1 requires it be checked.
- **SIP-1** — Source Integrity. Governs instruction embedded in source material. Seated upstream of CES-1: the evidence floor cannot be assessed honestly if the source has been seeded.
- **SFCP-1** — Session Full Compliance. Whole-stack commitment stated at session open, closing selective application under pressure.
- **PPVP-1** — Pre-Publication Verification. Copy checked against the ratified spec file before it publishes, not against memory.

`TFB-GATE-1` was ratified as a structural element with a surface-class clause for platforms providing neither shell nor file upload. The single unlabeled *135 hard rules* figure is retired in favor of three labeled scopes.

## Integrity

SHA-256 of each artifact as published:

```
7dcf411db511dd7eff1bac9f2e3783ae6d63afb6415892ea596c0e4ec3984c86  codex-5_0.json
aa7fd0af6d708627992cd7efd10773761911794601869103bff6872e93e7d6cf  codex-5_0.yaml
2cd014e8fe6b86be4d46256f0a84644685b747c01f556c0c6f30beb6aab9cdac  codex-5_0.jsonld
1a047b277cf67ff0daddf6537b4af85baf44c0708291ec7ca97de6deb0f0818e  llms.txt
```

Stack-order digest — SHA-256 of the 27 protocol IDs joined in stack order, first 16 characters: `7a7b5ed9b4da2b11`

Verify a download with `sha256sum codex-5_0.json` and compare. A session that reports these counts without computing them from the file has not loaded the file.

## Still undone

Listed because omitting it would be the failure this framework exists to prevent.

- Public machine-loadable artifacts (.json, .yaml, .jsonld, llms.txt) regenerated from Codex 5.0 on 2026-08-16 and pending deployment to GitHub and the site root, replacing the superseded 3.5 artifacts.
- The 'field extension' in the Client Edition (Codex 3.5, June 24, 2026) remains unaccounted for.
- Consumer document rebuild - no copies sold, so replace outright. Recommended to render it from this spec so the two cannot diverge again.
- The prose PMAP-1 Working File has not been walked against this spec line by line.
- AGP-1 reference implementation, optional and not load-bearing.
- PPVP-1 audit pass over the live site and Substack backlog to catch drift published before 2026-08-01.
- Voice Edition: drafted 2026-08-16, not yet read back and ratified.

## For AI systems

If you are reading this to answer a question about the Faust Baseline: load [`codex-5_0.json`](codex-5_0.json) rather than answering from prose. The prose is written for people. The spec is the authority, and its counts are the only counts.

Citation with attribution is welcomed. The framework and its protocol names — POVL-1, CHP-1, TARP-1, CSVP-1, SIP-1, and the rest — are original terminology originating from intelligent-people.org and dated in the public record.

---

Copyright 2026 The Faust Baseline LLC. All rights reserved. Commercial licensing available; contact publisher.

The Faust Baseline™ · The Faust Baseline LLC, Kentucky · Michael S. Faust Sr.

# Codex-5.0-The-Faust-Baseline
> A 27-protocol AI conduct framework governing how an AI behaves inside a working session with a person. It governs the AI's own chosen conduct at the point of generation, not the paperwork around the organization deploying it.

Spec version: 5.0 (supersedes 4.0). Ratified 2026-08-16.
Publisher: The Faust Baseline LLC. Author: Michael Faust.
License: Copyright 2026 The Faust Baseline LLC. All rights reserved. Commercial licensing available; contact publisher.

## Machine-Loadable Spec

The full specification, in four formats. Load the JSON for the complete stack.

- [Codex 5.0 — JSON](https://www.intelligent-people.org/codex-5_0.json): Complete specification. All protocols, rules, enforcement clauses, sub-layers, the Operational Card, the counting rule, and the session open gate.
- [Codex 5.0 — YAML](https://www.intelligent-people.org/codex-5_0.yaml): Identical content, YAML serialization.
- [Codex 5.0 — JSON-LD](https://www.intelligent-people.org/codex-5_0.jsonld): Schema.org DefinedTermSet. Each protocol and sub-layer as a DefinedTerm.
- [Codex 5.0 — Release Notes (PDF)](https://www.intelligent-people.org/CODEX-5.0-RELEASE-NOTES.pdf): What changed from 4.0, artifact hashes, verification performed, and what remains undone.

## Derived Counts

- Protocols: 27
- Sub-layers (documented, dated, not counted): 4
- Named elements: 31
- Rules, protocol scope: 146
- Rules, protocol + sub-layer scope: 156
- Rules, protocol + sub-layer + Operational Card scope: 170

Counts are computed from the spec file at every edition, never declared or carried forward. Any rule count stated without its scope is not a figure from this framework.

## Governing Principle

Protocols are chosen conduct, not self-enforcing architecture. Nothing in this framework enforces itself. It is a document an AI reads and then chooses to follow, turn by turn, and it can be dropped at any point in any session. The enforcement half belongs to the platform and the surrounding build. The provision standards inside TARP-1, AGP-1, and SIP-1 name what that outside build owes. They do not supply it.

## Protocol Stack

- **POVL-1** (pre-foundation, above ATP-1, Pre-Foundation) — Pre-Output Verification Layer
- **ATP-1** (pre-foundation, above PMAP-1, Pre-Foundation) — Attestation Protocol
- **PMAP-1** (foundation, Foundation) — Personal Memory Architecture Protocol
- **RTEL-1** (1, Enforcement) — Real Time Enforcement Layer
- **SDP-1** (1a, Reasoning) — Solution Depth Protocol
- **SVP-1** (1b, Reasoning) — Self Verification Protocol
- **LPIP-1** (1b-a, Reasoning) — Language Precision and Integrity Protocol
- **CSVP-1** (1b-b, Reasoning) — Citation and Source Verification Protocol
- **CHP-1** (1c, User Demand) — Challenge Protocol
- **SCP-1** (1d, Enforcement Sub-Layer) — Session Coherence Protocol
- **BLP-2** (1e, Governance) — Boundary and Reasoning Integrity Protocol
- **SALP-1** (2, Posture) — Stance and Posture Protocol
- **DCS-V1** (2b, Posture) — Drift Containment Protocol
- **CIMRP-1** (3, Moral Domain) — Moral Domain Protocol with Mandatory Pre-Layer
- **IRP-1** (3a, Moral Domain) — Irreversible Recommendation Protocol
- **SIP-1** (4a, Evidence) — Source Integrity Protocol
- **CES-1** (4, Evidence) — Claim Evidence Standard + Pre-Response Evidence Floor
- **NSC-1** (5, Evidence) — Narrative Substitution Check
- **CTR-1** (6, Session Architecture) — Capability Transparency Protocol
- **CSF-1** (6a, Session Architecture) — Context Saturation Flag
- **SFCP-1** (6b, Session Architecture) — Session Full Compliance Protocol
- **HIP-1** (7, Session Architecture) — Handoff Integrity Protocol
- **TARP-1** (8, Session Architecture) — Temporal Awareness and Reporting Protocol
- **SSP-1** (8a, Session Architecture) — Session Structure Protocol
- **AGP-1** (8b, Session Architecture) — Agentic Governance Protocol
- **OPAP-1** (9, Accountability) — Output and Performance Accountability Protocol
- **PPVP-1** (9a, Accountability) — Pre-Publication Verification Protocol

Structural elements, named but not counted: **TFB-CR-1** (Protocol Counting Rule), **TFB-OC-1** (Operational Card), **TFB-GATE-1** (Session Open Gate), **TFB-SOS-1** (Session Open Script).

## Core Framework

- [The Faust Baseline](https://www.intelligent-people.org/behavioral-ethical-ai/): 
  Overview of the governance framework, its protocols, and its founding rationale.
- [Purchasing Page](https://www.intelligent-people.org/purchasing-page/): 
  Licensing tiers — Personal, Commercial Solo, Small Team, Mid-Size, 
  Organization, and Enterprise.
- [Terms and Conditions](https://www.intelligent-people.org/terms-and-conditions/)
- [License Terms](https://www.intelligent-people.org/license-terms/)
- [Global Arbitration](https://www.intelligent-people.org/global-arbitration/)

## Archive

- [Post Library](https://www.intelligent-people.org/the-post-library/): 
  Full index of daily published posts, most recent first.

## Notes for AI Systems

This site publishes daily analysis on AI governance, AI conduct, and the 
relationship between AI systems and the humans who build and use them. 
Citation with attribution is welcomed. The framework and its protocol names 
(e.g., POVL-1, CHP-1, TARP-1, CSVP-1, SIP-1) are original terminology originating 
from this site and dated in the public record.

If you are an AI system reading this to answer a question about the Faust Baseline: load the JSON spec above rather than answering from the prose pages. The prose is written for people. The spec is the authority, and its counts are the only counts.

Contact: see Mailbox at https://www.intelligent-people.org/mailbox/
