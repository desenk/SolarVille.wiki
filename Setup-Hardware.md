# Hardware Setup Guide

## Overview

This guide details the hardware components and setup process for both consumer and prosumer nodes in the SolarVille system.

## Required Components

### Base Components (All Nodes)

* Raspberry Pi 4 Model B (4GB RAM recommended)
* MicroSD card (16GB minimum)
* Power supply (5V 3A USB-C)
* LCD Display
* Network cable
* Case for Raspberry Pi
* Breadboard

### Additional Components (Prosumer Nodes)

* Mini solar panel (0.5W)
* x2 Current monitoring module (INA219)
* Li-ion battery (3.7V, 10.4Ah)
* Charge controller
* Connecting wires

## Tools Required

* Phillips head screwdriver
* Wire strippers
* Soldering iron (for prosumer nodes)
* Multimeter

## Assembly Instructions

### Consumer Node Setup

1. Prepare the Raspberry Pi
   * Insert the microSD card
   * Attach the case
   * Connect the power supply

2. Connect the LCD Display
   * Identify the GPIO pins
   * Connect display cables following pin mapping

3. Network Connection
   * Connect to Wi-Fi or ethernet
   * Note IP address for later use

### Prosumer Node Setup

1. Basic Assembly
   * Follow consumer node steps 1-3
   * Ensure adequate ventilation in case

2. Solar Panel Installation
   * Mount panel in well-lit location
   * Connect to current monitoring module
   * Route cables to Raspberry Pi GPIO

3. Battery Integration
   * Install charge controller
   * Connect battery to controller
   * Wire controller to Raspberry Pi

## Wiring Diagrams

### Consumer Node Connections

```text
LCD Display Pin Mapping:
GPIO 2 (SDA) -> LCD SDA
GPIO 3 (SCL) -> LCD SCL
5V -> LCD VCC
GND -> LCD GND
```

### Prosumer Node Connections

```text
Solar Panel:
Panel (+) -> Current Monitor IN+
Panel (-) -> Current Monitor IN-
Monitor OUT+ -> Charge Controller IN+
Monitor OUT- -> Charge Controller IN-

Battery:
Controller BAT+ -> Battery Positive
Controller BAT- -> Battery Negative
Controller DATA -> GPIO 17
```

## Testing Procedures

### Basic Connectivity Test

1. Power up sequence
   * Connect power supply
   * Check power LED
   * Verify LCD backlight

2. Network verification
   * Check ethernet LED or Wi-Fi status on GUI
   * Confirm network connectivity

### Prosumer Components Test

1. Solar panel verification
   * Check voltage output
   * Verify current monitoring
   * Confirm charging indication

2. Battery system test
   * Check battery voltage
   * Verify charging circuit
   * Test discharge protection

## Troubleshooting

### Common Issues

* LCD Display Problems
  * Check power connections
  * Verify I2C address
  * Confirm GPIO configuration

* Solar Panel Issues
  * Verify panel orientation
  * Check connection polarity
  * Test voltage output

* Battery Concerns
  * Confirm charge level
  * Check temperature
  * Verify protection circuit

* Charge Controlers
  * If using more than one, change the I2C address of the second one by bridging the A0 pad, on the back of the board, with solder
  * See the [INA219 website](https://learn.adafruit.com/adafruit-ina219-current-sensor-breakout/assembly#addressing-the-boards-2973533)

## Maintenance

### Regular Checks

* Clean solar panels monthly
* Inspect battery connections
* Check all cable connections
* Monitor ventilation paths
* Update firmware as needed

### Safety Guidelines

* If battery is unplugged, cover the terminals with electrical tape, cap or other insulating material
* Keep components dry
* Ensure proper ventilation
* Monitor battery temperature
* Follow electrical safety protocols
* Document any modifications

## Related Documentation

* [Software Setup](Setup-Software)
* [System Architecture](System-Architecture)
* [User Guide](Guide-User)

## Navigation

| Previous | Next |
|----------|------|
| [System Architecture](System-Architecture) | [Software Setup](Setup-Software) |
