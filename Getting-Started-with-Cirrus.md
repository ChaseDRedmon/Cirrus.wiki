### Cirrus v2.X - Getting Started
If you are using Cirrus v2.X, find the updated getting started page [here](https://github.com/ChaseDRedmon/Cirrus/wiki/Getting-started-with-Cirrus-v2.X.X)


***


# Installation
Install the package from nuget here: https://www.nuget.org/packages/Cirrus/
```
dotnet add package Cirrus --version 1.1.0
```

# Setup
There's two different entry points into the library, manually creating an instance of the Cirrus class or using dependency injection and adding the `ICirrus` interface to your container.

## Instance of Cirrus
```cs
// Credentials found here: https://ambientweather.net/account
// You will need to create your own application key and api key. 
// You will have to own or know of a device mac address to retrieve information from the API
var apiKey = "<your api key here>"; 
var applicationKey = "your application key here";
var deviceMacAddress = "your device mac address here";

var weather = new AmbientWeather(apiKey, applicationKey, deviceMacAddress);
var result = weather.FetchDeviceHistory(1, CancellationToken.None);

await foreach (var days in result)
{
	foreach (var events in days)
	{
		Console.WriteLine(events.EpochMilliseconds);
	}
}
```

## Dependency Injection in Cirrus
Create a .json file as follows and add the json file to an `IConfigurationRoot` instance

### Configuration.json

```cs
{
  "MacAddress": "your mac address here",
  "ApiKey": ["your api key here"],
  "ApplicationKey": "your application key here"
}
```

### Dependency Injection Container
Create our dependency injection container and call our wrapper to fetch data from the service

```cs
// Build Configuration
var config = new ConfigurationBuilder()
	.SetBasePath(Directory.GetCurrentDirectory())
	.AddJsonFile("Configuration.json", optional: false, reloadOnChange: false)
	.Build();

// Setup our DI
var services = new ServiceCollection()
	.Configure<CirrusConfig>(config)
	.AddTransient<ICirrusRestWrapper, CirrusRestWrapper>()
	.AddTransient<ICirrusRealtime, CirrusRealtime>()
	.AddTransient<ICirrus, Cirrus>()
	.AddOptions();

// Build the service provider
var provider = services.BuildServiceProvider();

// Get the service
var service = provider.GetRequiredService<ICirrus>();

// Call our FetchDeviceHistory Method
var result = service.FetchDeviceHistory(1, CancellationToken.None);

// Loop through each day and each day's events
await foreach (var days in result)
{
	foreach (var events in days)
	{
		Console.WriteLine(events.EpochMilliseconds);
	}
}


