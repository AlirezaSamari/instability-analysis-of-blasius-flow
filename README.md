# Instability Analysis of Blasius Flow

**Date:** Fall 2021 (edited version 2026)

**Course:** Advanced Fluid Mechanics Course (Prof. Kayvan Sadeghy, University of Tehran)

Numerical solution of the Blasius boundary layer equation and linear stability analysis of the resulting velocity profile.

## What's in the Notebook
- **Base Flow:** Solved the Blasius boundary-layer ODE using RK4 shooting with the secant method, then refined with `DOP853` to extract the velocity profile, curvature, and integral thicknesses ($\delta^*/\delta \approx 1.7208$).
- **Stability Analysis:** Discretized the Orr–Sommerfeld eigenvalue problem using clamped Chebyshev spectral collocation with Malik algebraic stretching.
- **Results:** Computed the eigenvalue spectrum, Tollmien–Schlichting eigenfunctions, and the neutral stability ("thumb") curve.

## Key Results

- **Jordinson (1971) Benchmark** ($Re_{\delta^{\ast}} = 998,\ \alpha\delta^{\ast} = 0.308$): $c = 0.364121 + 0.007963i$
- **Critical Point ($\delta^{\ast}$ scaling):** $Re_{\delta^{\ast},\,\text{cr}} = 519.06$, $\alpha\delta^{\ast}_{\text{cr}} = 0.3038$, $c_r = 0.3966$
- **Critical Point ($\delta$ scaling):** $Re_{\delta,\,\text{cr}} = 301.64$ ($Re_{x,\,\text{cr}} \approx 9.10 \times 10^4$), $\alpha\delta_{\text{cr}} = 0.1765$

## Requirements
- Python 3
- `numpy`, `scipy`, `matplotlib`
