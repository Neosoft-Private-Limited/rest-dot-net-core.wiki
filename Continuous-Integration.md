A **Continuous Integration(CI)** pipeline is a series of steps that must be performed in order to deliver a new version of software. **Continuous Integration** is a software development method where members of the team can integrate their work at least once a day. In this method, every integration is checked by an automated build to search the error.

### Stages of a CI pipeline
* Check-in/Source Code
* Build
* SonarQube
* Test(Integration)

**Check-in/Source Code** - In the source stage, CI pipeline is triggered by a code repository. Any change in the program triggers a notification to the CI tool that runs an equivalent pipeline.

**Build** - The stage where the application is compiled. This is the second stage of the CI/CD Pipeline in which you merge the source code and its dependencies. It is done mainly to build a runnable instance of software.

**SonarQube** is an Open Source tool for continuous inspection of code quality. SonarQube has a collection of rules to analyze source code at compile time to identify potential vulnerabilities, bugs, anti-patterns, refactoring and poor coding practices. 


**Quality Gates** are the set of conditions a project must meet before it should be pushed to further environments. It is combination of various conditions, against which SonarQube server measures project quality thresholds. Quality Gates considers all of the quality metrics for a project and assigns a passed or failed designation for that project.

**Test** - Test Stage includes the execution of automated tests to validate the correctness of code and the behaviour of the software. This stage prevents easily reproducible bugs from reaching the clients. 


CD
* Release
* Deploy

***

Three Pipelines,
1. Ci.yml
1. Build.yml
1. Integration


* GIT Hub action
* Code checkin 
* Pull request
* Work flow trigger
* Reviewer ==> approval
* Main Branch 
* Work flow  
![CiPipelineWorkflow](https://user-images.githubusercontent.com/80381121/133959927-f5df7b57-d412-460e-8f76-13c41df6e15d.png)