# The Wise40 computers

Mainly due to historical reasons, more than one computers are involved:

* The `dome-ctlr` computer runs:
 * The ASCOM dome, telescope and focuser drivers
 * The Wise40 Dashboard
 * An ASCOM ObservingConditions Hub
 * The ASCOM Remote Server
 * The **ACP** observatory control software and **FocusMax**.

* The `weather-pc` computer is hooked via a serial line to a [**VantagePro2**|vantagepro] weather station, controlled by the ***WeatherLink*** software.
* The `neo-pc` computer is hooked via USB to a **Boltwood CloudSensor** station, controlled by the ***ClarityII*** software package.

The controlling software packages on both weather computers are configured to produce periodical reports in folders that are shared with `dome-ctlr` on the local network.