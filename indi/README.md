# INDI | Hybrid Tilt-Rotor Flight Control

[Back to portfolio](../README.md)

This ISAE-SUPAERO research project, conducted with ENAC, applies **Incremental Nonlinear Dynamic Inversion (INDI)** to a hybrid UAV with four rotors, two shared tilt axes and two elevons. It explores how a fixed wing and multiple actuators can work together during trajectory tracking.

## My contribution

I co-developed the simulator and evaluated the INDI controller and its weighted least-squares (WLS) allocator. My work included integrating a segmented tether model, incorporating elevon effectiveness using AVL aerodynamic data, configuring the controller and supporting indoor flight tests at ENAC's Volière. **Research project co-author** · Enrique Valverde Sacristán.

## Control architecture

The guidance loop turns position and velocity error into acceleration commands. The inner loop stabilises attitude and angular rates using acceleration feedback and a local estimate of actuator effectiveness. The WLS allocator distributes the requested increments across rotor thrust, tilt and elevon deflection. Including the elevons in the allocator lets their aerodynamic effectiveness vary with flight condition.

## Circular-flight simulation results

The table uses the 60 s runs in `analysis/summary.csv`. The comparisons use the same circular position reference with the cable disconnected and wind disabled.

| Configuration | Elevons | Mean commanded thrust, 0–60 s | RMS position error, 0–60 s |
| --- | --- | ---: | ---: |
| WLS efficiency | Locked | 10.452 N | 0.217 m |
| WLS efficiency | Active | 9.347 N | 0.211 m |
| Coordinated turn | Locked | 4.784 N | 0.155 m |
| Coordinated turn | Active | 4.521 N | 0.156 m |

With identical WLS settings, active elevons reduced mean commanded thrust by **10.6%**. In the coordinated-turn comparison, the additional reduction from active elevons was **5.5%**. The commanded-thrust metric is the sum of the four rotor commands. Electrical power was outside the scope of this model.

## Run the simulator

From the extracted `simulation-atlas-elevones-circular-thrust/` directory, set up a Python 3.11 environment with the simulator dependencies. The dependencies below cover the simulator and the checks. The original package versions are listed in `configs/requirements.txt`.

```bash
python -m pip install numpy scipy matplotlib PyYAML pygame numpy-stl pyqtgraph PyOpenGL PySide6
```

```bash
python simulation.py --profile original
python simulation.py --profile efficiency
python simulation.py --profile coordinated_turn
```

For a short headless check and a control-allocation check, run the following from the same directory.

```bash
python validacion_elevones/run_sim.py . nominal_check.npz 4
python validacion_elevones/test_joint_wls.py
```

See `docs/Atlas_Circular_Thrust_Investigation_EN.pdf` for the circular-flight study and `analysis/figures/` for the supporting plots. The simulator's existing README documents the profile variants and the full reproduction workflow.
