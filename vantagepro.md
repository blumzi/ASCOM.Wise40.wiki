# The VantagePro2 weather station

The station itself is mounted on the wall inside the Wise40 observatory dome.  It monitors both internal and external weather sensors.  The external ones (wind vane, etc.) are mounted on the observatory's roof.

The data is:
* Gathered by the _WeatherLink_ software which is configured to produce a periodical (every 5 minutes) report using a [template file](https://github.com/blumzi/ASCOM.Wise40/DavisVantage/Template and Sample/Weather_Wise40_Vantage_Pro.htx) provided by the [Wise40 Project](https://github.com/blumzi//ASCOM.Wise40).
* The report is produced in a folder which is shared on the local network with the `dome-ctlr` computer ...
* ... where the [[ObservingConditions Hub|observingconditionshub]] presents it in **ASCOM** format.

## External documentation
We used [this description of the WeatherLink template files](https://github.com/blumzi//ASCOM.Wise40/ASCOM.Wise40/DavisVantage/Documents/Template Descriptions.rtf).  It needs to be downloaded and opened in the Write application.

## Monitored data
The template file makes WeatherLink output the values of all its internal variables.  The vantagepro driver picks up only the following ones:
* Wind direction
* Wind speed
* Humidity
* Temperature (inside)
* Pressure (outside)
* Rain rate
* Temperature (inside)

## Preliminary setup on the `weather-pc`

### Copy template file to `weather-pc`

Copy the [template file] (https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Template%20and%20Sample/Weather_Wise40_Vantage_Pro.htx) to `C:\WeatherLink\Vantagep\Templates\Weather_Wise40_Vantage_Pro.htx` on `weather-pc`

### Setup WeatherLink on `weather-pc`

* Open the _WeatherLink_ application
* Select *Setup* on the main menu
* Select *Internet Settings* in the drop-down menu

![Internet Settings](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Images/Setup/Internet%20Settings.PNG)

Make sure the highlighted values are correct.

Press the _Configure_ button for _Profile1_ to configure the data that gets reported.

![Configure Profile 1](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Images/Setup/Data Upload%20fort%20Profile%201.PNG)

Press the *Select Template Files* button for the next screen

![Select Template Files](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Images/Setup/Weather%20Template%20Files%20for%20Data%20Upload%20Profile%201.PNG)

Again, make sure both paths on the form and the file extension are correct.

## The VantagePro ASCOM driver
