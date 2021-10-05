### Description
**Exception handling** is one of the most important part of any application that needs to addressed and implemented properly. Exceptions are mainly means for the run time errors which occur during the execution time of the application. So, if this type of error is not properly handled, then the application will be terminated.

**The Global Exception Handler** is a type of workflow designed to determine the project’s behavior when encountering an execution error.
The benefit of implementing global exception handling is that you need to implement in at _one place_. Any exception occurs in your application will be handled, even when you add new controllers or new methods.

### Code Snippet
**_Custom Global Exception Handling Middleware_** is a piece of code that can be configured as a middleware in the ASP.NET Core pipeline which contains our custom error handling logics. There are a variety of exceptions that can be caught by this pipeline. This when configured in the Configure method of the **startup** class adds a middleware to the pipeline of the application that will catch any exceptions in and out of the application.

So, we need to configure _UseCustomExceptionHandler_ inside configure() of Startup.cs file.

![Exception1](https://user-images.githubusercontent.com/80381121/136019424-1cef9c6c-db06-41cc-a76d-2f8317c31e03.png)

```bash
app.UseCustomExceptionHandler();
```

Now create a **_MiddlewareExtensions_** file inside the _Middlerware_ folder of API to add this middleware to the application pipeline as below,

![Exception2](https://user-images.githubusercontent.com/80381121/136019429-12b9d07b-694d-491b-bb70-0b8f1f419224.png)

```bash
public static class MiddlewareExtensions
    {
        public static IApplicationBuilder UseCustomExceptionHandler(this IApplicationBuilder builder)
        {
            return builder.UseMiddleware<ExceptionHandlerMiddleware>();
        }
    }
```

Create a class **Response** inside _Responses_ folder of _Application_ to send uniform responses no matter what kind of requests it gets hit with. This make the work easier for whoever is consuming the API.

```bash
public class Response<T>
    {
        public Response()
        {
        }
        public Response(T data, string message = null)
        {
            Succeeded = true;
            Message = message;
            Data = data;
        }
        public Response(string message)
        {
            Succeeded = false;
            Message = message;
        }
        public bool Succeeded { get; set; }
        public string Message { get; set; }
        public List<string> Errors { get; set; }
        public T Data { get; set; }
    }
```
The **Response** class is of a generic type, meaning any kind of data can be passed along with it. _Data_ property will hold the actual data returned from the server. _Message_ contains any Exceptions or Info message in string type. And finally there is a boolean that denotes if the request is a _success_. 

As mentioned earlier, let’s also create a Global Exception Handling Middleware. Create a new class and name it _ExceptionHandlerMiddleware.cs_ inside the Middleware folder of API as below,

```bash
public class ExceptionHandlerMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly ILogger _logger;

        public ExceptionHandlerMiddleware(RequestDelegate next ,ILogger<ExceptionHandlerMiddleware> logger)
        {
            _next = next; _logger = logger;
        }

        public async Task Invoke(HttpContext context)
        {
            try
            {
                await _next(context);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "", null);
                await ConvertException(context, ex);
            }
        }

        private Task ConvertException(HttpContext context, Exception exception)
        {
            HttpStatusCode httpStatusCode = HttpStatusCode.InternalServerError;

            context.Response.ContentType = "application/json";

            var result = string.Empty;

            switch (exception)
            {
                case ValidationException validationException:
                    httpStatusCode = HttpStatusCode.BadRequest;
                    result = GetErrorMessages(validationException.ValdationErrors);
                    break;
                case BadRequestException badRequestException:
                    httpStatusCode = HttpStatusCode.BadRequest;
                    result = GetErrorMessage(badRequestException.Message);
                    break;
                case NotFoundException notFoundException:
                    httpStatusCode = HttpStatusCode.NotFound;
                    result = GetErrorMessage(notFoundException.Message);
                    break;
                case ApplicationException appexception:
                    httpStatusCode = HttpStatusCode.BadRequest;
                    result = GetErrorMessage(appexception.Message);
                    break;
                case Exception ex:
                    httpStatusCode = HttpStatusCode.BadRequest;
                    result = GetErrorMessage("Internal server error occurred contact dev team.");
                    break;
            }

            context.Response.StatusCode = (int)httpStatusCode;
                       
            return context.Response.WriteAsync(result);
        }

        private string GetErrorMessage(string message)
        {
            var response = new Response<string>();
            response.Succeeded = false;
            response.Errors = new List<string>();
            response.Errors.Add(message);
            return JsonConvert.SerializeObject(response);

        }

        private string GetErrorMessages(List<string> messages)
        {
            var response = new Response<string>();
            response.Succeeded = false;
            response.Errors = new List<string>();
            response.Errors= messages;
            return JsonConvert.SerializeObject(response);

        }
    }
```

With that done, let’s run the application and throw the case _Exception_ exception in the Get method of the default controller and see how the error get’s displayed on Swagger.

![Exception3](https://user-images.githubusercontent.com/80381121/136020988-cf147adb-a524-4577-ac89-1ce42ac10e51.png)