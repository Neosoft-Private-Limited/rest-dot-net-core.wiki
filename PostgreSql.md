### PostgreSql

You can create the **_Clean Architecture Project with PostgreSql Database_** either by CLI or by Visual Studio 2022

#### CLI
* Step 1:- Open the PowerShell in the folder where you need to create the project.
* Step 2:- Write this command:
  ``` dotnet new neotech-ca -db PGSQL ```

![PS](https://user-images.githubusercontent.com/87525401/147341020-a180bb8a-8b9c-4b9f-aafd-d8dc312c7be2.PNG)

Your Project is created Successfully.

#### Visual Studio 2022
* Step 1:- In Visual Studio 2022, select the template **_Neosoft Technologies Clean Architecture_** and then click on **_Next_**.

![Select Template](https://user-images.githubusercontent.com/92291258/147340536-cbad4b15-bd94-461e-8647-5f6cdc8ad1db.PNG)

* step 2:- Give the name of your Project and then click on **_Next_**.

![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Step 3:- Select the PGSQL Database from the Database Provider Dropdown and then click on **_Create_**.

![Select database](https://user-images.githubusercontent.com/92291258/147340568-1095b98d-aa45-4742-86f4-d777f900cbac.PNG)


##### Code

The changes are reflected in the following file.

* HealthcheckExtension.cs

* IdentityServiceExtension.cs 

    Respective Migration files are also created

* PersistenceServiceRegistration.cs

    Respective Migration files are also created

* DbFixture


