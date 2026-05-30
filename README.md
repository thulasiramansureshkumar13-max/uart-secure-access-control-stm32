# UART-Based Secure Access Control System

Master-slave UART communication system with a hardware security lockout
mechanism implemented using STM32 timers. Demonstrates multi-node embedded
protocol design for secure access control applications.

## Features
- Master-slave UART communication architecture
- Hardware security lockout on failed attempts
- Timer-based lockout mechanism
- Modular embedded C firmware design
- Real-time response with interrupt handling

## Hardware
- STM32 microcontroller (ARM Cortex-M4)
- UART interface modules
- IDE: STM32CubeIDE / Keil uVision

## How It Works
1. Master node sends access request via UART
2. Slave node validates the request
3. On repeated failure, timer-based lockout is triggered
4. System resets after lockout period expires

## Applications
- Embedded access control systems
- UAV/robotics subsystem authentication
- Multi-node secure communication protocols

## Author
Thulasiraman S — Embedded Systems Engineer (R&D)
