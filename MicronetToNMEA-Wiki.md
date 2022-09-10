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

