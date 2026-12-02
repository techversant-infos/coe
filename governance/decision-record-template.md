# Decision Record Template

**Status:** Draft · **Owner:** CoE Lead (proposed) · **Last updated:** 2026-12-02 · **Next review:** 2027-06-02

Record each material design decision, such as a new service, a database choice or a change to how sign-in works.
Keep the records in the project repository, for example `docs/decisions/0001-use-postgresql.md`, and link the
record from the pull request that makes the change. Write it before the code, and update its status when it is
replaced. The
[architecture decision records](../engineering-academy/00-engineering-foundations/05-design-thinking.md#architecture-decision-records)
topic in Engineering Foundations explains how to write a good one.

## Template

```markdown
# 0001. <Decision in a few words>

- **Status:** Proposed, Accepted, or Replaced by <record number>
- **Date:** YYYY-MM-DD
- **Decided by:** <names and roles>

## Context

What problem or need led to this decision, and what limits it: deadlines, budget, client rules, existing systems.

## Options Considered

1. <Option>: its main benefit and its main cost
2. <Option>: its main benefit and its main cost

## Decision

The option chosen and why it fits the context better than the others.

## Consequences

What becomes easier, what becomes harder, the main risk, and how the team will know if the decision is wrong.
```

## Related Documents

- [Application Review Checklist](./application-review-checklist.md)
