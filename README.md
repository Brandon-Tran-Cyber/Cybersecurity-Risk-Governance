# Cybersecurity Risk & Governance

**Brandon Tran | RRC Polytech cybersecurity student**

## Term 2 — Academic projects

- [Northgate risk assessment](projects/northgate-risk.md)
- [IT asset audit](projects/asset-audit.md)
- [Asset lifecycle](projects/asset-lifecycle.md)
- [Security awareness](projects/security-awareness.md)

Projects distinguish academic findings, planning estimates and proposed controls from production implementations. Sensitive source material is withheld.

[Main portfolio](https://github.com/Brandon-Tran-Cyber/Cybersecurity-homelab)

## Risk assessment methodology

The Northgate Module 7 lab assessed configuration controls and sensitive-data exposure. The weighted score was 7/77 (9.09%, rounded to 9% in the worksheet), with ten failed settings. High-severity failures included SMBv1, absent account lockout, disabled domain firewall and excessive service-account privileges. Seven files contained sensitive-data pattern matches; these are simulated findings, not verified real personal records.

[Redacted configuration audit screenshot](northgate-audit.png)

| Exposure | Proposed treatment | Validation |
|---|---|---|
| Legacy SMB | Disable after dependency review | Confirm supported clients and protocol settings |
| Weak authentication | Appropriate lockout and stronger identity controls | Controlled policy tests |
| Excessive privileges | Least privilege and credential rotation | Review effective permissions |
| Disabled firewall | Enable approved policy | Verify allowed and denied traffic |
| Sensitive files | Restrict access and handle retention securely | Review permissions and rescan |

## Governance approach

Asset inventory, ownership, lifecycle planning and awareness support technical controls. Risk treatment should identify accountable owners, document acceptance decisions, estimate costs and verify residual risk. The weighted lab score is not a formal compliance certification. Proposed treatments and financial estimates are not realized outcomes.
