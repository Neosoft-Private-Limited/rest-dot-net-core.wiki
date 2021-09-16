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


We need to download **Docker** platform to run the integartion test cases. [Click here](https://docs.docker.com/desktop/windows/install/) to download it.
Docker is an open source _containerization_ platform. It enables developers to package applications into containers—standardized executable components combining application source code with the operating system (OS) libraries and dependencies required to run that code in any environment.

![IntegrationTestWorkflow](https://user-images.githubusercontent.com/80381121/133588771-ce11a689-03fa-4aac-a4f0-98b9697bf771.png)

### Steps to run Test Cases

We have a _docker-compose.yml_ file at the root of our repository which starts a SQL Server container for us. Now execute the below command at the root of repository,

```bash
docker-compose up 
```
_This command builds, (re)creates, starts, and attaches to containers for a service_.
![IntegrationTest5(cmd)](https://user-images.githubusercontent.com/80381121/133066061-243052b3-91ce-475f-9f0b-90e47def664c.png)

Right click on Test case application and click on **Run Tests** as shown below,

![IntegrationTest1](https://user-images.githubusercontent.com/80381121/133065904-4a72785e-1755-4d62-aee9-1361d59db06a.png)

Select **Test** in toolbar then select **Run All Tests** to run all test cases or **Test Explorer**.

![IntegrationTest2](https://user-images.githubusercontent.com/80381121/133066041-6c77d01d-7732-4278-943f-a0adc958e6fd.png)

This will display the list of test case methods. Then right click on the **_Get_CategoriesList_ReturnsSuccessResult_** method and click Run, and the result will be shown as below,

![IntegrationTest3](https://user-images.githubusercontent.com/80381121/133066047-110a09f2-773f-450c-ba9d-c0611f8a2b32.png)

All integration test cases,

![IntegrationTest4](https://user-images.githubusercontent.com/80381121/133066051-95a39061-5cde-4dfb-946b-71360948a2dd.png)

The **[Fact]** attribute will be green as test case is passed. **[Fact]** attribute, which is used by the **xUnit** framework, marking them as the actual testing methods.

![IntegrationTest6(fact)](https://user-images.githubusercontent.com/80381121/133075978-ad39b06f-5e73-46ed-a4b7-42a97ec19175.png)

CI Build Result,

Here docker-compose will start a SQL Server container for us.

![IntegrationTest(Build1)](https://user-images.githubusercontent.com/80381121/133247975-a247154e-d47e-4e34-969b-64da2b1d042c.png)

These are total integration test cases in project and the test result which is passed.

![IntegrationTest(Build2)](https://user-images.githubusercontent.com/80381121/133247986-e957621b-d486-4a42-adec-9eaa69f4cdb1.png)

### Demo

Demo video to get the clear result view of above implemented module.

[![IntegrationTestThumbnail](https://user-images.githubusercontent.com/80381121/133378350-a688960f-cc2e-425e-90c0-35a9f9fd2701.png)](https://user-images.githubusercontent.com/80381121/133377797-d2c95245-d2c3-4e3d-ae9d-65dc77ea1b41.mp4)


### Reference Links 
***