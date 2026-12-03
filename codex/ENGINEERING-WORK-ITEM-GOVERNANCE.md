# Engineering Work Item Governance

## Purpose

This document establishes the canonical governance for Engineering Work Items within the Codex Engineering Methodology (CEM).

Engineering Work Item Governance defines the classification, lifecycle, ownership, accountability, traceability, producer–consumer relationships, completion criteria, and closure requirements for every engineering work item executed within an authoritative CEM repository.

This governance ensures that every engineering work item progresses deterministically through the Engineering Execution Lifecycle while preserving complete engineering evidence and repository traceability.

---

# Scope

This governance applies to every Engineering Work Item executed within the repository.

Engineering Work Items include all governed units of engineering effort regardless of implementation size or engineering activity.

This document governs:

- engineering work item classifications;
- engineering work item lifecycle;
- lifecycle state transitions;
- ownership;
- accountability;
- producer–consumer relationships;
- engineering traceability;
- completion criteria;
- closure criteria.

This governance does not redefine Repository Execution Governance, Engineering Execution Lifecycle Governance, Repository Runtime Governance, or Project Discovery Governance.

---

# Authority

This document is the authoritative governance for Engineering Work Item Governance.

Execution sequencing is governed by:

- ENGINEERING-EXECUTION-LIFECYCLE-GOVERNANCE.md

Repository execution authority remains governed by the canonical Repository Governance assets.

---

# Engineering Work Item Classifications

Engineering Work Items shall be classified according to their engineering purpose.

Canonical classifications include:

- Epic
- Engineering Activity
- Engineering Asset
- Engineering Story
- Repository Asset
- Repository Review
- Repository Correction
- Repository Closeout
- Engineering Retrospective
- Engineering Completion

Additional classifications may be introduced by future governance without modifying completed work item history.

---

# Engineering Work Item Lifecycle

Every Engineering Work Item progresses through the following lifecycle:

1. Proposed
2. Approved
3. Planned
4. In Progress
5. Under Review
6. Correction Required
7. Ready for Closeout
8. Ready for Commit
9. Published
10. Completed

Correction Required shall return the work item to the appropriate execution stage while preserving engineering evidence.

---

# Lifecycle State Definitions

## Proposed

Work item identified but not yet approved.

## Approved

Work item authorized for engineering execution.

## Planned

Engineering planning completed.

## In Progress

Engineering implementation actively underway.

## Under Review

Implementation undergoing engineering verification.

## Correction Required

Engineering corrections authorized following review findings.

## Ready for Closeout

Implementation approved and awaiting repository synchronization.

## Ready for Commit

Repository closeout completed.

## Published

Engineering changes committed and published.

## Completed

Engineering Completion successfully verified.

---

# Ownership and Accountability

Every Engineering Work Item shall have:

- one authoritative owner;
- one authoritative engineering objective;
- one authoritative lifecycle state;
- complete producer traceability;
- complete consumer traceability.

Ownership shall remain unambiguous throughout the work item lifecycle.

Accountability for lifecycle progression remains with the engineering owner responsible for the current execution stage.

---

# Producer–Consumer Relationships

Engineering Work Items participate in deterministic producer–consumer relationships.

Every work item shall:

- consume only approved upstream outputs;
- produce deterministic downstream outputs;
- identify upstream dependencies;
- identify downstream consumers;
- preserve engineering evidence across lifecycle transitions.

No work item may consume unapproved engineering artifacts.

---

# Traceability Requirements

Every Engineering Work Item shall maintain traceability for:

- originating Epic;
- Engineering Activity;
- Engineering Asset;
- execution stage;
- repository targets;
- produced repository artifacts;
- review findings;
- corrections;
- closeout;
- commit;
- publication;
- engineering completion.

Traceability shall remain continuous from work item proposal through Engineering Completion.

---

# Completion Criteria

A work item shall be considered complete when:

- required engineering objectives have been achieved;
- required repository artifacts have been produced;
- required reviews have been successfully completed;
- approved corrections have been resolved;
- repository closeout has completed;
- commit has completed;
- publication has completed;
- Engineering Completion has been verified.

---

# Closure Criteria

Engineering Work Items may only be closed after:

- completion criteria have been satisfied;
- downstream consumers have received required outputs;
- engineering evidence is complete;
- repository synchronization has been verified;
- Engineering Completion has been approved.

Closed work items become immutable engineering history.

---

# Governance Invariants

Engineering Work Item Governance shall satisfy the following invariants:

1. Every work item shall have exactly one authoritative lifecycle state.
2. Every work item shall have exactly one authoritative owner.
3. Every lifecycle transition shall preserve engineering evidence.
4. Every work item shall consume only approved upstream outputs.
5. Every work item shall produce deterministic downstream outputs.
6. Producer–consumer relationships shall remain deterministic.
7. Traceability shall be preserved throughout the lifecycle.
8. Completion shall precede closure.
9. Closure shall precede archival.
10. Governance ownership shall remain consistent with canonical repository governance.

---

# Canonical References

This governance consumes and complements, but does not supersede, the following canonical repository assets:

- `codex/ENGINEERING-EXECUTION-LIFECYCLE-GOVERNANCE.md`
- `codex/EXECUTION.md`
- `codex/REPOSITORY-EXECUTION.md`
- `codex/REPOSITORY-EXECUTION-RUNTIME.md`
- `docs/governance/engineering-asset-lifecycle.md`
- `docs/governance/repository-execution-runtime.md`
- `docs/governance/repository-execution-services.md`
- Repository Foundation Governance
- Project Discovery Governance