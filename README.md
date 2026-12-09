
# Real-Time Vaccine Storage Temperature Control System

## Problem Statement

Vaccines are temperature-sensitive biological products. If they are stored outside their recommended temperature range, they lose potency, and the damage is often invisible and cannot be reversed. Cold-chain failures are especially common in places with unreliable power, poor monitoring, or no way of seeing the storage temperature at a glance.

Commercial vaccine refrigerators are expensive and often unavailable to small clinics, remote health centres, and student projects. A low-cost system is needed that can sense the storage temperature continuously, actively cool the chamber, and show the current temperature clearly to the person using it.

## Overview

This project is an embedded temperature control system that keeps a small storage chamber within the standard 2-8°C vaccine cold-chain range using a Peltier (thermoelectric) cooling module. An Arduino Uno reads a DS18B20 digital temperature sensor, decides whether cooling is needed, and switches the Peltier module on and off through an IRLZ44N MOSFET. A 16x2 I2C LCD shows the live temperature and system status.

The whole system runs from a single 12V, 15A (180W) SMPS connected to 230V AC. An LM7805 regulator steps the 12V down to 5V for the Arduino, so no laptop or USB supply is needed during operation.

![Circuit Diagram](circuit_diagram.jpeg)

## Objectives

What the system does:

- Continuously measures the storage temperature with a DS18B20 sensor
- Keeps the temperature between 2°C and 8°C, the standard vaccine cold-chain range, using ON/OFF control with hysteresis
- Switches the Peltier module through a logic-level MOSFET driven by an Arduino pin
- Displays live temperature and status on a 16x2 I2C LCD
- Logs temperature and Peltier state to the Serial Monitor
- Runs standalone from a single 12V SMPS, with an LM7805 supplying 5V to the Arduino
- Protects the circuit with a flyback diode across the fan and a gate pull-down resistor on the MOSFET

## Components

| Ref | Component | Details | Role |
|---|---|---|---|
| U1 | Arduino Uno R3 | ATmega328P | Control logic |
| U2 | LM7805 | 5V linear regulator | Supplies 5V to the Arduino from the 12V rail |
| S1 | DS18B20 | 1-Wire digital temperature sensor | Measures storage temperature |
| LCD1 | 16x2 LCD with I2C backpack | Address 0x27 | Shows temperature and status |
| Q1 | IRLZ44N | Logic-level N-channel MOSFET | Switches the Peltier module |
| TEC1 | Peltier module | TEC1-12706, 12V | Thermoelectric cooling |
| FAN1 | Cooling fan | 12V DC | Removes heat from the Peltier hot side |
| PS1 | SMPS | 12V, 15A, 180W, 230V AC input | Main power supply |
| D1 | 1N4007 diode | | Flyback protection across the fan |
| R1 | Resistor | 220Ω | MOSFET gate resistor |
| R2 | Resistor | 10kΩ | Gate pull-down |
| R3 | Resistor | 4.7kΩ | DS18B20 data pull-up |
| C1 | Capacitor | 0.33µF | LM7805 input |
| C2 | Capacitor | 0.1µF | LM7805 output |

Supporting items: breadboard, jumper wires, aluminium heat sink, thermal paste, insulated enclosure, and an AC cord with enclosure for the SMPS mains side. See `Vaccine_Storage_BOM.xlsx` for the full bill of materials.

## Working Principle

**Power.** The SMPS converts 230V AC to 12V DC. The 12V rail powers the Peltier module and the fan directly. The LM7805, with C1 (0.33µF) on its input and C2 (0.1µF) on its output, reduces the 12V to 5V for the Arduino, the DS18B20, and the LCD. All grounds (SMPS V-, LM7805, Arduino, MOSFET source, sensor, and LCD) are joined to a common ground.

**Sensing.** The DS18B20 sends temperature readings to the Arduino over a single data line on D2, held high by the 4.7kΩ pull-up resistor (R3).

**Switching.** The Arduino drives the gate of the IRLZ44N from pin D9 through the 220Ω resistor (R1). The 10kΩ resistor (R2) holds the gate low when the pin is not driving it, so the Peltier module stays off during startup or reset. The Peltier module sits between +12V and the MOSFET drain, so the MOSFET completes the circuit to ground when it is turned on.

**Control.** The system uses ON/OFF control with hysteresis:

- If temperature is above 8°C, the Peltier is turned ON (cooling starts)
- If temperature is below 2°C, the Peltier is turned OFF (cooling stops)
- Between 2°C and 8°C, the Peltier keeps its previous state

The gap between the two thresholds stops the Peltier from switching rapidly on and off around a single set point.

```cpp
sensors.requestTemperatures();
float tempC = sensors.getTempCByIndex(0);

if (tempC > 8) {
    peltierState = true;   // Turn ON cooling
} else if (tempC < 2) {
    peltierState = false;  // Turn OFF cooling
}

analogWrite(PELTIER_PIN, peltierState ? 255 : 0);
```

**Display.** The LCD, connected on A4 (SDA) and A5 (SCL), shows the current temperature and whether cooling is active. The same data is printed to the Serial Monitor.

**Heat removal.** The fan and heat sink on the Peltier hot side carry heat away. This is essential: running the module without hot-side cooling can damage it.

## Future Improvements

- **PID control with PWM:** smoother regulation with less temperature swing than ON/OFF control, and a tighter band inside 2-8°C
- **Alarms:** a buzzer or LED that triggers when the temperature leaves the safe range
- **Remote alerts:** SMS or app notifications using a GSM or Wi-Fi module such as an ESP32
- **Data logging:** store temperature history on an SD card or in the cloud, with timestamps from an RTC module
- **Battery backup:** keep monitoring and cooling running through power cuts
- **Door sensor:** detect when the chamber is opened and account for the resulting temperature rise
- **Multiple sensors:** monitor different points in the chamber to catch uneven cooling
- **Cold-side heat sink and air circulation:** improve heat transfer inside the chamber
- **Custom PCB and enclosure:** replace the breadboard with a soldered, enclosed build with proper mains isolation

## Safety Notes

- Always run the fan and heat sink on the Peltier hot side.
- The SMPS connects to mains voltage. Keep the AC side insulated and enclosed.
- This is a prototype and is not certified for storing real vaccines.
