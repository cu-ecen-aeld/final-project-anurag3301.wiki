# Overview
This page provide's an overview of anurag3301's contribution to the AESD Final Project


# Video Outline
See [AEDS Final project](https://youtu.be/XZzqvpublFs)

The Video demonstrates:
* Overall outline of project and working on LockPi
* Hardware demonstration and its functioning
* Details about the device drivers and interaction of userspace app with the drivers using char devices
* Demonstration of successful unlock of doorlock with correct credentils
* The socket connection with client and data access

# Challengs
My most difficult challenge when implementing this project were:
* Getting GPIO working as `"Assuming you have kernel version higher 6.6 and higher, gpio pins are numbered differently. Instead of value 4 for GPIO PIN 4 use 516, for GPIO PIN 17 use 529. All gpio pin numbers can be found in /sys/kernel/debug/gpio"`
* I2C probe was not working
* Adding debounce in the keypad interrupt(it still is bit finiky)

# The most important topics I learned from this project were:
* Writing device drivers and installing them using yocto

