# Installation
Install the package from nuget here: https://www.nuget.org/packages/Cirrus/
```
dotnet add package Cirrus
```

# Setup
Since version 2 was released, the library must be added to a ServiceCollection, either by manually instantiating the ServiceCollection and adding it; or, by adding it to an existing DI container.

## DI Framework with IHostBuilder 
First, create a `connections.json` file as seen below and place this in the root of your project.

```
{
  "MacAddress": "your-weather-station-MAC-address-goes-here",
  "ApiKeys": ["your-list-of-api-keys-go-here"],
  "ApplicationKey": "your-application-key-goes-here",
}
```

Next, add the JSON file to your DI Container provided by the IHostBuilder


```cs
private static IHostBuilder CreateHostBuilder() =>
Host.CreateDefaultBuilder()
    .ConfigureAppConfiguration((context, builder) =>
    {
        builder
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("connections.json", optional: false, reloadOnChange: false)
            .Build();
    })
    .ConfigureServices((context, collection) =>
    {
        var apiKeys = context.Configuration.GetValue<List<string>>(nameof(CirrusConfig.ApiKeys));
        var applicationKey = context.Configuration.GetValue<string>(nameof(CirrusConfig.ApplicationKey));
        var macAddress = context.Configuration.GetValue<string?>(nameof(CirrusConfig.MacAddress));

        collection
            .Configure<CirrusConfig>(context.Configuration)
            .AddCirrusServices(cirrusConfig =>
            {
                cirrusConfig.ApiKeys = apiKeys;
                cirrusConfig.ApplicationKey = applicationKey;
                cirrusConfig.MacAddress = macAddress;
            });
    });
```

And bam, you're done adding Cirrus to your DI Container; now, you just need to consume the library. This can be done one or two ways. 

1. Create a class that has the `ICirrusWrapper`, `ICirrusRestWrapper`, or the `ICirrusRealtime` wrapper injected into it.

```cs
public class Example
{
    private readonly ICirrusRestWrapper _wrapper;
    public Example(ICirrusRestWrapper wrapper)
    {
        _wrapper = wrapper;
    }
    public async Task<IEnumerable<Device>> ExampleMethod()
    {
        // do whatever with _wrapper
        return result = await _wrapper.FetchDeviceDataAsync(date, limit, cancellationToken);
    }
}
```

2. Get the required server directly from the IHostBuilder's service collection after calling `CreateHostBuilder` from the above instructions

```cs
using var host = CreateHostBuilder().Build();
using var service = host.Services.GetRequiredService<ICirrusRestWrapper>();
var result = await service.FetchDeviceDataAsync(date, limit, cancellationToken);
```



