# Monte Carlo Estimation of Well Fracture Risk

Monte Carlo simulation to estimate the probability that the **bottom-hole pressure exceeds the formation fracture pressure**, an event that can open fractures and cause circulation losses while drilling.

> **Disclaimer:** all parameters are **hypothetical and educational**. They do not describe a real well and must not be used to design or support any drilling operation. A real assessment requires field data, calibration, and review by qualified engineers.

## Overview

In each of 200,000 iterations the notebook samples plausible values for depth, mud density, additional circulation pressure, and fracture gradient, then computes:

- **Well pressure** = mud density × g × depth + circulation pressure
- **Fracture pressure** = fracture gradient × depth

The event of interest is `P_well > P_fracture`. The probability is estimated as the fraction of simulations in which it occurs, with a 95% **Wilson confidence interval** quantifying the Monte Carlo sampling error.

## Model inputs

All inputs use triangular distributions (min, most likely, max), since no measurements are available to fit empirical ones. Inputs are assumed independent.

| Variable | Min | Mode | Max | Unit |
|---|---|---|---|---|
| Depth | 2200 | 2500 | 2800 | m |
| Mud density | 1800 | 1900 | 2050 | kg/m³ |
| Circulation pressure | 0.3 | 0.8 | 1.5 | MPa |
| Fracture gradient | 18.0 | 19.5 | 21.5 | MPa/km |

Random seed: `2026` (`numpy.random.default_rng`), so results are reproducible.

## What the notebook does

1. **Model and assumptions**: sampling of inputs and computation of both pressures.
2. **Probability and numerical uncertainty**: risk estimate, Wilson interval, and histograms of both pressure distributions.
3. **Scenario sensitivity**: mud density ±100 kg/m³ and fracture gradient ±1 MPa/km, reusing the same random samples so differences come from the change itself and not from resampling.
4. **Joint sensitivity map**: heatmap crossing mud density changes (−150 to +150 kg/m³) with fracture gradient changes (−1.5 to +1.5 MPa/km).
5. **Discussion**: interpretation, limitations, and next steps.

## Results

| Scenario | Estimated risk |
|---|---|
| **Base** | **28.60%** (95% CI 28.40%–28.80%) |
| Lighter mud (−100 kg/m³) | 4.25% |
| Heavier mud (+100 kg/m³) | 69.66% |
| Weaker formation (−1 MPa/km) | 70.37% |
| Stronger formation (+1 MPa/km) | 4.01% |

Mean simulated pressures: 47.86 MPa (well) and 49.16 MPa (fracture).

Key takeaways:

- The risk is highly sensitive to the margin between the two pressures: small shifts in mud density or fracture gradient move the probability from a few percent to roughly 70%.
- A +100 kg/m³ change in density is almost equivalent to a −1 MPa/km change in gradient (≈ 0.98 MPa/km), which explains the near-symmetric results.
- The confidence interval is narrow, so sampling error is small compared with the uncertainty in the assumptions themselves. The CI reflects Monte Carlo error only, not model validity.

## Limitations

- Distributions are not fitted to real data.
- Independence between inputs is assumed.
- Pore pressure, rock strength, geological layers, well control, and economic or temporal consequences are not modeled.
- The result is conditional on this model and is not a universal probability for oil wells.

**Possible next steps:** calibrate distributions with field data, incorporate correlations between variables, model the full window between pore pressure and fracture pressure, and validate with domain specialists.

## Getting started

Requirements: Python 3.9+ with `numpy`, `pandas`, `matplotlib`, `jupyter`.

```bash
git clone <repo-url>
cd <repo-name>
pip install numpy pandas matplotlib jupyter
jupyter notebook Monte_carlo3.ipynb
```

Run all cells in order. The notebook is self-contained and runs in a few seconds.

## Tech stack

Python · NumPy · pandas · Matplotlib

## License

Add the license of your choice (e.g. MIT).
