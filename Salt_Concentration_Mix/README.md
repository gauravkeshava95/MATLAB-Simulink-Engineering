
# Salt Concentration Control System – MATLAB & Simulink

## Overview

This project demonstrates a closed-loop control system for a salt-water mixing tank using MATLAB Simulink.

The objective is to maintain a desired salt concentration of **5%** at the tank outlet by continuously monitoring the output and adjusting the system through feedback control.

The model was developed as part of my learning journey in MATLAB and Simulink, focusing on control systems, dynamic modelling, and simulation.

## Problem Description

Fresh water is pumped into a mixing tank while salt is supplied from an overhead bin through a conveyor belt driven by a motor.

A stirrer is used to ensure uniform mixing throughout the tank. The resulting salt-water mixture leaves through the outlet.

The main objective is to achieve and maintain a salt concentration of 5% at the outlet.

## Closed-Loop Control Concept

A closed-loop control system continuously compares the desired output with the actual output.

The system consists of the following components:

- **Reference Input:** Defines the desired salt concentration of 5%.
- **Summation Block:** Calculates the difference between the desired and actual concentration.
- **PI Controller:** Uses the error signal to adjust the control action.
- **Plant (Tank Model):** Represents the dynamic response of the mixing tank.
- **Feedback:** Sends the measured output back to the controller.
- **Scope:** Displays the simulated concentration response.

The controller attempts to reduce the error and bring the output concentration closer to the desired value.

## Simulink Model

The model was created using the following Simulink blocks:

| Block | Function |
|---|---|
| Step | Provides the reference concentration |
| Sum | Calculates the control error |
| PID Controller | Implements PI control |
| Transfer Function | Represents the simplified tank dynamics |
| Scope | Displays the output response |

### Block Diagram

```text
Reference Input
      |
      v
   [ Sum ] <---------------- Feedback
      |
      v
 [ PI Controller ]
      |
      v
 [ Tank Model ]
      |
      v
   [ Scope ]
```

## Simulation Results

The simulation demonstrates the response of the closed-loop system to a change in the reference concentration.

The output initially rises from zero, briefly exceeds the desired concentration, and then gradually settles near the target value of 5%.

This behaviour demonstrates the basic operation of feedback control and the ability of a PI controller to reduce steady-state error.

### Output Graph

![Salt Concentration Control Output](images/Salt_Control_Output.png)

## Tools and Technologies

- MATLAB R2026b
- Simulink
- PI Control
- Transfer Function Modelling
- Closed-Loop Feedback Systems

## Project Structure

```text
Salt_Mixing_System/
│
├── salt_concentration_control.slx
├── README.md
└── images/
    └── Salt_Control_Output.png
```

## Learning Outcomes

Through this project, I explored:

- Building a Simulink model from scratch
- Understanding closed-loop feedback control
- Implementing a PI controller
- Modelling a simplified dynamic system using a transfer function
- Connecting and configuring Simulink blocks
- Running simulations and interpreting Scope outputs

## Note

This is a simplified demonstration model created for learning and simulation purposes.

The transfer function and controller parameters used in the current model are illustrative. A physically accurate representation of the actual mixing process would require additional system parameters, such as tank dimensions, inlet and outlet flow rates, and salt-feed characteristics.

---

**Author:** Gaurav Keshava  
**Repository:** MATLAB-Simulink-Engineering
