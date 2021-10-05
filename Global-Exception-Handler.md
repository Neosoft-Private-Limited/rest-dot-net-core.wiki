### Description
Exception handling is one of the most important part of any application that needs to addressed and implemented properly. Exceptions are mainly means for the run time errors which occur during the execution time of the application. So, if this type of error is not properly handled, then the application will be terminated.

**The Global Exception Handler** is a type of workflow designed to determine the project’s behavior when encountering an execution error.
The benefit of implementing global exception handling is that you need to implement in at _one place_. Any exception occurs in your application will be handled, even when you add new controllers or new methods.

### Code Snippet
**_Custom Global Exception Handling Middleware_** is a piece of code that can be configured as a middleware in the ASP.NET Core pipeline which contains our custom error handling logics. There are a variety of exceptions that can be caught by this pipeline. This when configured in the Configure method of the **startup** class adds a middleware to the pipeline of the application that will catch any exceptions in and out of the application.

So, we need to configure _UseCustomExceptionHandler_ inside configure() of Startup.cs file.

```bash
app.UseCustomExceptionHandler();
```

This will create a **_MiddlewareExtensions_** file inside the _Middlerware_ folder of API as below,

```bash
code
```


```bash
code
```


```bash
code
```


```bash
code
```