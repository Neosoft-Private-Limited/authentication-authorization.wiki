**As all the configuration is dynamic in the backend API, we provide JWT configurations in `appsettings.json`**

![jwt-settings](https://user-images.githubusercontent.com/92164758/208897402-cae2b42e-c447-4af5-80ad-cd16efa32824.png) 

We need some important properties like **Issuer**, **Key**, **Audience**

> Issuer: JWT Token Issuer is the party that "created" the token and signed it with its private key.

> Key: The secret key is combined with the header and the payload to create a unique hash. You are only able to verify this hash if you have the secret key.

> Audience: Here we provide client Id, it refers to the client application that will be requesting resources from the Resource Server.


### JWT