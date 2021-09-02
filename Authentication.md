
### Description
We have used **JWT(JSON Web Token)** Authentication. JWT is an open standard used for securely transmitting information between parties as a JSON object. JSON Web Tokens are very useful for various scenarios like authorization purposes or Information exchange using digitally signed key-value pairs.


### NuGet Packages

We need to install **Microsoft.AspNetCore.Authentication.JwtBearer** and **System.IdentityModel.Tokens.Jwt** packages from NuGet Package Manager.


### Code Snippet

appsettings.json file has specified the values for the issuer, the audience, the expiration duration and the signing key as key-value pairs.


```bash
"JwtSettings": {
    "Key": "", //Key
    "Issuer": "", //Issuer
    "Audience": "", //Audience
    "DurationInMinutes": 60 // Expiration Duration
  }
```

[![Authentication](https://user-images.githubusercontent.com/80381121/131614682-2d5ffdac-995c-492b-9ac0-be1383eef142.png)](https://user-images.githubusercontent.com/80381121/131446207-fefd32a4-a444-4098-8ac4-115f932a692f.mp4)


### Reference Links 
***