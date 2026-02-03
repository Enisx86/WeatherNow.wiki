# ⚙️ Service Layer
In WeatherNow, there are two services: `WeatherService` and `FavoriteService`.

`WeatherService` gets and parses geocoding and metereological data from the API, and `FavoriteService` fetches and saves favorited cities by the user.

📝 Note: `WeatherService` requires internet access, whereas `FavoriteService` is local and offline, saving a cache of the city data.

- [⚙️ Service Layer](#️-service-layer)
  - [📋 WeatherService](#-weatherservice)
    - [🏷️ GetGeocodedCitiesAsync(string cityName)](#️-getgeocodedcitiesasyncstring-cityname)
    - [🏷️ GetWeatherAsync(double latitude, double longitude)](#️-getweatherasyncdouble-latitude-double-longitude)
  - [📋 FavoriteService](#-favoriteservice)
    - [🏷️ GetFavorites()](#️-getfavorites)
    - [🏷️ ToggleFavorite(GeocodingResult city)](#️-togglefavoritegeocodingresult-city)
    - [🏷️ IsFavorite(GeocodingResult city)](#️-isfavoritegeocodingresult-city)
  - [🛠️ Registering the service](#️-registering-the-service)

## 📋 WeatherService
This service implements the `IWeatherService˙ interface. It contains methods for both geocoding and metereological data.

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

### 🏷️ GetGeocodedCitiesAsync(string cityName)
Returns a `GeocodingResult[]` consisting of 10 or less locations that the API has found after searching.

Returns `null` if it found nothing.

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

### 🏷️ GetWeatherAsync(double latitude, double longitude)
Returns a `WeatherResponse` object holding metereological data.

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

## 📋 FavoriteService
This service implements the `IFavoriteService` interface. It contains methods for reading and writing favorites.

It works by using the built-in `Preferences` feature of .NET MAUI, and JSON serialization/deserialization for writing/reading the favorites respectively.

```csharp
public interface IFavoriteService
{
    List<GeocodingResult> GetFavorites();
    void ToggleFavorite(GeocodingResult city);
    bool IsFavorite(GeocodingResult city);
}
```

### 🏷️ GetFavorites()
Returns a `List<GeocodingResult>` parsed from the local user `Preferences`

Returns an empty list if it has no favorites.

📝 Note: It filters and removes null objects, should any corruption occur.
```csharp
public List<GeocodingResult> GetFavorites()
{
    string json = Preferences.Default.Get("favorites", string.Empty);

    if (string.IsNullOrEmpty(json)) 
        return new List<GeocodingResult>();

    try
    {
        List<GeocodingResult>? list = JsonSerializer.Deserialize<List<GeocodingResult>>(json);

        // remove nulls bcuz json is being an ass
        return list?.Where(x => x != null).ToList() ?? new List<GeocodingResult>();
    }
    catch
    {
        return new List<GeocodingResult>();
    }
}
```

### 🏷️ ToggleFavorite(GeocodingResult city)
Toggles the `Favorite` bindable property of `city` and updates it in `Preferences`

```csharp
public void ToggleFavorite(GeocodingResult city)
{
    List<GeocodingResult> favorites = GetFavorites();
    GeocodingResult? favorite = favorites.FirstOrDefault(c => c.id == city.id);

    if (favorite != null)
    {
        city.Favorite = false;
        favorites.Remove(favorite);
    }
    else
    {
        city.Favorite = true;
        favorites.Add(city);
    }

    string json = JsonSerializer.Serialize(favorites);
    Preferences.Default.Set("favorites", json);
}
```

### 🏷️ IsFavorite(GeocodingResult city)
Returns `true` if favorited, `false` if not.

```csharp
public bool IsFavorite(GeocodingResult city)
{
    List<GeocodingResult> favorites = GetFavorites();
    GeocodingResult? favorite = favorites.FirstOrDefault(c => c.id == city.id);

    return favorite != null; // true if favorited, false if not
}
```

## 🛠️ Registering the service
In `MauiProgram.cs` register the service as a singleton using `AddSingleton()` method, enabling the use of dependency injection.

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
    builder.Services.AddSingleton<IFavoriteService, FavoriteService>();
// ...
```

After registering the service, it's used in the constructor of ViewModels for example, like in `MainViewModel.cs`

```csharp
private readonly IWeatherService _weatherService; // MauiProgram.cs

public MainViewModel(IWeatherService weatherService)
{
    _weatherService = weatherService;
}
```