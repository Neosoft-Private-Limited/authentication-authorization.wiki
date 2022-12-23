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

We are trying to access DeleteCategory page and we are not authorized to access that resource

![DeleteCategory](https://user-images.githubusercontent.com/92291258/209274105-0a31feca-fbd5-40cf-a493-e65e0b7c101a.png)
