# How trust works

## Where the trust actually comes from

Before anyone ever signs in, an administrator on each side exchanges setup information. That setup **is** the federation. Every sign-in afterwards simply follows an agreement that already exists.

What gets exchanged, and why each piece matters:

1. **An identifier for the application** (for example "salesforce-prod"). The identity provider uses it to know which app is asking, and writes it into the token as the **audience**. The application then checks: is this token addressed to me?
2. **A reply URL.** This is the only address the identity provider is allowed to send the token to, and it is registered in advance. That stops an attacker from asking the identity provider to send a real user's token to a website they control. It is a security control, not paperwork.
3. **The identity provider's public signing certificate.** The identity provider signs every token with a private key it never shares. The application gets the matching public key so it can check the signature. Nothing secret is handed over: everyone can recognise the signature, but only the identity provider can make it.
4. **Which claims to send**, such as email, name, department or groups, so the application gets the information it needs.

### What happens when the signing certificate expires unplanned?
The identity provider's signing certificate has an end date. If nobody renews it and updates the applications in time, every application that trusts it starts rejecting the signatures at the same moment, and nobody can sign in to any connected app. It is a company-wide outage caused by a missed renewal, and one of the most common self-inflicted outages in enterprise identity. The fix is to send expiry warnings to more than one person and to plan the certificate rollover ahead of time.

## What goes wrong

Both SAML and OpenID Connect issue **bearer credentials**. Like cash or a concert wristband, whoever holds the token can use it. The application does not check that the person presenting it is the person it was issued to, so **a stolen token is a valid token until it expires**. Every other part of the design exists to limit what a stolen token can do, and for how long.

| Protection | What it does | What happens without it |
|---|---|---|
| **TLS on every leg** | Encrypts the token while it travels between browser, application and identity provider | Anyone on the network path could copy the token in transit and use it |
| **Short lifetimes** | Tokens stop working after about an hour | A stolen token would work forever, a permanent key |
| **Audience check** | Each application accepts only tokens addressed to it | A token from a low-value app could be replayed to sign in to a high-value one |
| **Signature validation** | Proves the identity provider issued the token and nobody changed it | Anyone could write their own token ("I am an administrator") and the application would believe it. That is no security at all |
| **MFA** | Makes the initial sign-in much harder to fake, because a stolen password alone is not enough | MFA does nothing about a token stolen **after** sign-in. The thief never signs in; they just present the token |

The MFA point is the one to remember: MFA protects the front door, not the wristband handed out afterwards. That is why short token lifetimes, revoking sessions when someone leaves or is compromised, and features such as Continuous Access Evaluation still matter after MFA is in place.

The trade-off behind all of this: federation means a password is checked in exactly one place, which is a big security win, but it also makes the identity provider a single point of compromise. Much of identity security is spent protecting it.
