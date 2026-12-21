# Atlas | INDI Hybrid Tilt-Rotor Flight Control

[Back to portfolio](../README.md)

This ISAE-SUPAERO research project, conducted with ENAC, applies **Incremental Nonlinear Dynamic Inversion (INDI)** to a hybrid UAV with four rotors, two shared tilt axes and two elevons. It explores how a fixed wing and multiple actuators can work together during trajectory tracking.

[Download the Atlas source snapshot](Atlas_Source.zip). Extract it into a working directory; the paths below are relative to the extracted `indi/` folder.

## My contribution

I co-developed the simulator and evaluated the INDI controller and its weighted least-squares (WLS) allocator. My work included integrating a segmented tether model, incorporating elevon effectiveness using AVL aerodynamic data, configuring the controller and supporting indoor flight tests at ENAC's Volière. **Project team:** José Furiati, Enrique Valverde Sacristán and Mauro Villanueva.

## Control architecture

The guidance loop turns position and velocity error into acceleration commands. The inner loop stabilises attitude and angular rates using acceleration feedback and a local estimate of actuator effectiveness. The WLS allocator distributes the requested increments across rotor thrust, tilt and elevon deflection. Including the elevons in the allocator lets their aerodynamic effectiveness vary with flight condition.

## Tracking in simulation and indoor flight

For the circular trajectory shown in the portfolio, INDI reduced RMS position error in simulation from 0.481 m (PID) to 0.143 m. In the indoor flight comparison, PID and INDI yielded 0.145 m and 0.149 m respectively. The 4 mm difference describes a single run, not a general performance conclusion.

## Circular-flight simulation results

The table uses the 60 s runs in `analysis/summary.csv`. The comparisons use the same circular position reference with the cable disconnected and wind disabled.

| Configuration | Elevons | Mean commanded thrust, 0–60 s | RMS position error, 0–60 s |
| --- | --- | ---: | ---: |
| WLS efficiency | Locked | 10.452 N | 0.217 m |
| WLS efficiency | Active | 9.347 N | 0.211 m |
| Coordinated turn | Locked | 4.784 N | 0.155 m |
| Coordinated turn | Active | 4.521 N | 0.156 m |

With identical WLS settings, active elevons reduced mean commanded thrust by **10.6%**. In the coordinated-turn comparison, the additional reduction from active elevons was **5.5%**. The commanded-thrust metric is the sum of the four rotor commands. Electrical power was outside the scope of this model.

## Review the evidence

Read the `docs/Atlas_Circular_Thrust_Investigation_EN.pdf`. The flight replay in the portfolio illustrates a separate indoor test. The numerical results above come from simulation.

- `controllers.py` contains the guidance and attitude controllers.
- `utils/wls.py` implements the allocation solver.
- `models/cable_model.py` contains the tether dynamics.
- `check_results.py` checks the paired configurations and reports the changes from recorded data. The four JSON files under `analysis/specs` describe the selected cases.

## Run locally

From the indi directory, use Python 3.11 in a virtual environment. The full interactive simulator needs a graphical desktop.

```bash
python -m pip install -r requirements.txt
python validacion_elevones/test_joint_wls.py
python -X utf8 validacion_elevones/run_sim.py . check.npz 4
python simulation.py --profile efficiency
```

The four-second check exercises the original profile without a graphics window. For interactive comparisons, the other profiles include `original` and `coordinated_turn`. The two locked-surface baselines come from the separate study. This selection omits the raw run archive and batch-study pipeline.

## Cable sensitivity and current work

For a stretched tether segment, axial tension is $T_i=\max(0,k_c\Delta\ell_i+d_c\dot{\ell}_i)$ for $\Delta\ell_i>0$. Slack segments carry zero tension.

The research report used a free-flight envelope as a baseline for tethered studies. In the nominal tethered circular orbit, the RMS position error was 0.087 m over the sensitivity window. A one-at-a-time sensitivity sweep varied eight parameters by ±15%. Cable stiffness, length and linear density were among the parameters that could destabilise the closed loop. Damping and diameter had little effect in the tested range; increased reference speed increased tracking error. The `docs/tether_sensitivity.png` shows the original simulation outcomes, with red cells indicating divergence.

Current work:

- Review the Paparazzi C autopilot and align its implementation with the Python simulator.
- Debug stability loss in full-forward mode and characterise the speed limits.
- Investigate inactive flaps in full-forward flight.

These are ongoing engineering questions rather than completed validation results.
