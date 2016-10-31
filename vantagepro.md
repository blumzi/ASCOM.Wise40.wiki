# The VantagePro2 weather station

The station itself is mounted on the wall inside the Wise40 observatory dome.  It monitors both internal and external weather sensors.  The external ones (wind vane, etc.) are mounted on the observatory's roof.

The data is:
* Gathered by the _WeatherLink_ software which is configured to produce a periodical (every 5 minutes) report using a [template file](https://github.com/blumzi/ASCOM.Wise40/DavisVantage/Template and Sample/Weather_Wise40_Vantage_Pro.htx) provided by the [Wise40 Project](https://github.com/blumzi//ASCOM.Wise40).
* The report is produced in a folder which is shared on the local network with the `dome-ctlr` computer ...
* ... where the [[ObservingConditions Hub|observingconditionshub]] presents it in **ASCOM** format.

## External documentation
We used the 
## Monitored data


## Preliminary setup

## The VantagePro ASCOM driver
