## Overview
This project implements a ****Multi-Sensor Event Driver**** on a Raspberry Pi using the Linux kernel.
The driver will expose multiple device nodes, one for each measured parameter (temperature, humidity, pressure).  User-space process will monitor multiple device nodes using `poll()`. A kernel thread will periodically poll a BME280 sensor and generate events whenever the measured parameters  exceeds a configurable threshold.

### Goals
The goal of this project is to implement and demonstrate the following Linux kernel driver concepts:
* Implement `poll()` support to allow user-space applications to monitor multiple device nodes simultaneously.
* Expose sensor statistics (low temperature and high temperature event counts, average temperature) via `sysfs`.
* Provide runtime configuration of thresholds and parameters via `sysfs` entries instead of `ioctl`

### Motivation
The primary motivation for this project is to explore concepts in the Linux kernel driver that were not fully explored in previous assignments. While earlier work covered character device operations such as `open()`, `read()`, `write()`, and `ioctl()`, this project aims to deepen understanding of I/O multiplexing (`poll()`), `sysfs` interfaces for runtime configuration and ,expose device statistics.

***NOTE:** Since it is difficult to generate consistent real-world temperature, pressure, or humidity fluctuations with an actual sensor, events will be triggered using synthetic data by selecting random values within a predefined range directly in kernel space. Actual sensor data will be exposed via `/sysfs` filesystem.


### Block Diagram
![block](images/block.png)


## Target Build System
Buildroot will be used to configure and build the embedded Linux system, including integration of the custom kernel driver.

## Hardware Platform
* Raspberry Pi 4B
* BME280 (I2C interface)-
The BME280 sensor provides real environmental data (temperature, humidity, pressure).

## Open Source Projects Used
[I2C driver](https://github.com/sparkfun/SparkFun_BME280_Arduino_Library/tree/870c17da1f4c76561e14b8ffcc7cdffd63136e10/src)

## Previously Discussed Content
* Buildroot for building the custom Linux kernel image for the Raspberry Pi.
* File operations (`read()`, `write()`).
* Character driver concepts from previous assignments.
* Scripting concepts.

## New Content
* Implementing `poll()` in a device driver.
* Using `sysfs` for runtime configuration (instead of `ioctl`).
* The `cat` and `echo` commands will be used to interact with the driver through the `sysfs` interface. This will be implemented using `show` and `store` functions along with corresponding `sysfs` attributes.

## Shared Material
The I2C driver for the BME280 will be reused from my ECEN5813 final project.

## Changes from initial proposal
* At the project proposal stage, I initially planned to implement both `poll()` and `select()`. However, after further reading, I realized that implementing the `poll()` file operation in the driver is sufficient to support both `poll()` and `select()` system calls from user space. This is because, within the kernel, `select()` and `poll()` rely on the same underlying mechanism to determine whether a file descriptor is ready. As a result, once the `.poll` callback is implemented in the driver, user-space applications can use either `poll()` or `select()` without requiring any additional implementation in the driver.

* Initially, `procfs` was considered for exposing this information. However, after further reading, it was not used because `procfs` is generally intended for process-related (for e.g., info about a specific PID, memory, state etc.,) or system-wide information (such as CPU details or memory usage), whereas the statistics shown here are device-specific. Since the driver already uses `sysfs` for configuration (temperature thresholds) extending `sysfs` to include statistics provides a cleaner and more consistent design.

## Source Code Organization
[Buildroot](https://github.com/cu-ecen-aeld/final-project-VenetiaFurtado)  
[Application](https://github.com/VenetiaFurtado/Multi_Sensor_Event_Driver)

## Team project members:
Venetia Furtado

## Schedule Page
[Project Schedule](https://github.com/users/VenetiaFurtado/projects/1/views/1?groupedBy%5BcolumnId%5D=270173513&visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C270173513%5D)
