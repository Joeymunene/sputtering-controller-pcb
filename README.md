# Magnetron sputtering controller PCB

A supervisory control board for a DC magnetron sputtering machine, designed in KiCad 7. It reads the process sensors, monitors the safety interlocks, switches the gas valve, pump contactor and shutter, and connects to the commercial plasma supply.

![Top side of the board](images/pcb_top.png)

> **Status: concept design, Rev A. It has not been built or tested, and there is no firmware yet.**
> Do not connect it to a real machine until a qualified person has reviewed it. The board carries no high voltage or RF: a rated commercial supply produces the plasma power.

## Overview

| | |
|---|---|
| Board | 140 × 100 mm, two layers |
| Controller | STM32F103C8T6 with an 8 MHz crystal |
| Power | 24 V DC input, 5 V buck converter, 3.3 V linear regulator |
| Inputs | 7 analog channels and 6 optocoupled 24 V digital channels |
| Outputs | Supply-enable relay contact, three 24 V low-side switches, buzzer, status LEDs |
| Connections | RS-485 (intended for Modbus RTU), debug UART, display UART, SWD |
| Rule checks | ERC and DRC in KiCad 7.0.11: 0 errors, 0 warnings |

![Top level of the schematic](images/schematic_overview.png)

## Schematic sheets

| Sheet | Contents |
|---|---|
| `1_Power` | 24 V terminal, resettable fuse, TVS diode, reverse-polarity diode, LM2596 buck to 5 V, AMS1117 to 3.3 V |
| `2_MCU` | STM32, crystal, reset, boot jumper, SWD header, decoupling |
| `3_Sensors` | Two pressure gauges and the plasma supply voltage and current monitors (0–10 V), gas flow (0–5 V), NTC temperature, 24 V rail monitor |
| `4_DigitalIn` | Door, interlock chain, cooling flow, pump running, plasma supply on, plasma supply fault |
| `5_Comms` | MAX3485 RS-485 transceiver with bias, termination jumper and surge protection; debug UART |
| `6_Output_HMI` | Interlock relay, gas valve, pump contactor, shutter, buzzer, LEDs, user button, display connector |

## Safety interlock

The plasma supply enable passes through relay K1. The relay coil is powered through the interlock chain: emergency stop, door, cooling and overpressure contacts wired in series. If any contact opens, the enable drops, even if the firmware has stopped. The microcontroller can switch the enable off, but it cannot switch it on while the chain is open.

K1 is a general-purpose relay. A real machine needs a proper safety relay.

## Microcontroller pins

| Function | Pins |
|---|---|
| Chamber pressure, second pressure | PA0, PA1 |
| Temperature, gas flow | PA4, PA5 |
| Plasma supply voltage, current | PA6, PA7 |
| 24 V rail monitor | PB0 |
| Door, interlock chain, cooling flow | PB1, PB5, PB6 |
| Pump running, supply on, supply fault | PB7, PB8, PB9 |
| Supply enable, gas valve, pump, shutter | PB12, PB13, PB14, PB15 |
| Buzzer | PA11 |
| Run, fault and comms LEDs | PA12, PB3, PB4 |
| User button | PA15 |
| RS-485 (USART2) | PA2 TX, PA3 RX, PA8 driver enable |
| Debug UART (USART1) | PA9 TX, PA10 RX |
| Display (USART3) | PB10 TX, PB11 RX |
| SWD | PA13, PA14 |
| Spare | PC13, PC14, PC15 |

PB3, PB4 and PA15 are JTAG pins after reset. The firmware must disable JTAG and keep SWD.

## Opening the project

Open `Sputtering_Controller.kicad_pro` in KiCad 7.0 or newer. Newer versions convert the files when you save them, and KiCad 7 cannot open them after that.

To look at the design without KiCad, open the [schematic PDF](Sputtering_Controller_Schematic.pdf) or the [board PDF](Sputtering_Controller_PCB.pdf).

| File | Contents |
|---|---|
| `Sputtering_Controller_BOM.csv` | Parts list |
| `Sputtering_Controller_Placement.csv` | Part positions for assembly |
| `Sputtering_Controller_Gerbers.zip` | Gerber and drill files for Rev A. Read the next section before ordering. |

## Before ordering boards

- **Part sizes:** print the layout at 1:1 and check it against the real parts, especially the relay, buzzer, inductor, crystal and buttons.
- **Routing:** most tracks were autorouted with Freerouting 1.9.0. Review them, starting with the power section.
- **RS-485:** the A and B tracks are not a matched pair. Re-route them for long or noisy cables.
- **Ground layer:** some 24 V and 5 V tracks cross the ground copper on the bottom layer.
- **Setpoints:** there is no analog output. Gas flow and plasma power setpoints must go over RS-485, or a DAC must be added.
- **Isolation:** the optocouplers protect the microcontroller but do not isolate the grounds, because the field contacts use the board's own 24 V.
- **Parts list:** the resistors, capacitors and several power parts still need manufacturer part numbers, and stock has not been checked.
