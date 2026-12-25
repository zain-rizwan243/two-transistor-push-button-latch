# Two-Transistor Push-Button Latch

An electronic latch built from two NPN transistors. One push button latches
the load on and unlatches it. The circuit is simulated in Proteus.

## Features
- Latches on and off with a single push button
- Uses only two NPN transistors (BC547 and BC337)
- Load stays off at power-up, thanks to a small delay capacitor on the Q2 base

## Possible Uses
- Push-button on/off switching for low-power DC loads
- Switching medium loads through a relay, within its contact rating
- Replacing a toggle switch with a push button

## Components
- BC547 NPN transistor (Q1)
- BC337 NPN transistor (Q2)
- Push button
- Resistors: R1 10k, R2 100k, R3 1k, R4 100k, R5 100k
- Capacitors: C1 2.2 uF, C2 1 uF
- Load, either:
  - LED (D1) with current limiting resistor (R6)
  - Relay with a flyback diode across the coil, for real loads

## Software
- Proteus 8.10
- KiCAD 7.0

## How It Works
The circuit works like a tug of war: whichever transistor base turns on first
decides the state of the circuit.
- Q2 switches the load.
- Q1 holds Q2 off by pulling its base low.
- The push button changes which transistor wins, so one press latches the
  load on and the next press unlatches it.

## Changes Made
When the circuit was powered on for the first time, the load turned on
immediately because Q2 turned on before Q1. This is not good from a safety
point of view, so a small capacitor (C2, 1 uF) was added at the Q2 base. It
delays the current reaching Q2, so Q1 turns on first and the load stays off
at power-up.

## Driving Real Loads
An LED is used as the load for testing. To drive a real load, a relay can be
used instead. A flyback diode must be connected across the relay coil to absorb the
back EMF when the coil switches off

The load is wired to the normally open (NO) terminal. At first power-up, Q2
can turn on before Q1 and switch the load on instantly, which is not safe.
The delay capacitor C2 prevents this, so the load stays off at power-up.

## Reference Circuit Diagram
<p align ="center">
<img width="50% alt="Electronic Latch Ref Diagram" src="https://github.com/user-attachments/assets/b77e8244-0f87-41a0-9fbc-49765e06f32c" /></p>


## Simulation Screenshots
<p align="center">
<img width="67%" alt="image" src="https://github.com/user-attachments/assets/6cff59c2-5e17-4eee-9800-bae286950e6e" />
<img width="67%" alt="image" src="https://github.com/user-attachments/assets/0c58fff3-b9b9-4991-8271-eeee0647ba9c" />
</p>

## PCB Design
A simple PCB designed for this circuit.
- Board size: 60.5 mm x 36.4 mm
- Single layer, using bottom copper only

<p align="center">
<img width="70%"  alt="image" src="https://github.com/user-attachments/assets/98e35ca6-f1fd-432a-b68f-ed130f44d427"/>
<img width="70%"  alt="image" src="https://github.com/user-attachments/assets/133501f5-7531-450a-a525-e35b4d2656a7" />
</p>


## Repository Contents
- `Electronic_Latch.pdsprj` - Proteus project file
- `Electronic_Latch.kicad_pro`, `Electronic_Latch.kicad_sch`, `Electronic_Latch.kicad_pcb` - KiCad 7.0 project
- `Electronic_Latch.pdf` - plot of the PCB layout

## Project Status
- [x] Proteus simulation
- [x] PCB design

## Author
Zain Rizwan - Electrical Engineer<br>
Personal Exploratory Project (2026)
