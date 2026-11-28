# Real-Time Vaccine Storage Temperature Control System

An embedded temperature control system that maintains stable vaccine storage conditions between **8-10°C** using a Peltier cooling module controlled by an Arduino Uno.

## Overview

Vaccines require precise temperature control to remain effective. This project implements a real-time feedback control system using a DS18B20 temperature sensor and an ON/OFF control algorithm. The Peltier cooling module is switched through a MOSFET to keep the temperature within the target range. A 16x2 I2C LCD displays live temperature and system status.

> **Note on temperature range:** Standard vaccine cold-chain storage is **2-8°C**. This prototype holds **8-10°C**, which is close to the upper edge of that range but not fully inside it. Reaching and stabilizing at 2-8°C with a single TEC1-12706 and limited insulation was not achievable within the project's time and hardware constraints. The control logic is range-independent, so the thresholds can be lowered to 2-8°C with better insulation, a larger heat sink, or a more capable cooling stage.

## Components Used

| Component | Description |
|-----------|-------------|
| Arduino Uno | Microcontroller for control logic |
| DS18B20 | 1-Wire digital temperature sensor |
| Peltier Module (TEC1-12706) | Thermoelectric cooler |
| Cooling Fan | Attached to Peltier hot side for heat dissipation |
| IRLZ44N MOSFET | Switching element for Peltier control |
| SMPS (12V) | Powers the Peltier module and fan |
| LCD 16x2 I2C (0x27) | Real-time display of temperature and status |
| 1N4007 Diode | Flyback protection across fan |
| 4.7kΩ Resistor | Pull-up for DS18B20 data line |
| 100-220Ω Resistor | Gate resistor for MOSFET |
| 10kΩ Resistor | Gate pull-down resistor for MOSFET |
| Breadboard + Jumper Wires | Circuit assembly |

## Circuit Connections

### SMPS (Power Supply)

| Terminal | Connection |
|----------|------------|
| AC Input L | Live |
| AC Input N | Neutral |
| DC Output V+ | +12V rail |
| DC Output V- | GND rail |

### Peltier Module

| Wire | Connection |
|------|------------|
| Red | SMPS V+ |
| Black | MOSFET Drain |

### MOSFET (IRLZ44N)

| Pin | Connection |
|-----|------------|
| Drain | Peltier black wire |
| Source | SMPS V- (GND) |
| Gate | Arduino D9 via 100-220Ω resistor |
| Gate pull-down | 10kΩ resistor from Gate to GND |

### Fan

| Pin | Connection |
|-----|------------|
| Fan+ | SMPS V+ |
| Fan- | SMPS V- |
| 1N4007 diode | Across fan, stripe side to Fan+ |

### DS18B20 Temperature Sensor

| Pin | Connection |
|-----|------------|
| VCC | Arduino 5V |
| GND | Arduino GND |
| DATA | Arduino D2 |
| 4.7kΩ pull-up | Between DATA and 5V |

### LCD (16x2 I2C)

| Pin | Connection |
|-----|------------|
| VCC | Arduino 5V |
| GND | Arduino GND |
| SDA | Arduino A4 |
| SCL | Arduino A5 |

### Common Ground (Important!)

Connect these together: **SMPS V-, Arduino GND, MOSFET Source, DS18B20 GND, LCD GND**.

## How It Works

The system uses an ON/OFF control algorithm with hysteresis:

- If temperature **> 10°C**, turn **ON** the Peltier (start cooling)
- If temperature **< 8°C**, turn **OFF** the Peltier (stop cooling)

The 8-10°C hysteresis band prevents rapid switching and maintains a stable storage window for vaccines.

### Control Logic

```cpp
sensors.requestTemperatures();
float tempC = sensors.getTempCByIndex(0);

if (tempC > 10) {
    peltierState = true;   // Turn ON cooling
} else if (tempC < 8) {
    peltierState = false;  // Turn OFF cooling
}

analogWrite(PELTIER_PIN, peltierState ? 255 : 0);
```

## Getting Started

### Prerequisites

- [Arduino IDE](https://www.arduino.cc/en/software)
- Libraries (install via Library Manager):
  - `OneWire`
  - `DallasTemperature`
  - `LiquidCrystal_I2C`

### Setup

1. Assemble the circuit as described in [Circuit Connections](#circuit-connections).
2. Open the sketch in the Arduino IDE.
3. Select **Arduino Uno** and the correct port, then upload.
4. Open the Serial Monitor to view temperature and Peltier state logs.

### Changing the Temperature Range

Edit the thresholds in the control logic. For example, for standard 2-8°C cold-chain storage:

```cpp
if (tempC > 8) {
    peltierState = true;
} else if (tempC < 2) {
    peltierState = false;
}
```

Reaching 2-8°C will likely need better insulation and a larger heat sink.

## Results

- Successfully maintained temperature between 8°C and 10°C
- Real-time temperature and status displayed on the LCD
- Serial monitor logs temperature and Peltier state continuously
- Stable switching with hysteresis, with no rapid ON/OFF cycling

## Tools & Technologies

- **Arduino IDE** for firmware development
- **C/C++** as the programming language
- **OneWire + DallasTemperature** libraries for DS18B20 interfacing
- **LiquidCrystal_I2C** library for LCD control
- **Breadboard prototyping** for circuit assembly

## Safety Notes

- Always run the fan and heat sink on the Peltier hot side. Running without cooling on the hot side can damage the module.
- The SMPS connects to mains voltage. Keep the AC side insulated and enclosed.
