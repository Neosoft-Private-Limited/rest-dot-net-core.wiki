
### Description
While working on an existing application or creating a new one, we may create multiple APIs that may be consumed by many clients. At some point in time we eventually run into the point where a breaking change might be inevitable. Due to this, we may need to provide more functionality in the existing APIs. However, existing Web API can be consumed by many clients so instead of replacing the existing API we would provide a new version of our API so that consumers of the former model would be still served.

There are several ways to version a RESTful API. we are going to use **URL based Versioning**. In this type of versioning, we can define versions in a URL so that it is more readable.

### NuGet Packages
* **Microsoft.AspNetCore.Mvc.Versioning**
* **Microsoft.AspNetCore.Mvc.Versioning.ApiExplorer**

### Code Snippet


```bash
services.AddSwaggerGen(options => options.OperationFilter<SwaggerDefaultValues>());
```

```bash
app.UseSwagger();
app.UseSwaggerUI(
            options =>
            {
                foreach (var description in provider.ApiVersionDescriptions)
                {
                    options.SwaggerEndpoint($"/swagger/{description.GroupName}/swagger.json", description.GroupName.ToUpperInvariant());
                }
            });
```

### Demo

[![Version-control](https://user-images.githubusercontent.com/80381121/131610890-64e6f273-da39-430c-b2f3-67ccc105d87b.png)](https://user-images.githubusercontent.com/80381121/131490660-e3d755bd-21c2-45d0-b762-be6ee9dca207.mp4)


### Reference Links 
***