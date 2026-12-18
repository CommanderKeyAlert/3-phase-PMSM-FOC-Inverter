# 3-phase-PMSM-FOC-Inverter
## Overview
A closed loop Field Oriented Control (FOC) motor drive controlling a 3-phase Permanent Magnet Synchronous Motor (PMSM) from a DC bus.The project includes real time embedded C++ firmware running on a STM32G431 MCU inverter with Simulink controller modelling. 

## Hardware Specifications
| Parameter | Model |
| --- | --- |
| Motor controller & Inverter | STMicroelectronics B-G431B-ESC1 (STM32G431 MCU) |

## Software Toolchain 
| Parameter | Software |
| --- | --- |
| Simulation & Plant Modelling| Matlab/Simulink, Simscape Electrical| 
| Control Desisgn| Motor Control Blockset|

## Milestone 1: Open-loop simulation
To validate the 3-phase inverter and PMSM plant before closing the feedback loop, the motor was driven in a open-loop setup with balanced three-phase sine waves from DC bus. 

# Physics & Observation:
In open-loop operation, the stator magnetic field rotates without rotor-angle feedback. Between $t = 0\text{--}0.05\text{ s}$, initial misalignment pulls the rotor backward (dipping to $-13\text{ rad/s}$) and causes spring-like oscillation, inducing irregular back-EMF that distorts the startup currents.

# Steady-State Validation: 
Once damped into synchronous lock, the rotor settles at $\omega_{\text{mech}} = \frac{2\pi \cdot 10\text{ Hz}}{7} \approx 8.98\text{ rad/s}$, and the phase currents settle into balanced $0.35\text{ A}$ sine waves spaced $120^\circ$ apart. Milestone 2 (Closed-Loop FOC) eliminates this startup transient by locking the stator field at $90^\circ$ to the rotor.



## Engineering Challenges & Debugging Log
1. Simscape "Number of variables exceeds number of equations" Error (1)
   - Symptom: Simulation log threw "Number of variables exceeds number of equations" upon running model.
   - Root cause: Missing Mechanical Rotational Reference on the sensor casing port C. 
   - Fix: Connected the Ideal Rotational Motion Sensor port C to Mechanical Rotational Reference block.

2. Unresponsive Motor Plant (1)
 - Symptom: Simulation ran cleanly, but phase currents and rotor speed stayed flat at zero.
 - Root Cause: Traced internal Simscape nodes using sscexplore(out.simlog) and inspected p.v on the DC Voltage Source, revealing the DC bus voltage parameter had been left at $0\text{ V}$.
 - Fix: Set the DC Voltage Source constant voltage to V_dc ($12\text{ V}$), restoring balanced 3-phase currents and synchronous rotation.

3. Park axes rotating at 20Hz while the stator vector rotation at 10Hz (2a)
 - Symptom: The feedback Id and Iq graph of the pmsm oscillated to sine waves seen in the scope.![mismatch path](./images/mismatched%20rotation%20park&stator.png) Moreover from the park axes frame the stator vector was rotating at 20Hz while both the vectors are supposed to rotate at 10Hz in the same direction. 
 - Root Cause: The park axes was physically rotating in the opposite direction relative to the stator vector caused by the sign conventions of the ideal rotational motion sensor and park transform angle. 
 - Fix: The gain P was changed to -P and the Id and Iq vector graphs collapsed to stragit DC lines of around 0.35A and 0A respectively.![Id & Iq](./images/openloop_IdIq.png) 



## Next Steps
- Milestone 1: Build and validate open-loop 3-phase PMSM plant in Simulink (simulation/pmsm_foc_model.slx).
- Milestone 2: Add Clarke/Park transforms and closed-loop $I_d$/$I_q$ PI current controllers ($I_d = 0$, $I_q$ step response).
- Milestone 3: Hardware bring-up and encoder verification on the STM32 B-G431B-ESC1.
- Milestone 4: Deploy closed-loop FOC firmware and compare benchtop waveforms against Simulink.
