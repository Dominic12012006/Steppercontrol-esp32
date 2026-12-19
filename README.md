# ESP32 Stepper Motor Serial Control

A small ESP32 experiment for controlling a stepper-driver interface
through serial commands.

The sketch reads characters from the serial interface and uses them to
select the direction output before generating step pulses.

## Current pin configuration

  Signal     ESP32 GPIO
  -------- ------------
  STEP               26
  DIR                32

## Serial interface

-   Baud rate: `115200`
-   `w`: set the direction output HIGH
-   `s`: set the direction output LOW

The sketch generates step pulses by toggling the STEP output with a
fixed delay.

## Setup

1.  Open `stepcontrol.ino` in the Arduino IDE.
2.  Select the correct ESP32 board and serial port.
3.  Confirm that the STEP and DIR pins match the wiring to the external
    stepper driver.
4.  Upload the sketch.
5.  Open Serial Monitor at `115200` baud.
6.  Send `w` or `s` to select a direction.

## Notes

This repository contains the controller sketch only. The motor, driver,
power supply, and wiring must be selected and connected separately. Do
not connect a stepper motor directly to ESP32 GPIO pins.

The current implementation uses a fixed pulse delay and is a basic
control experiment, not a closed-loop motion controller.
