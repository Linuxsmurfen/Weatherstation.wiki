## Inspeed Wind direction

![](https://github.com/Linuxsmurfen/Weatherstation-ESP8266/blob/master/docs/inspeed.png)

Wind vane uses Hall effects
* Wind direction resolution higher than one degree.
* Zero dead band. Many potentiometer wind vanes have a dead spot of several degrees.
This device has no dead band at all.
* Near-zero friction. Since the magnet is not in contact with the Hall sensor, there is no
friction from the sensor.
* Virtually infinite life. Unlike potentiometers that wear out, the magnetic Hall sensor is
non-contacting and should theoretically last forever .

### Technical summary
Wind direction will be calculated from the VDD and VAD register of the DS2438.
To obtain wind direction, use the following formula:

D = (400(VAD − 0.05VDD)) / VDD

Where:
* D=wind direction in degrees
* VAD=wind vane output voltage
* VDD=supply voltage

### Connect
* +5v - Red wire
* A/D - White wire
* GND - Black wire


### Notes
- The E-Vane requires an input of 5 VDC and provides an analog output of 5% to 95% of the input voltage.
- The E-Vane requires 2.7-5.5 volts DC for power.  
   CAUTION: some power supplies - even regulated - can generate spikes that will destroy the Hall sensor.  