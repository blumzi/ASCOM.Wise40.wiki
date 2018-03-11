== Legacy mode ==
The control is performed via a list of software Agents written in Delphi, not ASCOM compliant.  This has been the de-facto mode of operations since the early 2000's.

== Wise40 mode ==
The control is performed via the Wise40.Dashboard, which uses the internal ASCOM objects to drive the Observatory.  This mode is intended:
* For a local or remote human operator 
* As a visual development/debugging environment

== LCO mode ==

== ACP mode ==
When not controlled by '''LCO''' the Observatory will be automated with the ''ACP'' suite.  In this operational mode:
* The dome-slaving is performed by '''ACP''' itself, not the telescope driver.