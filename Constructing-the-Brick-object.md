# Dependency injection and the BrickOptionsBuilder
```csharp
AS
```
# Dependency injection and IConfiguration
```csharp
            IConfigurationBuilder builder = new ConfigurationBuilder()
            .SetBasePath(System.IO.Directory.GetCurrentDirectory())
            .AddJsonFile("brick.json", optional: true, reloadOnChange: true); // set the file to copy if newer

            IConfigurationRoot configuration = builder.Build();

            ServiceProvider provider = new ServiceCollection()
           .AddBrick(configuration) //adds the brick as singleton instance to servicecollection
           .AddLogging(opt => opt.AddConsole().SetMinimumLevel(LogLevel.Trace))
           .AddTransient<Robot>()
           .BuildServiceProvider();
```

# Calling the constructor
