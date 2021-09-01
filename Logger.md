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

Now, we will need to configure Serilog at the entry point of our Application, ie, the Program.cs file. Navigate to Program.cs and make the following changes,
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

### Code Snippet
Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged.

[![Logger](https://user-images.githubusercontent.com/80381121/131611498-0eb4d2be-d51f-418f-b70b-9ed9384509c8.png)](https://user-images.githubusercontent.com/80381121/131301143-1e7af816-014f-4bce-a2d8-601de3e8c4f8.mp4)


### Reference Links 
***