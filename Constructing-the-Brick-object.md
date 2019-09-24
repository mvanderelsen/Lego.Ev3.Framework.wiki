# Dependency injection and the BrickOptionsBuilder
## Packages
* Microsoft.Extensions.DependencyInjection
```csharp
            ServiceProvider provider = new ServiceCollection()
            .AddBrick(opt => 
            {
                opt.DisablePowerUpSelfTest();
                opt.AddTouchSensor("touchSensorId", InputPortName.One);
            }) //adds the brick as singleton instance to servicecollection
            .BuildServiceProvider();
```
# Dependency injection and IConfiguration
## Packages
* Microsoft.Extensions.Configuration.FileExtensions
* Microsoft.Extensions.Configuration.Json
* Microsoft.Extensions.DependencyInjection

```csharp
            IConfigurationBuilder builder = new ConfigurationBuilder()
            .SetBasePath(System.IO.Directory.GetCurrentDirectory())
            .AddJsonFile("brick.json", optional: true, reloadOnChange: true);
            IConfigurationRoot configuration = builder.Build();

            ServiceProvider provider = new ServiceCollection()
            .AddBrick(configuration) //adds the brick as singleton instance to servicecollection
            .BuildServiceProvider();
```

# Calling the constructor
```csharp
            BrickOptions options = new BrickOptions();
            options.UseUsbSocket();
            options.AddMediumMotor("mediumMotorId", OutputPortName.A, Polarity.Backward);
            Brick brick = new Brick(options);
```