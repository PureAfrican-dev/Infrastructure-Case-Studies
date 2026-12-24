# Infrastructure Case Studies

**Albert D. Timpo | Hybrid cloud, systems administration, technical problem-solving**

These summaries reflect selected projects from my hands-on infrastructure administration experience. They focus on technical reasoning, validation, and outcomes rather than confidential environment details. My typical approach is to own the investigation and implementation plan, collaborate with stakeholders or external specialists when appropriate, and validate changes against business requirements.

## 01 — Hybrid identity modernization

**Technologies:** Active Directory Domain Services, Microsoft Entra ID, Entra Cloud Sync, self-service password reset (SSPR).

**Challenge:** Maintain reliable identity synchronization between on-premises Active Directory and Microsoft cloud services while modernizing the synchronization architecture and supporting password reset workflows.

**My contribution:** Coordinated migration from a legacy synchronization configuration to Entra Cloud Sync. Reviewed synchronization scope, agent connectivity and identity source-of-authority considerations. Validated the password reset writeback workflow with test accounts and documented the transition.

**Outcome:** Established the modernized hybrid identity workflow and successfully tested password writeback. The project reinforced the importance of validating synchronization health and identity lifecycle behavior, not simply checking whether an agent is installed.

**Engineering considerations:** Source authority, attribute scope, service availability, delegated permissions, pilot validation and documented rollback.

## 02 — File service recovery and cloud modernization

**Technologies:** Windows Server, backup-based recovery, Microsoft SharePoint Online and OneDrive for Business.

**Challenge:** Recover business files after a file server failure and establish a practical long-term collaboration approach instead of simply recreating the same legacy storage dependency.

**My contribution:** Participated in recovery from backup and helped transition departmental collaboration data to SharePoint Online, while moving user-specific files to OneDrive. Coordinated the migration around business workflows and supported users as they transitioned to cloud-based access.

**Outcome:** Recovered accessible business data and moved collaboration and personal storage to appropriate Microsoft 365 services. The work combined operational recovery with infrastructure modernization.

**Engineering considerations:** Backup integrity, prioritized restoration, data ownership, permissions, retention, user adoption and post-migration verification. Cloud storage is not itself a replacement for a tested recovery plan.

## 03 — Legacy protocol hardening

**Technologies:** Windows Server, TLS, application and network service compatibility, cloud identity.

**Challenge:** Reduce reliance on legacy protocols while maintaining continuity across existing systems and devices.

**My contribution:** Reviewed protocol and service dependencies, implemented TLS 1.2 hardening across applicable services, and coordinated compatibility checks for dependent clients and devices. Investigated legacy authentication modernization options and used provider escalation where the required change was outside the locally controlled service layer.

**Outcome:** Improved the security posture of applicable services while treating compatibility validation and provider-managed dependencies as distinct workstreams. I do not treat a proposed or attempted change as successful without evidence.

**Engineering considerations:** Dependency discovery, representative connection tests, controlled change windows, rollback criteria and separation of local versus managed-service responsibilities.

## 04 — Directory and license lifecycle review

**Technologies:** Active Directory, Microsoft Entra ID, PowerShell, Microsoft Graph, CSV reporting.

**Challenge:** Identify inactive identities and potentially unused licenses without incorrectly classifying service accounts, guests or incomplete activity data as safe to remove.

**My contribution:** Gathered historical sign-in information and produced a review inventory for account owners and administrators. Separated candidates for review from identities requiring additional investigation and kept deletion decisions subject to authorization.

**Outcome:** Created an evidence-based foundation for manual disposition and licensing review. The approach supports reduced unnecessary cost and exposure without treating an old or missing timestamp as sufficient grounds for deletion.

**Public lab:** [PowerShell Automation — offline account review](https://github.com/PureAfrican-dev/PowerShell-Automation) is a synthetic example of this classification approach, not an employer's original script or dataset.

## Supporting portfolio

- [Azure Infrastructure Labs](https://github.com/PureAfrican-dev/Azure-Infrastructure-Labs) — infrastructure-as-code and network design example.
- [Microsoft 365 Security](https://github.com/PureAfrican-dev/Microsoft-365-Security) — phased email protection and operational validation case study.

---

Actual company names, domains, server names, addresses, configuration values, user records, internal statistics, credentials and screenshots have been intentionally omitted. These are narrative case studies, not production runbooks or audited claims of measured results.

[GitHub profile](https://github.com/PureAfrican-dev) | [LinkedIn](https://www.linkedin.com/in/alberttimpo/)
