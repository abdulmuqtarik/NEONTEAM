# Security Policy

NEON TEAM takes the security of contributors, users and project infrastructure seriously.

## Reporting a vulnerability

**Do not report exploitable vulnerabilities in public GitHub issues or pull requests.**

Use GitHub's private vulnerability reporting feature if enabled for this repository. If it is unavailable, contact the repository owner through the private contact method listed on the GitHub profile and request a secure reporting channel. Do not include exploit details in an initial public message.

Include, where safe:

- Affected repository, component and version/commit.
- Impact and conditions required to reproduce.
- Minimal reproduction steps or a proof of concept.
- Suggested mitigation, if known.
- Your preferred security contact method.

Do not access, modify, download or disclose data that is not yours. Stop testing once impact is demonstrated.

## Response process

The maintainers will acknowledge reports as soon as practical, validate and assess severity, coordinate remediation, and agree on disclosure timing with the reporter. Do not promise a fixed response SLA until a staffed security team and monitoring process exist.

## Contributor security requirements

- Never commit secrets, access tokens, private keys, certificates or `.env` files.
- Use synthetic data in tests and demonstrations.
- Do not include personal, customer or production data in public repositories.
- Pin and review dependencies where practical.
- Review third-party code and licenses before adoption.
- Do not run untrusted code on production systems.
- Use isolated, authorized labs for security testing.
- Document security assumptions and known limitations.

## Scope

This policy covers NEON TEAM repositories and infrastructure explicitly operated by the community. It does not authorize testing third-party systems or ZIAM production systems. Obtain written authorization and a defined scope before any security assessment.
