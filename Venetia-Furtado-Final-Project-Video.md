# Overview
This project implements a Linux kernel driver for the BME280 environmental sensor (temperature, humidity, pressure) on a Raspberry Pi 4B, utilizing the I2C protocol for real hardware communication. The driver follows the standard Linux I2C driver model where the `bme280_sensor_driver` structure registers with the I2C subsystem using `module_i2c_driver()`, and when a matching device is detected (via device tree), the `probe()` function executes. During probe, the driver verifies the chip ID (`0x77`) over I2C, initializes the sensor hardware, creates three device nodes (`/dev/bme280_temp`, `/dev/bme280_humidity`, `/dev/bme280_pressure`) using the `miscdevice` framework for reading sensor data, and launches two kernel threads - one that reads real I2C sensor data every 100ms, and another that generates synthetic temperature data for event testing.

For the event notification system for temperature threshold crossings, the driver also creates two additional device nodes (`/dev/high_temperature_event` and `/dev/low_temperature_event`) that support `poll()`. Userspace applications can use `poll()` on these event devices, which causes the kernel to put the process to sleep on wait queues (`wq_high` and `wq_low`). When the synthetic temperature thread detects that the current temperature has crossed configurable thresholds, it sets event flags and calls `wake_up_interruptible()` to wake sleeping processes, which then reads the temperature value that triggered the event. Additionally, the driver exports six `sysfs` attributes (`high_temp_threshold`, `low_temp_threshold`, `event_generation_enabled`, `high_event_count`, `low_event_count`, and `avg_temp`) using `sysfs_create_group()`, each implementing `show()` and `store()` functions to allow runtime configuration and statistics monitoring without the requirement of driver recompilation. The driver properly handles concurrency with mutex locks, maintains statistics counters protected by `stats_lock`, and includes proper cleanup in the `remove()` function that de-registers device nodes, stops kernel threads, and removes `sysfs` groups.

# Video Outline
[Final Project Demo Video](https://drive.google.com/drive/folders/1GtRCQwvFIv0zlOMk_smNwTaS5XDA8tev?usp=drive_link)

The video demonstrates:
* Hardware setup
* Buildroot setup for RPi firmware and I2C tools
* Code Walkthrough
* Project demo

## Challenges
* Setting up the correct kernel configurations and device tree overlays in buildroot to enable I2C support and detect the sensor at boot. Initially had trouble with unreliable sensor readings and configuration problems.
* Sharing data between kernel threads (sensor reader thread, synthetic event thread) and user read operations required proper locking with `mutex_lock()`/`mutex_unlock()` to prevent corrupted readings.
* Understanding that the BME280 sensor returns floating-point values, but the kernel avoids floating-point operations.

## Lessons Learned
### 1. Binary vs ASCII problem
After loading my I2C driver, I ran `cat /dev/bme280_temp` to read temperature values but got garbage output instead of numbers. This taught me an important lesson about how data is represented between kernel and userspace. My driver's `user_read()` function was sending raw binary data (for example, I initially sent `0x24` as a test value). The `cat` command, however, expected ASCII text data. When cat received binary bytes it couldn't interpret as readable characters and printed garbage.
* Solution using `hexdump`: With help from ChatGPT, I wrote a script called `sensor_data.sh` that uses the `hexdump` utility. `hexdump` reads the raw binary data from my device node and converts it into a decimal string (in human readable format). The script then applies the proper scaling factors (dividing by 100 for temperature, 1024 for humidity, and 25600 for pressure) to display the actual sensor values.

```
temp=$(hexdump -v -e '"%d\n"' -n 4 /dev/bme280_temp)
echo "$(awk "BEGIN {printf \"Sensor data: Temperature reading = %.2f °C\", $temp/100}")"
```
* Solution using `sprintf`: As the project progressed, I learned that there's a cleaner solution. This is why when I implemented `sysfs`, I used `sprintf()` in my `show()` functions and `cat` would work perfectly without the need of writing a script. `sprintf()` is a kernel function that converts binary data into formatted text strings. 

```
//My sysfs implementation example (for high temperature events)
static ssize_t high_temp_threshold_show(struct device *dev, struct device_attribute *attr, char *buf)
{
    return sprintf(buf, "%d\n", high_temp_threshold);
}

```

### 2. `poll()` implementation
In the `poll()` implementation, the flags `high_flag` and `low_flags` are critical. Without it, there's a race condition: event could happen between `poll()` returning and `read()` being called. The flag ensures no event is missed. `read()` clears it so next `poll()` blocks again.

### 3. `sysfs()` implementation
Understanding the `show()`/`store` functions and attributes in `sysfs`:
* `show` is called when you `cat` the file. It allows userspace applications to read from kernel.
* `store` is called when you `echo` into a file. It allows userspace applications to write into the kernel.
* Attributes acts as bridges between the userspace and kernel space. They turn internal kernel variables into files that users can read/write into. Attributes can be:
* RW(read-write) - configure behaviour
* RO(read-only) - view statistics
* WO(write-only) (not used in this project).

### 4. Reading all available documentation before starting a project
I wasted hours debugging my I2C setup in Buildroot because I missed reading the course Wiki's debugging tips. Reading all documentation upfront would have saved me from struggling with device configuration and unreliable sensor readings initially.
