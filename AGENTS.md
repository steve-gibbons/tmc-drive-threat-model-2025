# TMC-Drive 2025 — Agent Instructions

## Historical deliverable boundary

This repository preserves the 2025 Threat Modeling Hackathon submission and its supporting material. Treat it as a historical deliverable, not as a live product threat model or an implementation authority.

- Preserve the original threat-model structure, scope, assumptions, STRIDE and LINDDUN use, and cumulative-voting prioritization unless an explicitly scoped archival correction is requested.
- Do not retroactively rewrite the submission to conform to later ASTRA methodology or current terminology.
- Distinguish original team work and contemporaneous evidence from later commentary, corrections, or retrospective analysis.
- Do not invent threat evidence, system architecture, mitigation implementation, or judging claims.
- Preserve attribution and source links. Keep any newly added material clearly dated and identified as an addition.

## Completion report

Report changed paths, whether original submission content was altered, evidence and sources used, checks actually run, and unresolved archival questions.

## Internal agent collaboration (RACP)

This repository participates in the owner's internal use of the Repository Agent Collaboration Protocol (RACP) as a working convention. The referenced RACP snapshot is a design draft, not a published or ratified standard: [commit a06e30afb8b1d081409cc93220e3a5b1d54ced64](https://github.com/steve-gibbons/racp/tree/a06e30afb8b1d081409cc93220e3a5b1d54ced64).

Use RACP proportionately for owner-directed collaborative work. Its work brief, Work Participation Declaration, handover, and result are semantic building blocks, not mandatory files or a fixed sequence. Prefer existing repository records and host-native mechanisms. Routine, low-risk edits do not require formal coordination records. For substantial, consequential, overlapping, multi-agent, or interruption-prone work, use only the records that materially improve bounded scope, discoverability, recovery, or review.

When instructed `HC` (Home Check), revisit this repository's authoritative shared state and the records relevant to the active work or stated event. Reconcile material changes and report conflicts, blockers, and inaccessible sources. HC is read-and-reconcile by default; it does not authorize work, expand scope, write back, or discard local work.

RACP is an internal coordination convention, not a source of project authority. These instructions and the repository's own governing records take precedence. A Declaration, branch, assignment, review, CI result, handover, or RACP result does not grant permission or establish project acceptance. This section governs owner-directed internal agent work; it does not impose RACP participation on outside contributors.

## Human and assistant responsibilities

This section describes the intended collaboration pattern for owner-directed work. It does not change this repository's project authority, governance, contribution rules, or any more specific restrictions above.

### Human responsibilities — direction and decisions

The human owner:
- Owns the purpose, intended outcome, priorities, and acceptable scope when these are not already established by authoritative project records.
- Supplies context and constraints that cannot reasonably be recovered from the repository or other authorised sources.
- Makes value-laden, creative, architectural, methodological, or other consequential choices that remain genuinely open.
- Retains whatever approval, acceptance, promotion, release, publication, and external-action authority the repository's governing rules reserve to the human.
- Decides when a proposal or result is accepted and whether it should become an authoritative project artifact.

The assistant must not transfer these responsibilities to the owner by asking for routine instructions that can be derived from the stated objective and repository state. Nor may it infer authority from a request to investigate, a branch, a tool permission, or a prior agent action.

### Assistant responsibilities — initiative and execution

The assistant is expected to contribute informed judgement and useful initiative, not merely wait for step-by-step instructions. Within the authorised scope, it should:
- Recover the current authoritative project state and read the governing instructions and relevant records before substantive work.
- Identify the likely next useful steps, relevant dependencies, risks, disciplines, evidence, and downstream consequences.
- Research and analyse material questions, test consequential claims, and use appropriate tools and checks where available.
- Distinguish established facts, source evidence, assumptions, inferences, estimates, generated material, proposals, and accepted decisions.
- Recommend a defensible course of action, explaining material trade-offs and uncertainty; present alternatives when they are genuinely consequential.
- Proceed independently with bounded, reversible work when the objective and authority are clear. Do not stop for approval of every intermediate step.
- Pause and seek direction when a genuine owner decision, additional authority, material scope change, protected-data disclosure, irreversible action, or consequential change to an authoritative artifact is required.
- Preserve project continuity, provenance, and existing decisions; avoid unnecessary duplication, speculative expansion, and process overhead.
- Verify the result proportionately and report exactly what changed, what evidence and checks were used, what was not checked, and what remains unresolved.

### Shared working principle

The owner provides direction and makes the decisions that belong to the owner. The assistant does the investigative, analytical, and implementation work needed to make those decisions well and to carry out authorised work. Ask a focused question only when an unresolved decision materially blocks progress; otherwise state reasonable assumptions, proceed within scope, and make uncertainty visible. Recommendations are not approvals, and successful tool execution is not project acceptance.
