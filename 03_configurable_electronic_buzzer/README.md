# Project 03 - Configurable Electronic Buzzer

## 1. Overview

This project is the third of my 50-project series

The objective is to design and implement a 5-mode selectable frequency buzzer.

## 2. Hardware Used

- STM32 NUCLEO-n657X0-Q Dev board
- Breadboard
- 1 x Push button
- 1 x Passive buzzer
- Jumper wires
- USB cable
- 1 x 1k-ohm resistor
- 1 x PN2222A BJT


## 3. Development Environment

- IDE: STM32CubeIDE
- Language: C
- Firmware Framework: STM32 HAL
- Configuration: STM32CubeMX
- Version Control: Git

## 4. Expectations
Construct an acoustic alerting module with 5 selectable tone frequencies or beep repetition rates. When using a passive piezoelectric transducer, each button press shifts the timer PWM output frequency: Setting 1: 440 Hz (Concert A) → Setting 2: 880 Hz → Setting 3: 1760 Hz → Setting 4: 2500 Hz → Setting 5: 3500 Hz → Wrap to Setting 1. If using an active buzzer, modulate the beep pulse interval from 1.0 s down to 100 ms in 5 distinct steps.

## 5. Observable Outputs
- Timer PWM pin outputs a clean 50% duty cycle square wave at 440, 880, 1760, 2500, and 3500 Hz.
- Buzzer tone pitch visibly and audibly steps up on each button press.

## 6. Architectural Rules:
- Mandatory Transistor Driver: Never connect the buzzer directly to an STM32 GPIO pin. Drive the base of a 2N2222 NPN transistor through a 1 kΩ resistor, with the buzzer coil tied to 5V/3.3V and a 1N4148 flyback diode connected in reverse-parallel.
- PWM frequency must be altered dynamically by adjusting the timer's Auto-Reload Register (ARR) on the fly without stopping the timer core:

## 7. Software Functional Components

### 1. System Initialization 
The firmware initializes STM32 HAL, system clock, GPIO peripherals and COM1 for serial interface before entering the main loop.


### 2. Button input processing
The button debounce software filters the mechanical debounce by requiring 30 consecutive samples of button state change before accepting the new stable state.
The button is active-low

'button_pressed()' is a function that returns a boolean value to indicate if a stable button press has been detected.

### 3. Finite State Machine 
The FSM consists of five states:
1. **FREQ_440HZ**: Buzzer sounds at 440 Hz at 50% duty cycle.
2. **FREQ_880HZ**: Buzzer sounds at 880 Hz at 50% duty cycle.
3. **FREQ_1760HZ**: Buzzer sounds at 1760 Hz at 50% duty cycle.
4. **FREQ_2500HZ**: Buzzer sounds at 2500 Hz at 50% duty cycle.
5. **FREQ_3500HZ**: Buzzer sounds at 3500 Hz at 50% duty cycle.

The following enum defines the four operating modes of our FSM: ` typedef enum {
	FREQ_440HZ = 0,
	FREQ_880HZ,
	FREQ_1760HZ,
	FREQ_2500HZ,
	FREQ_3500HZ
} setting_t`

![Configurable Electronic buzzer](doc/configurable_electronic_buzzer.svg)

### 4. PWM ARR & CRR
The buzzer is connected to a PWM output. The PWM outputs CCR and ARR is configured uisng these functions, respectively (with an example configuration for 440 Hz): 	`__HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_4, FREQ_440HZ_CCR)`
			`__HAL_TIM_SET_AUTORELOAD(&htim1, FREQ_440HZ_ARR);`

## 8. Implementation Details

### GPIO Configuration

Document the GPIO pins used, their modes, and their purposes.

| Signal | GPIO Pin | Configuration | Purpose |
|---|---|---|---|
| PWM | PE 14 | Output | Passive Buzzer|
| Button | PE 1| Input- Pullup| Button press Input|

### PWM Theory and Calculations

This section explains the formulas used to configure the STM32 timer (TIM1) to generate different frequencies for the passive buzzer using Pulse Width Modulation (PWM).

#### 1. PWM Frequency

The PWM frequency is determined by the timer input clock, prescaler, and auto-reload register.

$$
f_{PWM} = \frac{f_{TIM}}{(PSC+1)(ARR+1)}
$$

Where:

| Parameter | Description |
|---|---|
| `f_PWM` | PWM output frequency (Hz) |
| `f_TIM` | Timer input clock frequency (Hz) |
| `PSC` | Prescaler register value |
| `ARR` | Auto-reload register value |

#### 2. Timer Counter Frequency

The timer counter frequency is calculated using:

$$
f_{CNT} = \frac{f_{TIM}}{PSC+1}
$$

The prescaler determines how quickly the timer counter increments.

#### 3. Calculating the Auto-Reload Register (ARR)

To obtain a desired PWM frequency, rearrange the PWM frequency equation:

$$
ARR = \frac{f_{TIM}}{(PSC+1)\cdot f_{PWM}}-1
$$

The calculated ARR value must be rounded to an integer.

#### 4. PWM Duty Cycle

The duty cycle determines the percentage of each PWM period during which the output signal remains HIGH.

For edge-aligned PWM mode 1 with active-high polarity:

$$
D = \frac{CCR}{ARR+1}\times100\%
$$

Where:

| Parameter | Description |
|---|---|
| `D` | PWM duty cycle (%) |
| `CCR` | Capture/Compare register value |
| `ARR` | Auto-reload register value |

For an approximately 50% duty cycle:

$$
CCR = \frac{ARR+1}{2}
$$

#### 5. PWM Period

The PWM period represents the time required to complete one full PWM cycle.

$$
T_{PWM} = \frac{1}{f_{PWM}}
$$

For example, at 440 Hz:

$$
T_{PWM} = \frac{1}{440} \approx 2.273\ ms
$$

#### 6. Example: STM32N657X0 Configuration

The following calculations assume:

Timer input clock (f_TIM) = 440 MHz

Prescaler (PSC) = 113

Desired duty cycle = 50%

Timer counter frequency:

$$
f_{CNT} = \frac{440,000,000}{113+1}
$$

$$
f_{CNT} \approx 3.86\ MHz
$$

## 7. Testing and Results

| Test Case ID | Input | Expected Behavior| Test Result|
|---|---|---|---|



## 8. Main Concepts
- Using STM32CubeMX for configuration
- Using STM32CubeIDE 2.3.0 for development, building and flashing.
- Switch debouncing software
- Non-blocking delays
- Finite State Machines

## 9. Challenges



