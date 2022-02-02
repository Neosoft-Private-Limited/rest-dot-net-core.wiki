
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


### Demo

Demo video to get the clear result view of above implemented module.

[![Setup Demo](https://user-images.githubusercontent.com/80381121/131613698-630e7eb2-a7f5-4d5d-8cab-c37cf6822f1e.png)](https://user-images.githubusercontent.com/80381121/132301809-1cb8aee4-54a2-40c1-8aa0-c0394b731bd2.mp4)
