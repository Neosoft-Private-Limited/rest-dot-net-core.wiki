### PostgreSql

You can create the **_Clean Architecture Project with PostgreSql Database_** either by CLI or by Visual Studio 2022

First we need to install **_clean architecture template_** using CLI and the command for the same is 

    dotnet new --install Neosoft.Technologies.Templates::1.1.0

![templateInstall](https://user-images.githubusercontent.com/92291258/147443335-59652d3f-de28-4f62-81a4-4370b69d804e.png)

  The template is successfully installed.

#### CLI
* Step 1:- Open the PowerShell in the folder where you need to create the project.
* Step 2:- Write this command:- 

   **```dotnet new neotech-ca -db PGSQL```**


![PS](https://user-images.githubusercontent.com/87525401/147341020-a180bb8a-8b9c-4b9f-aafd-d8dc312c7be2.PNG)

Your Project is created Successfully.

#### Visual Studio 2022
* Step 1:- In Visual Studio 2022, select the template **_Neosoft Technologies Clean Architecture_** and then click on **_Next_**.


![Select Template](https://user-images.githubusercontent.com/92291258/147340536-cbad4b15-bd94-461e-8647-5f6cdc8ad1db.PNG)

* Step 2:- Give the name of your Project and then click on **_Next_**.


![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Step 3:- Select the PGSQL Database from the Database Provider Dropdown and then click on **_Create_**.


![Select database](https://user-images.githubusercontent.com/92291258/147340568-1095b98d-aa45-4742-86f4-d777f900cbac.PNG)


### Code

The changes are reflected in the following file.

* **HealthcheckExtension.cs**


![HealthCheck](https://user-images.githubusercontent.com/87525401/147347060-ee6cd47f-736a-4b5b-b9f6-f0d81e9d462c.PNG)


* **IdentityServiceExtension.cs**


    Respective Migration files are also created

![Identity](https://user-images.githubusercontent.com/87525401/147345514-e52292f9-af8c-4e21-ae77-8087cc088a4e.PNG)


* **PersistenceServiceRegistration.cs**


    Respective Migration files are also created


![Persistence](https://user-images.githubusercontent.com/87525401/147345572-37d0d1fd-9c7f-4d41-a32c-aac0bf17742e.PNG)


* **DbFixture**


![IntegrationTest](https://user-images.githubusercontent.com/87525401/147347070-3f6e8618-873b-4c0e-9e45-d11d10c604d5.PNG)

### HealthCheck Result

![Health](https://user-images.githubusercontent.com/87525401/147354494-1ea60053-9885-44cd-ac90-8f6fc23d2253.PNG)


### Integration Test Result

![postgresql](https://user-images.githubusercontent.com/87525401/147361156-c87d7e7f-636b-4da7-a5e3-b3c937d51126.png)

### Load Testing Result

![Postgres](https://user-images.githubusercontent.com/80381121/150533251-73b2ccce-ada9-45ee-97a9-3800b15ba79e.png)

**To get the JMeter result [click here](https://github.com/NeoSOFT-Technologies/rest-dot-net-core/files/7914843/PostgresLoadTestingJmeterResult.docx).**
