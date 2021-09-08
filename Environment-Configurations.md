**ASPNETCORE_ENVIRONMENT** is an environment variable, which ASP.NET Core uses to identify the runtime environment. ASP.NET Core configuration system uses it to load different configurations for different stages of application like Development, Staging & Production, etc.

To run in **_Development_** mode make changes as shown below,

![EnvVar1](https://user-images.githubusercontent.com/80381121/132337748-174a1c4a-16a6-4e1e-af32-127079d60b5f.png)

To run in **_Production_** mode make changes as shown below,

![EnvVar2](https://user-images.githubusercontent.com/80381121/132337785-94e6f466-0e73-4f8d-ad31-82f4d6613135.png)

The Environment Variable used is visible on Swagger UI :

![EnvVar3](https://user-images.githubusercontent.com/80381121/132340212-2c2d2a84-bc91-46c4-bacf-d715dd046ad3.png)