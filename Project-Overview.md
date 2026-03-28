## Overview
This project implements a ****Multi-Channel Event Driver**** on a Raspberry Pi using the Linux kernel.
The driver will create multiple device files. Each device will generate I/O multiplexing using `poll()` and `select`. A kernel thread will periodically poll a BME280 sensor, and generate an event whenever the measured temperature exceeds a defined threshold.
### Goals
The primary goal of this project is to implement and demonstrate the following Linux kernel driver concepts:
* Implement `poll()`and `select()` support to allow user-space applications to monitor multiple devices simultaneously.
* Expose statistics via `/proc`
* Configure devices using `sysfs` instead of `ioctl`

### Motivation
The primary motivation for this project is to explore concepts in the Linux kernel driver that were not fully explored in previous assignments. While earlier work covered character device operations such as `open()`, `read()`, `write()`, and `ioctl()`, this project aims to deepen understanding of I/O multiplexing (poll()/select()), sysfs interfaces for runtime control, and scalable driver design using multiple device instances.


### Block Diagram


## Target Build System
Buildroot will be used to configure and build the embedded Linux system, including integration of the custom kernel driver.

## Hardware Platform
* Raspberry Pi 4B
* BME280 (I2C interface)
The BME280 sensor provides real environmental data (temperature, humidity, pressure), which will be used to generate events.

## Open Source Projects Used
I2C driver

## Previously Discussed Content
* Buildroot for building the custom Linux kernel image for the Raspberry Pi.
* File operations (`read()`, `write()`).
* Character driver concepts from previous assignments.
* Scripting concepts.

## New Content
* Implementing `poll()` and `select()` in a device driver.
* Parsing device tree entries to configure devices.
* Using `sysfs` for runtime configuration (instead of `ioctl`).

## Shared Material
The I2C driver for the BME280 will be reused from my ECEN5813 final project.

## Source Code Organization
[Buildroot](https://github.com/cu-ecen-aeld/final-project-VenetiaFurtado)  
[Application](https://github.com/VenetiaFurtado/Multi_Channel_Event_Driver)

## Team project members:
Venetia Furtado

## Schedule Page
[Project Schedule](https://github.com/users/VenetiaFurtado/projects/1/views/1?groupedBy%5BcolumnId%5D=270173513)
