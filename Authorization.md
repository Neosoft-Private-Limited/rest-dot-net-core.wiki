### Description

**Authorization** is the process of checking privileges for a user to access specific modules in an application. Simply it is the process of determining whether a user has access to a resource after authentication based on their identity and check the user has sufficient rights to access the requested resources. Resources can be ASP.NET web page, media files, Compressed file, etc.

We have used **JWT(JSON Web Token) Role-based Authorization**. Authorizing based on roles is available out-of-the-box with ASP.NET Identity. As long as the bearer token used for authentication contains a roles element, ASP.NET Core’s JWT bearer authentication middleware will use that data to populate roles for the user.

So, a roles-based authorization attribute (like **[Authorize(Roles = "Administrator")]** to limit access to admins) can be added to APIs and work immediately.


### Code Snippet

