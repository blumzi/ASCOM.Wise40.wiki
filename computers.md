# The Wise40 computers

Mainly due to historical reasons, more than one computers are involved:

* The `dome-pc` computer runs:
 * The ASCOM dome, telescope and focuser drivers
 * The Wise40 Dashboard
 * An ASCOM ObservingConditions Hub
 * The ASCOM Remote Server
 * The **ACP** observatory control software and **FocusMax**.
 * The ***WeatherLink*** software that controls a **VantagePro2** weather station (via RS-232).

* The `neo-pc` computer is hooked via USB to a **Boltwood CloudSensor** station, controlled by the ***ClarityII*** software package.

The software packages controlling the weather stations are configured to produce periodical reports that get parsed by the ASCOM ObservingConditions drivers.