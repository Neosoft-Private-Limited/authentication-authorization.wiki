### AuthGuard

- AuthGuard is the Authorization guard which prevent unauthorized users from accessing the web page when they are not supposed to see it and redirect them to unauthorized page.

```react

<Route
              path="/createCategory"
              element={
                <AuthGuard
                  resource={access.resources.Category}
                  scope={access.scopes.Create}
                  protect={access.protect}
                >
                  <CreateCategory />
                </AuthGuard>
              }
            />
```

