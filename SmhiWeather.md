The SmhiWeather namespace is a .NET Standard API that allows .NET developers a convenient access to SMHI's weather forecast service.

## The Smhi Object
The main object in the package is the Smhi object that has the following two methods:
* **GetForecast** - Gets the forecast for 10 days ahead.
* **GetCurrentWeather** - Gets the time serie from the forecast that applies to now.

## Example
Get the weather for Stochkolm and write it out in a console window

```c#
using System;
using SmhiWeather;

namespace MyConsoleApp
{
    class Program
    {
        static void Main(string[] args)
        {
            // Initialize an SMHI object for Stockholm
            Smhi smhi = new Smhi(60.68m, 17.14m);

            var currentWeather = smhi.GetCurrentWeather();

            Console.WriteLine("Weather in Stockholm: " + currentWeather);
            Console.Read();
        }
    }
}

```

## General information
The classes in this API are directly parsed from the Json object returned by the SMHI service. All object properties starting with a lowercase letter has that exact name in the Json stream. All object properties starting with a capital letter, however, are extended properties and shorthand properties to increase the usability.

## About the SMHI service
SMHI's own documentation on weather parameters can be found here:
[https://opendata.smhi.se/apidocs/metfcst/parameters.html](https://opendata.smhi.se/apidocs/metfcst/parameters.html)