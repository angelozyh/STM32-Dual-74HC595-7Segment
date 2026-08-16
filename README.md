# STM32 Dual 74HC595 4-Digit 7-Segment Display

An STM32 project demonstrating how to control a multiplexed 4-digit 7-segment display using **two cascaded 74HC595 shift registers**.

This project was developed as an improvement to my original GPIO-driven 7-segment display implementation. The original design required a large number of MCU GPIO pins, which became a limitation when planning the final **STM32-Based Environmental Monitoring System**. Two 74HC595 shift registers were therefore introduced to reduce the number of STM32 pins required to control the display.

## Motivation

The original 4-digit 7-segment implementation connected the segment and digit-selection lines directly to the STM32.

While this worked, it consumed many GPIO pins that would also be needed for other components in the final project, including the environmental sensor, pushbutton, and communication interfaces.

To solve this issue, I implemented **two cascaded 74HC595 shift registers**.

The STM32 now controls the display using only three GPIO signals:

* **DATA**
* **CLOCK**
* **LATCH**

The two shift registers provide the additional parallel outputs required by the 7-segment display while significantly reducing MCU GPIO usage.

## Features

* Controls a 4-digit 7-segment display using two 74HC595 shift registers
* Cascades the two registers to create a 16-bit output
* Uses only three STM32 GPIO control signals for the shift-register interface
* Implements timer-interrupt-based display multiplexing
* Supports digits 0–9
* Supports negative values
* Supports decimal-point positioning
* Converts floating-point values into displayable 4-digit patterns
* Uses non-blocking display refresh

## How the Shift Registers Work

The two 74HC595 shift registers are cascaded so that the STM32 can transmit a **16-bit output value serially**.

The display information is combined into a single 16-bit value:

```c
segment_position_binary[digit_current] =
    (uint16_t)segment_display[digit_current] << 8 |
    digit_position[digit_current];
```

The upper byte contains the **7-segment pattern**, while the lower byte contains the **digit-selection pattern**.

The STM32 then shifts all 16 bits into the cascaded registers:

```c
ShiftOut16(segment_position_binary[digit_current]);
```

After all bits have been transmitted, the latch signal updates the outputs of both shift registers simultaneously.

This allows the STM32 to control the display through three GPIO signals rather than dedicating individual MCU pins to each segment and digit-selection line.

## Display Multiplexing

Only one digit is activated at a time.

A hardware timer interrupt repeatedly calls the display refresh function:

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if(htim == &htim3)
    {
        refresh_display();
    }
}
```

Each interrupt advances to the next digit and sends its segment and position information through the shift registers.

Because the digits are refreshed rapidly, they appear continuously illuminated to the user.

## Floating-Point Display

The project also includes a `float_to_digit()` function that converts a floating-point number into the segment patterns required by the display.

For example:

```c
float_to_digit(-81.353, 1);
```

The conversion logic handles:

* Individual decimal digits
* Decimal-point positioning
* Negative values
* Blank leading positions
* Rounding to the selected decimal precision

## Hardware

* STM32F303K8 / NUCLEO-F303K8
* 4-digit 7-segment display
* 2 × 74HC595 shift registers
* Current-limiting resistors
* Breadboard
* Jumper wires

## Software

* C
* STM32CubeIDE
* STM32CubeMX
* STM32 HAL
* GPIO
* TIM3
* Hardware timer interrupts

## Project Photo

<p align="center">
    <img width="4032" height="2567" alt="74HC595_7_Segment" src="https://github.com/user-attachments/assets/48d2c80a-1dba-4d3c-8332-feb8874eb6bd" />
</p>

## What I Learned

This project helped me develop a better understanding of:

* 74HC595 shift registers
* Cascading serial-to-parallel shift registers
* Serial data shifting
* GPIO optimization
* Bit manipulation and bitwise operations
* 16-bit data construction
* Timer interrupts
* Display multiplexing
* Floating-point to display conversion
* Designing around MCU hardware resource limitations

## Role in Final Project

This project was developed specifically to address a hardware limitation encountered while planning my **STM32-Based Environmental Monitoring System**.

Driving the 4-digit display directly required too many MCU GPIO pins. By replacing the direct GPIO connections with two cascaded 74HC595 shift registers, the display interface was reduced to three STM32 control pins.

This freed GPIO resources for the BME280 environmental sensor, pushbutton input, and other peripherals required by the final system.
