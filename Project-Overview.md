# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

# Project Goals and Motivation

TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

# Target Build System
Buildroot is implemented as bring-up tool in order to manage kernel, toolchain and packages for this project.

# Hardware Platform
Three  Raspberry Pi 3B+ has been chosen as target hardware platform in order to furnish the requirements for this project.For further details for buildroot support in case of Raspberry Pi please refer the link : (https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support).

3 Raspberry Pi B+ has been borrowed by the team from the ECEN department for implementation of this project. 
In addition to the above mentioned boards , the below sensors are used for interfacing with the Raspberry Pi - Clients.
1. TMP102 Sensor ( Temperature sensor).
2. Heart Rate Monitoring Sensor.

# Open Source Projects Used

The below mentioned Open Source Projects are used  : 

1. Buildroot
2. rpi-wifi-firmware
3. apache
4. mosquitto
5. wpa_suppicant

# Previously Discussed Content

The below mentioned previously discussed content are as follows: 

1. Buildroot.
2. Syslog functionality.
3. Custom package development. 
4. Configuration of  init scripts and creating daemon processes at startup.

# New Content

The  new content which we plan to cover with our assignment are as follows: 
1. Setting up of wifi interface on Raspberry pi using buildroot. 
2. Communication between server and client using mosquitto. 
3. Interfacing of sensors over the Client Raspberry Pi using wiringpi ,i2c-tools package. 
4. Setting up of apache based httpd web-server on the server side to host real time data.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

Application Xcode will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

_Suraj Thite(RPi Client-1)_
_Role: Setting up of buildroot, transmitting data over mqtt over wifi network and interfacing of temperature sensor._

_Sankalp Pund(RPi Client -2)_
_Role: Setting up of buildroot,transmitting data over mqtt over wifi network and interfacing of heart-rate sensor._

_Saket Penurkar(Rpi Server)_
_Role: Setting up of buildroot,receiving data over mqtt from both clients over wifi network and hosting data received from the clients over the web implementing multi threaded technology._

# Schedule Page
Project Schedule Page : https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Final-Project-Schedule-Page