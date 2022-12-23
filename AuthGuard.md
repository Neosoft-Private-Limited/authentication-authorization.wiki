### AuthGuard

- AuthGuard is the Authorization guard which prevent unauthorized users from accessing the web page when they are not supposed to see it and redirect them to unauthorized page.
- Whenever you develop a Application there will be the need to restrict unauthenticated users to access certain parts of your application like only allow to access the resouces and methods which are allowed to that perticular user. But there is no built-in way to protect a <Route> from unrestricted access.

- To access any route it require a user being authorized to visit a route (read: page). So if a user is not authorized for a specific page, they cannot access it. The most common example is authentication in a React application where a user can only access the protected pages when they are authorized (which means in this case being authenticated). Authorization goes beyond authentication though. For example, a user can also have permissions which give a user access to specific areas of the application.


```react

    <Route
     path="/createCategory"
     element={
     <AuthGuard
     resource={access.resources.Category}
     scope={access.scopes.Create}
     protect={access.protect}>
       <CreateCategory />
     AuthGuard>
     }
     />
```



## Permission Helper

with the help of permission helper we can get access token from local storage and retrives the user details, add some permission and scopes based on resources on it.
eg:
#Read access token from local storage.
```react 

let user: any =
    localStorage.getItem(
      "oidc.user:https://login.microsoftonline.com/1e3bab2c-ff49-4d6c-827a-5017e6fd859c:93220d6d-a71a-4e6f-9919-49ab354c35a0"
    ) || undefined;
  if (user) {
    user = JSON.parse(user);
  }
  return user?.id_token;

```


## OIDC Config

_What’s an authProvider?_ 

Just like a _dataProvider_, an _authProvider_ is an object that handles authentication and authorization logic. It exposes methods that react-admin calls when needed, and that you can call manually through specialized hooks.

In _oidc-config_ file, we have configured different IAM/IDP AuthProviders for authentication and authorization.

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
  client_secret: "wBJ2qPw8WhWK7NqD1iyM9K7NGirDOL47",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};

const AUTH0_IDENTITY_CONFIG = {
  authority: "https://dev-ba0ok41t.us.auth0.com",
  client_id: "GdSP4Sfu2zMq9trCY8pxHgtJ78aUPOXT",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};

const OKTA_IDENTITY_CONFIG = {
  authority: "https://dev-76985921.okta.com",
  client_id: "0oa7co7g2nnpRjjlh5d7",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};

const AZURE_ACTIVE_DIRECTORY_CONFIG = {
  authority:
    "https://login.microsoftonline.com/1e3bab2c-ff49-4d6c-827a-5017e6fd859c",
  client_id: "93220d6d-a71a-4e6f-9919-49ab354c35a0",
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


We can choose IAM/IDP from index file.

```bash
import { AuthProviders } from "./utils/oidc-config";

const Identityprovider: any = AuthProviders.Azure;
```
