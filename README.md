# Smart Home Automation

A model smart home controlled from an Android phone over Bluetooth, built on the TI Tiva C TM4C123GH6PM LaunchPad. University lab project for the Microprocessor Systems lab, 2022.

## What it does

- The phone sends commands to an HC-05 Bluetooth module, which passes them to the microcontroller over UART.
- Switches four DC loads: two fans and two LED lights (7-9 V).
- Raises fan speed (PWM duty cycle) as the temperature measured by an LM35 sensor rises.
- Adjusts room brightness using an LDR sensor module.
- Shows the temperature on a common anode seven segment display.
- Prints load duty cycles, light intensity and temperature to a UART terminal.

## Hardware

TM4C123GH6PM LaunchPad, HC-05, L298N motor driver, PC817 optocouplers (isolating the loads from the microcontroller), LM35, LDR module, seven segment display.

## Files

- `Project File/Main.c`: application source
- `Project File/Main.uvproj`: Keil uVision project
- `Designs/`: block diagram, circuit diagram and PCB design

## Build

Open `Project File/Main.uvproj` in Keil uVision, build, and flash the LaunchPad.

## Author

Aziz Haider
