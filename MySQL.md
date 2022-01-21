### Description
You can create **_clean architecture project with MySQL database_** either by using CLI or Visual Studio 2022

First We need to install **_clean architecture template_** using CLI and the command for the same is

    dotnet new --install Neosoft.Technologies.Templates::1.1.0

  ![templateInstall](https://user-images.githubusercontent.com/92291258/147443335-59652d3f-de28-4f62-81a4-4370b69d804e.png)

  The template is successfully installed.
#### Creating project using CLI
* In the command prompt head over to the folder where you want to create project and enter the following command => **```dotnet new neotech-ca -db MySQL```**

  ![Create command With MySQL](https://user-images.githubusercontent.com/92291258/147340240-86849092-f585-4266-80e5-3ada133cb3a0.png)

  Your project is created successfully.

#### By Using Visual Studio 2022
* In the visual studio select **_Neosoft Technologies Clean Architecture (Neosoft Technologies)_** template and click **next**

  ![Select Template](https://user-images.githubusercontent.com/92291258/147340536-cbad4b15-bd94-461e-8647-5f6cdc8ad1db.PNG)

* Give a name to your project and click **next**

  ![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Now select **MySQL** database from database provider dropdown and click **create**

  ![Select database](https://user-images.githubusercontent.com/92291258/147340568-1095b98d-aa45-4742-86f4-d777f900cbac.PNG)

  Your project is created successfully.

### Code

 The changes are reflected in the following files-

* **HealthCheckExtension** 

  ![HealthExtension](https://user-images.githubusercontent.com/92291258/147344009-53b915fb-45a0-47a9-b7e8-95e34c41d860.png)
  
* **IdentityServiceExtension**
  
  Respective migration files are also added.

  ![identityServiceExtension](https://user-images.githubusercontent.com/92291258/147344014-a82c3a2f-9d93-43f4-84eb-a62825144458.png)

* **PersistanceServiceRegistration**

  Respective migration files are also added.

  ![persistanceServiceRegistration](https://user-images.githubusercontent.com/92291258/147344017-34775351-2269-414c-840f-44a31064b10f.png)

* **DbFixture**

  ![apiIntegrationTest](https://user-images.githubusercontent.com/92291258/147344018-f3eab5e4-5259-4c49-ba14-942dd04c6cd2.png)

### HealthCheckUI

  ![HealthCheckUI](https://user-images.githubusercontent.com/80381121/147356686-eba2d105-7287-4062-bacc-bed1f732a6cc.jpeg)

### Integration Test Result

![IntegrationMysql](https://user-images.githubusercontent.com/87525401/147362561-5bb1ad55-1a9e-4acd-9b0b-f064bef56646.jpeg)
 
### Load Testing Result

![MySql](https://user-images.githubusercontent.com/80381121/150533166-61761847-5b97-4de5-979f-f696189418ea.png)

**To get the JMeter result [click here](https://github.com/NeoSOFT-Technologies/rest-dot-net-core/files/7914927/MySqlLoadTestingJmeterResult.docx).**