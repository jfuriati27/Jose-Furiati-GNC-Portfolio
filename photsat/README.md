# PhotSat | CubeSat Attitude Determination

[Back to portfolio](../README.md)

This bachelor's thesis project compares four methods for estimating a CubeSat's three-dimensional attitude from simulated Sun-sensor, magnetometer and gyroscope measurements. A known attitude trajectory provides the reference for comparing accuracy and computation time.

## My contribution

I built the MATLAB comparison, generated the reference attitude and noisy sensor measurements, and evaluated how the four estimators respond across the simulation cases. The benchmark reports the relative rotation error in arcseconds and the mean computation time per update.

## Estimators

| Method | Implementation |
| --- | --- |
| TRIAD | Builds an attitude matrix from two vector observations and their reference directions. |
| Davenport's q-method | Finds a quaternion from weighted vector observations using the dominant eigenvector of Davenport's matrix. The archive implements this in `QUESTmethod.m` and labels the benchmark series QUEST. |
| REQUEST | Propagates the previous attitude profile using gyro data and updates it with current vector observations. |
| Extended Kalman filter (EKF) | Propagates a quaternion with gyro measurements and corrects it using body-frame vector observations. |

## Run the benchmark

Use MATLAB with Aerospace Toolbox for quaternion and direction cosine matrix conversions. Unzip `PhotSat.zip` beside this README and run the following from the `Copy_tfg/` directory in MATLAB.

```matlab
rng(0)
CASE2
```

| Script | Scenario |
| --- | --- |
| `CASE1.m` | Workspace-driven case. Define `dt`, `time`, `yaw`, `pitch`, `roll`, `w_i` and `fading_memory` before running it. |
| `CASE2.m` | Self-contained comparison using a 5 s sample period over 1,000 s. |
| `CASE3.m` | Simulates a 5,400 s run with a 0.1 s sample period and a Sun-sensor dropout. It calls `DavenportsQmethod.m`, which is missing from this archive. |

Compare the rotation-error plots and console timings after running the benchmark. The random seed makes the synthetic inputs repeatable. Timing depends on the MATLAB installation and hardware.
