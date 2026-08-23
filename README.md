# STM32 Bare-Metal Ladder

Bare-metal firmware for the STM32F446RE (NUCLEO-F446RE) demonstrating direct
peripheral control for embedded medical device development.

## Goal

A versioned ladder of bare-metal STM32 milestones, each committed and tagged.
No HAL abstraction unless explicitly used as a fallback with register notes.
Every peripheral is configured by writing to the reference manual registers
directly.

## Relevance to Medical Robotics

STM32 Cortex-M4 is widely used in surgical robotics and prosthetic control
systems (CMR Versius, Open Bionics Hero Arm). This ladder builds the register
fluency required to write, debug, and review firmware in that context.

## Hardware

- NUCLEO-F446RE (STM32F446RE, Cortex-M4F, 180 MHz)
- Onboard ST-LINK v2 (SWD debugger, no external hardware needed)
- Onboard LED: PA5

## Planned Circuit (extends per milestone)

| Milestone | Additional hardware |
| --------- | ------------------- |
| v0.1 to v0.2 | None (onboard LED + UART over ST-LINK virtual COM) |
| v0.3 | MPU6050 GY-521 over I2C (SDA: PB7, SCL: PB6) |
| v0.4 | Voltage input on PA0 (ADC1 CH0), DMA to memory |
| v0.5 | FreeRTOS, no additional hardware |

## Milestone Ladder

| Tag | Deliverable | Status |
| --- | ----------- | ------ |
| v0.1 | Blink via RCC + GPIOA register writes; SysTick 1 ms delay | WIP |
| v0.2 | UART2 send + receive via USART registers; printf retargeted | Pending |
| v0.3 | MPU6050 over I2C1, manual register init; decoded I2C capture | Pending |
| v0.4 | ADC1 at 1 kHz on hardware timer, DMA to circular buffer | Pending |
| v0.5 | FreeRTOS: 2 tasks, queue, ISR-to-task notification | Pending |

## Planned Firmware Architecture (v0.1)
startup_stm32f446.s   — vector table, reset handler
main.c
SystemClock_Config() — RCC registers: HSE, PLL, AHB/APB dividers
GPIO_Init()          — RCC->AHB1ENR, GPIOA->MODER, ODR
SysTick_Init()       — SysTick->LOAD, CTRL
while(1): toggle PA5 with 500 ms SysTick delay
Each subsequent milestone extends this; earlier peripherals remain
configured and running.

## Engineering Decisions

- **Register-level over HAL/LL:** The goal is register fluency, not
  application delivery. HAL fallback is permitted under R5 (2-day stall rule)
  with a note on which registers the library touches.
- **STM32F446RE over lower-spec parts:** Matches hardware used in commercial
  surgical robotics controllers. Cortex-M4F with FPU is common in this sector.

## Captures Folder

`/captures` — committed screenshots: UART decode, I2C transaction, ADC
timing toggle, 3.3V rail at bring-up.

## Reference

- STM32F446RE Reference Manual (RM0390)
- STM32 Step-by-Step guide, parts 1-2 (ST)
- NUCLEO-F446RE user manual (UM1724)


**Board Anatomy**

The NUCLEO-F446RE is currently powered by the host machine's USB. The board has the option of supplying two different voltages: 5V, accessible via the 5V pin, and 3.3V, accessible via the 3V3 pin. This is achieved by a step-down regulator named U4 on the board.

The start sequence is as follows: the board initially requests 100mA from the host machine. If that is successful, an LED turns on indicating the ST-LINK has been powered. Following that, the board requests up to a total of 300mA to finish the booting process; this is shown by LD3 turning on, confirming that the STM32 chip (target chip) is powered.

During testing, the 5V pin correctly produced 5V, however the 3V3 pin produced 3.2V instead of the expected 3.3V. This could be down to tolerance on the multimeter used (ANENG DT9205A). This is not a problem, as it is within the acceptable variance of ±0.1V from the expected value. When testing continuity between the two ground pins, an audible beep was achieved (the multimeter's indicator for good continuity), with a recorded reading of 0.1 ohms.




**What a register actually is**

A register is a location within a specific MCU, which you can directly read and write a value that directly reports or changes the state of a specific hardware on the board. It is not just storage, like a normal memory location.

Example: if you were trying to light an LED based on a button state.

IDR — input data register. If you were to click the button, it will change the value at the register that the button is sitting on, which you can then read via software and perform an action.

ODR — output data register. If you're writing to turn on an LED, you would write to the GPIOA ODR, which would in turn turn the LED on by sending voltage to that bit.

Gate: teach-back passed cold, 23 Aug 2026.


## B1 — Bench LED, predict-then-measure
5V supply (NUCLEO 5V pin), 220Ω resistor, red LED (~2V forward voltage assumed).
Predicted: I = (5V - 2V) / 220Ω ≈ 13.6mA
Measured: 13.1mA (multimeter, DC current mode, 20mA range)
Match: close, within expected tolerance for LED Vf and resistor variance.
Gate: predict-then-measure completed, 23 Aug 2026.

<img width="3024" height="4032" alt="unnamed" src="https://github.com/user-attachments/assets/879f96ea-0ff2-4cf8-912f-fea992551831" />


