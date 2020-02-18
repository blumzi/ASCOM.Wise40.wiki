# Human Intervention
In an ideal setting the safety decisions would be automatic, based on a set of reliable sensors and some clever code.
As things are not ideal (the code is not that clever and the sensors not very reliable) **Wise** employs human operators that keep an eye on things and act when needed (e.g. the all-sky camera shows too much clouds even though the cloud sensors are not complaining).

## Activation/Deactivation
The _Human Intervention_ can be activated or deactivated via the [[obsmon|Observatory Monitor]].  The current status is displayed and there is a button for activating/deactivating it.

When a _Human Intervention_ is activated, the following window appears:

![](https://github.com/blumzi/ASCOM.Wise40/blob/master/Dash/Images/HumanIntervention.JPG)

* The Operator's name goes into the `Operator` text field (it will be pre-populated if the operator is already known)
* The reason for activating this intervention goes into the `Reason` field.  Please make this as informative as possible!
* The `Campus global` check box (pre-checked) indicates whether this intervention is relevant to all the observatories on campus (when checked) or just to the **Wise40** observatory (when un-checked).