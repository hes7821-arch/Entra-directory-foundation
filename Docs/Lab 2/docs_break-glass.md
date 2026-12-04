## Emergency Access (Break-Glass) Strategy

To prevent administrative lockout during cloud identity provider outages, MFA service disruptions, or misconfigured Conditional Access policies, an Emergency Access (Break-Glass) account has been established for the tenant.

### 1. Account Naming & Design
* **User Principal Name:** `emergencyadmin@hes7821gmail515.onmicrosoft.com`
* **Account Type:** Cloud-only (never synced from on-premises AD to avoid sync dependencies).
* **Role Assignment:** Permanently assigned the **Global Administrator** role.
* **Credential Storage:** Uses a high-entropy, 32-character passphrase split across two secure physical locations (e.g., physical safe / encrypted vault).

### 2. Policy Exclusions & MFA Rationale
* **Conditional Access Exclusion (planned):** To be explicitly excluded from all current and future Conditional Access (CA) policies, including mandatory MFA and location-based blocking. Conditional Access requires Microsoft Entra ID P1, so this is documented as the design rather than configured in this free-tier lab.
* **Rationale:** If an external authentication service, telephony provider, or MFA service experiences a critical outage, standard administrators would be locked out of the tenant. Excluding this emergency account ensures system access remains possible under disaster scenarios.

### 3. Monitoring & Incident Response
* **Audit & Sign-in Alerts (planned):** Route sign-in logs through Microsoft Entra ID Diagnostic Settings to Log Analytics / Microsoft Sentinel to trigger an immediate High-Severity alert whenever this UPN signs in. This requires an Azure subscription, so it is documented as the design rather than configured in this free-tier lab.
* **Routine Verification:** Credential validity and exclusion group membership are audited on a bi-annual rotation schedule.