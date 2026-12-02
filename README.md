# Soil Moisture Based Plant Watering System with GSM Alert using LPC2129

## 1. Project Overview

The Soil Moisture Based Plant Watering System with GSM Alert is an embedded system developed using the LPC2129 ARM7 microcontroller. The system automatically controls a water pump based on soil moisture conditions.

When the soil becomes dry, the water pump automatically turns ON, and an SMS alert is sent to the owner. When the soil becomes wet, the pump turns OFF, and a confirmation SMS is sent.

The system also allows the owner to remotely monitor the soil condition and pump status by sending an SMS command.

## 2. Objectives

- Automate the plant watering process.
- Reduce unnecessary water consumption.
- Minimize manual intervention.
- Monitor soil moisture conditions.
- Provide automatic SMS notifications.
- Enable remote monitoring through GSM communication.

## 3. Features

- Automatic plant watering.
- Digital soil moisture detection.
- Automatic water pump ON/OFF control.
- Real-time soil status display using a 16×2 LCD.
- Red and green LED status indication.
- GSM-based SMS alerts.
- Remote status monitoring using SMS.
- Prevention of repeated SMS alerts using state-change detection.
- Modular Embedded C programming.

## 4. Hardware Requirements

| S.No | Component |
|------|-----------|
| 1 | LPC2129 ARM7 Microcontroller |
| 2 | Soil Moisture Sensor |
| 3 | 16×2 LCD Display |
| 4 | L293D Motor Driver |
| 5 | DC Motor / Water Pump |
| 6 | GSM Module |
| 7 | SIM Card |
| 8 | Red LED |
| 9 | Green LED |
| 10 | Resistors |
| 11 | Regulated Power Supply |
| 12 | Connecting Wires |

## 5. Software Requirements

- Embedded C
- Keil µVision IDE
- Proteus Design Suite (Simulation)
- LPC2129 Programming Tool

## 6. Block Diagram

```mermaid
flowchart TD
    P[Regulated Power Supply] --> M[LPC2129 ARM7 Microcontroller]
    S[Soil Moisture Sensor] --> M
    M <--> G[GSM Module]
    M --> L[16x2 LCD Display]
    M --> R[Red LED]
    M --> E[Green LED]
    M --> D[L293D Motor Driver]
    D --> W[DC Water Pump]
```

## 7. Pin Configuration

| Component | LPC2129 Pin | Description |
|-----------|-------------|-------------|
| GSM RX | P0.0 | UART0 TXD |
| GSM TX | P0.1 | UART0 RXD |
| Motor IN1 | P0.4 | Motor Control |
| Motor IN2 | P0.5 | Motor Control |
| Motor EN | P0.6 | Motor Enable |
| Soil Moisture Sensor | P0.9 | Digital Input |
| LCD Enable | P0.12 | Enable Signal |
| LCD RS | P0.13 | Register Select |
| LCD D4 | P0.14 | Data Pin |
| LCD D5 | P0.15 | Data Pin |
| LCD D6 | P0.16 | Data Pin |
| LCD D7 | P0.17 | Data Pin |
| Green LED | P0.23 | Wet Soil Indication |
| Red LED | P0.24 | Dry Soil Indication |

## 8. Working Principle

### System Initialization

When the system is powered ON, the LPC2129 microcontroller initializes the LCD, GPIO pins, motor driver and UART0 communication.

The LCD displays the welcome message:

```
Plant Watering
System with GSM
```

The GSM module is configured using AT commands for SMS transmission and reception.

### Dry Soil Condition

When the soil moisture sensor produces a HIGH logic signal:

- The microcontroller detects dry soil.
- The water pump turns ON.
- The red LED turns ON.
- The green LED turns OFF.
- The LCD displays `SOIL: DRY`.
- The GSM module sends the following SMS:

```
SOIL DRY, WATERING STARTED
```

### Wet Soil Condition

When the soil moisture sensor produces a LOW logic signal:

- The microcontroller detects wet soil.
- The water pump turns OFF.
- The green LED turns ON.
- The red LED turns OFF.
- The LCD displays `SOIL: WET`.
- The GSM module sends the following SMS:

```
WATERING DONE
```

### System Operation Table

| Parameter | Dry Soil | Wet Soil |
|-----------|----------|----------|
| Sensor Output | HIGH (1) | LOW (0) |
| Water Pump | ON | OFF |
| Red LED | ON | OFF |
| Green LED | OFF | ON |
| LCD Display | SOIL: DRY | SOIL: WET |
| SMS Alert | Watering Started | Watering Done |

## 9. Remote SMS Status Monitoring

The owner can remotely monitor the soil condition and water pump status by sending the following SMS to the GSM module:

```
*STATUS#
```

The system also accepts:

```
*status#
```

The microcontroller receives the SMS through UART0 and extracts the command between the `*` and `#` delimiters.

Based on the current soil condition and commanded pump status, the system sends one of the following responses to the configured owner number:

```
SOIL: DRY, PUMP: ON
```

```
SOIL: WET, PUMP: OFF
```

```
SOIL: DRY, PUMP: OFF
```

```
SOIL: WET, PUMP: ON
```

## 10. GSM Communication

The GSM module communicates with the LPC2129 microcontroller using the UART0 communication protocol.

### UART Configuration

| Parameter | Configuration |
|-----------|---------------|
| Communication Protocol | UART |
| UART Channel | UART0 |
| Baud Rate | 9600 bps (approximately) |
| Data Bits | 8 |
| Stop Bits | 1 |
| Parity | None |
| Peripheral Clock | 15 MHz |
| Divisor Latch Value | 97 |

### AT Commands Used

| AT Command | Description |
|------------|-------------|
| AT | Checks GSM module communication |
| AT+CMGF=1 | Enables SMS text mode |
| AT+CNMI=2,2,0,0,0 | Routes incoming SMS directly to the UART interface |
| AT+CMGS | Sends SMS to the configured mobile number |
| 0x1A | Ctrl+Z character used to submit the SMS |

## 11. Firmware Modules

The project follows a modular programming approach.

| File Name | Description |
|-----------|-------------|
| main.c | Main program, soil monitoring and system control |
| delay.h | Timer0-based millisecond and second delay functions |
| lcd.h | LCD initialization, command and data transmission |
| motor.h | Motor initialization, starting and stopping |
| uart.h | UART communication, GSM SMS transmission and reception |

### main.c

- Initializes the system peripherals.
- Reads the soil moisture sensor.
- Controls the water pump and LEDs.
- Updates the LCD display.
- Detects soil condition changes.
- Sends automatic SMS alerts.
- Processes incoming status commands.

### delay.h

- Implements hardware Timer0-based delays.
- Provides millisecond and second delay functions.

### lcd.h

- Initializes the 16×2 LCD.
- Operates the LCD in 4-bit mode.
- Sends commands, characters and strings.

### motor.h

- Initializes the motor driver GPIO pins.
- Starts and stops the DC water pump.

### uart.h

- Configures UART0 communication.
- Transmits and receives serial data.
- Sends SMS using AT commands.
- Processes incoming SMS commands.
- Sends soil and pump status responses.

## 12. Project Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Initialize LCD, GPIO, Motor and UART]
    B --> C[Configure GSM Module]
    C --> D[Read Soil Moisture Sensor]
    D --> E{Soil State Changed?}
    E -->|No| K[Check Incoming SMS]
    E -->|Yes| F{Soil Dry?}
    F -->|Yes| G[Pump ON and Red LED ON]
    G --> H[Display SOIL DRY and Send SMS]
    F -->|No| I[Pump OFF and Green LED ON]
    I --> J[Display SOIL WET and Send SMS]
    H --> U[Update Previous Soil Status]
    J --> U
    U --> K
    K --> L{Valid STATUS Command?}
    L -->|Yes| M[Send Soil and Pump Status SMS]
    L -->|No| N[Delay 200 ms]
    M --> N
    N --> D
```

## 13. Repository Structure

```
Soil-Moisture-Based-Plant-Watering-System/
│
├── README.md
│
├── Source_Code/
│   ├── main.c
│   ├── delay.h
│   ├── lcd.h
│   ├── motor.h
│   └── uart.h
│
├── Documentation/
│   └── Project_Documentation.pdf
│
├── Circuit/
│   └── Circuit_Diagram.png
│
├── Images/
│   └── Hardware_Setup.jpg
│
└── Demo/
    └── Working_Demo.mp4
```

## 14. Setup and Execution

1. Connect all hardware components according to the pin configuration.
2. Ensure compatible voltage levels, suitable power supplies and common ground connections.
3. Insert an active SIM card into the GSM module.
4. Open Keil µVision IDE.
5. Create a new project and select the LPC2129 microcontroller.
6. Add the source files and appropriate startup code.
7. Configure the peripheral clock to 15 MHz.
8. Configure the recipient mobile number in uart.h.
9. Build the project and generate the HEX file.
10. Flash the HEX file into the LPC2129 microcontroller.
11. Power ON the hardware.
12. Verify GSM network registration.
13. Test the dry and wet soil conditions.
14. Verify automatic pump operation and SMS alerts.
15. Send the *STATUS# command to verify remote monitoring.

### Owner Number Configuration

Configure the recipient mobile number in uart.h:

```c
#define OWNER_NUMBER "+91XXXXXXXXXX"
```

Replace the placeholder with the required mobile number before compiling the program.

## 15. Embedded Systems Concepts Used

- ARM7 Microcontroller Architecture
- Embedded C Programming
- GPIO Interfacing
- Digital Sensor Interfacing
- LCD Interfacing in 4-bit Mode
- Hardware Timer Programming
- UART Serial Communication
- GSM Communication
- AT Commands
- Motor Driver Interfacing
- Bitwise Operations
- Register-Level Programming
- Polling Method
- Modular Programming
- State-Change Detection

## 16. Applications

- Home gardening.
- Agricultural irrigation systems.
- Greenhouse automation.
- Smart farming.
- Nursery plant maintenance.
- Remote plant monitoring.

## 17. Advantages

- Reduces manual watering effort.
- Helps prevent unnecessary water consumption.
- Provides automatic soil condition monitoring.
- Enables remote monitoring through SMS.
- Provides local visual status indications.
- Uses a simple and modular embedded system architecture.

## 18. Limitations

- The digital soil moisture sensor detects only wet and dry conditions.
- GSM communication depends on cellular network availability.
- Blocking delays can affect real-time sensor monitoring and UART reception.
- Partial SMS commands may be lost between function calls.
- The system does not include water tank level monitoring.
- Pump dry-run protection is not implemented.
- Pump status represents the commanded state rather than measured motor operation.
- The recipient mobile number is configured in the source code.

## 19. Future Enhancements

- ADC-based soil moisture percentage measurement.
- IoT-based remote monitoring.
- Mobile application integration.
- Water tank level monitoring.
- Automatic pump dry-run protection.
- Solar-powered operation.
- Interrupt-based UART communication.
- Non-blocking delay implementation.
- Configurable moisture threshold and recipient number.

## 20. Conclusion

The Soil Moisture Based Plant Watering System with GSM Alert using LPC2129 demonstrates the practical application of embedded systems in automated irrigation.

The system integrates digital soil moisture sensing, automatic motor control, LCD interfacing, GPIO, Timer0 and GSM communication to automate plant watering and provide remote status monitoring.

This project demonstrates register-level Embedded C programming and hardware peripheral interfacing using the LPC2129 ARM7 microcontroller.

## Author

**Vasanthamukilan M**

Embedded Systems Project

**Microcontroller:** LPC2129 ARM7

**Programming Language:** Embedded C
