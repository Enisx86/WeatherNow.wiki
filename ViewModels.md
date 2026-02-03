# 🏗️ View Models
View Models serve as the brain behind the page, which fetches and works with data to present it in the UI.

- [🏗️ View Models](#️-view-models)
  - [🕹️ MainViewModel](#️-mainviewmodel)
    - [📄 Bindable properties](#-bindable-properties)
    - [🏷️ Methods](#️-methods)
  - [🕹️ SearchPageViewModel](#️-searchpageviewmodel)
    - [📄 Bindable properties](#-bindable-properties-1)
    - [⚡ Commands](#-commands)
  - [🕹️ FavoritesPageViewModel](#️-favoritespageviewmodel)
    - [📄 Bindable properties](#-bindable-properties-2)
    - [⚡ Commands](#-commands-1)


## 🕹️ MainViewModel
The ViewModel that belongs to `MainPage.xaml`.

It presents data for the current weather and the 24 hour forecast, and data about the next three days. The `MainViewModel` loads the data, and creates `Forecast` models for the UI to bind to.

It first checks if the city has been found, and then loads the weather. If the weather has been succesfully fetched, it loads the data in the observable collections for presentation.

### 📄 Bindable properties
```csharp
public ObservableCollection<DailyForecast> DailyForecasts { get; set; } = new();
public ObservableCollection<HourlyForecast> HourlyForecasts { get; set; } = new();

public TodayForecast TodayForecast { get; set; } // uses INotifyPropertyChanged, shortened for wiki

private GeocodingResult _city;
public GeocodingResult City
{
    get => _city;
    set
    {
        _city = value;
        OnPropertyChanged(nameof(City));

        if (_city != null) // city info loaded, we can now get weather
            _ = LoadWeather();
            
    }
}

public bool IsValidCity => City != null; // only show data if city is visible
public bool IsNotValidCity => !IsValidCity;

private WeatherResponse? _weather;
public WeatherResponse? Weather
{
    get => _weather;
    set
    {
        _weather = value;
        OnPropertyChanged(nameof(Weather));

        if (_weather is not null)
        {
            LoadTodayForecast();
            LoadDailyForecasts();
            LoadHourlyForecasts();
        }
    }
}
```

### 🏷️ Methods
```csharp
private void LoadTodayForecast()
{
    if (Weather is null) return;

    TodayForecast = new TodayForecast
    {
        WeatherCode = (WeatherCode)Weather.current.weather_code,
        // maps all of the properties of TodayForecast from Weather ...
    };
}

private void LoadHourlyForecasts()
{
    if (Weather is null) return;
    
    HourlyForecasts.Clear();

    // time[] is an array of 24 date strings corresponding to each hour
    for (int i = 0; i < Weather.hourly.time.Length; i++)
    {
        HourlyForecast forecast = new HourlyForecast
        {
            WeatherCode = (WeatherCode)Weather.hourly.weather_code[i],

            Time = DateTime.Parse(Weather.hourly.time[i]),
            Windspeed = Weather.hourly.wind_speed_10m[i],
            Temperature = Weather.hourly.temperature_2m[i],

            IsNow=i==0 //The first card is "Now"   -Enis
        };

        HourlyForecasts.Add(forecast);
    }
}

private async Task LoadWeather()
    => Weather = await _weatherService.GetWeatherAsync(City);
```

## 🕹️ SearchPageViewModel
The `SearchPageViewModel` presents search results and clickable cards used for selecting what city the user wants to load, or favorite.

It waits for user input from the search bar or button, then sends a search request based on what the user searched, and checks if the result has been favorited or not.

### 📄 Bindable properties
`SearchBarText` is used for the `<Entry />` element, configured to use TwoWay binding.


`IsSearching` and `IsNotSearching` are used for the `<ActivityIndicator />` element to visualize a process happening.

```csharp
public ObservableCollection<GeocodingResult> AvailableCities { get; set; } = new();

public bool IsNotSearching => !IsSearching;
private string _isSearching = false;
public string IsSearching
{
    get => _isSearching;
    set {if (_isSearching != value) {_isSearching = value; OnPropertyChanged(nameof(IsSearching));}}
}

private string _searchBarText = "";
public string SearchBarText
{
    get => _searchBarText;
    set {if (_searchBarText != value) {_searchBarText = value; OnPropertyChanged(nameof(SearchBarText));}}
}
```

### ⚡ Commands
```csharp
public ICommand SearchCommand { get; set; }
public ICommand SelectCityCommand { get; set; } // sends them back to MainPage with updated city info
public ICommand FavoriteCommand { get; set; }
public ICommand RefreshFavoritesCommand { get; set; } // update the UI to show favorites
```

``SearchCities()`` declines empty strings, and prevents the user from interrupting the search by clicking the search button multiple times. If there are no results, then the search process is stopped. Otherwise, it clears the cities collection and updates it.


```csharp
private async void SearchCities() // SearchCommand
{
    try
    {
        // don't waste precious resources on an empty dumb search request
        if (SearchBarText.Length == 0) return;

        if (IsSearching) return;
        IsSearching = true;

        AvailableCities.Clear();

        GeocodingResult[] cities = await _weatherService.GetGeocodedCitiesAsync(SearchBarText);
        if (cities == null)
        {
            IsSearching = false;
            return;
        }

        List<GeocodingResult> uniqueCities = cities
            .DistinctBy(c => new {c.name, c.country}) // prevent duplicates from the same country
            .ToList();

        await Task.Delay(365); // this API is a little too fast ngl

        foreach (GeocodingResult city in uniqueCities)
        {
            city.Favorite = _favoriteService.IsFavorite(city);
            AvailableCities.Add(city);
        }

        IsSearching = false;
    }
    catch (Exception e)
    {

    }
}

private async void SelectCity(GeocodingResult city) // SelectCityCommand
{
    // https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/navigation?view=net-maui-10.0
    var navigationParameter = new Dictionary<string, object>
    {
        { "City", city }
    };

    await Shell.Current.GoToAsync("//MainPage", navigationParameter); // routes are registered in AppShell.xaml
}
```

`SetFavorite(GeocodingResult city)` first updates the UI, then updates the favorites data using the service.

`RefreshFavorites()` grabs the newest favorites in case they changed, and checks if any UI cards have been unfavorited, updating their state.

```csharp
private void SetFavorite(GeocodingResult city) // FavoriteCommand
{
    city.Favorite = !city.Favorite;
    _favoriteService.ToggleFavorite(city);
}

private void RefreshFavorites() // RefreshFavoritesCommand
{
    List<GeocodingResult> favorites = _favoriteService.GetFavorites();

    foreach (GeocodingResult city in AvailableCities)
    {
        bool isFavorited = favorites.Any(favCity => favCity.id == city.id);

        if (city.Favorite != isFavorited)
        {
            // mismatch. UI state doesn't reflect the global state, refresh!
            city.Favorite = isFavorited;
        }
    }
}
```

## 🕹️ FavoritesPageViewModel
### 📄 Bindable properties
```csharp
public ObservableCollection<GeocodingResult> AvailableFavorites { get; set; } = new();

public bool HasFavorites => AvailableFavorites.Count > 0;
```
### ⚡ Commands
📝 Note: SelectCityCommand implementation is the same one found in [🕹️ SearchPageViewModel](#️-searchpageviewmodel)

```csharp
public ICommand LoadFavoritesCommand { get; set; }
public ICommand RemoveFavoriteCommand { get; set; }
public ICommand SelectCityCommand { get; set; }
```

`RemoveFavorite(GeocodingResult city)` removes the card entirely from the page, and updates it.

`LoadFavorites()` clears the collection, and then updates it in case anything changed.

```csharp
private async void RemoveFavorite(GeocodingResult city)
{
    _favoriteService.ToggleFavorite(city);
    AvailableFavorites.Remove(city);
}

private void LoadFavorites()
{
    AvailableFavorites.Clear();

    List<GeocodingResult> favorites = _favoriteService.GetFavorites();

    foreach (GeocodingResult city in favorites)
    {
        AvailableFavorites.Add(city);
    }

    OnPropertyChanged(nameof(HasFavorites));
}
```