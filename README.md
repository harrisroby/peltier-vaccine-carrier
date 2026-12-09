Vaccine Storage Controller

1. Project Overview
The Vaccine Storage Controller is an Arduino-based temperature monitoring and cooling system designed for a vaccine storage unit.
It uses a DS18B20 temperature sensor to monitor temperature, an LCD to display information, and a thermoelectric (Peltier) element with a fan for cooling.
A 12 V power supply provides the main power, while an LM7805 regulator provides a 5 V supply for the controller and other low-voltage components.

2. Problem Statement
Vaccines need to be stored within their recommended temperature range to maintain their quality and effectiveness.
Temperature changes caused by ambient conditions or power interruptions can affect safe storage.
This project aims to develop a system that monitors the storage temperature and controls cooling components to help maintain suitable storage conditions.

3. Components Used
Component	Purpose
12 V, 15 A SMPS	Main power supply
LM7805 voltage regulator-Converts 12 V to regulated 5 V
Arduino Uno R3-	Main controller
DS18B20 temperature sensor-	Measures storage temperature
4.7 kΩ resistor-	DS18B20 data-line pull-up
16×2 I²C LCD-	Displays temperature and system information
TEC1-12706 Peltier module-	Thermoelectric cooling
12 V DC fan-	Provides airflow for the cooling assembly
IRLZ44N MOSFET-	Switches the load
220 Ω resistor-	MOSFET gate resistor
10 kΩ resistor-	MOSFET gate pull-down
1N4007 diode-	Flyback protection across the fan
0.33 µF capacitor-	LM7805 input bypass capacitor
0.1 µF capacitor-	LM7805 output bypass capacitor


4. Working Principle
The 12 V SMPS supplies power to the system. The LM7805 regulator converts this supply to 5 V for the Arduino Uno, DS18B20 sensor, and LCD.
The DS18B20 measures the temperature inside the storage unit and sends the reading to the Arduino through its digital data connection.
The Arduino can display the measured temperature on the 16×2 I²C LCD.
The Arduino controls the cooling load through an IRLZ44N MOSFET switching circuit.
The Peltier module provides thermoelectric cooling, while the 12 V fan helps move air through the cooling assembly.
A 1N4007 diode is connected in parallel with the fan, with its cathode toward the positive 12 V side and its anode toward the switched negative side, to suppress the fan's inductive voltage transient when switched off.
The exact temperature setpoint, switching thresholds, and control sequence depend on the firmware.

6. Future Improvements
- Add temperature alarms for conditions outside the required storage range.
- Add data logging to record temperature over time.
- Include battery backup to keep monitoring active during power failures.
- Add a more efficient DC-DC buck converter instead of the LM7805 if regulator heat dissipation is excessive.
- Improve enclosure insulation and airflow for better temperature stability.
- Add sensor-failure detection and an alert mechanism.
- Calibrate the temperature sensor and validate temperature uniformity inside the storage compartment.
- Add suitable fuses and electrical protection for the power supply and high-current loads.
