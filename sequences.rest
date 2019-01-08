Slew the telescope to new coordinates:

```mermaid
sequenceDiagram
  participant C as Clients<br/>(LCO, Dash, ACP)
  participant R1 as ASCOM<br/>Telescope.Remote1<br/>Diver
  participant S as ASCOM<br/>RESTServer
  participant WT as Wise40<br/>Telescope<br/>Driver
  participant PS as PrimarySlewer<br/>Thread
  participant SS as SecondarySlewer<br/>Thread
  participant DS as DomeSlewer<br/>Thread
  C->>R1: Tracking = true
  R1->>S: PUT http://ip-address/telescope/0/Tracking Parameters=true
  S->>WT: Tracking = true
  Note over WT: Starts tracking motor
  C->>R1: SlewToCoordinates(ra, dec)
  R1->>S: PUT http://ip-address/telescope/0/v1/SlewToCoordinates(ra, dec)
  S->>+WT: SlewToCoordinates(ra, dec)
  alt InvalidValueException
    WT->>-S:  Not safe at (ra, dec)
  else SafetyException
    WT->>S:  NotSafe
  end
  opt Why not safe?
    C->>R1: Action("unsafereasons", "")
  end
  WT->>PS: Slewer(ra)
  note over PS: slewers.Add(RA)
  note over PS: Slews to RA<br/>looping through the<br/>possible speeds<br/>handles over- or<br/>under-shoots
  note over PS: slewers.Delete(RA)
  WT->>SS: Slewer(dec)
  note over SS: slewers.Add(DEC)
  note over SS: Slews to DEC<br/>looping through the<br/>possible speeds<br/>handles over- or<br/>under-shoots
  note over SS: slewers.Delete(DEC)
  WT->>DS: SlewToAz(ra, dec)
  note over DS: Calculates AZ
  note over DS: slewers.Add(DOME)
  note over DS: Slews dome to AZ
  note over DS: slewers.Delete(DOME)
  loop Wait for slew completion
    C->>R1: Slewing
    R1->>S: GET http://ip-address/telescope/0/v1/Slewing
    S->>+WT: Slewing
    alt slewers.Count == 0
      WT->>S: False
    else
    WT->>S: True
  end
  S->>R1: True/False
  R1->>C: True/False
  end
```
