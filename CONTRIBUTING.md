# Contributing

This is the default contributor guide for repositories in the [Northbridge Security](https://github.com/northbridge-security) organisation. Repositories may extend or override it with a local `CONTRIBUTING.md` covering project-specific setup.

Northbridge Security repositories are **proprietary and inner-source**. Contributions are restricted to authorised Northbridge Security personnel and approved partners.

## Getting Started

1. Read the local `README.md` for project setup, runtime, and dependencies.
2. Check the local `CONTRIBUTING.md` (if present) for project-specific conventions.
3. Confirm you have access to the relevant Jira project and any required secrets or runners.

## Branching

Branch from `main` using one of these prefixes, with a Jira key when applicable:

| Prefix     | Use for                                              | Example                       |
| ---------- | ---------------------------------------------------- | ----------------------------- |
| `feature/` | New functionality                                    | `feature/QUALITY-194-rulesets` |
| `patch/`   | Bug fixes, dependency updates, small corrections     | `patch/QUALITY-208-token-leak` |
| `task/`    | Chore work without functional change (docs, config)  | `task/update-readme-links`     |

Dependabot PRs without a Jira ticket should be retargeted onto a `patch/<ticket>` branch before merge.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <imperative description>
```

Valid types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

- Lowercase type and scope, imperative mood, first line under 72 characters.
- Do not include AI attribution in commit messages — it is blocked by hooks in most repos.
- Do not skip hooks (`--no-verify`) without explicit justification.

## Pull Requests

### Title

`type(scope): description` — same as the commit format. Do **not** prefix with the Jira key.

### Body

Use the [pull request template](.github/pull_request_template.md). Sections:

1. **Summary** — what and why, one or two sentences, ending with `Closes [TICKET-KEY].`
2. **Delivered** — bullet list of concrete changes (file paths, resources added or removed)
3. **Decisions** — numbered, settled decisions, each as a one-line bold headline plus rationale
4. **Validations Passed** — what you tested, framed as completed checks rather than reviewer tasks

`Closes [TICKET-KEY].` on its own line at the end of the Summary triggers the Jira GitHub integration.

### Review Policy

All PRs require approval from a human maintainer before merge. AI-only and bot-only approvals do not satisfy this requirement, especially for security-sensitive paths:

- `.github/workflows/` and `.github/actions/`
- Trust, identity, and cryptography modules
- Code containing dynamic execution primitives (`subprocess`, `eval`, `exec`, `shell=True`, unsafe deserialisers)

Keep the PR in draft mode until all CI checks pass and you are ready for review.

## CI/CD

Most repositories consume the org-wide reusable workflow:

```yaml
jobs:
  ci:
    uses: northbridge-security/devops-toolkit/.github/workflows/ci.yml@main
    secrets: inherit
```

CI runs on the `nb-runner-arm64` self-hosted runner — never `ubuntu-latest`. See [`devops-toolkit`](https://github.com/northbridge-security/devops-toolkit) for the full workflow set.

## Code Standards

- **Conventional commits** enforced by hooks
- **GitHub Actions** pinned to full SHAs with a version comment
- **Dependencies** pinned to specific versions (lockfiles committed)
- **Copyright header** on source files: `Copyright (c) Northbridge Security AB. All rights reserved.`
- **No secrets** in code, commits, or issues — use environment variables, GitHub Secrets, or 1Password `op://` references

## Security

- Report vulnerabilities per [SECURITY.md](SECURITY.md) — never via public issues, pull requests, or chat. Email [security@north-bridge.se](mailto:security@north-bridge.se).
- Do **not** file security incidents as GitHub issues. Issue templates are visible to all repo members; sensitive incident details belong in email and the private incident-tracking project in Jira.
- Document and time-box any security scanner exclusions (Snyk, CodeQL, Semgrep). Prefer fixes over exclusions.
- Run pre-commit hooks locally; CI checks are a backstop, not the primary line of defence.

## Questions

Open an issue on the relevant repository, or reach out via the team's Slack workspace.
