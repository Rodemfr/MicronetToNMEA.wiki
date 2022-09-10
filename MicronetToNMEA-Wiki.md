# MicronetToNMEA Wiki

Welcome to MicronetToNMEA wiki's. You will find here information to help you to understand, install and use MicronetToNMEA.

# Introduction

## What is MicronetToNMEA

MicronetToNMEA is a Teensy/Arduino based project aimed at building a cheap NMEA/Micronet bridge. The initial purpose of this project was to understand Micronet wireless protocol and to be able to record wind and speed data on a PC. The understanding of the protocol went so well that MicronetToNMEA is now doing a lot more. It can:

* Send NMEA stream to your PC/Tablet with data on depth, water speed, wind, magnetic heading, GNSS positioning, speed, time, etc.
* Send Heading data from the navigation compass to your Micronet's displays (HDG).
* Send GNSS data to your Micronet displays (LAT, LON, TIME, DATE, COG, SOG).
* Send navigation data from OpenCPN or qtVlm to your Micronet displays (BTW, DTW, XTE, ETA).

## What is NOT MicronetToNMEA

MicronetToNMEA is not waterproof and more generally not reliable. All electronics used in this project are made for hobbyist and are all but robust. In the brutal, wet and salty environment of a boat, it will likely fail quickly. So be careful that MicronetToNMEA should not be used as primary navigation tool. Also note that Micronet wireless protocol has been reverse engineered and that many of its aspects are not yet properly understood. Worse, some understandings we think to be correct might very well be false in some circumstances. If you need state of the art and reliable navigation devices, just go to your nearest Raymarine/TackTick reseller.

## Contributors

* Ronan Demoment : Main author
* Dietmar Warning : LSM303 drivers & Bugfixes
* [j-lang](https://github.com/j-lang) : UBLOX M8N initialization code
* Contributors of YBW forum's Micronet thread : [Micronet Thread](https://forums.ybw.com/index.php?threads/raymarines-micronet.539500)

# Needed hardware and software

## Required hardware

To work properly, MicronetToNMEA needs at least a Teensy 3.5 board and a CC1101 based breakout board.

### Teensy 3.5
Teensy 3.5 has been chosen as the core micro-controller of the MicronetToNMEA system. This choice has been led by one main reason : I had one available when I started investigating Micronet protocol. That's indeed a good reason but with time this board has also proven to be pretty well adapted :

* It is small
* Teensy software stack is rich and stable
* It has a lot of highly configurable peripherals
* GPIOs are 5V tolerant (important to connect 5V GNSS)
* It has a MicroSD slot for future recording features

In theory, you can port MicronetToNMEA SW to any 32bit Arduino compatible board. Practically, this might be a different story. Several people got into troubles trying to use ESP32 boards. While this is technically feasible, Arduino's library implementation between Teensy and ESP32 board can be slightly different in some sensitive areas like interrupt handling. This makes porting complex.

Several users successfully used MicronetToNMEA on Teensy 3.6, 4.0 and 4.1 boards with minimal adaptations.

Teensy boards can be ordered here : https://www.pjrc.com/teensy

### CC1101 board

CC1101 is mandatory to MicronetToNMEA. It is the IC which enable RF communication with Micronet/TackTick devices. CC1101 breakout boards are very cheap but the quality of design and components is often less than average. So do not expect to have the same distance performance than an original TackTick device, at least not without some additional effort. Be careful when ordering this board since it is designed for a specific range of frequencies (filter and antenna), even if the board is announced to support 434 & 868MHz (the IC can, but the antenna filter can not). MicronetToNMEA needs a board designed for 868/915MHz usage. Ordering the wrong board would dramatically reduce operating distance between MicronetToNMEA and TackTick devices. Here is an example of a suitable board: [868MHz CC1101](https://www.amazon.fr/laqiya-cc1101-868-MHz-Transmission-Antenne-Transceiver/dp/B075PFQ57G)
These low-cost boards are often delivered without any documentation, especially pin-out description. In that case CC1101 data-sheet might help : [CC1101 data-sheet](https://www.ti.com/lit/ds/symlink/cc1101.pdf)

## Optional hardware

You can add optional HW to MicronetToNMEA to enhance its capabilities.

### NMEA0183 GNSS

If you want to connect a GNSS/GPS to MicronetToNMEA, there is only one important point : it must output localization data on a RS232 link using NMEA0183 format. An example of cheap GNSS which fits the need is the UBLOX NEO-M8N. The NEO-M8N can directly output NMEA stream to its serial output. Avoid too cheap offers from unknown HW sources, this might be counterfeit hardware.

### LSM303DLH or LSM303DLHC navigation compass

Connected to Teensy I2C bus, this IC will allow measuring magnetic heading. MicronetToNMEA automatically detects the presence and type of LSM303DLH/DLHC on its I2C bus.

### HC-06 Bluetooth transceiver

You can connect HC-06 device to MicronetToNMEA serial NMEA input/output to easily get a wireless connection to a PC/Tablet. Note that MicronetToNMEA does not configure HC-06 link, it is up to you to configure HC-06 before connecting it.

## Required software

### Arduino IDE (required)
Arduino IDE provides gcc-arm compiler and all libraries necessary for MicronetToNMEA. This is the first software you must install.

### Teensyduino (required)

Teensyduino is an extension to Arduino IDE which adds full support for all Teensy’s board, including Teensy 3.5. It must be installed on top of Arduino IDE to enable compilation for Teensy 3.5.

## Optional software

### Sloeber (optional)

If you plan to do more than just configure and compile MicronetToNMEA’s code, you probably need a more serious IDE. Sloeber is an Arduino compatible version of Eclipse. It provides many useful features which will highly improve your productivity. It requires Arduino IDE and Teensyduino to be already installed.

