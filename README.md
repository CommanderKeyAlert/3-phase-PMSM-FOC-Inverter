# 3-phase-PMSM-FOC-Inverter
## Overview
A closed loop Field Oriented Control (FOC) motor drive controlling a 3-phase Permanent Magnet Synchronous Motor (PMSM) from a DC bus.The project includes real time embedded C++ firmware running on a STM32G431 MCU inverter with Simulink controller modelling. 

## Hardware Specifications
| Parameter | Model |
| --- | --- |
| Motor controller | STM32G431 |

## Software Toolchain 
| Parameter | Software |
| --- | --- |

## Engineering Challenges & Debugging Log
1. Simscape "Number of variables exceeds number of equations" Error
   - Symptom: Simulation log produced "Number of variables exceeds number of equations" upon running and used 'sscexplore(out.simlog)'  in MATLAB command line to trace fault across the components and found DC voltage source current graph to be zero. 
   - Root cause: the constant DC voltage value was set to zero. 
   - Fix: Set Constant DC voltage value to 12V. 



## Next Steps

