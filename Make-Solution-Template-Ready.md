### Description
In order to convert our solution to template we need to make some changes in our existing solution.

### Steps to make solution template-ready
* Change solution, project and folder names to simpler ones like NeoCA
* Hide the .vs folder if not hidden already
* Change names of context classes and connection strings
* Remove user secrets and drive connection strings from appsettings
* Remove dbProvider from appsettings
* Remove dbProvider switch case from HealthCheckExtensions, IdentityExtensions, PersistenceExtensions and DbFixture
* Add if else in .csproj for database related packages if not present
* Add if else in HealthCheckExtensions, IdentityExtensions, PersistenceExtensions and DbFixture for database
* Delete UI Project if present
* Delete bin, obj folders from all the projects
* Add if else in docker-compose if not present
* Add if else in sln to add/remove projects if needed
* Change the last step in Integration Testing.yml workflow to following
* - name: Test
*       run: dotnet test --filter FullyQualifiedName~IntegrationTests --no-build --verbosity normal