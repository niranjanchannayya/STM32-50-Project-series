# Project 01 – User Inactivity Detector using FSM

## 1. Overview

This project is the first of my 50-project series **(which God knows when will be finished xD)**

The objective is to develop an inactivity detection system using the STM32 microcontroller using Finite State Machines (FSMs) principle

## 2. Hardware Used

- STM32 NUCLEO-n657X0-Q Dev board
- Breadboard
- 1 Push button
- 1 LED
- Jumper wires
- USB cable
- 1 330-ohm resistor


## 3. Development Environment

- IDE: STM32CubeIDE
- Language: C
- Firmware Framework: STM32 HAL
- Configuration: STM32CubeMX
- Version Control: Git

## 4. Expectations
The firmware acts as a dead-man inactivity monitor. A countdown timer initializes to 60.0 seconds upon system boot. Whenever the user actuates the tactile push button, the inactivity timer instantly resets back to 60.0 seconds. If no valid button press is registered for 60 consecutive seconds, the system enters an "INACTIVE" warning state, oscillating the indicator LED at exactly 250 ms ON / 250 ms OFF (2.0 Hz blink frequency). As soon as the user presses the button during this flashing warning, the LED immediately turns OFF and the 60-second inactivity countdown restarts.

## 5. Observable Outputs
- GPIO Output Pin (e.g., PA5 / Green User LED): Inactive state: 2.0 Hz square wave (250 ms HIGH, 250 ms LOW, 50% duty cycle). Active state (< 60 s): Constant LOW (0.0V).
- UART Telemetry (Optional 115200 baud): Periodic debug output logging seconds remaining every 5 seconds and an alert banner upon timeout.

## 6. Architectural Rules:
- Zero HAL_Delay() calls. The 60-second timeout and 250 ms flash interval must run simultaneously using non-blocking delta-time arithmetic (HAL_GetTick()) or a hardware timer.
- The push button input must incorporate software debouncing (minimum 30 ms threshold) to ignore contact bounce.
- Resetting the timer must occur on the falling edge (press event) of the debounced input.

## 5. Software Functional Components

### 1. System Initialization 
The firmware initializes STM32 HAL, system clock, GPIO peripherals and COM1 for serial interface before entering the main loop.


### 2. Button input processing
The button debounce software filters the mechanical debounce by requiring 30 consecutive samples of button state change before accepting the new stable state.
The button is active-low

'button_pressed()' is a function that returns a boolean value to indicate if a stable button press has been detected.

### 3. Finite State Machine 
The FSM consists of two states:
1. ST_ACTIVE: The system monitors user activity. The LED remains OFF.
2. ST_INACTIVE: The inactivity timeout has been reached. The LED blinks at 2 Hz.

![Inactivity Detecter FSM](doc/inactivity_detector_fsm.drawio.svg)

### 3. Inactivity monitoring
### 4. LED control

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
| TC1.1 | Boot device and leave untouched. | LED remains completely OFF for exactly 60 seconds; at T = 60.00 s, LED starts blinking at 250 ms toggle interval. | PASS |
| TC1.2 | Press button at T = 45 s. | Inactivity timer resets; LED remains OFF until T = 105 s (45 + 60). | PASS |
| TC1.3 | Allow LED to blink (inactive state), then press button. | LED turns OFF immediately (< 10 ms latency) and inactivity countdown resets to 60 s.| PASS |
|TC1.4 | Rapid chatter: button pressed 10 times in 1 second. | Debouncer absorbs physical bounce; timer resets cleanly without spurious locks. | PASS |


## 8. Main Concepts
- Using STM32CubeMX for configuration
- Using STM32CubeIDE 2.3.0 for development, building and flashing.
- Switch debouncing software
- Non-blocking delays
- Finite State Machines

## 9. Challenges



