# Infrastructure Case Studies

These are a few projects I've worked on while supporting hybrid Microsoft infrastructure. I enjoy taking ownership of the investigation and implementation, consulting with specialists when I need another perspective, and verifying the results. I've left out organization names, machine identifiers, tenant details and internal data.

## Entra Cloud Sync migration

I migrated directory synchronization from the legacy Azure AD Connect implementation to Microsoft Entra Cloud Sync. I set up redundant agents, reviewed which Active Directory organizational units were in scope, and tested self-service password reset (SSPR) writeback to on-premises Active Directory. The important part was verifying that the identity and password flows worked as intended, not just that the agents were installed.

## File server recovery and cloud migration

When a file server failed, I worked to recover departmental data from Synology backups. I addressed path-related issues and moved data in batches to make verification more manageable. Departmental files were migrated to SharePoint and individual user files to OneDrive. This involved more than copying data: access permissions, user support and making sure employees could find their files were also important.

## Exchange mailbox recovery

After an Exchange mailbox reconnect, I investigated why the visible mailbox contents no longer matched the expected data. The issue involved the authority for Exchange attributes in the hybrid environment. I corrected that configuration, restored mail from a PST and verified the import. It reinforced the importance of understanding how on-premises and cloud-managed attributes interact before attempting recovery.

## TLS hardening and Kerberos troubleshooting

I enforced TLS 1.2 on applicable Windows servers and moved supported printer management interfaces to HTTPS. I also worked on a separate legacy Kerberos issue, rotating the single sign-on key to AES-256. A change to disable RC4 in Microsoft Entra Domain Services encountered a provisioning failure. I checked network security groups, routes and required connectivity before escalating it for further investigation. The RC4 disablement is not presented here as a completed change.

## Directory and license review

I reviewed historical sign-in activity across Active Directory and Microsoft Entra ID to identify potentially inactive accounts and opportunities to review unused licensing. Missing activity was not treated as proof that an account could be deleted. Service accounts, shared or guest identities and unclear ownership needed further investigation and business approval before any action.

The [PowerShell account review example](https://github.com/PureAfrican-dev/PowerShell-Automation) is an AI-assisted practice lab inspired by this work, using fictional account records rather than the original employer script or data.

## Related work

- [Microsoft 365 email security project](https://github.com/PureAfrican-dev/Microsoft-365-Security)
- [Azure infrastructure practice labs](https://github.com/PureAfrican-dev/Azure-Infrastructure-Labs)

[GitHub profile](https://github.com/PureAfrican-dev) · [LinkedIn](https://www.linkedin.com/in/alberttimpo/)
