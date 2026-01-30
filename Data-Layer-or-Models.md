# Models
A standard weather forecast API takes in only `latitude` and `longitude` data, not city names. As such, it's important to use a geocoding API that maps city names to coordinates, enabling users to search their locations and the weather API to utilize coordinates.
 

### GeocodingResult
`GeocodingResult` is a result from the Geocoding API, containing valuable information, specifically `name` and `country` referring to the names of the city and country, and most importantly: `latitude` and `longitude` coordinates to obtain a `WeatherResponse` for weather data.


```csharp
public class GeocodingResponse // Root
{
    public GeocodingResult[] results { get; set; }
}

public class GeocodingResult
{

    public string name { get; set; } // contains the name of a city 
    public double latitude { get; set; }
    public double longitude { get; set; }
    public string country { get; set; }
    // other properties...

    public Location Coordinates => new(latitude, longitude, elevation);
}
```

### WeatherResponse
`WeatherResponse` is a result from the Weather API. It contains a plethora of meteorological data for use in the application.

- `Current` represents weather data associated today.
- `Hourly` represents every hour in the next 24 hours.
- `Daily` represents the following three days including today.

`HourlyUnits` `DailyUnits` describe the units used for data such as temperature, pressure, visibility and such. They're not used in the application, but can serve a helpful role when scaling up the app to become more complex.

```csharp
public class WeatherResponse
{
    public float latitude { get; set; }
    public float longitude { get; set; }
    public Current current { get; set; }
    public HourlyUnits hourly_units { get; set; }
    public Hourly hourly { get; set; }
    public DailyUnits daily_units { get; set; }
    public Daily daily { get; set; }
}

public class Current
{
    public string time { get; set; } // DateTime string of this exact moment in time
    public float temperature_2m { get; set; } // real temperature
    public float apparent_temperature { get; set; } // "feels like..."
    public int relative_humidity_2m { get; set; }
    public float pressure_msl { get; set; } // sea pressure
    public float wind_speed_10m { get; set; }
    public int weather_code { get; set; } // code for describing weather (clear, rainy, etc.)

    public WeatherCode WeatherCode => (WeatherCode) weather_code;
}

public class Hourly // each array contains 24 elements, pertaining to each hour
{
    public string[] time { get; set; }
    public float[] temperature_2m { get; set; }
    public float[] wind_speed_10m { get; set; }
    public float[] temperature_80m { get; set; }
    public int[] weather_code { get; set; }
    public float[] visibility { get; set; }
}

public class Daily // each array only contains 3 elements for: today, tomorrow, day after tomorrow
{
    public string[] time { get; set; }
    public float[] uv_index_max { get; set; }
    public string[] sunset { get; set; }
    public int[] weather_code { get; set; }
    public float[] temperature_2m_max { get; set; }
    public float[] temperature_2m_min { get; set; }
}
```

### WeatherCode
The Weather API uses integer weather codes to describe the weather state, such as it being rainy, cloudy, etc.
`enum WeatherCode` maps these integer codes to human-readable descriptions, and additionally provides two extensions to convert them into a more human-friendly description or return a string featuring a link to the image.

There is also an `enum WeatherCode` which serves to map the weather codes of the API to human-readable enumerations.
```csharp
public enum WeatherCode
{
    ClearSky = 0,
    MainlyClear = 1,
    PartlyCloudy = 2,
    Overcast = 3,
    Fog = 45,
    DepositingRimeFog = 48,
    DrizzleLight = 51,
    DrizzleModerate = 53,
    DrizzleDense = 55,
    RainSlight = 61,
    RainModerate = 63,
    RainHeavy = 65,
    SnowFallSlight = 71,
    SnowFallModerate = 73,
    SnowFallHeavy = 75,
    Thunderstorm = 95,
    Unknown = 999
}
```
`WeatherCode` provides two useful extensions, for usage in the UI layer.
```csharp
    // returns a string pointing to the image file for the icon
    public static string ToIconSource(this WeatherCode code)
    {
        return code switch
        {
            WeatherCode.ClearSky => "sunny.png",
            WeatherCode.MainlyClear or WeatherCode.PartlyCloudy => "pcloudy.png",
            // ...
            _ => "unknown.png"
        };
    }

    // returns a human friendly description of said weather code
    public static string ToDescription(this WeatherCode code)
    {
        return code switch
        {
            WeatherCode.ClearSky => "Clear Sky",
            WeatherCode.MainlyClear => "Mainly Clear",
            // ...
            _ => "Unknown"
        };
    }
```

## Presentation models
Presentation models are primarily used for presenting data. They greatly help in making code readable and digestible, and specifically in the application they're found in the form of:
- `TodayForecast`
- `DailyForecast`
- `HourlyForecast`

Compared to the data models mentioned previously, presentation models are more lax as they serve the UI, as such models like `TodayForecast` have plenty of miscellaneous properties, such as making colors for certain UI elements.

`DailyForecast` `HourlyForecast` is best paired with an `ObservableCollection` which can hold the data, and then be presented in the UI layer using `BindableLayout`.

```csharp
public record HourlyForecast
{
    public WeatherCode WeatherCode { get; set; }
    public string WeatherIconSource => WeatherCode.ToIconSource();

    public DateTime Time { get; set; }
    public float Windspeed { get; set; }
    public float Temperature { get; set; }

    public string TimeText => Time.ToString("HH:mm"); // 24h clock
}

public record DailyForecast
{
    public WeatherCode WeatherCode { get; set; }
    public string WeatherIconSource => WeatherCode.ToIconSource();

    public float TemperatureMin { get; set; }
    public float TemperatureMax { get; set; }

    public DateTime Time { get; set; }
    public string DayName // it's either Today, Tomorrow or (name of day after tomorrow)
    {
        get
        {
            DateTime today = DateTime.Today;
            DateTime tomorrow = today.AddDays(1);

            if (Time.Date == today) return "Today";
            else if (Time.Date == tomorrow) return "Tomorrow";
            else return Time.ToString("dddd");
        }
    }
}
```

### TodayForecast
```TodayForecast``` has a plethora of properties, notably holding percentages *(0.0 to 1.0)* and `Color` objects. Percents and `Color`s are used in the UI layer to color radial meters and text related to the data, and such radial meters are based on a percentile value of `0.0` to `1.0`

```csharp
public record TodayForecast
{
    public WeatherCode WeatherCode { get; set; }
    public string WeatherIconSource => WeatherCode.ToIconSource();
    public string WeatherDescription => WeatherCode.ToDescription();

    public float TemperatureMin { get; set; }
    public float TemperatureMax { get; set; }
    public float CurrentTemperature { get; set; }
    public float ApparentTemperature { get; set; }

    public float Windspeed { get; set; } // km/h
    public double WindspeedPercent => Math.Clamp(Windspeed / 120.0, 0, 1.0); // from 0.0 to 1.0 for the UI meter
    // public Color WindspeedMeterColor;

    public int Humidity { get; set; }
    public double HumidityPercent => Humidity / 100.0;
    // public Color HumidityMeterColor;

    public float Pressure { get; set; }
    // public string PressureDescription;
    // public Color PressureTextColor;


    public float Visibility { get; set; } // meters
    public float VisibilityKilometers => Visibility / 1000f;

    public float UVIndexMax { get; set; }
}
```

<img width="181" height="153" alt="image" src="https://github.com/user-attachments/assets/b12c742d-5110-4cae-bbcf-cb4954e3b3a3" />
<img width="182" height="116" alt="image" src="https://github.com/user-attachments/assets/0e81b7c3-50f1-436d-bd07-460d8544d321" />

*These images highlight the usage of `TodayForecast` presentation model in the UI layer.*
