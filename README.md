# Localized Asset Tethering & Proximity Security System

## Project Overview
This repository contains the architecture, high-level simulation models, and hardware description concepts for an intelligent, localized proximity security system. Designed as a robust, low-latency, and low-overhead alternative to battery-heavy global tracking networks (like GPS or crowdsourced cellular mesh networks), this system establishes a continuous real-time "electronic tether" between a stationary master anchor node and a mobile slave asset tag.

### Core Target Applications
1. **Mass Transit Passenger Luggage Safety:** Securing bulky passenger luggage in vehicle cargo compartments by alert-triggering a physical boundary breach ($\pm1\text{-meter}$ adaptive threshold) relative to a bus-mounted master anchor.
2. **High-Value Logistics & Fleet Transportation:** Protecting high-density, high-value inventory (such as consumer electronics or pharmaceutical crates) during transit. The system provides immediate, low-power perimeter alerts the moment a container is breached or cross-docked onto an unauthorized asset.

---

## System Architecture

The system utilizes a Master-Slave topology optimized to maintain a highly defensive, low-cost, and ultra-low-power operational profile.

+---------------------------------------+
             |  MASTER ANCHOR (Vehicle Gateway Node)  |
             +------------------+--------------------+
                                |
                    ~~~ Wireless Beaconing ~~~
                                |
                                v
             +---------------------------------------+
             |    SLAVE TAG (Low-Power Asset Node)   |
             +------------------+--------------------+
                                |
                +---------------+---------------+
                |                               |
                v                               v
     [Event-Driven Sensors]           [Hardware Accelerator]
      - Low-g Accelerometer            - Verilog SPI Master
      - Deep-Sleep Interrupts          - Moving Average Filter

### Phase 1: Microcontroller Prototyping (Embedded Firmware Focus)
* **Hardware Nodes:** Implemented using low-cost single-chip System-on-Chip (SoC) platforms (such as the ESP32-C3 or Nordic nRF series architecture).
* **Distance Telemetry:** Designed around specialized wireless transceiver modules (Ultra-Wideband / BLE Channel Sounding) calculating precise Time-of-Flight (ToF) metrics. This completely mitigates traditional Received Signal Strength Indication (RSSI) fluctuations caused by metallic multipath reflections inside cargo holds.
* **Alert Mechanism:** Lightweight, event-driven C routines monitor the geometric boundary. If $\text{Distance} > \text{Threshold}$, a high-priority GPIO interrupt is asserted to drive a local hardware buzzer and transmit an asynchronous Bluetooth notification to a host mobile application.

### Phase 2: Hardware Acceleration (ASIC/FPGA RTL Focus)
To optimize processing efficiency and drive down system power consumption, computationally expensive tasks are shifted out of software and into hard-coded digital logic implemented in structural Verilog:
* **Custom SPI Master Controller:** A synthesizable register-transfer level (RTL) state machine designed on the Xilinx/AMD Vivado platform to handle high-speed register polling directly from the RF transceiver chip.
* **Hardware DSP Pipeline:** A pipelined hardware digital logic block utilizing synchronous registers and lookahead adders to compute a moving average filter. Processing this telemetry directly in hardware shields the host processor from expensive software clock cycles, allowing it to remain in a low-power state longer.

---

## Technical Challenges & Engineering Design Choices

### I. Ultra-Low Energy Consumption (Power Management)
Continuous radio scanning drains small batteries rapidly. The slave asset tags solve this using two primary power-saving strategies:
* **Event-Driven Sleeping (Hardware Interrupts):** Crate tags are maintained in an ultra-low-current deep-sleep state ($< 15\,\mu\text{A}$). A low-cost, low-g accelerometer is wired directly to the microcontroller’s external wake-up pin. The tag remains completely dormant until it senses physical motion (e.g., a crate being lifted or shifted).
* **Asynchronous Beaconing Rates:** The system scales its handshake frequency based on motion states. When stationary inside a locked trailer, it drops its beaconing rate to a minimum interval, extending shelf-life to months on a single coin-cell battery.

### II. Adaptive Kinetic Thresholding
Vehicular vibrations, sudden braking, and cargo shifting can introduce brief distance variations. The implementation incorporates an engineered $\pm1\text{-meter}$ adaptive geometric buffer. By coupling this threshold buffer with the hardware moving average filter, transient noise is smoothed out, eliminating false alarms while maintaining high detection sensitivity.
