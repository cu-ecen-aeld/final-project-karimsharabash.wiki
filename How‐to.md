## Usage

This section explains how to build the image, flash it to an SD card, and run the Smart Watering System (SWS).

---

### 1. Build the Image

Use the provided automation script:

```bash
./build.sh <build_dir>```

Example

```bash
./build.sh build
```

### 2. Flash the Image to the SD Card

```bash
sudo ./flash.sh <build_dir> <device>
```
Example
```bash
sudo ./flash.sh build /dev/mmcblk0
```
⚠️ Warning:

`Make sure the device path is correct. Flashing will erase the entire device.`

### 3. Boot the Raspberry Pi
1. Remove the SD card from the host machine.
2. Insert it into the Raspberry Pi.
3. Power on the Raspberry Pi.

You can access the system using either:

* HDMI + keyboard
* UART serial console

### 4. Connect Using UART (Optional)
minicom -b 115200 -o -D /dev/ttyUSB0

* Read Moisture Sensor Value (ADC)
```bash
adc <device> <channel>
```
Example 
```bash
adc /dev/spidev0.0 0
```
* Control the Water Pump
```bash
pump on
```
```bash
pump off
```
* Run the Full Smart Watering System
```bash
sws_controller
```
The controller will:

* Continuously read the soil moisture sensor
* Automatically activate the pump when soil is dry
* Stop watering when sufficient moisture is detected