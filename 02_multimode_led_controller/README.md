# Project 02 - Multi-Mode LED Controller

## 1. Overview

This project is the second of my 50-project series.

The objective is to design and implement a 4-mode LED controller on an STM32 Microcontroller.

## 2. Hardware Used

- STM32 NUCLEO-n657X0-Q Dev board
- Breadboard
- 1 x Push button
- 1 x LED
- Jumper wires
- USB cable
- 1 x 330-ohm resistor


## 3. Development Environment

- IDE: STM32CubeIDE
- Language: C
- Firmware Framework: STM32 HAL
- Configuration: STM32CubeMX
- Version Control: Git

## 4. Expectations
Implement a cyclostationary 4-mode lighting controller. Each successive valid push button depression advances the operational mode in a strict ring sequence: Mode 0: Constant OFF → Mode 1: Constant ON → Mode 2: 500 ms Slow Blink (1 Hz, 500 ms HIGH / 500 ms LOW) → Mode 3: 100 ms Fast Blink (5 Hz, 100 ms HIGH / 100 ms LOW) → Wrap to Mode 0.

## 5. Observable Outputs
- Mode 0: 0.0V DC constant.
- Mode 1: 3.3V DC constant.
- Mode 2: 1.0 Hz square wave, 50% duty cycle on logic analyzer.
- Mode 3: 5.0 Hz square wave, 50% duty cycle on logic analyzer.

## 6. Architectural Rules:
- Structure the firmware around an explicit C 'enum { MODE_OFF, MODE_ON, MODE_BLINK_500MS, MODE_BLINK_100MS }'.
- Button state transition must trigger strictly on the rising edge of the debounced press, advancing mode = (mode + 1) % 4;.
- Timing logic for Mode 2 and Mode 3 must be non-blocking. Switching modes while an LED is in the middle of a 500 ms blink phase must immediately transition to the new mode's output state without waiting for the prior timer interval to expire.


## 5. Software Functional Components

### 1. System Initialization 
The firmware initializes STM32 HAL, system clock, GPIO peripherals and COM1 for the serial interface before entering the main loop.

### 2. Button input processing
The button debounce software filters the mechanical debounce by requiring 30 consecutive samples of button state change before accepting the new stable state.
The button is active-low

`button_pressed()` is a function that returns a boolean value to indicate if a stable button press has been detected.

### 3. Finite State Machine 
The FSM consists of four states:
1. **MODE_OFF**: The LED is in OFF state.
2. **MODE_ON**: The LED is in ON state.
3. **MODE_BLINK_1HZ**: The LED is blinking once per second.
4. **MODE_BLINK_5HZ**: The LED is blinking five times per second.

The following enum defines the four operating modes of our FSM:
`typedef enum
{
	MODE_OFF =0,
	MODE_ON,
	MODE_BLINK_1HZ,
	MODE_BLINK_5HZ
} state_t;`

![02_multimode_led_controller](doc/multimode_led_controller.drawio.svg)

### 4. LED control
The LED output is controlled by `led_set()` function.

## 6. Implementation Details

### GPIO Configuration

Document the GPIO pins used, their modes, and their purposes.

| Signal | GPIO Pin | Configuration | Purpose |
|---|---|---|---|
| LED | PE 0 | Output | LED output |
| Button | PE 1| Input- Pullup| Button press Input|


## 7. Testing and Results

| Test Case ID | Input | Expected Behavior| Test Result|
|---|---|---|---|
| TC2.1 | Power ON system (initial boot). | System enters Mode 0; LED is completely OFF. | PASS |
| TC2.2 | Press button 1 time. | System transitions to Mode 1; LED turns solid ON. | PASS |
| TC2.3 | Press button again (2nd press). | System transitions to Mode 2; LED blinks at 1.0 Hz (500 ms ON / 500 ms OFF). | PASS |
| TC2.4 | Press button again (3rd press). | System transitions to Mode 3; LED blinks at 5.0 Hz (100 ms ON / 100 ms OFF). | PASS |
| RC2.5 | Press button a 4th time. | System wraps back to Mode 0; LED shuts OFF instantly. | PASS |



## 8. Main Concepts
- Using STM32CubeMX for configuration
- Using STM32CubeIDE 2.3.0 for development, building and flashing.
- Switch debouncing software
- Non-blocking delays
- Finite State Machines

## 9. Challenges



