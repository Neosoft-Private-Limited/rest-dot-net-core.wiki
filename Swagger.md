## Swagger

### Description
[Swagger UI](https://swagger.io/tools/swagger-ui/) allows anyone — be it your development team or your end consumers — to visualize and interact with the API’s resources without having any of the implementation logic in place. It’s automatically generated from your OpenAPI (formerly known as Swagger) Specification, with the visual documentation making it easy for back end implementation and client side consumption.

### Browser Support
Swagger UI works in the latest versions of Chrome, Safari, Firefox, and Edge.

### NuGet Packages
We need to install **Swashbuckle.AspNetCore** and **Swashbuckle.AspNetCore.Swagger** packages from NuGet Package Manager.


### Code Snippet


We need to write extension service class code for *AddSwaggerExtension* as below,
```bash
public static void AddSwaggerExtension(this IServiceCollection services)
        {
            services.AddSwaggerGen(c =>
            {
                c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
                {
                    Description = @"JWT Authorization header using the Bearer scheme. \r\n\r\n 
                      Enter 'Bearer' [space] and then your token in the text input below.
                      \r\n\r\nExample: 'Bearer 12345abcdef'",
                    Name = "Authorization",
                    In = ParameterLocation.Header,
                    Type = SecuritySchemeType.ApiKey,
                    Scheme = "Bearer"
                });

                c.AddSecurityRequirement(new OpenApiSecurityRequirement()
                  {
                    {
                      new OpenApiSecurityScheme
                      {
                        Reference = new OpenApiReference
                          {
                            Type = ReferenceType.SecurityScheme,
                            Id = "Bearer"
                          },
                          Scheme = "oauth2",
                          Name = "Bearer",
                          In = ParameterLocation.Header,

                        },
                        new List<string>()
                      }
                    });
                c.OperationFilter<FileResultContentTypeOperationFilter>();
            });
        }
```

Now we need to configure *AddSwaggerExtension* and *AddSwaggerGen* to service in Startup.cs class. Please refer to the below snippet which is required to set up Swagger UI.

![Swagger_1](https://user-images.githubusercontent.com/80381121/131788871-f4183899-60a9-4dd1-91b9-f15264bef2e6.png)

![Swagger_2](https://user-images.githubusercontent.com/80381121/131657420-31f4019c-2ca5-4213-adca-792fafaee399.png)



Swagger UI Page will look like as below, 

![Swagger](https://user-images.githubusercontent.com/80381121/131624965-8348c7f3-d37c-41ef-9903-bdbd2e5c7ceb.PNG)

### Demo

Demo video to get the clear result view of above implemented module.

[![Swagger](https://user-images.githubusercontent.com/80381121/131610890-64e6f273-da39-430c-b2f3-67ccc105d87b.png)](https://user-images.githubusercontent.com/80381121/131336267-27fe6895-547f-4dbb-b53a-36ba565cd133.mp4)


### Reference Links 
***