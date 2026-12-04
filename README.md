# Entra ID Directory Foundation - Northwind Services

## Project Overview
Northwind Services is a growing 15-person organization transitioning from unmanaged, shared credentials and spreadsheet tracking to a centralized Identity and Access Management (IAM) framework using Microsoft Entra ID. 

This project establishes a standardized directory architecture, role-based access control (RBAC) groups, automated user provisioning pipelines, and audit log auditing to support scalable growth and security compliance.

---

## Business Scenario
Prior to this deployment, Northwind Services lacked standardized user naming, centralized access governance, and structured offboarding boundaries. 

### Organizational Breakdown
| Department | Headcount | Primary Functions & Notes |
| :--- | :--- | :--- |
| **Executive** | 2 | Owner / CEO and Executive support |
| **IT** | 3 | IT Manager, Systems Administrator, Help Desk Support |
| **Finance** | 2 | Payroll and invoicing management |
| **Sales** | 4 | Rapidly growing revenue execution team |
| **HR** | 2 | Onboarding, offboarding, and personnel records |
| **Contractors** | 2 | Non-employee consultants with fixed contract end dates |

---

## Tools Used
* **Identity Platform:** Microsoft Entra ID (Free Tier)
* **Data Structuring:** Microsoft Excel / CSV
* **Documentation & Version Control:** Markdown, Git, GitHub
* **Tenant Domain:** `hes7821gmail515.onmicrosoft.com`

---

## What I Built

### 1. Standardized Naming Conventions
Established UPN and security group conventions to prevent administrative sprawl and facilitate future rule-based access.
* **User Principal Names (UPN):** `firstname.lastname@hes7821gmail515.onmicrosoft.com`
* **Security Group Format:** `SEC-<Type>-<Value>` (e.g., `SEC-Dept-Sales`, `SEC-Role-Helpdesk`, `SEC-Type-Contractor`)

### 2. Identity Provisioning & Bulk Operations
* **Manual Provisioning:** Created the initial 5 administrative and core IT accounts manually to verify full attribute mapping (`displayName`, `userPrincipalName`, `jobTitle`, `department`, `manager`, `usageLocation`).
* **Bulk Import Execution:** Engineered and uploaded `users.csv` to bulk-provision the remaining 10 user accounts while ensuring 100% attribute consistency.

### 3. Role-Based Group Architecture
Created assigned Security groups mapping to business departments and cross-functional roles:
* `SEC-Dept-Executive`
* `SEC-Dept-IT`
* `SEC-Dept-Finance`
* `SEC-Dept-Sales`
* `SEC-Dept-HR`
* `SEC-Role-Helpdesk`
* `SEC-Type-Contractor`

### 4. Group Access Efficiency Analysis (The 16th User)
To measure administrative efficiency, a 16th user (`Chloe Bennett`) was onboarded to the Sales team. We evaluated the administrative overhead required to grant access to 4 core sales applications (Salesforce, Concur, Slack, Outreach):

* **With Group-Based Access:** **2 administrative steps** (Create user + assign to `SEC-Dept-Sales`). Total application grants required across 5 sales reps = **4 grants** (1 grant per app to the group).
* **Without Group-Based Access:** **6 administrative steps** (Create user + 4 individual application assignments). Total application grants required across 5 sales reps = **20 grants** (5 users × 4 apps).

> **Result:** Implementing group-based access reduced access assignment steps by **80%** across the team and eliminated orphaned permission risks during offboarding.

---

## Lab 2: Least Privilege and Admin Roles

### Project Overview
Assigned Microsoft Entra ID administrative roles to Northwind's IT staff using the principle of least privilege, designed an emergency access (break-glass) account, and tested where each role's boundaries actually sit.

### What I Built
* **Role assignments with written justification** ([docs_role-assignment-rationale.md](Docs/Lab%202/docs_role-assignment-rationale.md)):

| Person | Job | Role assigned | Why not the next role up |
| :--- | :--- | :--- | :--- |
| David Chen | Help Desk Technician | Helpdesk Administrator | User Administrator could delete users and reset limited admins' passwords |
| Alex Mercer | System Administrator | User Administrator | Global Administrator gives unrestricted control and tenant-takeover risk |
| Marcus Vance | IT Manager | Reports Reader | Oversight only needs read access to directory data and logs |
| 12 standard users | Business staff | No administrative role | Every extra admin account expands the attack surface |

* **Emergency access (break-glass) strategy:** a cloud-only Global Administrator account with split credential storage and twice-yearly verification, plus a documented plan to exclude it from Conditional Access and alert on every sign-in once Entra ID P1 and an Azure subscription are available ([docs_break-glass.md](Docs/Lab%202/docs_break-glass.md))
* **Help desk ticket exercise:** six realistic requests, my first guess at the role needed, and the actual least-privileged role ([docs_ticket-exercise.md](Docs/Lab%202/docs_ticket-exercise.md))
* **Global Administrator count kept at 2** (initial admin plus break-glass), within Microsoft's recommendation of fewer than 5

| Privileged role labels | Role boundary enforced |
| :--- | :--- |
| ![Privileged roles](Screenshots/Lab%202/roles-privileged-label%201.png) | ![Action blocked](Screenshots/Lab%202/action-blocked-boundary.png) |

### Key Takeaway
"Resetting a password" is not one permission. The role needed depends on the **target account**: Helpdesk Administrator for a standard user, User Administrator for a limited admin, and Privileged Authentication Administrator or Global Administrator for a highly privileged admin. Resetting an admin's password effectively lets you become that admin, which is why it is treated as a privilege escalation path.

### At Enterprise Scale
At 500+ users, roles should be assigned to role-assignable groups rather than individuals to prevent privilege drift. That requires Entra ID P1, so it was documented here as a free-tier gap.

---

## Lab 3: How a Login Actually Works (SAML and OpenID Connect)

### Project Overview
Documented what happens when someone clicks "sign in with your work account" and lands in an application without typing a password there. No console work: the goal was to build the mental model before configuring SSO in Lab 4.

### What I Built
* **Vocabulary:** identity provider, service provider, token, claim, assertion and federation, in my own words ([docs_vocabulary.md](Docs/Lab%203/docs_vocabulary.md))
* **Both flows diagrammed:** SAML (every message passes through the browser) and OpenID Connect (adds a direct back-channel call to the token endpoint), with written answers on audience checks, token lifetimes, signature keys, ID vs. access tokens, the nonce and discovery documents ([docs_saml-and-oidc.md](Docs/Lab%203/docs_saml-and-oidc.md))
* **Where trust comes from and what goes wrong:** the configuration exchanged before any sign-in, certificate expiry as a common outage, and why bearer tokens must be short-lived, audience-restricted, signed and sent over TLS ([docs_how-trust-works.md](Docs/Lab%203/docs_how-trust-works.md))
* **The explanation:** "I click login and land in Salesforce. What happened?" in about 300 words ([docs_the-explanation.md](Docs/Lab%203/docs_the-explanation.md))

| SAML | OpenID Connect |
| :--- | :--- |
| ![SAML flow](Screenshots/Lab%203/saml-flow.png) | ![OIDC flow](Screenshots/Lab%203/oidc-flow.png) |

### Key Takeaways
* The application never sees the password; the identity provider checks it in exactly one place.
* In SAML the application and identity provider never talk directly during sign-in; OpenID Connect adds a back channel the browser never sees.
* Tokens are bearer credentials, so short lifetimes, audience restriction, signatures and TLS exist to limit what a stolen token can do. MFA protects the sign-in, not a token stolen afterwards.

### What I Found Hardest
Keeping the ID token and the access token straight: one tells the application who I am, the other lets it call an API on my behalf, and using one in place of the other is a real security mistake.

---

## Repository Structure
```text
Entra-Directory-Foundation/
├── README.md
├── users.csv
├── Docs/
│   ├── Lab 1/   docs_org-design.md
│   ├── Lab 2/   docs_break-glass.md, docs_role-assignment-rationale.md, docs_ticket-exercise.md
│   └── Lab 3/   docs_vocabulary.md, docs_saml-and-oidc.md, docs_how-trust-works.md, docs_the-explanation.md
└── Screenshots/
    ├── Lab 1/   users, groups, profile and audit log screenshots
    ├── Lab 2/   role assignment and audit log screenshots
    └── Lab 3/   saml-flow.png, oidc-flow.png