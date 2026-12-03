# Grid-Constrained Optimal Charging of Electric Bus Fleets

Code and data supporting the paper:

> F. P. de Albuquerque, C. A. Fantin, E. C. M. da Costa, M. Rivera, J. P. Bonaldo, W. N. Silva,
> **"Grid-Constrained Optimal Charging of Electric Bus Fleets for Energy Transition in Real Distribution Networks"**,
> submitted to *Sustainable Energy, Grids and Networks* (Elsevier).

The repository implements a coordinated overnight charging framework for battery electric buses (BEBs) that
**maximises the number of buses supplied** in a depot while respecting the operating limits of an existing
medium-voltage feeder. The problem is formulated as a Mixed-Integer Nonlinear Programming (MINLP) model and
solved with Differential Evolution (DE) coupled to three-phase power-flow simulations in OpenDSS.

---

## Overview

For each bus *i* of a fleet of *N* buses, the optimisation decides:

| Variable | Type | Meaning |
|---|---|---|
| `b_i` | binary {0, 1} | activation: bus *i* is scheduled to charge |
| `f_i` | continuous [f_min, 1] | power-scaling factor applied to the charger rating, `P_i = f_i · P_max` |

The objective is to maximise the energy delivered to the fleet, `J_E = Σ f_i · b_i · P_max · T_i`, subject to:

- battery SoC dynamics, with charging efficiency η = 0.95;
- minimum departure SoC: `SoC_i(T) ≥ 0.9 · b_i`;
- charging window 00:00–06:00 (each active session must end within 6 h);
- voltage limits at the 13.8 kV bus (PRODIST, 0.93–1.05 p.u.);
- feeder ampacity at the feeder entrance (291 A).

Electrical constraints are evaluated by an OpenDSS time-series power flow. DE handles the mixed-integer
decision vector `X = [b_1 … b_N | f_1 … f_N]` (dimension D = 2N) through a rounding decoder on the binary
part and a penalised fitness:

```
min  f(X) = −J_E(X) + ρ_V·Φ_V(X) + ρ_I·Φ_I(X) + ρ_SoC·Φ_SoC(X)
```

For an active bus, the charging time follows from the energy requirement and is discretised to the
15-min simulation step:

```
T_i = (SoC_dep − SoC_0) · E / (η · f_i · P_max),     T_i^d = Δt · ceil(T_i / Δt)
```

---

## Case study

| Item | Value |
|---|---|
| Feeder | Real 13.8 kV urban feeder, Energisa Mato Grosso, Várzea Grande substation (138 kV) |
| Source of the model | BDGD / ANEEL |
| Feeder maximum demand | 662.11 kW |
| MV segments / LV segments / MV transformers | 170 / 7 / 4 |
| Trunk conductor | 150 mm² Al, compact overhead, protected PVC, I_rated = 291 A |
| Bus model | BYD D11A — 516 kWh LiFePO4, 160 kW charger |
| Fleet | 60 buses, evenly distributed among the 4 MV transformers |
| SoC | arrival 20 %, departure 90 % |
| Bus representation in OpenDSS | `Storage` element (constant-power load while charging) |
| PV plant | 3 MWp `PVSystem`, unity PF, typical summer day in Cuiabá (SunData/CRESESB), 15-min resolution |

The PV plant does not inject power during the 00:00–06:00 window, so all grid-constraint results correspond
to the worst case without PV support.

---

## Main results

| Scenario | Buses supplied | Max. feeder current |
|---|---|---|
| Uncoordinated (all chargers at 160 kW, ≈2.5 h) | 36 | 289.3 A |
| Coordinated (DE) | **55 of 60 (91.7 %)** | 283 A (97.25 % of 291 A) |

- Coordination increases the number of accommodated buses by **52.8 %** without network reinforcement.
- Inactive buses in the best solution: 4, 12, 21, 30 and 46.
- Charging durations range from ≈2.38 h to 5.41 h (5.50 h after discretisation).
- PCC voltage stays between 0.9996 and 1.0373 p.u.; the **thermal limit is the binding constraint**.

---

## Repository structure

> Suggested layout — update it to match the files actually committed.

```
.
├── README.md
├── requirements.txt
├── opendss/                # BDGD-derived feeder model (.dss), load shapes, PV irradiance profile
├── data/                   # bus/fleet parameters and input profiles
├── src/
│   ├── baseline.py         # uncoordinated charging scenario (Section 4.1)
│   ├── optimisation.py     # DE optimisation (Sections 2 and 4.2)
│   ├── powerflow.py        # OpenDSS interface: voltages and feeder currents
│   └── plots.py            # figures of the paper
└── results/                # outputs and figures
```

---

## Requirements

- Python 3.x
- [OpenDSS](https://opendss.epri.com) and a Python interface (e.g. `opendssdirect.py` or `py-dss-interface`)
- `numpy`, `scipy`, `pandas`, `matplotlib`

```bash
pip install -r requirements.txt
```

---

## Usage

> Update the commands below to the actual script names.

```bash
# Uncoordinated charging baseline (Figs. 3–5)
python src/baseline.py

# Coordinated charging optimisation with DE (Figs. 6–9)
python src/optimisation.py
```

### Differential Evolution parameters (Appendix A of the paper)

| Parameter | Value |
|---|---|
| Strategy | `best1bin` |
| `maxiter` | 100 |
| `popsize` | 15 (NP = popsize · D = 1800 individuals) |
| `mutation` (F) | (0.5, 1.0) |
| `recombination` (CR) | 0.7 |
| `tol` | 1e-3 |
| Dimension D | 2N = 120 |
| Maximum evaluations | ≈ 1.8 × 10⁵ |

Because DE is a metaheuristic, results may vary between runs; fix the random seed to reproduce the reported
solution. `f_min` and the penalty coefficients `ρ_V`, `ρ_I`, `ρ_SoC` are defined in the source code.

---

## Limitations

The results assume a homogeneous fleet, identical initial and departure SoCs, a deterministic charging window
and constant charging power during each session. The DE solution carries no formal guarantee of global
optimality.

---

## Citation

If you use this code, please cite the paper (reference will be updated after publication):

```bibtex
@article{albuquerque_grid_constrained_ebus,
  author  = {de Albuquerque, Felipe P. and Fantin, Camila A. and da Costa, Eduardo C. M. and
             Rivera, Marco and Bonaldo, Jakson P. and Silva, Walquiria N.},
  title   = {Grid-Constrained Optimal Charging of Electric Bus Fleets for Energy Transition
             in Real Distribution Networks},
  journal = {Sustainable Energy, Grids and Networks},
  note    = {Submitted},
  year    = {2026}
}
```

Related work on supplying the fleet with solar generation:

> C. A. Fantin, M. Rivera, B. Farah, R. L. Lima, J. P. Bonaldo, "Electric bus rapid transit supported by solar
> generation: A scalable economic model for zero-emission urban transit", *Energy Policy* 209 (2026) 114981.

---

## Acknowledgements

CAPES (Finance Code 001); FAPEMAT (grants 000428/2022 and 01047/2022); CONACYT (PINV01-272); University of
Nottingham (A7C200 IRCF); CAPES PRAPG (Edital nº 14/2023); FONDECYT Iniciación (11261540); CORFO
(24EVDT-262305).

## Contact

Camila A. Fantin — Department of Electrical Engineering, Federal University of Mato Grosso (UFMT).

## License

To be defined.
