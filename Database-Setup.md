
### Description

Being able to securely store database password and API keys in web applications while maintaining full efficiency in terms of debug and testing has always been a challenge for all developers. Mostly we use the **appsettings** file of the project to store them. Unfortunately, there’s a high risk that we’ll end up _accidentally_ pushing them in a GitHub repository, with all the other developers being able to see and use them. So we should _never_ store passwords or other sensitive data in source code. Secrets shouldn't be deployed with the application. For that very reason, we should follow **Secret Manager** approach.

The **Secret Manager tool** stores _sensitive data (DB passwords, API Keys, and so on)_ during the development of an ASP.NET Core project. App secrets are stored in a separate location from the project tree. The app secrets are associated with a specific project or shared across several projects. The app secrets aren't checked into source control. This is good for a number of reasons, including:

* The **secrets.json** file cannot be accessed from _remote_ users, such as those who could get the project from a GitHub repository, because it will be created in a local folder.
* The **secrets.json** file cannot be accessed from _local_ users, because it will be created in the developer’s very own personal folder (which is inaccessible for other local users).
* The **secrets.json** file will work right out of the box, basically _extending_ the _appsettings.json_ file without forcing us to write any secret there.


First of all we need to add _Connection Strings_ in **secrets.json** file. For that right click on _Project API_ and go to **Manage User Secrets** and add the _ConnectionStrings_ as given below,

![DB_SetupSecret](https://user-images.githubusercontent.com/80381121/134319610-546835cd-4e9b-403f-a0e1-75ea00eba477.png)

```bash
{
	"ConnectionStrings": {
		"GloboTicketTicketManagementConnectionString": "Server=DESKTOP-H2TCN7P\\SQLEXPRESS;Database=GloboTicketTicketManagementDb2;Trusted_Connection=True;",
		"GloboTicketIdentityConnectionString": "Server=DESKTOP-H2TCN7P\\SQLEXPRESS;Database=GloboTicketIdentityDb;Trusted_Connection=True;",
		"GloboTicketHealthCheckConnectionString": "Server=DESKTOP-H2TCN7P\\SQLEXPRESS;Database=HealtchCheck;Trusted_Connection=True;",
		"TenantDbConnectionString": "Server=DESKTOP-H2TCN7P\\SQLEXPRESS;Database=TenantDb;Trusted_Connection=True;",
		"KeyValue": "MAKV2SPBNI99212"
	}
}
```

**NOTE :** _Change the Server Name with your Server Name. Also you can change the default Database name._


Run below commands in Package manager console,

* To update database for _Identity_ layer set _Default project_ as **GloboTicket.TicketManagement.Identity**,
```bash
update-database -Context GloboTicketIdentiyDbContext
```

* To update database for _Persistance_ layer set _Default project_ as **GloboTicket.TicketManagement.Persistance**,
```bash
update-database -Context GloboTicketDbContext
```

### Demo

Demo video to get the clear result view of above implemented module.

[![Database setup](https://user-images.githubusercontent.com/80381121/131612349-fd6d0ed9-d381-4517-99b3-ec6130923091.png)](https://user-images.githubusercontent.com/80381121/134120429-24dffb45-1ab5-4a25-b831-77f5763d58da.mp4)

