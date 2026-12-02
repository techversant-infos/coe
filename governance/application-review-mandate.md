# Application Review Mandate

**Status:** Draft · **Owner:** CoE Lead (proposed) · **Last updated:** 2026-12-02 · **Next review:** 2027-06-02

Every Techversant client project team follows this mandate from the Center of Excellence (CoE), on every stack. It
sets when the ten application reviews happen, who owns them and what evidence they leave. The
[Application Review Checklist](./application-review-checklist.md) says what to check. Keep the evidence and decisions
in the team's existing pull request (PR), release ticket or tracker: this mandate adds no new tool.

The ten areas are architecture, frontend, backend and database, security and compliance, code quality, performance,
SEO (search engine optimisation) and platform health, refactoring, AI usage and effectiveness, and testing and
effectiveness.

## When Reviews Happen

| Moment | What is reviewed | Who decides | Evidence |
|--------|------------------|-------------|----------|
| Project start or takeover | All ten areas at the depth of the quarterly check, and a decision record for the main design | Project Tech Lead, signed off by the CoE Lead before the first sprint, or within four weeks of taking over a running project | Starting [scorecard](./project-scorecard-template.md#quarterly-health-scorecard) |
| Every pull request | The minimum review below | The PR reviewer | The PR |
| Every production release | The release checks in the checklist, then **Ship** or **Hold** | Project Tech Lead | [Release record](./project-scorecard-template.md#release-record) |
| Every quarter | Health review of all ten areas, due by the last working day of the quarter | Project Tech Lead, with the CoE area owner for any red area | [Quarterly scorecard](./project-scorecard-template.md#quarterly-health-scorecard) |

## Minimum Review

- **Before merge**, get an independent PR approval and pass the required checks. Follow the
  [Git Workflow](../standards/git/git-workflow.md) and run the
  [security minimum bar](../security/audit/security-audit-checklist.md#minimum-bar). Disclose AI use as the
  [AI Era Coding Guidelines](../standards/general/ai-era-coding-guidelines.md#32-ai-usage-disclosure) require.
- **Before production**, the Project Tech Lead records **Ship** or **Hold** with a link to the test results and any
  checks triggered by the change. QA and the CoE run the release security checks at the scope the
  [security audit reference](../security/audit/security-audit-reference.md#11-who-runs-it-and-when) sets. Keep any
  approvals that existing CoE or client requirements call for.
- **After a Hold**, record a new decision with its date in the same release record once the cause is fixed.
- **For an emergency fix**, ship first if needed and complete the release record within one working day.

## When to Hold

Hold if a required check fails or lacks evidence, a critical user journey fails, a required rollback or recovery
plan is missing, or a security release blocker remains open. For a permitted exception, link the approval and
expiry. An expired exception holds the release. Exceptions follow the
[exception process](./coe-audit-framework.md#8-exception-process): the Security Lead approves security exceptions
and the CoE Lead approves the rest.

The security checklist and reference are drafts until the Security Lead signs them off. Until then, a security
finding holds a release only when the Security Lead confirms it as a release blocker; record other security
findings as advisory.

## Quarterly Health Review

The release checks decide whether one release can ship. The quarterly review looks at the health of the whole
application over time.

1. The Project Tech Lead fills in the quarterly scorecard: red, amber or green for each area, with evidence links,
   using the quarterly checks in the checklist.
2. The team discusses it in its existing project review. The CoE area owner joins for any area that is red.
3. Each red or amber area gets a ticket with an owner and a due date.
4. An area that is red in two quarters in a row goes to the CoE Lead.

A new project completes the same scorecard before its first sprint, and a project taken over while running
completes it within four weeks, as its starting point.

## Roles

| Role | Responsibility |
|------|----------------|
| Engineering Head | Sponsors the mandate, names the CoE area owners, and includes scorecard results in leads' objectives |
| CoE Lead | Owns this mandate, signs off starting scorecards, approves exceptions other than security, and reports monthly |
| CoE area owner | Keeps one checklist area and its standard up to date, supports teams, and joins reviews where the area is red |
| Project Tech Lead | Runs the reviews, records decisions and scorecards, and owns findings until they are closed |
| Delivery or Project Manager | Puts review dates in the project plan, tracks findings and escalates overdue ones |
| QA Lead | Confirms test evidence at release and reports test effectiveness each quarter |
| Security Lead | Decides security release blockers and approves security exceptions |
| Audit team | Runs the monthly compliance audit, checking that recorded evidence exists and is real, under the [CoE Audit Framework](./coe-audit-framework.md#9-application-review-alignment) |

Proposed owner for each area, to be named by the Engineering Head:

| Area | Owner |
|------|-------|
| Architecture, performance | Architecture lead |
| Frontend, and the SEO part of SEO and platform health | Frontend lead |
| Backend and database | Backend lead |
| Security and compliance | Security Lead |
| Code quality | The lead for each stack |
| The platform health part of SEO and platform health | DevOps lead |
| Refactoring | Architecture lead, with each Project Tech Lead |
| AI usage and effectiveness | CoE AI lead |
| Testing and effectiveness | QA Lead |

## Follow-up

The Project Tech Lead assigns an owner and due date for each open finding and follows up in the existing team
check-in. Flag a release blocker as soon as it is known. Close a finding when the fix evidence is linked.

- Raise each finding as a ticket in the project tracker with the `coe-finding` label.
- Set its severity and deadline from [audit framework §5.1](./coe-audit-framework.md#51-severity-levels). Security
  vulnerabilities use the deadlines in
  [security audit reference §18.2](../security/audit/security-audit-reference.md#182-slas). A finding that is both
  takes the stricter deadline.
- Escalate at the times in [audit framework §10.3](./coe-audit-framework.md#103-sla-tracking), which come before the
  deadline: the Delivery or Project Manager raises the finding at the team check-in, then takes it to the CoE Lead
  at the escalation time. The CoE Lead takes any finding still open after its deadline to the Engineering Head in
  the monthly report.

## Monthly Report

The CoE Lead reports these measures to engineering leadership each month, for every project. The data comes from
tracker queries on the `coe-finding` label and the release tickets, which each Delivery or Project Manager
supplies.

| Measure | Target |
|---------|--------|
| Projects with a scorecard for the last completed quarter | 100% |
| Releases with a recorded Ship or Hold decision | 100% |
| Releases shipped under an expired exception | 0 |
| Findings closed within their deadline | 90% or more |
| AI-assisted PRs that disclose AI use | 100% |
| Defects found after release | Falling, quarter on quarter |

## Rollout

| Phase | Scope | Duration |
|-------|-------|--------|
| 1. Pilot | Two or three projects: a web app, an API (application programming interface) and an older application | Six weeks after approval |
| 2. New projects | Every project that starts after the pilot | From the end of the pilot |
| 3. Existing projects | In order of risk, each with a starting scorecard | The following two quarters |

The CoE Lead adjusts the checklist after the pilot, before phase 2.

## Standards Still Planned

Some areas have no CoE standard yet. Until each one exists, teams use the academy references in the checklist and
agree targets with the area owner:

- Frontend best practices and review checklist
- An SEO checklist for public web pages
- Database, performance, testing and platform health standards
- PHP code review checklist
- A starter kit for product repositories: PR template, code owners file and continuous integration workflow

## Exceptions

When a team cannot meet a check, it asks for an exception under the
[CoE audit exception process](./coe-audit-framework.md#8-exception-process) instead of skipping it. Every exception
has an expiry date, and the scorecard links it.

## Related Documents

- [Application Review Checklist](./application-review-checklist.md)
- [Project Scorecard](./project-scorecard-template.md)
- [Decision Record Template](./decision-record-template.md)
- [Tech Debt Register Template](./tech-debt-register-template.md)
- [CoE Audit Framework](./coe-audit-framework.md)
