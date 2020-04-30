# Overview

This page provides an overview of Suraj Thite's contribution of the AESD Final Project [Remote Health Monitoring System](https://github.com/cu-ecen-5013/final-project-surajthite/wiki/Project-Overview)

# Video Outline

Please refer to my demonstration video [here.](https://drive.google.com/file/d/1CXrUokxGxfrhp-_e3X4I4paXFnnc6Ww-/view?usp=sharing)

The video demonstrates:
* Integration of TMP102 with I2C
* Setting up drivers for Buildroot
* Communication between server and client using MQTT over WiFi Network.
* Logging and creating backup file in case of network failure. 

## Challenges
My most difficult challenge when implementing this project were:
* Connecting Raspberry Pi to the wifi network
* Integration of python script with c binary inorder to send data over MQTT
* Logging in case of network failure between client and server.

## Lessons Learned
The most important topics I learned from this project were:
* Setting up the Buildroot for Raspberry Pi.
* Implementation of I2C driver for supporting TMP102 sensor.
* Running POST test at system boot up.
* Implementing paho-mqtt for mqtt support over python. 

