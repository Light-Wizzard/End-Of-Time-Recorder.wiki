# Atmospheric-Sensors  
 
There are many types of Atmospheric Sensors, besides Gas Analyzers that can determine what types of Gases make up our Atmosphere, I will incorporate as many as I can, in Star Trek they called them Tricorders, in Star Wars they were Sensors, in Harry Potter a Wand, and in Science, we call them Atmospheric-Sensors, so that is what I will call them, but I must point out that all of those devices are Scientifically valid, all Technology, even the Wand can sense its owner, so it is self-aware, and understands Spells.  
   
I will use the BMP280-3.3 High Precision Digital Atmospheric Barometric Pressure Atmospheric Pressure Sensor  

![BMP280](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Atmospheric-Sensors-BMP280.png)  
   
Note this does not do Humidity, that is the BME280, and it does not do Barometric Pressure, so do not confuse them, and I will try to stay with all 3.3 Volts for battery power. I have another sensor pack that does Humidity, but I wanted one dedicated to Pressure since it indicates vacuum, as the lack of pressure, and how low does it go, how about a Negative 30 inches of Mercury, keep in mind that a positive 30 inches of mercury in psi = 14.73462 psi, so we are only interested in plus or minus 30 inches of Mercury, we need to know the full range around 0 Atmospheres or 0 PSI, and for those that believe in the Torah, 0 Torr, also known as the End of Time.  
  
All Sensors should be in a minimum of 3 redundancy, with comparators to find a bad module, and take it offline for repair or replacement, so we do not record a false End of Time, just because a part went bad.  
   
Barometric Pressure has a fluctuation table that you can refer to, we will not be using it for its normal intent and will ignore all the measurements in the table since we only want to know when our Magnetosphere is venting Atmosphere, and for how long.  
  
We can use different types of gas sensors like the CS811 Carbon Dioxide CO2 VOCs Air Quality Gas Sensor Module for the Arduino, so we know what type of Atmosphere we are sensing, we need many more types of Gas Detectors,   
  
![CS811](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/CCS811-Carbon-Dioxide.png)  
  
We need both physical and non-contact temperature readings, we can use the GY-906 MLX90614ESF Non-contact Infrared Temperature Sensor Module IIC I2C Serial for Arduino, in combination with probes.  
 
![MLX90614ESF](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/MLX90614ESF-Non-contact-Infrared-Temperature.png)  
  
We need to monitor every spectrum of Light we can, so one of many types of sensors like Adafruit 4162 VEML7700 Lux Sensor - I2C Light Sensor, can detect specific types of Light.  
  
![4162](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Adafruit-4162-VEML7700-Lux-Sensor.png)  
 
Ambient Light sensors like the MAX44009 Digital Ambient light Sensor Light Intensity Sensor Module I2C interface Output Development Board  

![MAX44009](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/MAX44009-Digital-Ambient-light-Sensor.png)  

We also need to monitor Sound, Earthquakes are load, so we can use the I2C Ultrasonic Sensor, MB1202-000 I2CXL-MaxSonar-EZ0, with Ranges from 25cm to 765cm  

![Ultrasonic Sensor](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/I2C-Ultrasonic-Sensor.png)  

We also need to monitor our Ground for moisture, since a dry Ground is not Ground, so we can use the Adafruit 4026 Stemma Soil Sensor - I2C Capacitive Moisture Sensor, to monitor Ground.  

![4026](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Adafruit-Soil-Sensor.png)  

We need a Real-Time Clock, there are many out there, like the DS3231 AT24C32 IIC Module Precision Real Time Clock Memory Module with a Temperature-Compensated Crystal Oscillator for Arduino   

![Real-Time-Clock](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Real-Time-Clock.png)  

We also need to monitor what is in the Air, so something like this Dust Sensor Pm2.5 Air Particle Monitor for Arduino  

![Dust Sensor](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Dust-Sensor.png)  

You will also need Water Sensors, as well as water level monitoring, if we are underwater, we can only hope our Airtight and Watertight containers hold.  

We need Lightning detectors, this AS3935 I2C SPI Lightning Sensor, Lightning Strike Storm Distances Detector Sensor Lightning Detection would be a good start, but we also need strike detectors.  

![Lightning Sensor](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Lightning-Sensor.png)  

The more things I add here, the more things you know I forgot, so never think that this is all you need, but more like the least you need to build a good End of Time Recorder, so we need to add full-spectrum Light Cameras, as well as different types of cameras to record what we are measuring, so think about using 8 Channel (TCA9548A) - Easily Read Multiple sensors with The Same I2C Address or Communicate with Multiple I2C Devices with Different addresses 

![8-Channel-TCA9548A](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/8-Channel-TCA9548A.png) 

Below is another list of parts to look at, the home page ReadMe.md has a list also. 

Ozone Sensor. o3 Air Meter (0-10ppm) 
 
Triad Spectroscopy Sensor. SparkFun Triad Spectroscopy Sensor - AS7265x Optical inspection breakout Combines visible UV IR LEDs with three spectral sensors Vcc 3.3V Qwiic I2C 

UV Detection Sensor Module 

Digital Airspeed Sensor 

Neutrino Detector

Static Charge Sensor

MQ-4 Methane and Natural Gas (CNG) Analog Sensor

Human Presence Sensor

