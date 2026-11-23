Welcome to the chassis-dyno-daq-validation-system wiki!

# Welcome to the Chassis Dyno DAQ & Validation Wiki

This Wiki provides comprehensive engineering documentation, hardware wiring diagrams, calibration procedures, and data analysis guidelines for the **Automated Chassis Dyno Data Acquisition & Diagnostic Validation System**.

## Wiki Navigation
* **[[1. System Architecture & Hardware Setup]]** – Microcontroller pinouts, CAN-Bus transceiver wiring, and sensor integration.
* **[[2. CAN-Bus & OBD-II Protocol Specification]]** – Message IDs, PIDs, baud rates, and data framing details.
* **[[3. Sensor Calibration & Signal Conditioning]]** – Cold-junction compensation, Hall-effect offset calibration, and noise filtering.
* **[[4. Drive Cycle Profiles & Fault Thresholds]]** – Indian Driving Cycle (IDC) parameters and real-time diagnostic rules.
* **[[5. Troubleshooting & Safety Guidelines]]** – Common hardware/serial issues and chassis dynamometer safety compliance.

## Project Alignment with Automotive Validation Standards
This framework is modeled after industrial powertrain test cell workflows (similar to **ETAS INCA, Ipetronic, and AVL EDACS**), focusing on:
1. Synchronized multi-channel data logging (10 Hz deterministic sampling).
2. Non-intrusive OBD-II / CAN-Bus ECU telemetry capture.
3. Automated fault flagging and standardized post-test reporting.
