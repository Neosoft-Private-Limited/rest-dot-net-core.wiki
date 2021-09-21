### Running the Application Locally


### Description

First of all we need to add _Connection Strings_ in **secrets.json** file. For that right click on _Project API_ and go to **Manage User Secrets** and add the _ConnectionStrings_ as given below,

```bash
"ConnectionStrings": {
	"ApplicationConnectionString": "Server=DESKTOP-EMQ1HS5\\SQLEXPRESS;Database=Demo.ApplicationDb;Trusted_Connection=True;", //Server=ServerName;Database=CT.ApplicationDb;Trusted_Connection=True;
	"IdentityConnectionString": "Server=DESKTOP-EMQ1HS5\\SQLEXPRESS;Database=Demo.IdentityDb;Trusted_Connection=True;", //ServerServerName;Database=CT.IdentityDb;Trusted_Connection=True;
	"HealthCheckConnectionString": "Server=DESKTOP-EMQ1HS5\\SQLEXPRESS;Database=Demo.HealtchCheckDb;Trusted_Connection=True;", //Server=ServerName;Database=CT.HealtchCheckDb;Trusted_Connection=True;
}
```

**NOTE :** _Change the Server Name with your Server Name. Also you can change the default Database name._


Run below commands in Package manager console,

* To update database for _Identity_ layer,
```bash
update-database -Context IdentityDbContext
```

* To update database for _Persistance_ layer,
```bash
update-database -Context ApplicationDbContext
```

### Demo

Demo video to get the clear result view of above implemented module.

[![Database setup](https://user-images.githubusercontent.com/80381121/131612349-fd6d0ed9-d381-4517-99b3-ec6130923091.png)](https://user-images.githubusercontent.com/80381121/134120429-24dffb45-1ab5-4a25-b831-77f5763d58da.mp4)



