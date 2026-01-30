# Service Layer
In WeatherNow, one service called `CompanyService` is used for obtaining geocoding and weather data, and it implements the `IService` interface.

```csharp
public interface IWeatherService
{
    Task<GeocodingResult?> GetGeocodedCityAsync(string cityName); // 1 result
    Task<GeocodingResult[]> GetGeocodedCitiesAsync(string cityName); // 10 results, can feature partial city name like "Zen" for Zenica


    Task<WeatherResponse?> GetWeatherAsync(GeocodingResult city);
    Task<WeatherResponse?> GetWeatherAsync(double latitude, double longitude);
}
```
The class `WeatherService` implements the aforementioned interface, and contains the logic necessary for sending requests and receiving data using the `HttpClient` class provided by .NET

```csharp
public class WeatherService : IWeatherService
{
    private readonly HttpClient _client = new()
    {
        Timeout = TimeSpan.FromSeconds(5)
    };
}
```

`GetGeocodedCitiesAsync(string cityName)` returns a `GeocodingResult[]` consisting of 10 or less locations that the API has found after searching, returning `null` if it found nothing.

```csharp
    public async Task<GeocodingResult[]> GetGeocodedCitiesAsync(string cityName)
    {
        string url = $"https://geocoding-api.open-meteo.com/v1/search?name={cityName}&count=10&language=en&format=json";

        try
        {
            GeocodingResponse? response = await _client.GetFromJsonAsync<GeocodingResponse>(url);

            if (response?.results == null) return null; // city name couln't be found ;(

            return response.results;
        }
        catch (Exception e)
        {
            await Shell.Current.DisplayAlert("Error", $"Geocoding API failure. Message: {e.Message}", "OK");
            return null;
        }
    }
```
For obtaining `WeatherResponse` object holding weather data, methods `GetWeatherAsync(double latitude, double longitude)` or `GetWeatherAsync(GeocodingResult city)` are used.

```csharp
    public async Task<WeatherResponse?> GetWeatherAsync(GeocodingResult city)
        => await GetWeatherAsync(city.latitude, city.longitude);

    public async Task<WeatherResponse?> GetWeatherAsync(double latitude, double longitude)
    {
        string url = // ... long api url here ...

        try
        {
            WeatherResponse? response = await _client.GetFromJsonAsync<WeatherResponse>(url);

            return response;
        }
        catch (Exception e)
        {
            await Shell.Current.DisplayAlert("Error", $"Weather API failure. Message: {e.Message}", "OK");
            return null;
        }
    }
```

## Registering the service
In `MauiProgram.cs` register the service as a singleton using `AddSingleton()` method, enabling us to use dependency injection.

```csharp
        public static MauiApp CreateMauiApp()
        {
            var builder = MauiApp.CreateBuilder();
            builder
                .UseMauiApp<App>()
                .ConfigureFonts(fonts =>
                {
                    fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                    fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
                });

            builder.Services.AddSingleton<IWeatherService, WeatherService>();
       // ...
```

After registering the service, it's used in the constructor of ViewModels, like in `MainViewModel.cs`

```csharp
    private readonly IWeatherService _weatherService; // MauiProgram.cs

    public MainViewModel(IWeatherService weatherService)
    {
        _weatherService = weatherService;
    }
```