# Overview
This project implements a Linux kernel driver for the BME280 environmental sensor (temperature, humidity, pressure) on a Raspberry Pi 4B, utilizing the I2C protocol for real hardware communication. The driver follows the standard Linux I2C driver model where the `bme280_sensor_driver` structure registers with the I2C subsystem using `module_i2c_driver()`, and when a matching device is detected (via device tree), the `probe()` function executes. During probe, the driver verifies the chip ID (`0x77`) over I2C, initializes the sensor hardware, creates three device nodes (`/dev/bme280_temp`, `/dev/bme280_humidity`, `/dev/bme280_pressure`) using the `miscdevice` framework for reading sensor data, and launches two kernel threads - one that reads real I2C sensor data every 100ms, and another that generates synthetic temperature data for event testing.

For the event notification system for temperature threshold crossings, the driver also creates two additional device nodes (`/dev/high_temperature_event` and `/dev/low_temperature_event`) that support `poll()` and non-blocking I/O. Userspace applications can use `poll()` on these event devices, which causes the kernel to put the process to sleep on wait queues (`wq_high` and `wq_low`). When the synthetic temperature thread detects that the current temperature has crossed configurable thresholds, it sets event flags and calls `wake_up_interruptible()` to wake sleeping processes, which then reads the temperature value that triggered the event. Additionally, the driver exports six `sysfs` attributes (`high_temp_threshold`, `low_temp_threshold`, `event_generation_enabled`, `high_event_count`, `low_event_count`, and `avg_temp`) using `sysfs_create_group()`, each implementing `show()` and `store()` functions to allow runtime configuration and statistics monitoring without the requirement of driver recompilation. The driver properly handles concurrency with mutex locks, maintains statistics counters protected by `stats_lock`, and includes proper cleanup in the `remove()` function that de-registers device nodes, stops kernel threads, and removes `sysfs` groups.




# Video Outline

## Challenges

## Lessons Learned