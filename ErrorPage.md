### Introduction
In this project we have created an error page that is displayed when the user is unauthorized to access some resources and tries to access those resources.

In authGuard we have a property named protect, if we are using that property for some appRoutes then it will prevent users from accessing resources that he is not authorized to access.


**Code Example of protect in authgaurd**

``` bash
<Route
     path="/viewCategory"
     element={
     <AuthGuard
         resource={access.resources.Category}
         scope={access.scopes.View}
         protect={access.protect}
         >
         <View />
     </AuthGuard>
           }
/>
```
In authGuard we are checking if protect property is used and if user is not authorized to access that resource we are showing _**401 error page**_

**Code example for the same**

```bash  
function isChildren(children: any, protect: any, authorized: any) {
  // This will execute when AuthGuard is invoked from AppRoutes
  if (protect) {
    return authorized ? children : <Error401 />;
  }
  // This will execute when AuthGuard is invoked from Action Buttons
  else {
    return authorized ? children : <></>;
  }
}
```
### Error Page

We are trying to access ViewOrder page and we are not authorized to access that resource

![errorPage](https://user-images.githubusercontent.com/92291258/208841550-afa508ee-38b7-486e-9122-f76e9877278c.png)
