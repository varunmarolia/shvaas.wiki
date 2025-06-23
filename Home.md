Welcome to the Shvaas wiki!
# Functional requirements
- Design ultra low power air quality and environment monitoring sensor
    - Air quality Sensors to consider using
        - [x] CO2 also requires atmospheric pressure sensor
        - [x] VOC
        - [x] Particulate matter
    - Environment sensors
        - [x] Motion sensor
        - [x] Light sensor
        - [x] Temperature Humidity sensor
        - [ ] Microphone for sound pressure meter

- Power source
checkout electronic requirement section on how I reached to conclusion to use following configuration
   - [ ] 3 x AA batteries
   - [x] Li-Ion battery prismatic or 18650
   - [x] Solar or ambient light as alternate power source for charging
   - [x] USB-C external powered

- Display, LEDs and buttons options
   - [x] e-paper display
   - [ ] TFT color display
   - [x] LEDs for system status Bi-color
   - [x] Push button for soft reset

- Minimalistic design
    - [ ] Easy to mount and remove
        - [x] Three part design top, back and mounting clip
        - [x] Tape mount or screw mount or both. Going with both
- Assembly type 
    - [x] screw based assembly
    - [ ] snap fit assembly 

# Electronic design requirements
## Assumptions
Since this will be a battery operated device it must be as low power as possible in order to extend the ON time. A normal cycle time (sensor read) time could be every 2 minutes. For event based sensors there could be a cool off period between events (possible from few 10s of seconds to minutes). Is it even possible to make a battery driven system ? Calculating avg. current consumption for a 2 minute duty cycle for each sensor.

| Sensor | Part number | operating(V) min-max | Avg. current(uAmp) | Peak current(mAmp) | Sleep Current(uAmp) | Sample time (ms) | 2 minute cycle current | Notes (standard poll time is 2 minutes) |
|--------|-------------|:--------------------:|:------------------:|:------------------:|:-------------------:|:----------------:|:----------------------:|-------|
|Co2     | Sunrise-co2 | 3.05 - 5.5           | 38                 | 125                | 0.2                 | 1600             |                        | 200 ms/sample. total 8 samples |
|pressure| LPS22HB     | 1.7 - 3.6            | 1                  | 0.012              | 1                   | 5.5              |                        | one shot mode |
|VOC     | SGP40       | 1.7 - 3.6            | 4000               | 5                  | 105                 | 1000             |                        | Must be polled every second|
|Light   | APDS-9250   | 1.7 - 3.6            | 2.51               | 0.13               | 2                   | 4                |                        | one shot mode |
|T/RH    | SHT4x       | 1.08 - 3.6           | 2.2                | 0.5                | 1                   | 8.3              |                        | one shot mode |
|Motion  | EKMB1310113K| 2.3 - 4.0            | 6                  | 0.006              | 6                   | 0                |                        | 10 second warm up time|
|Particulate Matter| SPS30       | 4.5 - 5.5  | 65                 | 80                 | 50                  | 1000             |                        | 8 seconds start-up time, 1Hz sample rate, poll every 5 minutes|
|Sound level| MMICT5848-00-012 | 1.62 - 1.98  | 310                | 310                | 120                 | 1000             |                        | 1 second sample, A-weighing dbA output, Class 2 (20Hz to 16KHz) IEC61672|

- Board design
  - [ ] single board
  - [x] Two or more boards
     - for now it looks like a separate board for display, sensors, Viana4 and solar cells
     - second board could be Motion sensor, USB - C, and battery module
- Connectors and cable mange
  - [x] USB-C for power and battery charging management
  - [x] PM sensor cable
  - [x] SWD/debug 2 x 5 box header

# Mechanical design requirements
 - [ ] USB-C cable management in case of powered design else port access for Li-ion battery charging 
 - [ ] Ventilations for PM 2.5 and CO2 sensor
 - [ ] Atmospheric access for Light, temp/humidity, VOC and Microphone sensor
 - [ ] Lens for Light sensor
 - [ ] device mounting method
 - [ ] Clean display install 