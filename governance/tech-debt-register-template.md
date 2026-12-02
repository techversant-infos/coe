# Tech Debt Register Template

**Status:** Draft · **Owner:** CoE Lead (proposed) · **Last updated:** 2026-12-02 · **Next review:** 2027-06-02

Tech debt is any part of the code or set-up that slows the team down or adds risk, and that the team has chosen to
fix later. A register makes that choice visible, so it is reviewed instead of forgotten. Keep it in the project
tracker, with one ticket per item and the `tech-debt` label, and review it in the quarterly health review.

## Register Fields

| Field | What to record |
|-------|----------------|
| Item | What the debt is, in one sentence |
| Where | The module, service or files affected |
| Impact | What it costs today: slower changes, defects, security or performance risk |
| Effort | A rough size: small, medium or large |
| Priority | High, medium or low, from impact and effort |
| Owner | Who will plan the fix |
| Target | The sprint or release for the fix, or "Not planned" with a reason |
| Status | Open, Planned, In progress, Fixed or Accepted |

"Accepted" means the team has decided to live with the item. Record who decided and why.

## Refactor Proposal

Write a short proposal before a large refactor, such as one that touches several modules or takes more than a
sprint, and get the Project Tech Lead's agreement:

1. **Problem:** the register item and its impact today.
2. **Change:** what will change, and what will stay the same for users and other systems.
3. **Safety:** the tests that prove behaviour is unchanged, and any characterisation tests to add first.
4. **Steps:** small changes that can each be merged and released on their own.
5. **Rollback:** how to undo each step.
6. **Effort and timing:** the estimate, and where it fits in the plan.

## Related Documents

- [Application Review Checklist](./application-review-checklist.md)
- [Safe refactoring](../engineering-academy/00-engineering-foundations/07-testing-and-refactoring.md#safe-refactoring),
  in Engineering Foundations
