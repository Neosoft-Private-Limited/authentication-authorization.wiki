### AuthGuard

- AuthGuard is the Authorization guard which prevent unauthorized users from accessing the web page when they are not supposed to see it and redirect them to unauthorized page.
Whenever you develop a Application there will be the need to restrict unauthenticated users to access certain parts of your application like only allow to access the resouces and methods which are allowed to that perticular user. But there is no built-in way to protect a <Route> from unrestricted access.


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

