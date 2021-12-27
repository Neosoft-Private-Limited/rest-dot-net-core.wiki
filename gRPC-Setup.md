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

  ![next](https://user-images.githubusercontent.com/42858836/147475356-b347e9dd-1f34-4610-aa4f-65fbc3481c6d.png)

* Now select **GRPC** from Communication Protocol dropdown and click **create**

  ![cp](https://user-images.githubusercontent.com/42858836/147475436-56122013-9817-4fc3-a775-aa60ae6fb04a.png)

  Your project is created successfully.

### Code

The changes are reflected in the following files-

* **Added GRPC Project** 

  ![Screenshot (256)](https://user-images.githubusercontent.com/42858836/147475484-78656429-c225-4b8e-b808-d630597dac7d.png)



