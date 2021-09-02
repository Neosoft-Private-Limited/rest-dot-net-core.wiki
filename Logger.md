## Logger

### Description
Serilog is a third-party logging library that plugs into the default ILogger of our application with its own implementations. It enables the developers to log the events into various destinations like console, file, database, and more. Serilog supports structured logging, which allows more details and information about the event to be logged. With structured logging in place, you could use these logs to debug in a very logical way.


### NuGet Packages
1. **Serilog.AspNetCore** — Serilog support for ASP.NET Core logging(Main package)
2. **Microsoft.Extensions.Logging.Abstractions** - Logging abstractions for Microsoft.Extensions.Logging.
3. **Serilog** - Simple .NET logging with fully-structured events
4. **Serilog.Settings.Configuration** — Microsoft.Extensions.Configuration (appsettings.json) support for Serilog
3. **Serilog.Sinks.File** — Write Serilog events to text files in plain or JSON format.
6. **Serilog.Extensions.Logging** - Low-level Serilog provider for Microsoft.Extensions.Logging


### Code Snippet

Navigate to appsettings.json and update the settings for the sinks. E.g. the Logs will be logged in the logs folder of our application.

```bash
"AllowedHosts": "*",
  "Serilog": {
    "Using": [],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console"
      },
      {
        "Name": "File",
        "Args": {
          "path": "Logs/log-.txt",
          "rollingInterval": "Day",
          "restrictedToMinimumLevel": "Information",
          "formatter": "Serilog.Formatting.Json.JsonFormatter, Serilog"
        }
      }
    ]
  }
```


Now, we will need to configure Serilog at the entry point of our Application, ie, the Program.cs file. Navigate to Program.cs and make the following changes,

![Logger1](https://user-images.githubusercontent.com/80381121/131789383-6878e9b6-cfa4-4825-99c3-e8e9fa165f61.png)

![Logger2](https://user-images.githubusercontent.com/80381121/131789390-ba001c47-5ec6-44bf-823f-93f097d73ecb.png)

```bash
public class Program
    {
        public async static Task Main(string[] args)
        {
            var environment = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT");
            var configuration = new ConfigurationBuilder()
                .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
                .AddJsonFile(
                    $"appsettings.{Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT")}.json",
                    optional: true)
                .Build();

            Log.Logger = new LoggerConfiguration()
                .ReadFrom.Configuration(configuration)
                .CreateLogger();

            var host = CreateHostBuilder(args).Build();

            using (var scope = host.Services.CreateScope())
            {
                var services = scope.ServiceProvider;
                var loggerFactory = services.GetRequiredService<ILoggerFactory>();

                try
                {
                    var userManager = services.GetRequiredService<UserManager<ApplicationUser>>();

                    await Identity.Seed.UserCreator.SeedAsync(userManager);
                    Log.Information("Application Starting");
                }
                catch (Exception ex)
                {
                    Log.Warning(ex, "An error occured while starting the application");
                }
            }

            host.Run();
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
             .UseSerilog()
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                });
    }
```



### Demo

Demo video to get the clear result view of above implemented module.

[![Logger](https://user-images.githubusercontent.com/80381121/131611498-0eb4d2be-d51f-418f-b70b-9ed9384509c8.png)](https://user-images.githubusercontent.com/80381121/131301143-1e7af816-014f-4bce-a2d8-601de3e8c4f8.mp4)


### Reference Links 
***