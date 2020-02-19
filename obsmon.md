# The Observatory Monitor
This application monitors the status of the Wise40 Observatory and may decide to shut it down when any of the following conditions occur:
* A [[Human Intervention|humanintervention]] has been activated
* It is not [[SafeToOperate|safetooperate]]
* The telescope is [[idle|https://github.com/blumzi/ASCOM.Wise40/wiki/wisetelescope#inactivity-timer]]

## The interface
The Observatory Monitor displays the following window:

![](https://github.com/blumzi/ASCOM.Wise40/blob/master/Dash/Images/Observatory%20Monitor.JPG)

Some statuses are displayed:
* The current date and time
* The observatory's operating mode (can be either **LCO**, **Wise** or **ACP**)
* A countdown to when the next status check will be performed (see below)
* The _Computer Control_ status (either **operational** or **maintenance**) reflects the position of the respective toggle switch at the back of the console
* The _Safety_ status reflects the current value of the [[SafeToOperate|safetooperate]] component.  If not safe, the tool tip will show the reasons for it not being safe
* The _Telescope_ status reflects whether the telescope is **Active** (the tool tip will show the current activities) or **Idle**

The operator can use the buttons to:
* Turn the projector inside the dome on or off
* Activate or deactivate a [[Human Intervention|humanintervention]]

## Mode of operation
### Monitoring
The application periodically queries (via the _ASCOM Remote Server_):
* The Wise40 `Telescope` driver for its _status_
* The Wise40 `SafeToOperate` driver for its _status_

The various received values are displayed in the interface window

### Actions
When either the _Telescope_ has become **Idle** or it is no longer _SafeToOperate_, the application will issue a `shutdown` command to the telescope.  This, in turn, will:
* Abort any ongoing activities (slewing of the telescope or dome, tracking, pulsing, etc.)
* Close the dome's shutter
* Slew the dome and telescope (in parallel) to their respective parking positions

The observatory will become **Idle**.  Whenever conditions come back to normal it will re-start serving commands from its clients (usually **LCO**).

### Logging
A running log of all the decisions taken and the actions performed is shown in the scroll-able log section of the main interface window.

A daily log file (`C:\Wise40\Logs\<current-date>\ObservatoryMonitor.txt`) keeps record of all the logged items.

