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
   - [ ] Solar or ambient light as alternate power source for charging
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

| Sensor | Part number | Voltage min-max | Avg. current(uAmp) | Peak current(mAmp) | Sleep Current(uAmp) | Sample time (ms) | 2 minute cycle current | Notes |
|-------|-------|-------|-------|-------|-------|-------|-------|-------|


- Board design
  - [ ] single board
  - [ ] Two or more boards 
- Connectors and cable mange
  - [ ] USB-C for power and battery charging management
  - [ ] PM sensor cable
  - [ ] SWD/debug 2 x 5 box header

# Mechanical design requirements
 - [ ] USB-C cable management in case of powered design else port access for Li-ion battery charging 
 - [ ] Ventilations for PM 2.5 and CO2 sensor
 - [ ] Atmospheric access for Light, temp/humidity, VOC and Microphone sensor
 - [ ] Lens for Light sensor
 - [ ] device mounting method
 - [ ] Clean display install 