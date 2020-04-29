# Overview
This page provides an overview of Sankalp Pund's contribution to the AESD Final Project **"Remote Health Monitoring System"**

# Video Outline
See <TODO: insert link to video>

The video demonstrates:

* Buildroot setup on raspberry pi for Client-2 of this project.
* Humidity sensor using GPIO.
* MQTT Client-Server communication.
* Network down functionality.

# Challenges
My most difficult challenge when implementing this project were:
* Installing the python modules such as NumPy, hashlib in buildroot.
* Integrating the Heart rate sensor with raspberry pi using I2C.
* Stabilizing the readings of the humidity sensor.
* Running the MQTT client python script with an argument from Humidity C application.
* Figuring out MQTT Server-Client Communication.

# Lessons Learned
The most important topics I learned from this project were:

* Setting up the Buildroot on raspberry pi.
* Python scripting language.
* MQTT publish-subscribe network Protocol.
* GPIO communication. 