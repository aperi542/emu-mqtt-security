# Task 3 – ESP32 EMU Integration

## 1. Project Overview

The goal of this task is to move from simulated EMU devices to a physical EMU using an ESP32-S3. This task builds on the MQTT authentication, access control, and TLS work completed in the previous tasks.

## 2. Hardware and Software

- MacBook
- Physical EMU with ESP32-S3
- USB cable and adapter
- ESP-IDF v5.4
- Mosquitto MQTT broker
- 8 MB flash memory

## 3. Hardware Identification

I connected the EMU to my MacBook using a USB cable and adapter without connecting the EMU to a wall outlet.

Using esptool, I identified the chip as an ESP32-S3 and confirmed that it has 8 MB of flash memory.

I also checked the security settings and found that Secure Boot and Flash Encryption were disabled.

## 4. Original Firmware Backup

Before making any changes to the firmware, I created a complete backup of the original EMU flash memory.

The backup was 8,388,608 bytes. I verified the backup against the original flash memory and confirmed that the digest matched.

The backup is stored locally and is not included in the GitHub repository.

## 5. Firmware Configuration

I configured the project to use the ESP32-S3 target and an 8 MB flash size.

The firmware project is based on the ESP-IDF Hello World example and has been modified for EMU communication.

The project includes configuration for Wi-Fi and MQTT credentials. Actual credentials are stored in `main/secrets.h`, which is excluded from GitHub.

A sample configuration file is provided in `main/secrets.example.h`.

## 6. Build Instructions

Activate the ESP-IDF environment:

```bash
source ~/esp/esp-idf/export.sh
```

Navigate to the ESP32 project directory:

```bash
cd ~/emu-mqtt-security/esp32
```

Create a local credentials file if one does not already exist:

```bash
cp -n main/secrets.example.h main/secrets.h
```

Update the credentials file with the appropriate Wi-Fi and MQTT settings.

Build the firmware:

```bash
idf.py build
```

The default hardware configuration is stored in `sdkconfig.defaults`.

## 7. Current Progress

- ESP-IDF environment configured.
- Physical EMU detected through USB.
- ESP32-S3 chip identified.
- Original firmware backed up and verified.
- Flash size configured correctly.
- New firmware successfully compiled.
- Private credentials excluded from GitHub.

## 8. Remaining Work

- Confirm hardware compatibility before flashing.
- Test Wi-Fi connectivity on the physical ESP32-S3.
- Test secure MQTT communication.
- Verify authentication and access control.
- Record and document the test results.

The replacement firmware has not yet been flashed onto the physical EMU.
