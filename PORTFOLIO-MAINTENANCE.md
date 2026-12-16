# Portfolio maintenance

## Publish the website

The static portfolio is in [docs/index.html](docs/index.html). In GitHub, open repository **Settings → Pages**. Select **Deploy from a branch**, branch **main**, folder **/docs**, and save. The expected project-site address is https://waleedcybertec.github.io/WaleedCyberTec/ (verify it after GitHub reports successful deployment). Do not change an existing Pages configuration without checking it first.

## Repository organization

| Repository | Suggested description | Suggested topics |
|---|---|---|
| Cloud-SOC | Azure SOC and honeynet: Sentinel monitoring, hardening and lab metrics | azure, microsoft-sentinel, siem |
| Vulnerability-Management-implementation | Simulated enterprise vulnerability management with Tenable and remediation validation | vulnerability-management, tenable, governance |
| SOAR-EDR | Human-approved endpoint containment workflow with LimaCharlie and Tines | soar, edr, incident-response |
| threat-hunting-scenario-tor | Endpoint threat hunting case study using Defender and KQL | threat-hunting, kql, microsoft-defender |
| programmatic-vulnerability-remediations | Canonical security hardening and remediation reference | powershell, vulnerability-remediation, windows-security |
| Remediation-Email | Supporting stakeholder remediation communication example | vulnerability-management, documentation |
| WaleedCyberTec | Cybersecurity and solutions engineering portfolio | cybersecurity, portfolio, solutions-engineering |

Pin the first five case studies on the GitHub profile. Legacy repositories remain accessible and direct readers to the maintained project. Review their contents and dependencies before archiving. No repository deletion is required.

## Case study standard

Use a business challenge, scope, technical approach, conceptual architecture, evidence, validation, limitations, attribution and next steps. Preserve source evidence, redact secrets or personal data, and verify external sharing links. Do not represent lab results as production results or planned tests as completed tests.

## Further checks

- Review third-party script examples and licensing; never bypass TLS verification or execution policy in production.
- Review screenshot and report contents for sensitive data before public sharing.
- Test scripts in disposable virtual machines and record exact results.
- Verify GitHub Pages rendering and mobile layout after deployment.
