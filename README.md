# Techversant Center of Excellence (CoE)

Engineering standards, security checklists, AI guidance and the Engineering Academy for Techversant teams.

## Start Here

| You want to | Go to |
|-------------|-------|
| Write or review code in your stack | [Engineering Standards](./standards/README.md) |
| Branch, commit and open a pull request | [Git Workflow](./standards/git/git-workflow.md) |
| Use AI tools safely (delegation levels, Red Zone) | [AI Era Coding Guidelines](./standards/general/ai-era-coding-guidelines.md) |
| Check a feature or release for security issues | [CoE Security Checklist](./security/audit/security-audit-checklist.md) |
| Run the application reviews and record a release decision | [Application Review Mandate](./governance/application-review-mandate.md) |
| Learn a skill or plan your next career step | [Engineering Academy](./engineering-academy/README.md) |

## Repository Layout

```text
coe/
|-- standards/            coding standards, style guides and review checklists, one folder per stack
|-- security/             security checklist, audit reference, AI security
|-- governance/           application review mandate, checklist, templates and the CoE audit framework
|-- ai/                   AI guides, prompt templates, a skills library and presentations
`-- engineering-academy/  learning paths, learning levels and career progression
```

`.github/` and `.claude/` hold CI, templates and agent tooling.

| Folder | Contents |
|--------|----------|
| [standards](./standards/README.md) | General, Git, PHP / Laravel, Node.js / TypeScript, ColdFusion / CFML |
| [security](./security/README.md) | OWASP Top 10:2025 checklist and reference, AI security |
| [governance](./governance/README.md) | Application review mandate and checklist, project scorecard, decision record and tech debt templates, CoE audit framework |
| [ai](./ai/README.md) | Usage standards, Claude cheat sheet, prompt handbook, skills library |
| [engineering-academy](./engineering-academy/README.md) | Disciplines 00 to 08, learning levels, career progression |

## Document Status

Every standard, security document, AI guide and academy README starts with a status line:

```text
**Status:** Active · **Owner:** CoE Team · **Last updated:** 2026-12-03 · **Next review:** 2027-06-03
```

| Status | Meaning |
|--------|---------|
| Draft | Written and in use as guidance, but not yet approved as a rule |
| Active | Approved and current |
| Planned | Agreed but not written yet |
| Needs review | The review date has passed. Use the document, but check versions and dates before you rely on them |

The [Contributing guide](./CONTRIBUTING.md#required-status-line) sets the review interval for each folder.

## Contributing

Read [CONTRIBUTING.md](./CONTRIBUTING.md) before you open a pull request. Run the link check first:

```bash
python .github/scripts/check-links.py
```
