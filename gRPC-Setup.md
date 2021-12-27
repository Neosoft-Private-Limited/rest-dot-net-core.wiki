### Description
You can create clean architecture project with **gRPC** either by using CLI or Visual Studio 2022

First We need to install **_clean architecture template_** using CLI and the command for the same is 

     dotnet new --install Neosoft.Technologies.Templates::1.1.3

  The template is successfully installed.

#### Creating project using CLI
* In the command prompt head over to the folder where you want to create project and enter the following command => ```dotnet new neotech-ca -db MSSQL -com GRPC```
  
  Your project is created successfully.

#### By using Visual Studio 2022
* In the visual studio select **_Neosoft Technologies Clean Architecture (Neosoft Technologies)_** template and click **next**

  ![Select Template](https://user-images.githubusercontent.com/92291258/147340536-cbad4b15-bd94-461e-8647-5f6cdc8ad1db.PNG)

* Give a name to your project and click **next**

  ![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Now select **GRPC** from Communication Protocol dropdown and click **create**

  ![Select database](https://user-images.githubusercontent.com/92291258/147340568-1095b98d-aa45-4742-86f4-d777f900cbac.PNG)

  Your project is created successfully.

### Code

The changes are reflected in the following files-

* **Added GRPC Project** 

  ![healthCheckExtension](https://user-images.githubusercontent.com/92291258/147347345-3c09a0bd-bd89-4cc3-9a36-e646e5eebde6.png)


