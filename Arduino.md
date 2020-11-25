# Welcome to the End-Of-Time-Recorder Arduino Wiki! 

I would like to use the Arduino Nano and deal with 3 volts, this would require 2 or more of them if I needed the pins of the Arduino Mega, and if you can get an Arduino Mega or Uno in a 3-volts, that would work also, but I want to design a low voltage system that can run off a battery, at the same time, my Cell Phone 4G module needs 5 volts, so I need to use a 5 volt model like the Mega, Uno, or Nano, but if you wanted it without Cell and Internet, you can use 3 volts, instead I will just use a PI Hat for that, so I only need the Arduino to talk to I2C and SPI buses. 

## Arduino Due for around $50 
![Arduino Due](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Arduino-Due.png) 

The Arduino Due is a microcontroller board based on the Atmel SAM3X8E ARM Cortex-M3 CPU. It is the first Arduino board based on a 32-bit ARM core microcontroller. It has 54 digital input/output pins (of which 12 can be used as PWM outputs), 12 analog inputs, 4 UARTs (hardware serial ports), an 84 MHz clock, an USB OTG capable connection, 2 DAC (digital to analog), 2 TWI, a power jack, an SPI header, a JTAG header, a reset button and an erase button. 

Warning: Unlike most Arduino boards, the Arduino Due board runs at 3.3V. The maximum voltage that the I/O pins can tolerate is 3.3V. Applying voltages higher than 3.3V to any I/O pin could damage the board. 

The board contains everything needed to support the microcontroller; simply connect it to a computer with a micro-USB cable or power it with an AC-to-DC adapter or battery to get started. The Due is compatible with all Arduino shields that work at 3.3V and are compliant with the 1.0 Arduino pinout. 

The Due follows the 1.0 pinout: 

* TWI: SDA and SCL pins that are near to the AREF pin. 
* IOREF: allows an attached shield with the proper configuration to adapt to the voltage provided by the board. This enables shield compatibility with a 3.3V board like the Due and AVR-based boards which operate at 5V. 
* An unconnected pin reserved for future use. 

You can find your board warranty information here. 

## Arduino Leonardo for around $21 
![Arduino Leonardo](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Arduino-Leonardo.png) 

The Arduino Leonardo is a microcontroller board based on the ATmega32u4 (datasheet). It has 20 digital input/output pins (of which 7 can be used as PWM outputs and 12 as analog inputs), a 16 MHz crystal oscillator, a micro-USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with an AC-to-DC adapter or battery to get started. 

The Leonardo differs from all preceding boards in that the ATmega32u4 has built-in USB communication, eliminating the need for a secondary processor. This allows the Leonardo to appear to a connected computer as a mouse and keyboard, in addition to a virtual (CDC) serial / COM port. It also has other implications for the behavior of the board; these are detailed on the Getting started with the Arduino Leonardo. 

## Arduino Mega for around $16 
![Arduino Mega](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Arduino-Mega.png) 

The Arduino Mega 2560 is a microcontroller board based on the ATmega2560. It has 54 digital input/output pins (of which 15 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with an AC-to-DC adapter or battery to get started. The Mega 2560 board is compatible with most shields designed for the Uno and the former boards Duemilanove or Diecimila. 

The Mega 2560 is an update to the Arduino Mega, which it replaces. 

## Arduino Uno for around $13 
![Arduino Uno](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Arduino-Uno.png) 

Arduino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz ceramic resonator (CSTCE16M0V53-R0), a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with an AC-to-DC adapter or battery to get started. You can tinker with your Uno without worrying too much about doing something wrong, worst case scenario you can replace the chip for a few dollars and start over again. 

"Uno" means one in Italian and was chosen to mark the release of Arduino Software (IDE) 1.0. The Uno board and version 1.0 of Arduino Software (IDE) were the reference versions of Arduino, now evolved to newer releases. The Uno board is the first in a series of USB Arduino boards, and the reference model for the Arduino platform; for an extensive list of current, past, or outdated boards see the Arduino index of boards. 

## Arduino Nano for around $13 for 3 of them, making them the cheapest 
![Arduino Nano](https://github.com/Light-Wizzard/End-Of-Time-Recorder/blob/main/images/Arduino-Nano.png) 

The Arduino Nano is a small, complete, and breadboard-friendly board based on the ATmega328 (Arduino Nano 3.x). It has more or less the same functionality as the Arduino Duemilanove, but in a different package. It lacks only a DC power jack and works with a Mini-B USB cable instead of a standard one. 