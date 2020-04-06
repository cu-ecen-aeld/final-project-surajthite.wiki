# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

# Project Goals and Motivation

In the Advanced Embedded Software Design (AESD) course, we have learned about the fundamentals of embedded operating systems including a working understanding of how to configure and deploy a Linux based Embedded System. The course has covered various other important embedded specific topics such as Bash scripting, socket communication, concurrent software for embedded systems, POSIX API’s, linked list, multithreading, Linux device driver, Inter-thread and Inter-processes communication, Linux build systems such as Buildroot and Yocto, Configure, build and deploy the Linux kernel from source.

Our goal for this final project is to explore and implement the concepts learned in the AESD course and design a Linux based embedded system application. Our goal for this project is to design a Remote Health Monitoring system which comes out to be a very crucial Internet of things application in today’s pandemic situation.

The basic overview is that project is having a raspberry-pi board that acts as a server and the other two raspberry-pi boards are two different clients. One of the clients is interfaced with a temperature sensor and another client is interfaced with the heart rate monitor sensor. The data from both the sensors from the client-side is communicated to the server using WIFI. The server logs and segregates the data and hosts the same on apache webserver for accessing the data through the Internet.

Motivation: The motivation for remote health monitoring system is that, with the current pandemic situation which our world is facing right now because of COVID-19, Many of the coronavirus affected patients need to be monitored continuously for various parameters such body temperature, heart rate etc. The medical experts such as doctors and nurses cannot monitor the same continuously since it has higher chances of getting exposed to this deadly virus. To reduce the spread of disease and monitor the patients efficiently we are proposing the remote health monitoring system.

# Target Build System
Buildroot is implemented as bring-up tool in order to manage kernel, toolchain and packages for this project.

# Hardware Platform
Three  Raspberry Pi 3B+ has been chosen as target hardware platform in order to furnish the requirements for this project.For further details for buildroot support in case of Raspberry Pi please refer the link : (https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support).

3 Raspberry Pi B+ has been borrowed by the team from the ECEN department for implementation of this project. 
In addition to the above mentioned boards , the below sensors are used for interfacing with the Raspberry Pi - Clients.
1. TMP102 Sensor ( Temperature sensor).
2. AD8232 Heart Rate Monitoring Sensor.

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

[Project Overview Wiki Page](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Project-Overview)

[Project Schedule Page](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Final-Project-Schedule-Page)

[Saket's Repository - Buildroot(Server)](https://github.com/cu-ecen-5013/final-project-SaketPenurkar)

[Suraj's Repository - Buildroot(Client-1)](https://github.com/cu-ecen-5013/final-project-surajthite)

[Sankalp's Repository - Buildroot(Client-2)](https://github.com/cu-ecen-5013/final-project-Sankalppund)

We request 1 additional repository for application packages for client and server.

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