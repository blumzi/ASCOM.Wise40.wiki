# Weather at the Wise40 Observatory

In order to have a comprehensive weather gathering subsystem for the Wise40 we use:
* A [[VantagePro2|vantagepro]] weather station, by the **Davis Instrumentation** company.
* A [[Boltwood CloudSensor|boltwood]] weather station.
* An [[ASCOM ObservingConditions Hub|observingconditionshub]] configured to use the data from the two stations above.
* A [[SafeToOpen|safetoimage]] ASCOM SafetyMonitor driver that decides whether it is safe to open the dome.
* A [[SafeToImage|safetoimage]] ASCOM SafetyMonitor driver that decides whether it is safe to take images.