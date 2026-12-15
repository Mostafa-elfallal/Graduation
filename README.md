# CubeSat ADCS: Graduation Project

Firmware and ground station software for the Attitude Determination and Control Subsystem (ADCS) of a CubeSat, built as my graduation project.

## Repository layout

| Folder | Contents |
|---|---|
| `Graduate project` | Final firmware: STM32F4 with FreeRTOS (IAR Embedded Workbench project) |
| `Graduate - 22APRIL - Last before FreeRTOS` | The earlier bare-metal version, before the move to FreeRTOS |
| `GCS` | Ground control station apps built with MATLAB App Designer |

## Firmware

- **MCAL:** GPIO, RCC, ADC, I2C, SPI, USART, timers and internal flash drivers
- **HAL:** gyroscope drivers (A3G, IAM, MPU), magnetometer drivers (HMC, LIS2, LIS3), STDS75 temperature sensor, MRAM and flash storage
- **Services:** a framed serial protocol with CRC checking, FIFO buffers, latch control and a memory layout for stored data
- **FreeRTOS tasks:** receiver, transmitter, frame provider, telemetry update, log saver and latch

## Ground station

MATLAB apps to view and control the gyroscope, magnetometer, sun sensors, motors, memory, logs and latch, plus a simulator.
