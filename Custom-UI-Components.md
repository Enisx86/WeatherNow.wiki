# 🧰 Custom UI Components
The project uses homemade custom UI components, also known as controls, to make certain complex elements easy to use and be reuseable across multiple pages.

Specifically, the project has two custom controls as of now:
- `ProgressMeter`
- `FloatingNavbar`

- [🧰 Custom UI Components](#-custom-ui-components)
  - [📌 Requirements](#-requirements)
  - [🖼️ Progress Meter](#️-progress-meter)
    - [📝 Drawing](#-drawing)
  - [🖼️ Floating Navbar](#️-floating-navbar)
  - [🛠️ Registering routes](#️-registering-routes)


## 📌 Requirements
To use custom components, a reference to the `Controls` namespace has to be made in a page.
```csharp
<ContentPage
    xmlns:Controls="clr-namespace:WeatherNow.Controls"
    x:DataType="vm:MainViewModel"
    x:Class="WeatherNow.MainPage">
```

## 🖼️ Progress Meter
The `ProgressMeter` is a radial progress meter that creates a visual gauge based on a percentage from `0.0` to `1.0`, with varying colors.

For example:
```xml
<Controls:ProgressMeter Progress="{Binding TodayForecast.HumidityPercent}" ProgressColor="{Binding TodayForecast.HumidityMeterColor}" />
```

<img width="181" height="153" alt="image" src="https://github.com/user-attachments/assets/b12c742d-5110-4cae-bbcf-cb4954e3b3a3" />

`ProgressMeter` provides these bindable properties for additional customization:

```csharp
    public double Progress // percentile 0.0 to 1.0 (0% to 100%)
    {
        get => (double)GetValue(ProgressProperty);
        set => SetValue(ProgressProperty, value);
    }

    public float Thickness // thickness of the ring
    {
        get => (float)GetValue(ThicknessProperty);
        set => SetValue(ThicknessProperty, value);
    }

    public Color BaseColor // the gray/empty ring
    {
        get => (Color)GetValue(BaseColorProperty);
        set => SetValue(BaseColorProperty, value);
    }

    public Color ProgressColor //
    {
        get => (Color)GetValue(ProgressColorProperty);
        set => SetValue(ProgressColorProperty, value);
    }
```

### 📝 Drawing
Drawing logic for the meter is located in `Drawables/MeterDrawable.cs` and implements the interface `IDrawable` to render it in a `GraphicsView`.
It works by calculating the parent container size, then using `DrawCircle()` to draw an empty gray circle, after which the `DrawArc()` method is used to fill in the empty circle with a colored progress ring.

Credits: https://medium.com/@jasper76/creating-a-circular-progress-bar-in-net-maui-22f2f30565fc

## 🖼️ Floating Navbar
`FloatingNavbar` is a floating navbar located on the bottom of a page, featuring navigation buttons. The `FloatingNavbar` allows content to be rendered behind it using `ZIndex` property, at the cost of forcing the page to use a specific `Grid` layout, an example can be viewed in `FloatingNavbar.xaml`

```xml
    <!--
        EXAMPLE USAGE IN PAGE:
        xmlns:Controls="clr-namespace:WeatherNow.Controls"
    
        <Grid>
            <ScrollView>
                ...
            </ScrollView>
            <Controls:FloatingNavbar ActiveTab="Home" />
        </Grid>
    -->
```
For unknown reasons, .NET MAUI refuses to render content behind or results in buggy visuals when using other layouts, as such, using `FloatingNavbar` locks the page in the aforementioned layout.

The `FloatingNavbar` provides one bindable property named `ActiveTab` which designates which page it's located on.

```csharp
    public static readonly BindableProperty ActiveTabProperty =
    BindableProperty.Create(nameof(ActiveTab), typeof(string), typeof(FloatingNavbar), "",
    propertyChanged: (bindable, oldValue, newValue) => {
        if (bindable is not FloatingNavbar navbar) return;
        if (newValue is not string tab) return;

        navbar.HomeButton.BackgroundColor = Colors.Transparent;
        navbar.SearchButton.BackgroundColor = Colors.Transparent;

        if (tab == "Home") navbar.HomeButton.BackgroundColor = Colors.LightBlue;
        if (tab == "Search") navbar.SearchButton.BackgroundColor = Colors.LightBlue;
    });

    public string ActiveTab
    {
        get => (string)GetValue(ActiveTabProperty);
        set => SetValue(ActiveTabProperty, value); 
    }
```

A `Clicked` handler is used to navigate to other pages or prevent refreshing if the user is trying to navigate to the page they're located on.
For example:

```csharp
    private async void Home_Clicked(object sender, EventArgs e)
    {
		if (ActiveTab == "Home") return; // don't refresh
		if (sender is not ImageButton button) return;

		await Shell.Current.GoToAsync("//MainPage"); // registered route
    }
```

## 🛠️ Registering routes
Registering a route is necessary for navigation methods, and a route can be registered in `AppShell.xaml`.
For example:

```xml
    <ShellContent
        Title="Home"
        ContentTemplate="{DataTemplate local:MainPage}"
        Route="MainPage" />
```

The route `MainPage` is now registered, and can be navigated to with:
```csharp
await Shell.Current.GoToAsync("//MainPage");
```
