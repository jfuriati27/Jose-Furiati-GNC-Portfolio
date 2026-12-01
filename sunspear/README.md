# Sunspear | Apogee Control and State Estimation

[Back to portfolio](../README.md)

Sunspear is a student rocketry project with a **9 km target apogee**. The airbrakes work used simulation to study how drag modulation during coast could bring the predicted apogee closer to that target. The estimation work examined how a Kalman filter could supply flight-state estimates for the controller.

## My contribution

- Developed and evaluated a MATLAB model predictive control (MPC) prototype for airbrake deployment.
- Translated the MPC block into C for flight-software integration and worked on desktop validation against the MATLAB model.
- Worked on Kalman-filter simulations for flight-state estimation, including altitude and the vehicle's attitude-related states in the broader estimator work.

## Technical approach

The MATLAB prototypes use a flight model to predict the response to airbrake deployment. The controller updates its prediction from the estimated state and selects a command that trades apogee error against control effort and actuator constraints. The C port includes desktop test harnesses and a variant with a generated OSQP solver.

## Evaluation

The MATLAB/C harnesses exercise the controller with simulated measurements. They include a coast-phase comparison against a MATLAB reference and a separate test using synthetic inputs. The 9 km figure is the design target. Results from these harnesses describe simulation and desktop validation.

## Where to start

The paths below are relative to the extracted `Sunspear/` directory.

| Location | Contents |
| --- | --- |
| `Airbrakes-Sunspear-algorithms-/Control Algorithms/Control/` | MATLAB controller studies and the original project report |
| `Airbrakes-Sunspear-algorithms-/Control Algorithms/State_Estim/` | Kalman-filter studies and project notes |
| `MPC/matlab_test/README.md` | Original instructions for the MATLAB/MEX desktop test harness |
| `C/` and `MPC/` | C prototypes and solver variants |

The original algorithm archive identifies its contents as property of the Sunspear project. This page presents my contribution to that team effort.
