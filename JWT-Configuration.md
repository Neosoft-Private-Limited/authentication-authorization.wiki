**As all the configuration is dynamic in the backend API, we provide JWT configurations in `appsettings.json`**

![jwt-settings](https://user-images.githubusercontent.com/92164758/208897402-cae2b42e-c447-4af5-80ad-cd16efa32824.png) 

We need some important properties like **Issuer**, **Key**, **Audience**

> Issuer: JWT Token Issuer is the party that "created" the token and signed it with its private key.

> Key: The secret key is combined with the header and the payload to create a unique hash. You are only able to verify this hash if you have the secret key.

> Audience: Here we provide client Id, it refers to the client application that will be requesting resources from the Resource Server.


### JWT

**We have configured JWT Bearer in `AuthServiceExtensions.cs` file in Auth layer**

![JWT Configuration](https://user-images.githubusercontent.com/92164758/209108257-11fdcd49-c6d3-4f70-8034-10dd4ceca743.png)


* Here we can configure, how and what should be validated.
* We can customize or add some custom logic regarding token, or authentication or other events.
* We have provided a commented code we can be used for testing purpose if we don't have issuer.
* We have added logic to manually add some permission(as in our case token didn't had permissions) it can be modified according to requirement or use case.
* We are reading JWT Settings and JWT Permissions from `appsetting.json` here.
* We have added some additional logic on some of the events related to authentication and authorization.