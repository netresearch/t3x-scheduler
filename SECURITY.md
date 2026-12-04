<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->
# Security Policy

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| latest  | :white_check_mark: |

## Reporting a Vulnerability

**Do NOT open a public GitHub issue for security vulnerabilities.**

### How to Report

Use [GitHub Security Advisories](https://github.com/lufox-digital/t3x-scheduler/security/advisories/new) to report vulnerabilities privately.

### What to Include

- Description of the vulnerability
- Steps to reproduce (proof of concept if possible)
- Affected versions
- Potential impact assessment
- Suggested fix (if any)

### Response Timeline

| Severity | Initial Response | Fix Target   |
|----------|------------------|--------------|
| Critical | 48 hours         | 7 days       |
| High     | 5 business days  | 30 days      |
| Medium   | 10 business days | 90 days      |
| Low      | 14 business days | Next release |

### What to Expect

1. **Acknowledgment**: We will acknowledge receipt of your report within the timelines above
2. **Assessment**: We will investigate and assess the severity of the vulnerability
3. **Fix**: We will develop and test a fix
4. **Disclosure**: We will coordinate disclosure with you and publish a security advisory

### Scope

This policy covers the code of the `nr_scheduler` TYPO3 extension (Composer package `netresearch/nr-scheduler`). For vulnerabilities in dependencies or TYPO3 core, please report to the respective upstream projects.

## Security Expectations

What the extension protects and what it does not, its trust boundaries and the argument for how common weaknesses are countered are described in [docs/SECURITY-ASSURANCE.md](https://github.com/lufox-digital/t3x-scheduler/blob/main/docs/SECURITY-ASSURANCE.md).

## Safe Harbor

We consider security research conducted in good faith to be authorized. We will not pursue legal action against researchers who follow responsible disclosure practices.
