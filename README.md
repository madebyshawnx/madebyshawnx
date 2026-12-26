<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/homebanner-still.svg">
  <img src="assets/homebanner.svg" width="100%" alt="Banner reading: Welcome to my GitHub, Shawn Thomas. Product Management, AI and Automation, Cybersecurity, Cloud." />
</picture>

# Shawn Thomas

I'm a product leader who builds. This page collects my cloud and cybersecurity labs, which I designed, built and worked through myself. A first AI lab and a first product case study are on the way.

**Click around. Explore the work. See how I think, build and ship.**

## Start here

- **[Contoso Enterprise Identity Platform](https://github.com/madebyshawnx/CyberRange/tree/main/Contoso-Enterprise-Identity-Platform):** a hybrid identity environment, from Active Directory to Entra ID, with access managed in Terraform.
- **[Business Email Compromise Investigation](https://github.com/madebyshawnx/CyberRange/tree/main/Microsoft-365-Business-Email-Compromise-MFA-Fatigue):** following a simulated attack from repeated sign-in prompts to a fake invoice.
- **[Azure Two-Tier Architecture](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/010-setting-up-a-2-tier-architecture-in-azure):** a web server and a private database server in separate subnets.

All labs: **[CyberRange](https://github.com/madebyshawnx/CyberRange)** for security and identity, **[Cloud-Techniques](https://github.com/madebyshawnx/Cloud-Techniques)** for AWS and Azure.

## Identity and access management

| Lab | What it covers |
|---|---|
| [Contoso Enterprise Identity Platform](https://github.com/madebyshawnx/CyberRange/tree/main/Contoso-Enterprise-Identity-Platform) | Sign-in, access rights, hybrid identity and the identity lifecycle |
| [Enterprise Active Directory Administration](https://github.com/madebyshawnx/CyberRange/tree/main/Active-Directory-Enterprise-Administration) | Users, file shares, Group Policy and troubleshooting |
| [Entra ID Automation](https://github.com/madebyshawnx/CyberRange/tree/main/Automating-User-Role-Management-in-Microsoft-Entra-ID-with-PowerShell) | Users, groups and roles with PowerShell |
| [Kerberos and SQL Service Accounts](https://github.com/madebyshawnx/CyberRange/tree/main/Active-Directory-Kerberos-Authentication-SQL-Service-Account-Security-Lab) | Getting a service account to sign in with Kerberos |
| [Azure AD Tenant and MFA](https://github.com/madebyshawnx/CyberRange/tree/main/Azure-AD-Tenant-and-MFA-Setup) | A new tenant with multi-factor sign-in |
| [Active Directory on Azure VMs](https://github.com/madebyshawnx/CyberRange/tree/main/configure-ad-main) | A domain controller and a client in Azure |
| [Active Directory on AWS EC2](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/002-aws-ec2-configure-active-directory-adds) | A new domain on a Windows server in AWS |

## Threat detection and incident response

| Lab | What it covers |
|---|---|
| [Business Email Compromise](https://github.com/madebyshawnx/CyberRange/tree/main/Microsoft-365-Business-Email-Compromise-MFA-Fatigue) | A Microsoft 365 mailbox takeover, step by step |
| [Endpoint Compromise Investigation](https://github.com/madebyshawnx/CyberRange/tree/main/Enterprise-Endpoint-Compromise-Investigation-and-Attack-Reconstruction) | Rebuilding an attack from Defender XDR logs |
| [Tor Threat Hunt](https://github.com/madebyshawnx/CyberRange/tree/main/threat-hunting-scenario) | Finding Tor Browser use on a lab machine |
| [Password Spraying Detection](https://github.com/madebyshawnx/CyberRange/tree/main/Password-Spraying-Detection-in-Active-Directory) | Spotting one password tried on many accounts |
| [API Behavior Monitoring](https://github.com/madebyshawnx/CyberRange/tree/main/API-Behavior-Monitoring) | A Python script that warns about odd responses |

## Vulnerability management

| Lab | What it covers |
|---|---|
| [Vulnerability Management Program](https://github.com/madebyshawnx/CyberRange/tree/main/vulnerability-management-program--main) | A simulated program from policy to fixes, from 30 findings to 6 |
| [Tenable Scans on Windows](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/008-setting-up-a-virtual-machine-and-running-tenable-vulnerability-scans-in-azure) | Scanning a Windows machine in Azure |
| [Tenable Scans on Linux](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/009-running-vulnerability-scans-on-a-Linux-virtual-machine) | Scanning a Linux machine in Azure |

## Cloud engineering

| Lab | What it covers |
|---|---|
| [Azure Two-Tier Architecture](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/010-setting-up-a-2-tier-architecture-in-azure) | A web tier and a private database tier |
| [Azure Network Security Groups](https://github.com/madebyshawnx/CyberRange/tree/main/azure-network-protocols-main) | Controlling and reading traffic between machines |
| [Windows Server on AWS EC2](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/001-aws-ec2-launch-windows-vm-rdp) | Launching a server and connecting to it |
| [Static Website on Azure](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/007-how-to-host-a-static-website) | Hosting a site with no server |

## IT operations

| Lab | What it covers |
|---|---|
| [osTicket Installation](https://github.com/madebyshawnx/CyberRange/tree/main/osticket-prereqs-main) | Building a help desk system |
| [osTicket Setup](https://github.com/madebyshawnx/CyberRange/tree/main/post-install-config-main) | Roles, teams and response times |
| [Ticket Lifecycle](https://github.com/madebyshawnx/CyberRange/tree/main/ticket-lifecycle-main) | Working tickets from start to finish |
| [ServiceNow Tickets with PowerShell](https://github.com/madebyshawnx/Cloud-Techniques/tree/main/Labs/005-servicenow-provision-tickets-powershell) | Creating tickets from a script |

## In progress

- Active Directory: users, groups and bulk provisioning
- Recovering an EC2 machine after losing its key
- SIEM log analysis, and security automation with Shuffle and TheHive
- Hardening systems to DISA STIG benchmarks
- A first AI and machine learning lab, and a first product case study

## Certifications

<div>
  <img src="https://img.shields.io/badge/-PMP-2E3A87?&style=for-the-badge&logo=pmi&logoColor=white" alt="PMP" />
  <img src="https://img.shields.io/badge/-Security%2B-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white" alt="CompTIA Security+" />
  <img src="https://img.shields.io/badge/-SAFe%20POPM-FFB800?&style=for-the-badge&logo=scaled-agile-framework&logoColor=white" alt="SAFe POPM" />
  <img src="https://img.shields.io/badge/-PSPO%20I-0072C6?&style=for-the-badge&logoColor=white" alt="PSPO I" />
  <img src="https://img.shields.io/badge/-Prosci%20ADKAR-00A651?&style=for-the-badge&logoColor=white" alt="Prosci ADKAR" />
</div>
