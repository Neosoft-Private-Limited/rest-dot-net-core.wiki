### Description
When you create a new .NET Core project with **dotnet new** command it is possible to select from a list of predefined templates. This is a very handy feature, but out-of-the-box templates are not really convenient, additional changes are required afterwards to make the project fit for its purpose. In a situation where many projects with similar structures are created, such as many micro-services, a custom template is very helpful. Users can define a custom template and easily create new projects out of it.
In order to convert our solution to template, we need to make some changes to our existing solution.

### Steps to make solution template-ready
* Change solution, project and folder names to simpler ones like NeoCA

![Solution, Projects and Folders name](https://user-images.githubusercontent.com/80379995/176360698-a4a40162-7dcb-45ea-8a70-64270445ab2b.png)
* Hide the .vs folder if not hidden already

![.vs hidden](https://user-images.githubusercontent.com/80379995/176361145-5a2b7764-0514-4f0c-91bd-816937c60216.png)

* Remove user secrets and drive connection strings from appsettings
* Change names of context classes and connection strings in all the appsettings files

![Context classes](https://user-images.githubusercontent.com/80379995/176361553-bb7106f6-f46f-42fa-a33b-070e92fd1626.png)
```bash
"ConnectionStrings": {
    "ApplicationConnectionString": "",
    "IdentityConnectionString": "",
    "HealthCheckConnectionString": ""
  }
```
* Remove dbProvider from appsettings
* Remove dbProvider switch case from HealthCheckExtensions, IdentityExtensions, PersistenceExtensions and DbFixture
* Add if else in .csproj for database related packages if not present
1. NeoCA.Api.csproj
```bash
		<!--#if (Database == "MSSQL")-->
		<PackageReference Include="AspNetCore.HealthChecks.SqlServer" Version="3.1.1" />
		<PackageReference Include="AspNetCore.HealthChecks.UI.SqlServer.Storage" Version="3.1.2" />
		<!--#endif-->
		<!--#if (Database == "PGSQL")-->
		<PackageReference Include="AspNetCore.HealthChecks.NpgSql" Version="3.1.1" />
		<PackageReference Include="AspNetCore.HealthChecks.UI.PostgreSQL.Storage" Version="3.1.2" />
		<!--#endif-->
		<!--#if (Database == "MySQL")-->
		<PackageReference Include="AspNetCore.HealthChecks.MySql" Version="3.1.1" />
		<PackageReference Include="AspNetCore.HealthChecks.UI.MySql.Storage" Version="3.1.2" />
		<!--#endif-->

		<!--#if (Database == "SQLite")-->
		<PackageReference Include="AspNetCore.HealthChecks.Sqlite" Version="3.1.1" />
		<PackageReference Include="AspNetCore.HealthChecks.UI.SQLite.Storage" Version="3.1.1" />
		<!--#endif-->
```
2. NeoCA.Identity.csproj
```bash
                <!--#if (Database == "MSSQL")-->
		<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="3.1.10" />
		<!--#endif-->
		<!--#if (Database == "PGSQL")-->
		<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="3.1.1" />
		<!--#endif-->
		<!--#if (Database == "MySQL")-->
		<PackageReference Include="Pomelo.EntityFrameworkCore.MySql" Version="3.1.1" />
		<!--#endif-->
		<!--#if (Database == "SQLite")-->
		<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="3.1.2" />
		<!--#endif-->
```
2. NeoCA.Persistence.csproj
```bash
                <!--#if (Database == "MSSQL")-->
		<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="3.1.10" />
		<!--#endif-->
		<!--#if (Database == "PGSQL")-->
		<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="3.1.1" />
		<!--#endif-->
		<!--#if (Database == "MySQL")-->
		<PackageReference Include="Pomelo.EntityFrameworkCore.MySql" Version="3.1.1" />
		<!--#endif-->
		<!--#if (Database == "SQLite")-->
		<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="3.1.2" />
		<!--#endif-->
```
* Add if else in HealthCheckExtensions, IdentityExtensions, PersistenceExtensions and DbFixture for database
* Delete UI Project if present
* Delete bin, obj folders from all the projects
* Add if else in docker-compose if not present
* Add if else in sln to add/remove projects if needed
* Change the last step in Integration Testing.yml workflow to following
```bash
 - name: Test
       run: dotnet test --filter FullyQualifiedName~IntegrationTests --no-build --verbosity normal
```