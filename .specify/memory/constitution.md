<!--
Sync Impact Report
Version change: unversioned → 1.0.0
Modified principles: Template Principle 1 → I. Maintainable Code Quality; Template Principle 2 → II. Verified Behavior; Template Principle 3 → III. Consistent, Accessible UX; Template Principle 4 → IV. Measured Performance; Template Principle 5 → V. Focused WinForms Design
Added sections: Technical Constraints; Development Workflow
Removed sections: None
Follow-up TODO: Confirm original ratification date.
-->
# FLArranger Constitution

## Core Principles

### I. Maintainable Code Quality
C# code MUST follow the repository's established formatting, naming, and architectural
conventions. Types and methods MUST have clear responsibilities; duplication, unnecessary
coupling, dead code, and unexplained complexity MUST be avoided. Public or non-obvious behavior
MUST be documented where code alone is insufficient. Rationale: maintainable code reduces the
cost and risk of future changes.

### II. Verified Behavior
Features MUST have testable acceptance criteria before implementation. Tests MUST verify
observable behavior, including relevant failure and boundary cases; test doubles MUST NOT replace
validation of important integration boundaries. The applicable automated test suite and build
MUST pass before a change is considered complete. Rationale: repeatable evidence protects
existing behavior while enabling safe evolution.

### III. Consistent, Accessible UX
User-facing screens MUST use shared patterns for navigation, commands, labels, validation,
feedback, and error presentation. Interactive controls MUST support keyboard use, expose
meaningful accessible names, and provide visible focus. Related screens MUST behave consistently
for equivalent actions. Rationale: predictable, accessible interaction reduces user effort and
prevents avoidable errors.

### IV. Measured Performance
User-visible performance requirements and representative workloads MUST be stated in feature
acceptance criteria when relevant. Performance-sensitive changes MUST be validated against those
criteria using a repeatable measurement or test. Long-running I/O or computation MUST NOT block
the WinForms UI thread; progress and completion MUST be communicated when an operation takes
noticeable time. Rationale: measurable requirements prevent both regressions and premature
optimization.

### V. Focused WinForms Design
The application MUST use C# and Windows Forms for its desktop UI, following the repository's
selected .NET target and existing dependency choices. New abstractions and dependencies MUST solve
a demonstrated need and remain proportionate to the feature. UI controls and forms MUST delegate
non-visual work to suitable application logic rather than accumulating unrelated responsibilities.
Rationale: a focused design keeps the application understandable and aligned with its platform.

## Technical Constraints

Changes MUST preserve the repository's selected target framework and established project
structure unless a feature specification explicitly justifies a change. UI updates MUST be
performed on the WinForms UI thread. New dependencies, persistence mechanisms, and platform
requirements MUST be justified in the feature design rather than introduced implicitly.

## Development Workflow

Specifications MUST define user-visible behavior and verifiable acceptance criteria before
implementation. Planning and task artifacts MUST remain consistent with the approved
specification. Feature implementation MUST begin only when the user issues `speckit.implement`.
Changes MUST be validated with the narrowest relevant tests and build, and any wider validation
required by the change MUST also pass. User-facing changes MUST be reviewed for consistency and
accessibility; performance-related acceptance criteria MUST be measured.

## Governance

This constitution governs project specifications, plans, tasks, implementation, and reviews.
Amendments MUST update this document and its version together. Versioning follows semantic
versioning: MAJOR for incompatible governance changes, MINOR for added or materially expanded
principles or sections, and PATCH for clarifications that do not change governance intent. Every
amendment MUST update the last-amended date and include a temporary Sync Impact Report for human
review; remove that report before committing the amended constitution. Changes MUST be checked
against these principles during planning and review, and any justified exception MUST be stated
in the relevant specification or review record.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): original adoption date unknown | **Last Amended**: 2026-12-27
