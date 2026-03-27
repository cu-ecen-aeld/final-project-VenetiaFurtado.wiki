## Overview
This project implements a ****Multi-Channel Event Driver**** on a Raspberry Pi using the Linux kernel.
The driver will create multiple device files. Each device will generate I/O multiplexing using `poll()` and `select`. Events will be generated using a BME280 sensor connected via I2C.
### Goals
The primary goal of this project is to implement and demonstrate the following Linux kernel driver concepts:
* Implement `poll()`and `select()` support to allow user-space applications to monitor multiple devices simultaneously.
* Expose statistics via `/proc` and `/sys`
* Configure devices using `sysfs` instead of `ioctl`
* Define multiple event devices in device tree and dynamically create devices based on device entries.

### Motivation
The primary motivation for this project is to explore concepts in the Linux kernel driver that were not fully explored in previous assignments. While earlier work covered character device operations such as `open()`, `read()`, `write()`, and `ioctl()`, this project aims to deepen understanding of I/O multiplexing (poll()/select()), device tree–based configuration, sysfs interfaces for runtime control, and scalable driver design using multiple device instances. It also provides practical exposure to concurrency and deferred processing concepts, such as top-half and bottom-half handling. 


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
* Workqueues or bottom-half mechanisms for deferred processing.

## Shared Material
Not applicable

## Source Code Organization
Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

## Team project members:
Venetia Furtado

## Schedule Page
TBD: Include link to shared schedule wiki page below.[text](url)
