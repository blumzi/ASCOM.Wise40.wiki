# The VantagePro2 weather station

The station itself is mounted on the wall inside the Wise40 observatory dome.  It monitors both internal and external weather sensors.  The external ones (wind vane, etc.) are mounted on the observatory's roof.

The data is:
* Gathered by the _WeatherLink_ software which is configured to produce a periodical (every 5 minutes) report using a template file provided by the [Wise40 Project](https://github.com/blumzi//ASCOM.Wise40).
* The report is produced in a folder which is shared on the local network with the `dome-ctlr` computer ...
* ... where the [[ObservingConditions Hub|observingconditionshub]] presents it in **ASCOM** format.

## External documentation
We used [this description of the WeatherLink template files](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Template%20Descriptions.rtf).  It needs to be downloaded and opened in the Write application.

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

#### Internet Settings
Select *Internet Settings* in the drop-down menu

![Internet Settings](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Images/Setup/Internet%20Settings.PNG)

Make sure the highlighted values are correct.

#### Configure the Data Profile

We use only the _Profile 1_ data profile. Press the *Configure* button for _Profile1_ to configure the data that gets reported.

![Configure Profile 1](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Images/Setup/Data Upload%20fort%20Profile%201.PNG)

#### Templates

We use a single report based on a Web page template, the one we have uploaded to the `weather-pc` in a [[previous step|vantagepro#copy-template-file-to-weather-pc]].
Press the *Select Template Files* button for the next screen

![Select Template Files](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Images/Setup/Weather%20Template%20Files%20for%20Data%20Upload%20Profile%201.PNG)

Again, make sure both paths on the form and the file extension are correct.

Press ***OK*** twice to get back to the **Internet Settings** window and press the ***Internet Connection Settings*** button (upper right side of the window).  You get:

![Internet Connection Settings](https://github.com/blumzi/ASCOM.Wise40/blob/master/DavisVantage/Documents/Images/Setup/Internet%20Connection%20Settings.PNG)
## The VantagePro ASCOM driver
