## Inspeed Anemometer

Wind speed measurement will be done using an Inspeed Vortex anemometer.

![](https://github.com/Linuxsmurfen/Weatherstation-ESP8266/blob/master/docs/inspeed.png)

Anemometer with 3 cup rotor
* Measures wind speeds of 3 to 125+ MPH.
* Rugged Delrin body with bronze and Rulon bushings.
* Sapphire bearing to minimize wear.

### Technical summary
* Reed contact (1 pulse per turn)
* 2.5 mph per Hz (1 Hz = 1 pulse/second)

To obtain wind speed, use the following formula:

WS = 2.5C / T

Where:
* WS=wind speed in miles per hour
* C=counts
* T=time interval over which counts are measured


### Connect
* ?        - Black wire
* Counter  - Red wire


### Notes
You can rotate the anemometer one revolution and count the number of pulses it generates. You can do this with a DVM if you do not have a scope or counter. If you have 8 pulses per rev you have the optical unit, if you have 4 per rev you have the Hall effect type and if there is only one pulse per rev you have the reed switch.