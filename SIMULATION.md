# Simulation setup and numerical implementation

[Back to NMEC](README.md)

## Initial conditions for Figs. 4 and 5

The five pursuers exchange information over the cycle P1–P2–P3–P4–P5–P1 with unit edge weights. P1 and P3 measure the evader's position. Each pursuer initially points toward its assigned point on a circle of radius 3 m centered on the evader. Angles in the table are measured counterclockwise from the positive x-axis.

| Pursuer | Assigned angle | Standard position (m) | Init. & Noise position (m) | Init. & Noise speed (m/s) |
| --- | ---: | --- | --- | ---: |
| P1 | 216° | (−8, −6) | (−7.2, −6.6) | 0.90 |
| P2 | 144° | (−5, 7) | (−5.7, 7.5) | 1.05 |
| P3 | 72° | (4, 8) | (4.5, 7.6) | 0.95 |
| P4 | 0° | (8, −5) | (7.4, −4.3) | 1.10 |
| P5 | 288° | (0, −9) | (0.4, −9.5) | 0.92 |

In Standard, all six vehicles start at 1 m/s. The evader starts at the origin with a heading of 30°. In Init. & Noise, the evader starts at (0.60, −0.45) m with a heading of −22.5° and a speed of 1.05 m/s. All other runs in Figs. 4 and 5 use the Standard initial conditions.

## Maneuvers and sampling

In Standard, the evader accelerates away from the pursuers' centroid and adds a periodic maneuver. With $d_c$ pointing from the centroid to the evader, the acceleration in m/s² is

$$
\mu_e^{\mathrm{std}}(t) =
\frac{0.12 d_c}{\sqrt{\lVert d_c\rVert^2+0.3^2}}
+0.05\begin{bmatrix}\sin(0.45t)\\ \cos(0.60t)\end{bmatrix}.
$$

| Run | Evader motion | Position noise | Control period |
| --- | --- | --- | ---: |
| [Fig. 4 replay](animations/turn-108.gif) | Standard for 30 s, then a turn at 3.6°/s for 30 s | None | 1.25 ms |
| Standard | Standard throughout | None | 2.5 ms |
| Init. & Noise | Standard with the second set of initial conditions | 1 mm | 2.5 ms |
| Strong Maneuver | 1.5 times the Standard acceleration | 1 mm | 0.625 ms |
| Short-Term Maneuver | Add $0.30\sin^2(\pi(t-48)/4)$ m/s² along the y-axis from 48 to 52 s | None | 1.25 ms |

Noise levels are standard deviations per coordinate. The two sensing nodes draw independent zero-mean Gaussian perturbations every 5 ms and hold each perturbation until the next draw. The NumPy random generator seeds are 2026112101 for Init. & Noise and 2026112102 for Strong Maneuver.

## Numerical updates

1. Initialize each critic with weight one on the geometric term and zero on the other 59 terms. Every 25 ms, process new data and update all 60 weights of each active critic. Data collection ends at 60 s. In longer runs, updates continue with the latest accepted history.
2. At each control instant, add the exploration signal to the learned command. Solve the CLF quadratic program subject to the vehicle limits. Bound the predicted evader acceleration in norm by 0.5 m/s².
3. Hold the filtered command and bounded prediction for one control period. Advance the observer by forward Euler. Velocity feedback starts once the first 0.5 s observation window is available.
4. Advance the pursuer positions using speed and heading at the midpoint of the control period. Update speed and heading using the applied acceleration and turn rate.

## Reading the results

**Fig. 4** uses a separate 60 s run. The replay displays one frame every 0.2 s of simulation time. During the turn from 30 to 60 s, the peak position, velocity and adjacent spacing errors were 0.190 m, 0.087 m/s and 0.071 rad. These peaks use every control sample.

**[Fig. 5](figures/fig-05-formation-errors.pdf)** shows the maximum error over all five pursuers in each 25 ms interval. Encirclement is confirmed once position, velocity and adjacent spacing errors stay within 0.30 m, 0.20 m/s and 0.20 rad at every sample for one second.

**[Fig. 9](figures/fig-09-action-sensitivity.pdf)** compares pairs of histories on 96 test states. The history plots on the [main page](README.md#additional-history-comparisons) show which histories the two rules actually accepted. Each rule requires at least 20% growth in its own criterion and at least 0.75 s between replacements.
