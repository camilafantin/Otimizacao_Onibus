# Grid-Constrained Optimal Charging of Electric Bus Fleets

Code, feeder model and results supporting the paper:

> F. P. de Albuquerque, C. A. Fantin, E. C. M. da Costa, M. Rivera, J. P. Bonaldo, W. N. Silva,
> **"Grid-Constrained Optimal Charging of Electric Bus Fleets for Energy Transition in Real Distribution Networks"**
> (under revision).

The study asks how many battery electric buses (BEBs) can be charged overnight in a depot connected to an existing
13.8 kV feeder of Energisa Mato Grosso (Cuiabá/Várzea Grande, Brazil), modelled in OpenDSS from the utility's
BDGD/ANEEL data, while respecting the feeder-head conductor rating (291 A), the PRODIST voltage bands and the depot
transformers, with every served bus leaving with at least 90 % state of charge (SoC).

All analyses are **Jupyter notebooks** in `notebooks/`; each one writes its tables to `results/<notebook>/` and its
figures (PNG, 600 dpi) to `figures/<notebook>/`.

---

## Notebooks

| Notebook | What it does | Run time |
|---|---|---|
| `01_original_formulation_check.ipynb` | Re-simulates the solution of the submitted manuscript (55 of 60 buses) and compares it with uncoordinated charging and with every bus at the same minimum power, on the same feeder model. | < 1 min |
| `02_reformulated_DE.ipynb` | Differential Evolution with a reformulated objective (bus count + peak-current tie-break + graded penalties, SoC read from OpenDSS) for 100 identical buses. | loads saved run; ≈ 13 min to repeat |
| `03_heterogeneous_fleet_MILP.ipynb` | Heterogeneous fleet (different arrival/departure times and SoC): OpenDSS calibration of current and voltages vs depot power, exact **MILP** (HiGHS), three charging rules, verification in OpenDSS, and detailed figures of the MILP schedule. | < 1 min |
| `04_method_comparison.ipynb` | MILP vs rules vs DE, GA and PSO (20 seeds × 100 000 evaluations each) on the problem of notebook 03; every final solution verified in OpenDSS. Requires notebook 03 to have run. | loads saved runs; ≈ 30 min to repeat |

Notebooks 02 and 04 load the saved optimisation runs by default (`RUN_DE = False`, `RUN_METAHEURISTICS = False`);
set the flag to `True` to repeat them. All random draws use fixed seeds.

---

## Main results

### Homogeneous fleet (all buses arrive at 00:00 with 20 % SoC, leave at 06:00) — notebooks 01 and 02

| Case | Buses that fit | Peak feeder-head current |
|---|---|---|
| Submitted manuscript, DE solution (60 candidates) | 55 | 283.3 A |
| Uncoordinated, 160 kW from 00:00 | 39 | 290.0 A |
| Every bus at the same minimum power (65.0 kW, 6 h) | **96** | 289.9 A |
| Reformulated DE, 100 candidates (best feasible) | 60 | — |

- With every bus present over the whole window, the peak happens when all charge together, so **uniform minimum
  power is the optimum** of this formulation; the 60-bus fleet uses about 64 % of the feeder rating.
- 14 of the 55 buses of the original solution leave slightly below 90 % SoC (minimum 88.9 %), because the charging
  time ignored the 1.6 kW idling loss of the OpenDSS `Storage` element.

### Heterogeneous fleet (120 candidates, arrival 00:00–02:00, departure 04:30–06:00, arrival SoC 15–45 %) — notebooks 03 and 04

| Method | Buses served (of 120) | Gap to optimum | Time |
|---|---|---|---|
| **MILP (HiGHS), certified optimum** (LP bound 106.1) | **106** | 0 % | 0.2 s |
| Least laxity first (LLF) | 102 | 3.8 % | 0.3 s |
| Constant minimum power per bus | 86 | 18.9 % | < 0.1 s |
| Genetic algorithm (20 runs) | 82.2 ± 1.6 | 22.5 % | 30 s |
| Particle swarm (20 runs) | 74.4 ± 2.6 | 29.8 % | 121 s |
| Differential Evolution (20 runs; 16 feasible) | 59.6 ± 1.7 | 43.8 % | 20 s |
| Uncoordinated (160 kW on arrival) | 48 | 54.7 % | < 0.1 s |

In the MILP solution simulated in OpenDSS: feeder-head current at the limit from 00:45 to 05:30 (max 290.9 A),
depot transformers up to 97.7 %, 380/220 V depot buses between 0.974 and 1.015 pu, MV ≥ 0.9987 pu, and every
served bus leaves with ≥ 90 % SoC.

---

## Optimisation model (notebook 03)

Variables: $b_i \in \{0,1\}$ (bus $i$ served) and $q_{i,t} \ge 0$ (charging power of bus $i$ in the 15-min step
$t$ of its depot window $\mathcal{W}_i$).

$$\max \sum_i b_i$$

subject to

- energy to 90 % SoC: $\eta\,\Delta t \sum_{t\in\mathcal{W}_i} q_{i,t} \ge (0.9 - SoC_i^0)\,E\,b_i$;
- charger: $0 \le q_{i,t} \le (P^{\max} - P^{idle})\,b_i$;
- feeder-head current and MV / LV 220 V voltages: $\sum_i (q_{i,t} + P^{idle} b_i) \le \min(P^{I}_t, P^{V}_t)$;
- depot transformers: $\sum_{i\in\mathcal{G}_g} (q_{i,t} + P^{idle} b_i) \le 1.9$ MW;
- 380/220 V depot buses: $V^0_{pcc,t} - s_{pcc} P_t - c\,P_{g,t} \ge 350/380 + \varepsilon$.

Because all chargers are connected at one depot, the current and voltage limits depend only on the total depot power
(and the share of each transformer). They are calibrated in OpenDSS: the feeder-head current follows
$I = I^0_t + k_1 P + k_2 P^2$ with a fit error below 0.15 A, and $P^{I}_t$ solves $I = 291 - 1$ A. Every schedule is
then verified in the full three-phase OpenDSS simulation.

Voltage bands (PRODIST Module 8, 'adequate'): MV 13.8 kV 0.93–1.05 pu; LV 380/220 V 350–399 V; LV 220/127 V
202–231 V. Check them against the revision of Module 8 in force before quoting.

---

## Case study and model files

| Item | Value |
|---|---|
| Feeder | 13.8 kV urban feeder, Energisa Mato Grosso, Várzea Grande substation (138 kV) |
| Source of the model | BDGD / ANEEL (`model/opendss/`) |
| Source equivalent | infinite bus, 1.029 pu (as in the original study) |
| Trunk conductor | 150 mm² Al compact, rated 291 A |
| Depot | 4 × 2 MVA, 13.8/0.38 kV transformers at one MV bus; chargers assigned to transformers in turn |
| Bus | BYD D11A, 516 kWh, 160 kW charger, η = 0.95; OpenDSS `Storage` element (idling loss 1 % of rating) |
| Time step | 15 min; charging window 00:00–06:00 |

`model/opendss/paper_solution/` keeps the OpenDSS files of the solution reported in the submitted manuscript, used by
notebook 01.

```
.
├── notebooks/        # 01–04 analysis notebooks
├── model/opendss/    # feeder model (BDGD/ANEEL) and the original paper solution
├── results/          # CSV/JSON outputs of each notebook (and saved optimisation runs)
├── figures/          # PNG figures of each notebook (600 dpi)
└── requirements.txt
```

---

## Requirements and use

```bash
pip install -r requirements.txt
cd notebooks
jupyter lab            # run 01, 02, 03, then 04
```

OpenDSS is used through `opendssdirect.py` (no separate installation needed). The notebooks write scratch OpenDSS
files to `build/` (ignored by git).

---

## Limitations

- The source is modelled as an infinite bus, so voltages barely drop; with the real Thévenin equivalent of the
  substation, voltage may become binding.
- Constraints cover the feeder head, all bus voltages and the depot transformers; branch loading downstream of the
  feeder head is not constrained. The existing LV network of the BDGD model already has a service drop above its
  rating without any bus.
- Chargers are modelled as balanced three-phase constant-power loads.
- Arrival/departure times and SoC of the heterogeneous fleet are synthetic (one seeded scenario).
- The MILP returns one of many optimal schedules; it does not penalise switching chargers on and off between steps.

---

## Citation

```bibtex
@article{albuquerque_grid_constrained_ebus,
  author  = {de Albuquerque, Felipe P. and Fantin, Camila A. and da Costa, Eduardo C. M. and
             Rivera, Marco and Bonaldo, Jakson P. and Silva, Walquiria N.},
  title   = {Grid-Constrained Optimal Charging of Electric Bus Fleets for Energy Transition
             in Real Distribution Networks},
  note    = {Under revision},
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
