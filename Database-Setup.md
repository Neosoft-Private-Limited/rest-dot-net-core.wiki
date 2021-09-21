
### Description

First of all we need to add Connection Strings in **secrets.json** file. For that right click on _Project API_ and go to **Manage User Secrets** and add the connectionStrings as given below,

```bash
"ConnectionStrings": {
	"ApplicationConnectionString": "Server=DESKTOP-EMQ1HS5\\SQLEXPRESS;Database=Demo.ApplicationDb;Trusted_Connection=True;", //Server=ServerName;Database=CT.ApplicationDb;Trusted_Connection=True;
	"IdentityConnectionString": "Server=DESKTOP-EMQ1HS5\\SQLEXPRESS;Database=Demo.IdentityDb;Trusted_Connection=True;", //ServerServerName;Database=CT.IdentityDb;Trusted_Connection=True;
	"HealthCheckConnectionString": "Server=DESKTOP-EMQ1HS5\\SQLEXPRESS;Database=Demo.HealtchCheckDb;Trusted_Connection=True;", //Server=ServerName;Database=CT.HealtchCheckDb;Trusted_Connection=True;
}
```

**NOTE :** _Change the Server Name with your Server Name. Also you can change the default Database name._


Run below commands in Package manager console,

To add migration and update database for _Persistance_ layer,
* **add-migration initial -Context ApplicationDbContext**
* **update-database -Context ApplicationDbContext**

To add migration and update database for _Identity_ layer,
* **add-migration initial -Context IdentityDbContext**
* **update-database -Context IdentityDbContext**


### Demo

Demo video to get the clear result view of above implemented module.

[![Database setup](https://user-images.githubusercontent.com/80381121/131612349-fd6d0ed9-d381-4517-99b3-ec6130923091.png)](https://user-images.githubusercontent.com/80381121/131328478-b930cc44-03e4-459b-880a-e49e4c2bbe5f.mp4)


### Reference Links 
***
