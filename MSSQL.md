### Description
You can create clean architecture project with **_MSSQL_** database either by using CLI or Visual Studio 2022

First We need to install **_clean architecture template_** using CLI and the command for the same is 

     dotnet new --install Neosoft.Technologies.Templates

If you want to install the specific version of this template then you can refer [this](https://www.nuget.org/packages/Neosoft.Technologies.Templates) link.

  ![templateInstall](https://user-images.githubusercontent.com/92291258/147443335-59652d3f-de28-4f62-81a4-4370b69d804e.png)

  The template is successfully installed.

#### Creating project using CLI
* In the command prompt head over to the folder where you want to create project and enter the following command => ```dotnet new neotech-ca -db MSSQL```

  ![CreateProject](https://user-images.githubusercontent.com/92291258/147346578-50362851-5545-4b1f-a002-114a0e851f24.png)
  
  Your project is created successfully.

#### By using Visual Studio 2022
* In the visual studio select **_Neosoft Technologies Clean Architecture (Neosoft Technologies)_** template and click **next**

  ![Select Template](https://user-images.githubusercontent.com/92291258/147340536-cbad4b15-bd94-461e-8647-5f6cdc8ad1db.PNG)

* Give a name to your project and click **next**

  ![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Now select **MSSQL** database from database provider dropdown and click **create**

  ![Select database](https://user-images.githubusercontent.com/92291258/147340568-1095b98d-aa45-4742-86f4-d777f900cbac.PNG)

  Your project is created successfully.

### Code

The changes are reflected in the following files-

* **HealthCheckExtension** 

  ![healthCheckExtension](https://user-images.githubusercontent.com/92291258/147347345-3c09a0bd-bd89-4cc3-9a36-e646e5eebde6.png)

* **IdentityServiceExtension**
  
  Respective migration files are also added.

  ![IdentityService](https://user-images.githubusercontent.com/92291258/147346585-78d309df-71e0-417c-8f32-0dd4507ad163.png)

* **PersistanceServiceRegistration**

  Respective migration files are also added.

  ![persistanceServiceRegistration](https://user-images.githubusercontent.com/92291258/147346586-024990a7-0769-40e0-82a2-5f2d2962eb7c.png)

* **DbFixture**

  ![apiIntegrationtest(DbFixture)](https://user-images.githubusercontent.com/92291258/147346587-130c5444-c4e1-484c-adad-245278edb621.png)

### HealthCheckUI

  ![HealthCheckUI1](https://user-images.githubusercontent.com/80381121/147356687-2e4e1985-00fe-4764-9389-20bc4d96cadd.png)

### Integration Test Case Result

  ![IntegrationTestCase](https://user-images.githubusercontent.com/87525401/147362122-bd750987-80f6-4584-8bed-ec6585a445a3.jpeg)


### Load Testing Result

![MsSql](https://user-images.githubusercontent.com/80381121/150533234-f537d68e-f757-49dd-8a9f-4de7ee1d5b75.png)

**To get the JMeter result [click here](https://github.com/NeoSOFT-Technologies/rest-dot-net-core/files/7922861/MsSqlLoadTestingJmeterResult.docx).**
