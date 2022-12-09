# Welcome to my ESP32 weather station wiki!

**soon I will provide the wiring to the ESP32 but if you look at the code is quite intuitive to start the project**

## **LIST OF ITEMS:**

### SENSORS:

**1. wind speed sensor:**

_This is a common spare for MISOL weather station and it is a simple reed which close itself once per rotation (see [datasheet_1](https://github.com/Nik71git/ESP32-weather-station/files/10190321/sensor.datasheet.pdf) and [datasheet_2](https://github.com/Nik71git/ESP32-weather-station/files/10190323/sensor.datasheet.2.pdf) for detail)_

> ![anemometer](https://user-images.githubusercontent.com/61212989/205518234-8c06232e-ad31-40c9-84ec-7acd84d24777.jpg)

**2. wind direction sensor:**

_This is a common spare for MISOL weather station and it is based on resistance value related to specific position (see [datasheet_1](https://github.com/Nik71git/ESP32-weather-station/files/10190321/sensor.datasheet.pdf) and [datasheet_2](https://github.com/Nik71git/ESP32-weather-station/files/10190323/sensor.datasheet.2.pdf) for detail)_

> ![wind_direction](https://user-images.githubusercontent.com/61212989/205518347-7f9c7015-b36d-4186-91ff-9246a2af4412.jpg)

**3. rain gauge sensor:**

_This is a common spare for MISOL weather station and it is based on a simple reed switch which close itself at a specific amount of rain water (see [datasheet_1](https://github.com/Nik71git/ESP32-weather-station/files/10190321/sensor.datasheet.pdf) and [datasheet_2](https://github.com/Nik71git/ESP32-weather-station/files/10190323/sensor.datasheet.2.pdf) for detail)_

> ![rain_gauge](https://user-images.githubusercontent.com/61212989/205518946-891b7028-6393-49f3-a3b3-fa0978556f5c.jpg)

**4. capacitive rain sensor:**

_This is a very expensive rain sensor because it's not resistive but capacitive, if your budget is limited you can buy the resistive one but it's less affordable in heavy weather condition since it suffers oxidation on the surface and it's not capable to recognize non conductive water (like distilled water), on the other hand capacitive sensor has to be mounted inclined at least 30° to eliminate any possible total coverage of the surface by water. 
Sensor is 12Vdc powered and it has an internal heater to evaporate excess of water to be ready for new rain (otherwyse after rain it remain "on" because of drops on the surface). Very affordable sensor but quite expensive, made in Germany, quite rare nowadays, see [datasheet](https://github.com/Nik71git/ESP32-weather-station/files/10190328/m152k_datasheet.pdf)_ 

> ![kemo_rain_detector](https://user-images.githubusercontent.com/61212989/205518586-8bc7dead-d401-4ff2-a1a7-257b24a291ab.jpg)

**5. Temperature & pressure sensor:**

_Simple temperature and pressure sensor, the MS5611, it works with I2C protocol, it is useful for monitoring air pressure and temperature inside the box where ESP32 is placed; here the [database](https://github.com/Nik71git/ESP32-weather-station/files/10197979/ms5611.datasheet.pdf)_

> ![ms5611_temp_pressure](https://user-images.githubusercontent.com/61212989/205518993-0f802196-b9af-4bfe-8573-36303435599e.jpg)

**6. Temperature & humidity sensor:**

_The famous DHT22 sensor, very reliable, it needs a 10KOhm resistor between VCC and data pins and it has to be placed inside a [vent shield](https://user-images.githubusercontent.com/61212989/205519562-4f215cf9-05e0-4b4d-b2e4-c9f05c553b63.jpg) at aprox 2mt height possibly on a grass ground (not tarmac)_ , here the [datasheet](https://github.com/Nik71git/ESP32-weather-station/files/10190248/DHT22.datasheet.pdf)

> ![dht_22](https://user-images.githubusercontent.com/61212989/205519342-bf9a58eb-6013-4623-bcef-9b04b61ac380.jpg)

### CORE: 

**1. A small display:**

_Display is not necessary at all, just an exercise for learn to manage it, the choice is the SSD1306. Datasheet is [here](https://github.com/Nik71git/ESP32-weather-station/files/10190249/display.ssd1306.datasheet.pdf). I provide Futura font (which need to be downloaded and stored in fonts folder) and Roboto which Esphome obtain directly from Google via internet._  

> ![display_ssd_1306](https://user-images.githubusercontent.com/61212989/205519379-a26a22ca-ea8e-4ca8-ab1d-22784312d7dc.jpg)

**2. Obviously the ESP32:**

_Not necessary to explain the choice, it's the most versatile choice for an affordable price. Here [tech spec](https://github.com/Nik71git/ESP32-weather-station/files/10198185/ESP-32.DevKit.C.Development.Board.Datasheet.pdf)_

> ![esp32](https://user-images.githubusercontent.com/61212989/205519451-60072542-af30-49ce-a35b-92c2aeea9792.jpg)

### MOUNTING HARDWARE:

* the complete assembly guide is [here](https://github.com/Nik71git/ESP32-weather-station/files/10198231/sensor.assembly.guide.pdf)

**1. mounting for sensors:**

> ![mounting_arm](https://user-images.githubusercontent.com/61212989/205519506-0ddec41d-dbd0-4087-a291-4b231555c913.jpg)

> ![mounting_arm_2](https://user-images.githubusercontent.com/61212989/205519527-10b9e323-d966-4120-9de7-a971daba11c5.jpg)

**2. protection for DHT22 (mandatory for correct value readings):**
 
> ![protezione sensore temperatura](https://user-images.githubusercontent.com/61212989/205519562-4f215cf9-05e0-4b4d-b2e4-c9f05c553b63.jpg)

**3. assembly case:**

> ![case](https://user-images.githubusercontent.com/61212989/205519573-416ea0f8-37fc-4601-9639-ded0453460c2.jpg)

### WIRINGS:

**follow the color for correct wirings and note the presence of the two 10KOhm resistors; Rain Sensor has a separate 12VDC power supply**

> ![schema](https://user-images.githubusercontent.com/61212989/206810130-b3e16a60-336d-45f4-94cc-58652903698e.jpg)





