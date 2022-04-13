# LoRa Feather (Estop) Guide
The **ADAFRUIT Feather M0** is a microcontroller that uses RFM95 LoRa Radio to transmit packets at a frequency of 900MHz. It uses an ATSAMD21G18 ARM Cortex M0 processor, clocked at 48 MHz and at 3.3V logic. This chip has 256K of FLASH and 32K of RAM along with a built in USB with USB-to-Serial program & debug capability. The feather has an optional connector for 3.7V Lithium polymer batteries, but will run just fine with a micro USB connector. It has 20 GPIO pins, 8 PWM pins, 10 analog inputs, 1 analog output, 1 power/enable pin, 4 mounting holes, and 1 reset button. Pin 13 is used as an LED for blinking.
The Feather LoRa module is great for small data packet transmission over a large range. It has the following features:
* SX127x LoRa based module with SPI interface
* Packet radio with ready-to-go Arduino libraries
* (+5 to +20) dBm up to 100 mW Power Output Capability

## Pinout
![feather_Feather_M0_LoRa_v1 2-1](https://user-images.githubusercontent.com/57568361/163285784-5c7719dd-477e-4e8f-8444-7d26c9138797.png)

### Power Pins:
* GND - Common ground for all power and logic
* BAT - Positive voltage to/from the JST jack (for optional Lipoly battery)
* USB - Positive voltage to/from micro USB jack
* EN - 3.3V regulator's enable pin. It's pulled up, so connect to ground to disable the 3.3V regulator
* 3V - output from the 3.3V regulator, it can supply 500mA peak

### Logic Pins:
All logic is 3.3V
All pins can be interrupt inputs
Nearly all pins can do PWM output
* Pin 0/RX - GPIO #0, also receive (input) pin for Serial1 (hardware UART), also can be analog input
* Pin 1/TX - GPIO #1, also transmit (output) pin for Serial1, also can be analog input
* Pin 20/SDA - GPIO 




