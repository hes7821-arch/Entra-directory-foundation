# The explanation

> "I click login at work and land in Salesforce without typing a password there. Walk me through everything that happened."

## Written version

Before anyone signed in, Salesforce and our identity provider, Microsoft Entra ID, were set up to trust each other. Salesforce knows Entra's sign-in address and has Entra's public signing certificate. Entra knows Salesforce's identifier and the one reply URL it is allowed to send tokens to. That setup is the federation.

When I open Salesforce, it has no session for me, so it does not ask for a password. Instead it redirects my browser to Entra with a SAML authentication request: "who is this?"

Entra is the only place my credentials are ever checked. I did not have to type a password because I was already signed in to Entra earlier, when I signed in to my work computer or another work app, so Entra recognises my existing session. If I had not been, Entra would ask for my password and MFA here, and only here. Entra also checks that I am assigned to Salesforce and meet any access policies.

Entra then builds a SAML response containing an assertion: a package of claims about me, such as my email address, addressed to Salesforce and valid for a short time. Entra signs it with its private key and sends it back through my browser, which posts it to Salesforce's registered reply URL.

Salesforce checks three things: the signature is valid using Entra's public certificate, the assertion is addressed to Salesforce, and it has not expired. It matches my email to my Salesforce user and creates a session. I am in.

Two things to notice. Salesforce never saw my password. And the browser carried every message: Salesforce and Entra never talked to each other directly. Because the assertion is a bearer token, it is short-lived, signed and audience-restricted, so a stolen copy is worth as little as possible.

## Spoken version (about 90 seconds, for practice)

1. **Trust first:** Salesforce and Entra were set up in advance. Salesforce has Entra's public certificate; Entra knows Salesforce's ID and reply URL.
2. **Redirect:** I open Salesforce. No session, so it sends my browser to Entra with a SAML request: who is this?
3. **Sign-in at Entra only:** I'm already signed in to Entra from logging in to my work machine, so no password prompt. Otherwise password and MFA happen here, never at Salesforce. Entra also checks I'm assigned to the app.
4. **Signed assertion:** Entra builds a signed assertion with my claims, addressed to Salesforce, short-lived, and posts it back through my browser.
5. **Validate and session:** Salesforce checks signature, audience and expiry, maps me to my account and starts a session.
6. **The point:** Salesforce never sees my password, and every message went through my browser.
