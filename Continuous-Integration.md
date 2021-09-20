A **Continuous Integration(CI)** pipeline is a series of steps that must be performed in order to deliver a new version of software. **Continuous Integration** is a software development method where members of the team can integrate their work at least once a day. In this method, every integration is checked by an automated build to search the error.

### Stages of a CI pipeline
* **Check-in/Source Code**
* **Build and Unit Test**
* **SonarQube**
* **Integration Test**

### CI Pipeline Workflow

![CiPipelineWorkflow](https://user-images.githubusercontent.com/80381121/133959927-f5df7b57-d412-460e-8f76-13c41df6e15d.png)

### 1. **Check-in/Source Code**
**Check-in/Source Code** - In the source stage, CI pipeline is triggered by a code repository. Any change in the program triggers a notification to the CI tool that runs an equivalent pipeline.

These are the _All Workflows_, 

![CI_Stages1](https://user-images.githubusercontent.com/80381121/133996661-96fff99a-559f-41c5-b818-8cf3aad49b2a.png)

### 2. **Build and Unit Test**
**Build** - The stage where the application is compiled. This is the second stage of the CI/CD Pipeline in which you merge the source code and its dependencies. It is done mainly to build a runnable instance of software.

**Build running steps -**
![CI_StagesBuild1](https://user-images.githubusercontent.com/80381121/133996677-8789a6b7-8926-4bb8-9d19-ef043dd221c3.png)

**Build Succeeded -**
![CI_StagesBuild2](https://user-images.githubusercontent.com/80381121/133996681-9fe5cfaf-c5c5-4459-9207-595c5c96019d.png)

### 3. **SonarQube Analysis**
**SonarQube** is an Open Source tool for continuous inspection of code quality. SonarQube has a collection of rules to analyze source code at compile time to identify potential vulnerabilities, bugs, anti-patterns, refactoring and poor coding practices. 

**Sonar Scan running steps -** 
![CI_StagesSQ1](https://user-images.githubusercontent.com/80381121/133997390-44b9611b-0a9a-4d0c-899c-a687fb329896.png)

**SonarScan Passed Result -**
![CI_StagesSQ2](https://user-images.githubusercontent.com/80381121/133996859-2263a56d-c863-4cd1-aa51-b96df9fb5282.png)

### 4. **SonarQube Quality Gate**
**Quality Gates** are the set of conditions a project must meet before it should be pushed to further environments. It is combination of various conditions, against which SonarQube server measures project quality thresholds. Quality Gates considers all of the quality metrics for a project and assigns a passed or failed designation for that project.

![CI_QG](https://user-images.githubusercontent.com/80381121/133997917-f2c12cac-5c15-455b-b7ce-c7b70115aaaa.png)

### 5. **Docker-Compose**

Compose is a tool for defining and running multi-container Docker applications. We have a docker-compose.yml file at the root of our repository which starts a SQL Server container for us. 
```bash
docker-compose up 
```
_This command builds, (re)creates, starts, and attaches to containers for a service_.

### 6. **Test(Integration)**
**Integration Test** - Test Stage includes the execution of integration tests to validate the correctness of code and the behaviour of the software. This stage prevents easily reproducible bugs from reaching the clients. 

**Integration Test running steps -**

![CI_StagesIT1](https://user-images.githubusercontent.com/80381121/133996709-d31491e2-5d4f-458e-9487-fd36f258572d.png)

These are total integration test cases in project and the test result which is passed.

![IntegrationTest(Build2)](https://user-images.githubusercontent.com/80381121/133247986-e957621b-d486-4a42-adec-9eaa69f4cdb1.png)











![CI_StagesCQ1](https://user-images.githubusercontent.com/80381121/133996687-9571b6c8-eeae-4f96-a555-c4929cc98515.png)
