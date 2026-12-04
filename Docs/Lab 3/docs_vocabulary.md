# Vocabulary: six words in my own words

The one idea behind all of these: **the application never sees my password.** That is the whole point of federation.

**Identity provider (IdP)**
The system that verifies who I am, such as Microsoft Entra ID, Okta or Google. It holds my credential and vouches for me to other applications.

**Service provider (SP), also called the relying party (RP)**
The application I am trying to get into, such as Salesforce or ServiceNow. It trusts the identity provider to verify me and never sees my password.

**Token**
What the identity provider gives back after I have signed in, including any MFA. It is a package of information about me that the application can check and trust.

**Claim**
One statement about me inside the token. Examples: my roles and groups, my email, my department, or the fact that I completed MFA.

**Assertion**
SAML's name for its token. A SAML 2.0 assertion contains authentication, attribute and authorization statements, and it is signed by the identity provider so the application knows it is genuine.

**Federation**
Two systems agreeing in advance to trust each other's statements about users, so one authenticates me and the other accepts that. Deciding what I am allowed to access is a separate step.
