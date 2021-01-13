Poster supports `IServiceCollection` DI.
Use `serviceCollection.AddPoster();`, this method adds `IPoster` to services.
Poster uses `IHttpClientFactory`. You can ovveride `HttpClient`. For to do it you can invoke
```csharp
serviceCollection.AddHttpClient<IPoster>(client =>
{
	client.DefaultRequestHeaders.Add("Authorization", $"Bearer {token}");
});
```

Also you can add your all http services, you need just invoke `AddAllServices()` method and pass assembly or assemblies where Poster will search your services.
```csharp
            serviceCollection
                .AddPoster()
                .AddAllServices(Assembly.GetExecutingAssembly());
```
*Warning*: service should be marked via `HttpServiceAttribute`.
```csharp
    [HttpService]
    public interface IUserService
    {
		// Service methods
    }
```