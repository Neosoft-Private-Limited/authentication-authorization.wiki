## Introduction

**AzureAD**

Azure Active Directory is Microsoft’s multi-tenant, cloud-based directory and identity management service. For an organization, Azure AD helps employees sign up to multiple services and access them anywhere over the cloud with a single set of login credentials.

_**Steps to configure our application in AzureAD-**_

* First go to your Azure Dash-Board and click AzureAD

![1](https://user-images.githubusercontent.com/92291258/209283231-635780d7-88aa-4de1-ba95-c7d7c7a3a9ff.png)

* Select app registration from left menu

![2](https://user-images.githubusercontent.com/92291258/209283194-64396de4-26b1-4660-b419-8ab5d12b3d00.png)

* Click new registration

![3](https://user-images.githubusercontent.com/92291258/209283197-9c95c5ae-126f-49df-9ad5-3f57db0f0fc2.png)

* Fill details and click register

![4](https://user-images.githubusercontent.com/92291258/209283198-fb0cdaff-82a3-42bd-be26-3e738ad52386.png)

_**Code snippet of configuration in our application**_

```bash
const AZURE_ACTIVE_DIRECTORY_CONFIG = {
  authority:
    "https://login.microsoftonline.com/1e3bab2c-ff49-4d6c-827a-5017e6fd859c",
  client_id: "93220d6d-a71a-4e6f-9919-49ab354c35a0",
  redirect_uri: "http://localhost:3000/callback",
  scope: "openid profile email",
};
```

**To use azure as default in our application we need to use azure in our index.tsx**

```bash 
const Identityprovider: any = AuthProviders.Azure;
const oidc = {
  config: Identityprovider.config,
  name: Identityprovider.name,
};
```


