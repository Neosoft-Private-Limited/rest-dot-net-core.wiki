Controllers are a central part of any ASP.NET Core API service. As such, we should have confidence they behave as intended for our application. **Automated tests** can provide us with this confidence and can detect errors before they reach production.

![TestCase1](https://user-images.githubusercontent.com/80381121/132640329-39cd1c6b-7e9a-4408-acbe-5c787e4e6239.png)

The test pyramid illustrates that you should have a few **_UI tests_**, many **_Integration tests_**, and even more **_Unit tests_**.

* **UI Testing** — These tests ensure that proper testing coverage for business logic, corner cases and component interactions with unit and integration tests.
* **Integration Testing** — These tests ensure that component interactions work as expected against external artifacts like databases and file system.
* **Unit Testing** — These tests ensure that individual components of the application work as expected.


**Unit Testing** involves testing of small piece of functionality in a microservices. For eg. we have a **_CreateCategory_** method in our _Category_ controller and for that we have written **_Handle_EmptyCategory_AddedToCategoriesRepo_** and **_Handle_CategoryLength_GreaterThan_10_AddedToCategoryRepository_** unit test cases to validate if category name is empty or its length is more than 10 respectively.

![TestCase2](https://user-images.githubusercontent.com/80381121/134328869-f4b21b78-4ae7-4897-877a-ce86f3a89e12.png)


**Integration testing** sits in the middle of the automated test pyramid and ensures individual modules and components in our code can be successfully connected to produce the expected behavior. For the same **_CreateCategory_** method in our _Category_ controller we have written single integration test case named **_Post_Category_ReturnsSuccessResult_**, which tests the end-to-end functionality.

![TestCase3](https://user-images.githubusercontent.com/80381121/134328873-cb892629-49bd-4026-a9fc-fe34d8b664ac.png)

## Unit Testing 
**Unit testing** plays a very important role in making the software more maintainable. Unit tests involve **_testing a part of an application in isolation from its infrastructure and dependencies_**. It tests one small piece of functionality in a microservice. The unit represents a unit of work – usually a single method in our code.
A controller unit test avoids scenarios such as _filters_, _routing_, and _model binding_.

### Purposes of unit testing
The purposes of unit testing are:

* To segregate and test that each part of a program is working as expected.
* To increase confidence while modifying logic when maintaining code.
* To easily identify the defects in an application since unit testing data is closed to production.
* To verify the accuracy of each program unit.

We have used **xUnit Test Project** template for testing. The **xUnit** is an open-source unit testing tool for the .NET framework that simplifies the testing process.

### NuGet Packages

We need to install **xunit** and **xunit.runner.visualstudio** packages from NuGet Package Manager.

### Steps to run Test Cases
There are two ways to run a test case;
1. Right click on Test case application and click on **Run Tests** as shown below,

![UnitTest1](https://user-images.githubusercontent.com/80381121/132644449-b189505d-8757-4411-ab99-5203f4620b92.png)

2. Select **Test** in toolbar then select **Run All Tests** to run all test cases or **Test Explorer**.

![UnitTest2](https://user-images.githubusercontent.com/80381121/132644462-e2be87f0-5d9b-4769-8443-238b3028495b.png)

This will display the list of test case methods. Then right-click on the **_GetCategoriesListTest_** method and click Run, and the result will be shown as below,

![UnitTest4](https://user-images.githubusercontent.com/80381121/132666884-3905c65c-6a2e-49ed-abcd-b57bdbc7ea17.png)

The **[Fact]** attribute will be green as test case is passed.  **[Fact]** attribute, which is used by the **xUnit** framework, marking them as the actual testing methods.

![UnitTest6(Fact)](https://user-images.githubusercontent.com/80381121/132644526-53121074-50d6-461f-927a-0bee5b0e8e1a.png)

CI Build Result,

![UnitTest7(CiBuild)](https://user-images.githubusercontent.com/80381121/132665200-f6575c58-bb9c-4619-bde2-0abf38d4276b.png)

We have also integrated it with **sonarCloud**. [Click here](https://sonarcloud.io/dashboard?id=NeoSOFT-Technologies_rest-dot-net-core)  to **sign-in(through github account credentials)** to sonarCloud and go to **Coverage**.

![UnitTest9(SonarCloudPage)](https://user-images.githubusercontent.com/80381121/133204897-fe0226af-bc7d-40b0-a298-4a37682d3fb4.png)

Then select particular test case as shown below,

![UnitTest10(SonarCloudList)](https://user-images.githubusercontent.com/80381121/133204906-570ce667-0994-4ae8-bffd-5a861cf318db.png)

It will show code coverage for that test case. Code coverage is 100% for this unit test case.

![UnitTest8(SonarCloudCode)](https://user-images.githubusercontent.com/80381121/132665221-d94930b4-989e-4d03-9fb5-0b49ed48d1a6.png)

### Code Snippet

This is _GetCategoriesListQueryHandlerTests_ example code,

![UnitTest5(FullCode)](https://user-images.githubusercontent.com/80381121/132644514-d210b05b-4f5f-44f1-bb1a-bd500861818c.png)

### Demo

Demo video to get the clear result view of above implemented module.

[![DevOps](https://user-images.githubusercontent.com/80381121/133252159-0779c0c9-e78a-4326-bba4-4254a4b44121.png)](https://user-images.githubusercontent.com/80381121/133373316-9e187f71-8248-4ba8-a492-ea7b48fbfafc.mp4)



