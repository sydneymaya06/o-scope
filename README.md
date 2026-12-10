# o-scope
Creating a battery-powered, 2-channel, 1 MHz USB oscilloscope with ±10 V input range,
built around an STM32.


## Status

- [x] Requirements defined
- [ ] Analog front end simulated
- [ ] Analog front end built
- [ ] Analog front end tested
- [ ] ADC and DMA interfacing
- [ ] Prototype on dev boards
- [ ] Custom PCB
- [ ] Wi-Fi

## Features

- 2 channels, sampled simultaneously
- 1 MHz bandwidth, ≥ 5 MS/s per channel
- ±10 V input range with overvoltage protection
- USB connection to a desktop display app
- Frequency, RMS, and peak-to-peak measurements
- Rechargeable battery over USB-C

## Demo



## How It Works



### Analog Front End


### Acquisition and Triggering


### Host Software


## Results

## Requirements


## Design Decisions


## Hardware

- Schematics and PCB: `hardware/`
- Bill of materials: `hardware/bom.csv`

## Build and Run


## Repository Layout

    firmware/   STM32 and ESP32 code
    hardware/   KiCad schematics, PCB, BOM
    host/       Display software
    docs/       Design notes, test data, images

## Roadmap


## License
