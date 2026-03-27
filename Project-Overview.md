## Overview
This project implements a ****Virtual Multi-Channel Event Driver**** on a Raspberry Pi using the Linux kernel.
The driver manages multiple independent event sources, each exposed as a separate character device, for example:
* `/dev/event0`
* `/dev/event1`
* `/dev/event2`

Each device will generate I/O multiplexing using `poll()` and `select`. The project will use a kernel thread to simulate event generation.  
### Goals
The primary goal of this project is to implement and demonstrate the following Linux kernel driver concepts:
* Implement `poll()`and `select()` support to allow user-space applications to monitor multiple devices simultaneously.
* Expose statistics via `/proc` and `/sys`
* Configure devices using `sysfs` instead of `ioctl`
* Define multiple event devices in device tree and dynamically create devices based on device entries.
* Implement `cdev` arrays to support scalable multi-device architecture.

### Motivation
The primary motivation for this project is to explore concepts in the Linux kernel driver that were not fully explored in previous assignments. While earlier work covered character device operations such as `open()`, `read()`, `write()`, and `ioctl()`, this project aims to deepen understanding of I/O multiplexing (poll()/select()), device tree–based configuration, sysfs interfaces for runtime control, and scalable driver design using multiple device instances. It also provides practical exposure to concurrency and deferred processing concepts, such as top-half and bottom-half handling. 


### Block Diagram


## Target Build System
Buildroot will be used to configure and build the embedded Linux system, including integration of the custom kernel driver.

## Hardware Platform
The project will run on a Raspberry Pi 4B.

## Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

## Previously Discussed Content
* Buildroot for building the custom Linux kernel image for the Raspberry Pi.
* File operations (`read()`, `write()`).
* Character driver concepts from previous assignments.
* Scripting concepts.

## New Content
* Implementing `poll()` and `select()` in a device driver.
* Parsing device tree entries to configure devices.
* Using `sysfs` for runtime configuration (instead of `ioctl`).
* Kernel threads for event generation.
* Workqueues or bottom-half mechanisms for deferred processing.

## Shared Material
Not applicable

## Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

## Team project members:
Venetia Furtado

## Schedule Page
TBD: Include link to shared schedule wiki page below.[text](url)
