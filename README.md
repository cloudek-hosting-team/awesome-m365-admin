# Awesome Microsoft 365 admin

A short, hand-picked list of documentation, free tools and scripts for people who run Microsoft 365, Entra ID and Exchange Online day to day. Official Microsoft sources come first. Items marked **(Cloudek)** are ours; everything else is independent.

Rules for this list: every link was opened and checked when added, nothing paid-only, and no link farms. Suggestions are welcome as pull requests.

## Contents

- [Identity and access (Entra ID)](#identity-and-access-entra-id)
- [Email security and deliverability](#email-security-and-deliverability)
- [Exchange Online](#exchange-online)
- [Security posture and monitoring](#security-posture-and-monitoring)
- [Devices (Intune)](#devices-intune)
- [PowerShell and Microsoft Graph](#powershell-and-microsoft-graph)
- [Licensing](#licensing)
- [Certificates and DNS](#certificates-and-dns)
- [Free browser tools](#free-browser-tools)

## Identity and access (Entra ID)

- [Conditional Access: common policies](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-policy-common) - Microsoft's baseline policy templates.
- [Security defaults](https://learn.microsoft.com/entra/fundamentals/security-defaults) - what they turn on and when to use Conditional Access instead.
- [Block legacy authentication](https://learn.microsoft.com/entra/identity/conditional-access/policy-block-legacy-authentication) - the Conditional Access policy and how to find who still uses it.
- [Best practices for Entra roles](https://learn.microsoft.com/entra/identity/role-based-access-control/best-practices) - least privilege, fewer than five Global Administrators, PIM.
- [Emergency access accounts](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access) - how to set up and monitor break-glass accounts.
- [Authentication methods activity](https://learn.microsoft.com/entra/identity/authentication/howto-authentication-methods-activity) - the MFA registration report.
- [Conditional Access Policy Reviewer](https://www.cloudekhosting.com/tools/conditional-access-policy-reviewer.html) **(Cloudek)** - reviews exported Conditional Access JSON in your browser for missing MFA, legacy authentication and risky exclusions.

## Email security and deliverability

- [Set up SPF](https://learn.microsoft.com/defender-office-365/email-authentication-spf-configure) - SPF for Microsoft 365 domains.
- [Set up DKIM](https://learn.microsoft.com/defender-office-365/email-authentication-dkim-configure) - enabling DKIM signing for custom domains.
- [Set up DMARC](https://learn.microsoft.com/defender-office-365/email-authentication-dmarc-configure) - publishing and moving from `p=none` to enforcement.
- [RFC 7489 (DMARC)](https://www.rfc-editor.org/rfc/rfc7489) and [RFC 7208 (SPF)](https://www.rfc-editor.org/rfc/rfc7208) - the standards, including the SPF 10-lookup limit.
- [Email sender requirements at Google](https://support.google.com/a/answer/81126) - bulk sender rules that affect anyone mailing Gmail users.
- [Email Health Check](https://www.cloudekhosting.com/tools/email-health-check.html) **(Cloudek)** - SPF, DKIM, DMARC, MX, MTA-STS and more from public DNS, with a score.
- [email-auth-check](https://github.com/cloudek-hosting-team/email-auth-check) **(Cloudek)** - the same checks as a zero-dependency Python command-line tool.
- [dmarc-check-action](https://github.com/cloudek-hosting-team/dmarc-check-action) **(Cloudek)** - a GitHub Action that fails a workflow when SPF or DMARC breaks.

## Exchange Online

- [Message trace](https://learn.microsoft.com/exchange/monitoring/trace-an-email-message/message-trace-modern-eac) - following a message through Exchange Online.
- [Message header analyzer](https://mha.azurewebsites.net/) - Microsoft's open-source header analyser.
- [Control outbound forwarding](https://learn.microsoft.com/defender-office-365/outbound-spam-policies-external-email-forwarding) - automatic external forwarding policy.
- [Exchange Online PowerShell](https://learn.microsoft.com/powershell/exchange/exchange-online-powershell) - connecting and the REST-based cmdlets.

## Security posture and monitoring

- [Microsoft Secure Score](https://learn.microsoft.com/defender-xdr/microsoft-secure-score) - what it measures and how to improve it.
- [Microsoft 365 service health](https://learn.microsoft.com/microsoft-365/enterprise/view-service-health) - where incidents and advisories appear.
- [Maester](https://maester.dev/) - open-source PowerShell test framework for Microsoft 365 security configuration.
- [CISA ScubaGear](https://github.com/cisagov/ScubaGear) - CISA's assessment tool for Microsoft 365 secure configuration baselines.
- [OpsPilot read-only reviews](https://www.cloudekhosting.com/opspilot-reports.html) **(Cloudek)** - graded Microsoft 365 reviews with the evidence behind each finding. Read-only; it never changes a tenant.

## Devices (Intune)

- [Compliance policies](https://learn.microsoft.com/mem/intune/protect/device-compliance-get-started) - getting started with device compliance.
- [Windows Autopilot](https://learn.microsoft.com/autopilot/overview) - overview and requirements.

## PowerShell and Microsoft Graph

- [Microsoft Graph PowerShell SDK](https://learn.microsoft.com/powershell/microsoftgraph/overview) - install, connect, find the right cmdlet.
- [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer) - try Graph requests in the browser.
- [Graph permissions reference](https://learn.microsoft.com/graph/permissions-reference) - which permission each call needs.
- [m365-admin-scripts](https://github.com/cloudek-hosting-team/m365-admin-scripts) **(Cloudek)** - read-only scripts for MFA registration, licence use, stale guests, expiring app secrets, admin roles and mail forwarding.

## Licensing

- [Microsoft 365 licensing service descriptions](https://learn.microsoft.com/office365/servicedescriptions/office-365-service-descriptions-technet-library) - what each plan includes.
- [Product names and service plan identifiers](https://learn.microsoft.com/entra/identity/users/licensing-service-plan-reference) - mapping SKU part numbers such as `SPE_E3` to product names.

## Certificates and DNS

- [Let's Encrypt documentation](https://letsencrypt.org/docs/) - free certificates and how ACME works.
- [SSL Labs server test](https://www.ssllabs.com/ssltest/) - grade a public TLS configuration.
- [cert-toolkit](https://github.com/cloudek-hosting-team/cert-toolkit) **(Cloudek)** - Bash scripts for CSRs with SANs, PFX to PEM, expiry checks and chain checks.
- [Engineer Workspace](https://www.cloudekhosting.com/workspace.html) **(Cloudek)** - browser-based certificate, DNS, email and network tools; browser-only tools need no sign-in.

## Free browser tools

- [Free IT admin tools](https://www.cloudekhosting.com/tools.html) **(Cloudek)** - subnet and DNS helpers, email checks, Microsoft 365 licence tools, log and token helpers.

## Licence

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): to the extent possible under law, the contributors have waived all copyright to this list. Maintained by [Cloudek](https://www.cloudekhosting.com).
