# SAML and OpenID Connect

## The SAML flow

![SAML flow](../../Screenshots/Lab%203/saml-flow.png)

How to read it: the browser sits in the middle because every SAML message passes through it. The application and the identity provider never talk to each other directly during a sign-in.

1. The user opens Salesforce in the browser.
2. Salesforce does not know who the user is, so it redirects the browser to the identity provider with an **AuthnRequest** ("who is this?").
3. The user types their password and completes MFA **at the identity provider**. This is the only place credentials are handled. (Marked with the star.)
4. The identity provider builds a **SAML Response containing a signed Assertion** and POSTs it back to Salesforce through the browser. (Marked "SIGNED".)
5. Salesforce checks the signature, the audience and the expiry, then creates a session.

### Three questions, answered

**1. What if an assertion meant for a different app is accepted?**
Someone holding a token issued for app A could replay it at app B and be signed in as that user. The audience check makes each app accept only assertions addressed to it.

**2. Why does an assertion expire within about an hour?**
A stolen assertion that worked forever would be a permanent key. A short lifetime shrinks the window for replay to under an hour.

**3. What does the app need in advance to check the signature?**
The IdP's public key, usually its signing certificate, shared once through metadata when the trust is set up. The IdP signs with its private key and the app verifies with the matching public key.

## The OpenID Connect flow

![OIDC flow](../../Screenshots/Lab%203/oidc-flow.png)

How to read it: the solid arrows go through the browser. The two dashed arrows are the **back channel**: the application talks directly to the identity provider, and the browser is not involved. That is the structural difference from SAML.

1. The user opens the app.
2. The app redirects the browser to the identity provider's **authorization endpoint** with its client ID, redirect URI, scope and a one-time **nonce**.
3. The user signs in with password and MFA at the identity provider (the star).
4. The identity provider sends a **short-lived authorization code** back to the app through the browser.
5. **Back channel:** the app exchanges the code at the **token endpoint**, directly with the identity provider.
6. **Back channel:** the identity provider returns the **ID token** (plus an access token).
7. The app checks the signature, audience, expiry and nonce, then creates a session.

### Three questions, answered

**1. ID token vs. access token**
The ID token says who you are: it is a signed statement for the app about the user's sign-in. The access token lets the app call an API on your behalf. Swapping them is risky: an API that accepts an ID token would let any app that was merely told who you are act as you, and an app that treated an access token as proof of identity could be fooled by a token issued for someone else.

**2. The nonce**
The app sends a random value and checks it comes back inside the token. That stops an attacker replaying an old or stolen token into a new login, because the old token carries a nonce this session never issued.

**3. The discovery document**
The IdP publishes its endpoints and signing keys at a well-known address, so apps read them instead of hard-coding them. If every app had the keys baked in, a key rotation would break sign-in everywhere until each app was updated by hand. With discovery, apps pick up the new keys automatically.

## Side by side

### What is the same
- The identity provider checks the password, and the application never sees it.
- The journey always starts when the user tries to open the app in their browser.
- The identity provider sends back a signed package of facts about the user (claims).
- That package names the one app it is meant for, and it expires, usually within about an hour.
- Both only work because the two sides set up trust before anyone signed in.

### What is different

| | SAML | OpenID Connect |
|---|---|---|
| Format | XML | JSON |
| The token is called | an assertion | an ID token (a JWT) |
| Does the app talk to the IdP directly? | No. Every message goes through the browser | Yes. The browser only carries a short-lived code; the app swaps it for tokens over the back channel |
| Where I meet it | Enterprise SaaS such as Salesforce, Workday and ServiceNow | Modern web and mobile apps, and APIs |

### Why SAML is still everywhere
OpenID Connect is newer, but companies keep software for many years, and a SAML integration that works gives nobody a business reason to replace it. Migrating costs time and risks breaking sign-in for everyone. So in practice an identity team supports both, and will for a long time.
