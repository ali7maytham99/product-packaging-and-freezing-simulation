
# Product Packaging and Freezing Simulation

## Project Overview

This project presents a discrete-event simulation of a product packaging and freezing system developed using AnyLogic.
The model integrates production processes, automated guided vehicles (AGVs), machine resources, stochastic product arrivals, and product perishability.

## Project Objectives

- Model the packaging and transportation processes.
- Evaluate the average use of AGVs and machines.
- Determine the number of waste products.
- Perform sensitivity analysis by varying the number of AGVs and machines.

## Process Flow Diagram

![Process Flow Diagram](Images/ProcessFlowDiagram.png)

## Plant Layout

The system consists of an arrival area, three processing stations (A, B, and C), an AGV home station, and a freezing area.

![Plant Layout](Images/ProjectLayout.png)

## Simulation Model

The model includes:

- Three product types with different processing sequences and perishability times.
- Stochastic interarrival times and group sizes.
- Path-guided AGVs for product transportation.
- Resource pools for machine availability.
- Product classification based on perishability.

![Simulation Running](Images/SimulationRunning.webp)

## Experimental Design

Five configurations were evaluated through 50 simulation runs.

- Simulation duration: 300 minutes.
- Replications per configuration: 10.
- Random seed for each simulation run.
- AGV speed: 1 m/s.

## Statistical Results

| Scenario | AGVs | Machines A | Machines B | Machines C | Mean Waste Products |
|---|---:|---:|---:|---:|---:|
| S0 (Baseline) | 5 | 3 | 2 | 2 | 124.9 |
| S1 | 6 | 3 | 2 | 2 | 131.9 |
| S2 | 5 | 4 | 2 | 2 | 126.5 |
| S3 | 5 | 3 | 3 | 2 | 149.2 |
| S4 | 5 | 3 | 2 | 3 | 142.7 |

The baseline configuration produced the lowest mean number of waste products among the tested configurations over the 300-minute simulation period.
Products remaining in the system at the end of each run are not included in the waste product count.

## Tools and Technologies

- AnyLogic 8.9.10  (PLE) 
- Java
- Process Modeling Library
- Material Handling Library
- Microsoft Excel

## Project Files

- [AnyLogic Simulation Model](ProductPackagingAndFreezingSimulation.alp)
- [Project Presentation](Presentation.pdf)
- [Statistical Analysis](StatisticalAnalysis.xlsx)

## How to Run

1. Download or clone the repository.
2. Open the `.alp` file using AnyLogic.
3. Run the Simulation experiment.
4. Run the parameter variation experiments to evaluate the different configurations.

## Author

**Ali Maytham ALSAEEDI**<br>
MSc Student in Digital Automation Engineering<br>
UNIMORE
