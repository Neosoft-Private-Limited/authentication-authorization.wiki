## Introduction

_**IDP**_

An identity provider (IdP) stores and manages users' digital identities. Think of an IdP as being like a guest list, but for digital and cloud-hosted applications instead of an event. An IdP may check user identities via username-password combinations and other factors, or it may simply provide a list of user identities that another service provider (like an SSO) checks.

_**IAM**_

Identity and access management (IAM or IdAM for short) is a way to tell who a user is and what they are allowed to do. IAM is like the bouncer at the door of a nightclub with a list of who is allowed in, who isn't allowed in, and who is able to access the VIP area. IAM is also called identity management (IdM).

**Working**

![IDPIAM](https://user-images.githubusercontent.com/92291258/209277134-cbf7cc59-3cc9-4a60-90d5-19a846317f99.png)

**We have four IDP/IAM support in this project as of now**
1. AzureAD
2. Okta
3. KeyCloak
4. Auth0


These are the configurations for the same

```bash
interface IDENTITY_CONFIG {
  authority: string;
  client_id: string;
  redirect_uri: string;
  scope: string;
}
interface PROVIDERS {
  config: IDENTITY_CONFIG;
  name: string;
}

interface IDENTITY_PROVIDERS {
  KeyCloak?: PROVIDERS;
  Auth0?: PROVIDERS;
  Okta?: PROVIDERS;
  Azure?: PROVIDERS;
}

const KEYCLOAK_IDENTITY_CONFIG = {
  authority: "http://localhost:8080/realms/Neosoft",
  client_id: "React-Application",
  client_secret: "xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};

const AUTH0_IDENTITY_CONFIG = {
  authority: "https://dev-ba0ok41t.us.auth0.com",
  client_id: "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};

const OKTA_IDENTITY_CONFIG = {
  authority: "https://dev-76985921.okta.com",
  client_id: "xxxxxxxxxxxxxxxxxxxxxxxx",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};

const AZURE_ACTIVE_DIRECTORY_CONFIG = {
  authority:
    "https://login.microsoftonline.com/xxxxxxxxxxxxxxxxxxxxxxxxx",
  client_id: "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};

export const AuthProviders: IDENTITY_PROVIDERS = {
  KeyCloak: {
    config: KEYCLOAK_IDENTITY_CONFIG,
    name: "KeyCloak",
  },
  Auth0: {
    config: AUTH0_IDENTITY_CONFIG,
    name: "Auth0",
  },
  Okta: {
    config: OKTA_IDENTITY_CONFIG,
    name: "Okta",
  },
  Azure: {
    config: AZURE_ACTIVE_DIRECTORY_CONFIG,
    name: "Azure",
  },
};

```
