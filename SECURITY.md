# Security Policy

This is the default security policy for repositories in the [Northbridge Security](https://github.com/northbridge-security) organisation. Repositories may override it with a local `SECURITY.md`.

## Reporting a Vulnerability

**Do not report security issues through public GitHub issues, discussions, or pull requests.**

Email **[security@north-bridge.se](mailto:security@north-bridge.se)** with:

- Affected repository, branch, and commit (or release tag)
- Type of vulnerability and the file paths involved
- Steps to reproduce, plus a proof of concept if you have one
- Observed impact and any suggested mitigation

Encrypt sensitive details if you can. Contact us first to request a PGP key.

## Response Timeline

| Stage             | Target                          |
| ----------------- | ------------------------------- |
| Initial response  | 48 hours                        |
| Triage and status | 5 business days                 |
| Fix released      | Critical 7d / High 14d / Medium 30d / Low 60d |

We will keep you informed throughout, coordinate disclosure, and credit you in the advisory unless you request otherwise.

## Scope

This policy covers source code, build artefacts, and infrastructure-as-code under the `northbridge-security` organisation. It does not cover:

- Vulnerabilities in third-party dependencies (report upstream and let us know)
- Issues already documented in a published advisory
- Findings that require physical access or social engineering of staff

## Out of Scope

We do not run a public bug bounty. Ad-hoc rewards may be offered for high-impact reports at our discretion.
