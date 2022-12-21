## Introduction
* We have used .NET Core(v6.0) as a backend API, one can use any backend. 
* In `API` folder of we have our backend project, in order to run the project add database connection strings and need to implement the migration using command `update-database -context ApplicationDbContext` which is already created in `Persistence` layer ([same as boilerplate](https://github.com/NeoSOFT-Technologies/rest-dot-net-core-6/wiki/Database-Setup)).

### Authentication & Authorization
In order to work and test authentication and authorization in backend API, we have swagger implemented so we can use that.

Just click on Authorize and there would be a pop up.
![Auth in swagger](https://user-images.githubusercontent.com/92164758/208871461-11c4c848-9160-493b-9761-529923c62c25.png)

Enter access token along with `Bearer` keyword followed by a `<space>`. 
> Ex: `Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6Ii1LSTNROW5OUjdi...`

