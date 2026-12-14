# Grid Frequency & Automatic Generation Control (AGC) Loop in Simulink

A MATLAB/Simulink model of a single-area power system Load-Frequency Control (LFC) and Automatic Generation Control (AGC) loop. It simulates how grid frequency responds when electrical load suddenly increases and how primary droop control and secondary integral AGC work together to bring frequency back to nominal.

## About:

In an AC power grid (such as 50 Hz in India), electrical frequency stays steady when the total power generated equals the total electrical load consumed:
* When load suddenly increases, generators initially supply the extra energy from their rotating inertia, causing grid frequency to drop.
* **Primary Droop Control reacts immediately in proportion to the frequency drop to stop the fall**, though by itself it leaves a small steady-state frequency offset.
* **Secondary AGC (Integral Control) accumulates the frequency error over time** and adjusts generator power output until frequency deviation returns all the way back to zero.

## System Parameters, Values Used & Why:

| Parameter / Block | Value Used | Why This Value Was Chosen |
| :--- | :--- | :--- |
| Simulation Stop Time | 30 seconds | Grid mechanical and AGC recovery takes roughly 15 to 30 seconds, so a 30 s window captures both the initial frequency dip and the steady recovery. |
| Load Disturbance Step (ΔP_L) | 0 -> 0.1 pu at t = 5 s | Models a sudden 10% step increase in electrical demand on the grid, subtracted in the power summer because higher load pulls frequency down. |
| Governor Transfer Function | 1 / (0.2s + 1) | Represents the fast hydraulic/steam valve actuator lag with a standard governor time constant Tg = 0.2 s. |
| Turbine Transfer Function | 1 / (0.5s + 1) | Represents the mechanical power build-up delay inside a non-reheat steam turbine with a time constant Tt = 0.5 s. |
| Generator & Load Dynamics | 1 / (10s + 0.8) | Models rotating system inertia (2H = 10 s) and load damping (D = 0.8 pu/pu), converting net power imbalance into frequency deviation (Δf). |
| Primary Droop Gain (1/R) | 20 | Corresponds to a standard 5% speed droop regulation (R = 0.05 pu), providing fast proportional feedback to arrest the sudden frequency drop. |
| Secondary AGC Integral Controller | 0.8 / s | Integrates the negative frequency error (-Δf) with integral gain Ki = 0.8 so steady-state frequency error is driven cleanly back to zero without excessive oscillation. |

## Output Obtained & Explanation:
## Simulation stop time 30 seconds:
<img width="1912" height="1075" alt="image" src="https://github.com/user-attachments/assets/8873106c-274e-4b28-9f91-891a7105e443" />

* **Before t = 5 s**: Power generation and load are balanced, so frequency deviation (Δf) stays flat at 0 pu.
* **At t = 5 s (Frequency Dip / Nadir)**: When the +0.1 pu load step occurs, mechanical turbine output cannot rise instantaneously due to the 0.2 s governor and 0.5 s turbine lags. Grid frequency dips negatively to a minimum nadir of about ~-63 x 10^-4 pu (-0.0063 pu) around t = ~7 s. On a 50 Hz grid, -0.0063 pu equals -0.315 Hz *(frequency drops from 50.00 Hz to 49.685 Hz)*.
* Simulation stop time 100 seconds:
 <img width="1915" height="1077" alt="image" src="https://github.com/user-attachments/assets/91982514-e38d-4cff-b6be-59955908b19f" />
 
* **From t = 7 s to 30 s and beyond (Recovery)**: Primary droop (gain = 20) halts the downward drop right away, while the AGC integrator (0.8 / s) steadily ramps generation upward, bringing Δf back toward 0 pu *(reaching about -18.5 x 10^-4 pu at 30 s and continuing smoothly to 0)*.

## Key Takeaways:

* Primary droop control acts fast to limit the maximum frequency dip, while secondary AGC integral control eliminates steady-state frequency error.
* Tuning the AGC integral gain balances recovery speed against oscillation caused by the cascaded governor, turbine, and inertia lags.
