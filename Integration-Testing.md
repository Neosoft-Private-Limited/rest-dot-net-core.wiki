**Integration tests** ensure that an application's components function correctly at a level that includes the app's infrastructure and whole framework, often including the following components:

* Database
* File system
* Network appliances
* Request-response pipeline

ASP.NET Core supports integration tests using a unit test framework with a test web host and an in-memory test server.

We have used **xUnit Test Project** template for integration testing purpose.

### NuGet Packages
We need to installthese packages from NuGet Package Manager,
* **xunit**
* **xunit.runner.visualstudio**
* **AspNetCore.Mvc.Testing** – this package provides the TestServer and an important class WebApplicationFactory to help us bootstrap our app in-memory
* **Microsoft.EntityFrameworkCore.InMemory** – In-memory database provider