# Sunspear | Model Predictive Control and State Estimation

Sunspear is a collaborative student rocketry project aimed at reaching a target apogee of 9 km through active airbrake control.

## Project overview

- Rocket dynamics modelling and simulation in MATLAB.
- Kalman filtering for state estimation.
- Model Predictive Control (MPC) for airbrake actuation.
- Translation of the MPC algorithm from MATLAB to C.
- Software-in-the-Loop (SIL) validation using MATLAB, MEX and OSQP.

## My contributions

- Collaborative development of the Kalman filter.
- Porting the MPC controller from MATLAB to C.
- Implementation and integration of constrained optimisation solver interfaces.
- Integration of the C controller into MATLAB through a MEX interface.
- Closed-loop simulation and validation of the C implementation against the MATLAB reference trajectory.

## Source code

### MATLAB — Rocket dynamics and Kalman filter

[Download MATLAB source code](Sunspear.zip)

Includes:

- `Kalman.m` — Kalman filter implementation.
- `Rocket.m` — Rocket dynamics model.
- `compute_dynamics.m` — Dynamic equations.
- `main.m` — Reference trajectory simulation.
- `prot_1.m` — Simulation and estimation prototype.
- Flight, aerodynamic and atmospheric data.

### C — MPC and SIL validation

[Download MPC source code](Sunspear_MPC_Source.zip)

Includes:

- MPC controller, prediction model, cost function and constraints.
- Quadratic programming solver interfaces.
- OSQP solver generation script.
- MATLAB MEX interface and compilation script.
- Closed-loop MATLAB validation harness.

## Software-in-the-Loop architecture

```text
Rocket simulation
       ↓
Simulated measurements
       ↓
Kalman filter
       ↓
Estimated state
       ↓
C MPC controller (MEX + OSQP)
       ↓
Airbrake command
       ↓
Rocket simulation
```

## Contributors

- Alberto Fernández-Acero Campoamor — MATLAB MPC development.
- Pablo Rodríguez de Frutos — Collaborative Kalman filter development.
- José Furiati — Collaborative Kalman filter development, MPC implementation in C and SIL validation.

## Reproducibility

The repository provides selected original project source files for technical review.

The original standalone MATLAB MPC, additional development-stage MATLAB dependencies and generated OSQP sources are not included. The complete SIL validation therefore requires the original project environment.

This work represents simulation-level development and validation, not flight-qualified software.
