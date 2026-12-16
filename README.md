# NMEC

Selected simulation materials for **Nash-Minmax Encirclement Control for Acceleration-Controlled Unicycles with Partial Evader Information**.

[Simulation setup and numerical implementation](SIMULATION.md) · [Figures](figures) · [Additional history comparisons](additional)

## Encirclement through a 108° turn

Five pursuers form a circle around a moving evader. Only P1 and P3 measure its position directly. At 30 s, the evader starts a 108° turn. Watch the right panel to see how the pursuers maintain their spacing as the paths bend in the left panel.

![Replay of Fig. 4 showing the ground tracks and the positions of five pursuers relative to the evader](animations/turn-108.gif)

The replay uses the recorded positions from [Fig. 4](figures/fig-04-trajectories.pdf). The black diamond marks the evader. The dashed circle shows the desired 3 m radius. The right panel zooms in during the first 8 s and keeps its axes parallel to the ground frame.

## Figures

| PDF | What to look for |
| --- | --- |
| [Fig. 3](figures/fig-03-network.pdf) | Solid lines show communication. Dashed lines identify the two pursuers that directly sense the evader. |
| [Fig. 4](figures/fig-04-trajectories.pdf) | The inset shows the final formation after the turn. The time axis in the second view shows how the trajectories evolve. |
| [Fig. 5](figures/fig-05-formation-errors.pdf) | The four scenarios all reach the formation thresholds within 8.75 s. The short maneuver briefly disrupts the formation. |
| [Fig. 6](figures/fig-06-clf-filter.pdf) | The control Lyapunov function (CLF) filter corrects a constraint violation. A separate test shows how the control period affects turn rate oscillations. |
| [Fig. 7](figures/fig-07-frequency.pdf) | At a 15° prediction lag, the velocity estimation error of GP-DESO is lowest at all five tested maneuver frequencies. |
| [Fig. 8](figures/fig-08-phase-lag.pdf) | At both frequencies, prediction reduces velocity error relative to GP0 at 0°, 15° and 45° and increases it at 90°, 135° and 180°. |
| [Fig. 9](figures/fig-09-action-sensitivity.pdf) | The two tests for replacing a critic's history can disagree. The bars show the interquartile range of the decrease in fitted action sensitivity across history pairs. |
| [Fig. S1](figures/fig-s1-label-bias.pdf) | With the regression rows held fixed, biased labels change the learned acceleration and turn rate. The plot shows these changes before filtering. |

## Additional history comparisons

These plots show when each active critic replaces its stored data. All curves track the policy-sensitive information ratio relative to its value at first activation. The smooth curve follows the candidate history. The steps show the values retained by the eigenvalue-based update (EBU) and the proposed rule. Markers indicate replacements.

| Scenario | EBU replacements | Proposed rule replacements |
| --- | ---: | ---: |
| [Standard](additional/history-standard.pdf) | 23 | 7 |
| [Init. & Noise](additional/history-initial-conditions-and-noise.pdf) | 12 | 4 |
| [Strong Maneuver](additional/history-strong-maneuver.pdf) | 28 | 11 |

Counts exclude the initial activation and sum over P1, P3, P4 and P5. The critic for P2 remained inactive in these three runs.
