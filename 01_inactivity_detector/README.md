# Project 01 – User Inactivity Detector

## 1. Overview

This project is the first of my 50-project series **(which God knows when will be finished xD)**

The objective is to develop an inactivity detection system using the STM32 microcontroller.

## 2. Hardware Used

1. STM32 NUCLEO-n657X0-Q Dev board
2. Breadboard
3. 1 Push button
4. 1 LED
5. Jumper wires
6. USB cable
7. 1 330-ohm resistor


## 3. Development Environment

- IDE: STM32CubeIDE
- Language: C
- Firmware Framework: STM32 HAL
- Configuration: STM32CubeMX
- Version Control: Git

## 4. Expectations
The firmware acts as a dead-man inactivity monitor. A countdown timer initializes to 60.0 seconds upon system boot. Whenever the user actuates the tactile push button, the inactivity timer instantly resets back to 60.0 seconds. If no valid button press is registered for 60 consecutive seconds, the system enters an "INACTIVE" warning state, oscillating the indicator LED at exactly 250 ms ON / 250 ms OFF (2.0 Hz blink frequency). As soon as the user presses the button during this flashing warning, the LED immediately turns OFF and the 60-second inactivity countdown restarts.

## 5. Observable Outputs
GPIO Output Pin (e.g., PA5 / Green User LED): Inactive state: 2.0 Hz square wave (250 ms HIGH, 250 ms LOW, 50% duty cycle). Active state (< 60 s): Constant LOW (0.0V).
UART Telemetry (Optional 115200 baud): Periodic debug output logging seconds remaining every 5 seconds and an alert banner upon timeout.

## 6. Architectural Rules:
Zero HAL_Delay() calls. The 60-second timeout and 250 ms flash interval must run simultaneously using non-blocking delta-time arithmetic (HAL_GetTick()) or a hardware timer.
The push button input must incorporate software debouncing (minimum 30 ms threshold) to ignore contact bounce.
Resetting the timer must occur on the falling edge (press event) of the debounced input.

## 5. Software Architecture

Describe the firmware architecture here.

For example:

- Initialization
- Main application loop
- Input monitoring
- Inactivity detection logic
- Output control

Add a state diagram or flowchart when appropriate.

## 6. Implementation Details

### GPIO Configuration

Document the GPIO pins used, their modes, and their purposes.

| Signal | GPIO Pin | Configuration | Purpose |
|---|---|---|---|
| [Signal name] | [Verify pin] | [Input/Output] | [Purpose] |

### Main Logic

Explain how the firmware detects inactivity and responds to it.

Include important code snippets and explain their functionality.

## 7. Testing and Results

Document:

- Hardware testing procedure
- Expected behavior
- Actual observed behavior
- Debugging observations
- Known limitations

**Test status:** [Not tested / In progress / Passed]

## 8. Challenges and Lessons Learned

Document the technical challenges encountered and how they were solved.

Examples:

- Understanding the STM32 boot process.
- Configuring GPIO peripherals.
- Managing timing in embedded applications.
- Implementing reliable state transitions.

## 9. Future Improvements

- Improve the inactivity detection algorithm.
- Introduce timer-based timing instead of blocking delays, if applicable.
- Add additional operating states.
- Improve modularity and code reusability.
- Add automated tests where practical.

## 10. References

- [STM32N657 Documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32n6-series.html)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [STM32CubeN6](https://www.st.com/en/embedded-software/stm32cuben6.html)

---

*Part of my STM32 Embedded Systems Projects portfolio.*
