# Overview
This project aims at using Linux based machine for **Remote Health Monitoring System** in hospitals. 
# Project Goals and Motivation

In the Advanced Embedded Software Design (AESD) course, we have learned about the fundamentals of embedded operating systems including a working understanding of how to configure and deploy a Linux based Embedded System. The course has covered various other important embedded specific topics such as Bash scripting, socket communication, concurrent software for embedded systems, POSIX API’s, linked list, multithreading, Linux device driver, Inter-thread and Inter-processes communication, Linux build systems such as Buildroot and Yocto, Configure, build and deploy the Linux kernel from source.

**Goal**: Our goal for this final project is to explore and implement the concepts learned in the AESD course and design a Linux based embedded system application. Our goal for this project is to design a Remote Health Monitoring system which comes out to be a very crucial Internet of things application in today’s pandemic situation.

The basic overview is that project is having a raspberry-pi board that acts as a server and the other two raspberry-pi boards are two different clients. One of the clients is interfaced with a temperature sensor and another client is interfaced with the humidity sensor. The data from both the sensors from the client-side is communicated to the server using WIFI. The server logs and segregates the data and hosts the same on NGINX web server for accessing the data through the Internet.

**Motivation**: The motivation for remote health monitoring system is that, with the current pandemic situation which our world is facing right now because of COVID-19, Many of the coronavirus affected patients need to be monitored continuously for various parameters such body temperature, ICU environment for humidity [Effect of Humidity on COVID-19](https://www.medicalnewstoday.com/articles/how-humidity-may-affect-covid-19-outcome#4060) etc. The medical experts such as doctors and nurses cannot monitor the same continuously since it has higher chances of getting exposed to this deadly virus. To reduce the spread of disease and monitor the patients efficiently we are proposing the remote health monitoring system.

**Block diagram 1**:
![](https://github.com/cu-ecen-5013/final-project-surajthite/blob/master/wiki_images/Hosp_View.png)
As per the above block diagram 1 which shows prototype of a project where all patients who are being monitored are in intensive care unit (ICU) and each patient is equipped with temperature sensor. The ICU unit is equipped with a humidity sensor. The temperature data from each patient and the humidity data are transmitted to the server through WIFI. The server then hosts all the data to a web server from where data can be accessed through the internet by all health officials such as doctors.

**Block diagram 2:**
![](https://github.com/cu-ecen-5013/final-project-surajthite/blob/master/wiki_images/Project%20Overview.png)
As per the above block diagram 2, Client 1 which is Raspberry-pi 3 B+ module is interfaced with TMP102 temperature sensor using I2C protocol, Client 2 which is also Raspberry-pi 3 B+ module is interfaced with humidity sensor DH11. All the data from the client is communicated to a server which is Raspberry-pi 3 B+ module through WIFI which eventually hosts all the data to the web server.

# Target Build System
Buildroot is implemented as bring-up tool in order to manage kernel, toolchain and packages for this project.

# Hardware Platform
Three  Raspberry Pi 3B+ has been chosen as target hardware platform in order to furnish the requirements for this project.For further details for buildroot support in case of Raspberry Pi please refer the link : (https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support).

3 Raspberry Pi B+ has been borrowed by the team from the ECEN department for implementation of this project. 
In addition to the above mentioned boards , the below sensors are used for interfacing with the Raspberry Pi - Clients.
1. TMP102 Sensor ( Temperature sensor).
2. DH11 Humidity Sensor.

# Open Source Projects Used

The below mentioned Open Source Projects are used  : 

1. Buildroot
2. rpi-wifi-firmware
3. NGINX Server
4. mosquitto
5. wpa_suppicant

# Previously Discussed Content

The below mentioned previously discussed content are as follows: 

1. Buildroot.
2. Syslog functionality.
3. Custom package development. 
4. Configuration of  init scripts and creating daemon processes at startup.
5. Timers
6. i2c-tools
# New Content

The  new content which we plan to cover with our assignment are as follows: 
1. Setting up of wifi interface on Raspberry pi using buildroot. 
2. Communication between server and client using mosquitto. 
3. Interfacing of sensors over the Client Raspberry Pi using wiringpi ,i2c-tools package. 
4. Setting up of NGINX based httpd web-server on the server side to host real time data.

# Shared Material

We are utilizing the below mentioned shared resources from previous class: 

[Setting up Buildroot for raspberry pi ](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)

[RPi Hardware Hints ](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints)

# Source Code Organization

[Project Overview Wiki Page](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Project-Overview)

[Project Schedule Page](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Project-Schedule-Page)

[Saket's Repository - Buildroot(Server)](https://github.com/cu-ecen-5013/final-project-SaketPenurkar)

[Suraj's Repository - Buildroot(Client-1)](https://github.com/cu-ecen-5013/final-project-surajthite)

[Sankalp's Repository - Buildroot(Client-2)](https://github.com/cu-ecen-5013/final-project-Sankalppund)

[Application's Source Repository ](https://github.com/cu-ecen-5013/s20-remote-health-monitoring) 

# Group Overview

## Team project members:

Suraj Thite  (RPi Client-1)

Role: Setting up of buildroot, Setting up of wifi network (for all raspberry pi's) and data acquisition of temperature sensor, Building up a POST test , Developing alternative for Network Failure (backup).

Sankalp Pund  (RPi Client -2)

Role: Data acquisition of  DH11 Humidity Sensor sensor , logging of the data at client side and and transmission of both sensor data payload over mqtt.  

Saket Penurkar  (Rpi Server)

Role: Setting up of buildroot,receiving data over mqtt from both clients over wifi network and hosting data received from the clients over the web based application.

# Schedule Page
Project Schedule Page : [Schedule Page](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Project-Schedule-Page)

# Student Demo Videos

[Saket Penurkar](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Saket's-Final-Project-Video)

[Suraj Thite](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Suraj's-Final-Project-Video)

[Sankalp Pund](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Sankalp's-Final-Project-Video)
