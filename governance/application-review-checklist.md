# Application Review Checklist

**Status:** Draft · **Owner:** CoE Lead (proposed) · **Last updated:** 2026-12-02 · **Next review:** 2027-06-02

Check the rows that apply. Link existing pull request (PR), continuous integration (CI) or test evidence. Record the
release decision and the quarterly scorecard using the
[Application Review Mandate](./application-review-mandate.md).

## At Release

Run the rows that apply to the change before you record Ship or Hold.

| Review area | Minimum check | CoE reference |
| --- | --- | --- |
| Architecture | For a material design change, record the decision and main risk. | [Decision record template](./decision-record-template.md), [Architecture decision records](../engineering-academy/00-engineering-foundations/05-design-thinking.md#architecture-decision-records) |
| Frontend | For a changed user interface (UI), verify the affected journey and basic accessibility. | [Frontend Academy](../engineering-academy/01-software-engineering/02-frontend/README.md) |
| Backend and database | For application programming interface (API) or data changes, check compatibility and verify recovery for risky data changes. | [REST API](../standards/general/rest-api-best-practices.md), [Schema migrations](../engineering-academy/04-architecture/04-data-architecture.md#schema-migrations), [Retention and backups](../engineering-academy/04-architecture/04-data-architecture.md#retention-and-backups) |
| Security and compliance | Run the PR minimum bar and the applicable release security checks. | [Checklist](../security/audit/security-audit-checklist.md), [Release reference](../security/audit/security-audit-reference.md) |
| Code quality | Get PR approval and pass required checks. | [Git Workflow](../standards/git/git-workflow.md), [Engineering Standards](../standards/README.md) |
| Performance | When a critical path could slow down, measure it against the agreed target or baseline. | [Reliability and Performance](../engineering-academy/04-architecture/05-reliability-and-performance.md) |
| SEO (search engine optimisation) and platform health | Check indexing for affected public pages. Confirm production health and recovery for the release. | [Core Web Vitals](../engineering-academy/01-software-engineering/02-frontend/react-nextjs/10-performance-and-production.md#core-web-vitals), [Rollback](../standards/git/git-workflow.md#-rollback--database-script-management) |
| Refactoring | For material refactors, verify that expected behaviour still works. Track deferred work in the backlog. | [Testing and Refactoring](../engineering-academy/00-engineering-foundations/07-testing-and-refactoring.md) |
| AI usage and effectiveness | Disclose AI use and review its output. Discuss material rework in the existing team review. | [AI Era Coding Guidelines](../standards/general/ai-era-coding-guidelines.md) |
| Testing and effectiveness | Verify changed critical journeys and relevant failure cases. Follow up on production defects. | [Quality gates](../engineering-academy/02-quality-engineering/03-strategy/01-automation-strategy.md#quality-gates) |

## Each Quarter

Score every area red, amber or green on the
[quarterly scorecard](./project-scorecard-template.md#quarterly-health-scorecard). Green means every check below
passes with evidence; amber means a gap with a ticket whose due date has not passed; red means a release blocker,
an open Critical or High finding, or a ticket past its due date.

| Review area | Quarterly check | CoE reference |
| --- | --- | --- |
| Architecture | Decision records exist for the main design choices and are still true. The design still fits current load, integrations and hosting. | [Architecture reviews](../engineering-academy/04-architecture/10-architecture-practice.md#architecture-reviews) |
| Frontend | The main journeys pass an accessibility check against WCAG (Web Content Accessibility Guidelines) 2.2 AA, and work in the supported browsers and screen sizes. Frontend packages have no known vulnerabilities. | [Frontend Academy](../engineering-academy/01-software-engineering/02-frontend/README.md) |
| Backend and database | APIs follow the REST standard, or the exceptions are recorded. Slow queries have been reviewed. A backup has been restored in a test this quarter. | [REST API](../standards/general/rest-api-best-practices.md), [Disaster recovery](../engineering-academy/04-architecture/05-reliability-and-performance.md#disaster-recovery) |
| Security and compliance | The full security checklist is current for the application. Dependency and secret scans show nothing past its deadline. | [Checklist](../security/audit/security-audit-checklist.md), [Deadlines](../security/audit/security-audit-reference.md#182-slas) |
| Code quality | Linting and static analysis pass, and their list of ignored issues is not growing. The stack's review checklist is in use. | [Engineering Standards](../standards/README.md) |
| Performance | Critical journeys and APIs meet their agreed targets. Major releases had a load test. | [Service level objectives](../engineering-academy/04-architecture/05-reliability-and-performance.md#service-level-objectives), [Load testing](../engineering-academy/04-architecture/05-reliability-and-performance.md#performance-and-load-testing) |
| SEO and platform health | Public pages have titles, descriptions and a sitemap, and meet Core Web Vitals targets. Monitoring and alerts work, certificates and domains are valid past next quarter, and the runtime and framework versions are still supported. | [Core Web Vitals](../engineering-academy/01-software-engineering/02-frontend/react-nextjs/10-performance-and-production.md#core-web-vitals), [Observability](../engineering-academy/04-architecture/05-reliability-and-performance.md#observability) |
| Refactoring | The tech debt register is reviewed and prioritised, and agreed refactors are scheduled. Large refactors have a proposal. | [Tech debt register](./tech-debt-register-template.md), [Safe refactoring](../engineering-academy/00-engineering-foundations/07-testing-and-refactoring.md#safe-refactoring) |
| AI usage and effectiveness | The team reviews PR cycle time, rework rate and defect escape rate, and AI disclosure is complete. No Red Zone work was delegated to AI. | [AI metrics](../ai/guides/ai-team-best-practices.md#11-metrics--what-to-track-per-sprint), [Red Zone](../standards/general/ai-era-coding-guidelines.md#22-red-zone-manual-only) |
| Testing and effectiveness | Defects found after release are counted and their causes reviewed. Flaky tests are tracked. Critical journeys have automated tests. | [Metrics that matter](../engineering-academy/02-quality-engineering/03-strategy/01-automation-strategy.md#metrics-that-matter) |

## Related Documents

- [Project Scorecard](./project-scorecard-template.md)
- [Application Review Mandate](./application-review-mandate.md)
