# finite-validation-observational-bound

First observational confrontation of the Finite Validation programme with astrophysical data.

**Companion to:** I. Denysov, *Finite Validation: Programme Status and a First Observational Bound*, United Field Initiative, 2026. DOI: [https://doi.org/10.5281/zenodo.20666777]

Programme series: [Foundational](https://doi.org/10.5281/zenodo.20531237) · [Paper 1](https://doi.org/10.5281/zenodo.20633926) · [Paper 2](https://doi.org/10.5281/zenodo.20634290) · [Paper 3](https://doi.org/10.5281/zenodo.20640511) · [Paper 4](https://doi.org/10.5281/zenodo.20657843) · [Paper 5](https://doi.org/10.5281/zenodo.20664785)

## What this is

The programme models the vacuum as a discrete validation network (Papers 2–5). A discrete network has a lattice dispersion, ω² = c²(2/a²)(1−cos ka), which predicts a **quadratic (n=2) Lorentz-invariance violation** for photons — Δv/c ≈ −(1/8)(E/E_a)², with **no linear (n=1) term**. Standard physics predicts a dispersion-free vacuum. This is a falsifiable prediction of *form*.

These scripts confront that prediction with real data (GRB 221009A; LHAASO LIV limits) and yield:

1. **A bound on the node spacing** from GRB 221009A: a ≤ 7.6×10⁻²⁸ m (~5×10⁷ Planck lengths). *Constraint from external data — compatible, not confirming.*
2. **A cross-consistency**: the Planck-scale spacing required by dark energy (Paper 2, ε = σ²/2K²) also passes the LIV test, with margin ~5×10⁷. *Consistent, not yet constraining — both pass with large margin.*
3. **A prediction of form**: quadratic dispersion, no linear term. Linear (n=1) LIV is already nearly excluded by observation, consistent with the programme. *Prediction — a falsifiable handle.*
4. **The genuine open discriminator**: deriving the node spacing from the programme's *internal* physics, rather than assuming the Planck length, would turn compatibility into a sharp test. *Open, pending.*

The honest reading: the programme has made first contact with observation, is constrained by it, is not contradicted by it, and now has a named path to a decisive test. This is a **bound and a cross-consistency, not a confirmation.**

## Scripts

- `discriminator_grb_dispersion.py` — forward calculation: LIV scale E_QG(n=2) ≈ 3.5×10¹⁹ GeV at Planck spacing; predicted GRB photon delay (far below detectability).
- `discriminator_inverse.py` — inverse: from the LHAASO n=2 limit (~7×10¹¹ GeV) to the upper bound on node spacing (a ≤ 7.6×10⁻²⁸ m).
- `discriminator_closure.py` — cross-check: the Planck spacing simultaneously fits dark energy (Paper 2) and passes the GRB 221009A LIV test.
- `recheck_bound.py` — explicit step-by-step verification of the bound against the LHAASO convention (records and corrects an earlier 4-order arithmetic error in the limit value).

Requirements: Python 3.10+, numpy. Every script runs standalone; constants and assumptions are in the code.

## Status discipline

Results are confrontations of a model prediction with existing data, not new measurements. Labels follow the programme series: *constraint from external data*, *consistent / not yet constraining*, *prediction / falsifiable handle*, *open / pending*. No result here is a confirmation of the programme by experiment.
