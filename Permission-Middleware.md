We have implemented a middleware for handling resource based authorization.

In `PermissionMiddleware.cs` we have written logic where we are checking the requested controller and then checking for permission in claims, if user is authorized we are letting user proceed with the respective endpoint and if we find anything fishy we are blocking the request and sending response with appropriate HTTP error code.

> Resource based authorization occurs whenever the authorization depends on a specific resource that will be affected by an operation. let's say in surveys application, every survey has an owner and zero-to-many contributors.

    The owner can read, update, delete, publish, and unpublish the survey.
    The owner can assign contributors to the survey.
    Contributors can read and update the survey.
> *For more details on role based and resource based authorization [click here](https://github.com/microsoftdocs/architecture-center/blob/main/docs/multitenant-identity/authorize.md)*