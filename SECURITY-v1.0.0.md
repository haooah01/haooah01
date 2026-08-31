# Security Policy

## Security Status

This repository follows an evidence-first security maintenance policy.

Security-related changes should preserve confidentiality, integrity, availability, and repository supply-chain safety.

## Supported Versions

| Version | Supported |
| ------- | --------- |
| `main` / current release | :white_check_mark: |
| Older releases | :x: |
| Unreleased / experimental branches | :x: |

> Replace this matrix with explicit release versions when the project adopts tagged releases.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub Issues, Discussions, or pull requests.

Use GitHub's **private vulnerability reporting / security advisory** mechanism for this repository when available.

When reporting a vulnerability, include as much of the following as possible:

- Affected component, file, endpoint, dependency, or workflow
- Affected version or commit
- Security impact
- Reproduction steps or a minimal proof of concept
- Preconditions and required permissions
- Relevant logs, screenshots, or other evidence
- Suggested mitigation, when known

Do not include passwords, API keys, access tokens, personal secrets, or other sensitive credentials in a report.

## Response Process

Reports are processed through the following security lifecycle:

```text
REPORT
  ↓
ACKNOWLEDGE
  ↓
TRIAGE
  ↓
VALIDATE
  ↓
SEVERITY
  ↓
REMEDIATE
  ↓
VERIFY
  ↓
RELEASE
  ↓
DISCLOSE
```

The security review checks:

1. Whether the report is reproducible.
2. Whether the affected component is within project scope.
3. The affected versions and attack surface.
4. The practical security impact.
5. Whether a mitigation or fix is required.
6. Whether the remediation fully resolves the reported condition.

## Severity

Security issues are classified using a combination of:

- Impact
- Exploitability
- Required privileges
- Attack surface
- Affected scope
- Availability of mitigation
- Evidence quality

Severity levels:

| Severity | Meaning |
| -------- | ------- |
| Critical | Severe security impact requiring immediate remediation |
| High | Significant security impact with realistic exploitation potential |
| Medium | Material security weakness with limited or conditional impact |
| Low | Minor security weakness or limited-impact issue |
| Informational | Security-relevant observation without material vulnerability impact |

## Acceptance and Decline

A report may be accepted when sufficient evidence demonstrates a security-relevant condition affecting an in-scope component.

A report may be declined when it is:

- Not reproducible
- Out of scope
- Expected behavior
- Already fixed
- Insufficiently evidenced
- Not a security vulnerability

When practical, declined reports should receive a concise reason.

## Disclosure

Security issues should follow coordinated disclosure whenever remediation is required.

Public disclosure should occur only after the issue has been assessed and an appropriate mitigation or fix is available, unless circumstances require a different disclosure decision.

## Security Updates

Security fixes should be tracked through the repository's normal change-control process and verified before release.

Where applicable, security-relevant dependency and workflow updates should be reviewed through automated security checks and pull-request validation.

## Security Baseline

The repository should progressively enable and maintain:

- Dependabot alerts and security updates
- Secret scanning and push protection, where available
- Code scanning / static analysis
- Dependency review for pull requests
- Protected default branch rules
- Required CI checks before merge
- Least-privilege GitHub Actions permissions
- No plaintext credentials committed to the repository

## Verification Gate

A security change is considered complete only when:

```text
EVIDENCE
  ↓
SCOPE CHECK
  ↓
IMPACT CHECK
  ↓
FIX
  ↓
RETEST
  ↓
REGRESSION CHECK
  ↓
REVIEW
  ↓
RELEASE
```

### Final Security Rule

> No evidence → no security claim.
>
> No validation → no security closure.
>
> No verified remediation → no final resolution.
