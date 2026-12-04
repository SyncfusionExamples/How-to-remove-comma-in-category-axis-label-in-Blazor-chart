# How to Remove Comma-Separated Indexed Category Axis Labels in Syncfusion Blazor Chart

## Overview

This sample demonstrates how to customize indexed category axis labels in Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts). When multiple series are displayed with an indexed category axis, the chart can generate axis labels that contain multiple category values separated by commas. The sample handles the [`OnAxisLabelRender`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartEvents.html#Syncfusion_Blazor_Charts_ChartEvents_OnAxisLabelRender) event and modifies the label text so that only the first category value is displayed on the primary X-axis.

This approach helps improve chart readability when multiple series contain different category values but a simplified axis presentation is preferred.

## Features

- **Category axis label customization** - Demonstrates how to customize category axis labels to control their displayed format.
- **Comma removal in labels** - Removes comma separators from category axis labels for cleaner and more consistent data presentation.
- **Custom label formatting** - Applies custom formatting logic to axis labels based on specific visualization requirements.
- **Improved readability** - Enhances chart clarity by displaying labels in a simplified and user-friendly format.
- **Consistent axis presentation** - Ensures category labels follow a uniform formatting style across the chart.
- **Flexible label rendering** - Demonstrates how to modify default axis label behavior without affecting the underlying data source.
- **Enhanced data visualization** - Improves the overall appearance of charts by tailoring axis labels to application needs.
- **Custom axis configuration** - Showcases advanced axis label customization techniques for category-based charts.
- **Syncfusion Chart integration** - Demonstrates axis label formatting capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`RemoveComma.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `RemoveComma.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Home.razor**:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart>

    <ChartPrimaryXAxis IsIndexed="true" ValueType="Syncfusion.Blazor.Charts.ValueType.Category">
    </ChartPrimaryXAxis>

    <ChartEvents OnAxisLabelRender="OnLabelRender"></ChartEvents>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@WeatherReports1" XName="X" YName="Y" Type="ChartSeriesType.Column">
        </ChartSeries>
        <ChartSeries DataSource="@WeatherReports2" XName="X" YName="Y" Type="ChartSeriesType.Column">
        </ChartSeries>
    </ChartSeriesCollection>

</SfChart>

@code {
    
    public class WeatherData
    {
        public string X { get; set; }
        public double Y { get; set; }
    }

    public List<WeatherData> WeatherReports1 = new List<WeatherData>
    {
        new WeatherData{ X= "Myanmar", Y= 7.3 },
        new WeatherData{ X= "India", Y= 7.9 },
        new WeatherData{ X= "Bangladesh", Y= 6.8 },
        new WeatherData{ X= "Cambodia", Y=7.0 },
        new WeatherData{ X= "China", Y= 6.9 }
    };

    public List<WeatherData> WeatherReports2 = new List<WeatherData>
    {
        new WeatherData{ X= "Poland", Y=2.7 },
        new WeatherData{ X= "Australia", Y=2.5 },
        new WeatherData{ X= "Singapore", Y=2.0 },
        new WeatherData{ X= "Canada", Y=1.4 },
        new WeatherData{ X= "Germany", Y=1.8 }
    };

    public void OnLabelRender(AxisLabelRenderEventArgs args)
    {
        if(args.Axis.Name == "PrimaryXAxis")
        {
            args.Text = args.Text.Split(',')[0].Trim();
        }
    }
}

```

Comparatively, the screenshots below illustrate the outcome of the preceding code snippet.

**Output:**
| Before Solution | After Solution |
| ------ | ------ |
|  ![Blazor chart before removing comma in indexed category axis labels](before-solution.png) |  ![Blazor chart after removing comma in indexed category axis labels](after-solution.png) | 

## Conclusion

We hope you enjoyed learning how remove comma from axis label in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!

