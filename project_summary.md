# Project summary: Battery Quality Classification from formation data

**Goal:** predict whether a cell will have a long (`good`) or short (`bad`) cycle life using only the measurements from its formation process.

**Data:** 40 cells. `Dataset.xlsx` holds the formation time series (86,222 rows) and `CycleOfLife.xlsx` the cycle life of each cell (between 221 and 483 cycles).

Full details in [notebooks/exercise1.ipynb](notebooks/exercise1.ipynb) and [plan_by_steps.md](plan_by_steps.md).

---

## 1. Two formation types: `baseline` and `fast`

The dataset has no protocol column. We infer it from each cell's maximum current, and it matches the two protocols in Zou et al. (2024).

| | `baseline` | `fast` |
|---|---|---|
| Cells | 1–20 | 21–40 |
| Maximum current | 0.28 A (≈ C/10) | 2.8 A (≈ 1C) in the first step |
| Formation cycles recorded | 3 (cycles 0–2) | 8 (cycles 0–7) |
| Formation duration | ≈ 62 h | ≈ 36 h |
| Mean cycle life | 330 cycles | 415 cycles |

The cycle lives of the two groups barely overlap: `fast` cells last about 85 cycles longer on average.

---

## 2. Phases of each formation type

Cycle and step numbers **do not mean the same thing** in the two protocols, so we align by phase. The **diagnostic cycle** is identical in both and is the most comparable part.

### `baseline` (C/10): two full cycles and the diagnostic

| Cycle | Phase | What happens | Typical duration |
|---|---|---|---|
| 0 | Initial rest | Electrolyte wetting (~24 h, barely recorded) | – |
| 0 | 1st CC + CV charge | 0.28 A from ~0 V to 4.2 V, then constant voltage at 4.2 V | 9.2 h + 1.6 h |
| 0 | 1st discharge | 0.28 A down to 3.0 V | 8.3 h |
| 1 | 2nd CC + CV charge and 2nd discharge | Same as cycle 0, between 3.0 and 4.2 V | ≈ 17 h |
| 2 | **Diagnostic** | See the shared table below | ≈ 23 h |

### `fast` (C/5 with a fast step): fast charge, shallow cycles and the diagnostic

| Cycle | Phase | What happens | Typical duration |
|---|---|---|---|
| 0 | Initial rest | Electrolyte wetting (~24 h, barely recorded) | – |
| 0 | 1st fast charge | **2.8 A** from ~0 V to 3.9 V | 0.4 h |
| 0 | 1st CC + CV charge | 0.56 A up to 4.2 V, then CV at 4.2 V | 2.6 h + 1.3 h |
| 0 | Partial discharge | 0.56 A from 4.2 to 3.9 V | 0.9 h |
| 1–4 | 4 shallow cycles | 0.56 A + CV charge between 3.9 and 4.2 V, discharge to 3.9 V (≈ 0.5 Ah each) | ≈ 2 h each |
| 5 | Fast discharge | **2.8 A** down to 3.0 V | 0.6 h |
| 6 | **Diagnostic** | See the shared table below | ≈ 23 h |

### Diagnostic cycle (shared by both protocols)

| Phase | What happens | Duration |
|---|---|---|
| CC charge | 0.28 A up to 4.2 V | ≈ 8 h |
| CV charge | Constant 4.2 V until the current drops | ≈ 0.6 h |
| Rest | No current: voltage relaxation is recorded | 6 h |
| Discharge | 0.28 A from 4.2 V to 3.0 V | ≈ 8.5 h |

In the diagnostic, charging starts at ~3.10 V in `fast` and at ~3.39 V in `baseline`, so the charge is not comparable in Ah. The **discharge** is: same current and same voltage range.

---

## 3. Dataset variables

| Variable | Meaning |
|---|---|
| `cell_id` | Cell identifier (1–40) |
| `time_s` | Total time since the start of the test (s) |
| `step_time_s` | Time since the start of the current step (s) |
| `cycle` | Cycle number in the formation program |
| `step` | Cycler step number (CC charge, CV, rest, discharge…) |
| `current_A` | Current (A): **positive = charge, negative = discharge** |
| `voltage_V` | Cell voltage (V) |
| `Q_charge_Ah` / `Q_discharge_Ah` | Charge accumulated **within the cycle** (resets every cycle) |
| `E_charge_Wh` / `E_discharge_Wh` | Energy accumulated within the cycle |
| `Cycle of Life` (in `CycleOfLife.xlsx`) | Cell cycle life in cycles: the labels come from here |

Sampling is irregular (median 60 s), so times are computed by **integrating Δt**, not by counting rows.

---

## 4. Labels: global cut-offs (as the assignment asks)

P45 or below → `bad`, P55 or above → `good`, middle 10 % excluded, over all 40 cells (P45 = 359.45, P55 = 383.45 cycles):

| | `bad` | excluded | `good` |
|---|---|---|---|
| `baseline` | 17 | 2 | 1 (cell 3) |
| `fast` | 1 (cell 22) | 2 | 17 |

- The rule "if it is `fast`, it is `good`" scores **94.4 %**. It is kept **only as a reference**: the protocol is never a model input, and the 14 features that mostly encode it (|d| > 2) are excluded from every model.
- Per-protocol cut-offs were considered and **discarded**.

---

## 5. Features and model setup

- **Cycles used:** only the **first charge** (cycle 0) and the **diagnostic cycle** (cycle 2 / cycle 6). The intermediate cycles differ between protocols (2 full C/10 cycles vs 4 shallow C/5 cycles + a 2.8 A discharge).
- **49 features**, 14 of them protocol shortcuts → **35 allowed** in the models.
- **Selection on all 40 cells** (design decision): within-protocol partial ρ ≥ 0.35 with p < 0.05, same sign in both protocols, |d| ≤ 2, ≥ 10 distinct values, no redundancy > 0.8. It is optimistic; `S-fold` (same rules inside each fold) measures by how much.
- **Split:** 80/20 at cell level, seed 42, stratified by protocol × label (cells 3 and 22 merged into a `minority` stratum; with 8 test cells they always end up in train).

### Shortlist

| Feature | What it measures | Physics | Relation to cycle life |
|---|---|---|---|
| `diff_dis_shoulder_3.8V` | dQ/dV at 3.8 V in the diagnostic discharge (Ah/V) | Accessible capacity in the cathode's upper region, less polarization | + in both protocols (partial ρ = 0.42) |
| `vtime_diagdis_3.8_4.0` | Hours of diagnostic discharge between 4.0 and 3.8 V | Capacity in that window (constant 0.28 A) | + in both (partial ρ = 0.36) |
| `cap_CE_form` | Q diagnostic discharge / Q first charge (≈ 0.87) | The missing ~13 % is lithium trapped in the SEI | + mainly in `fast` (ρ = 0.59; `baseline` 0.12) |

### Main results (no protocol input)

| | CV (train, 20×5-fold) | Test (8 cells) | Repeated subsampling (500 × 4 cells) |
|---|---|---|---|
| Rule fast → good (reference) | 93.3 % | 100 % | 94.8 % |
| `A + PCA(2)` (final, k = 11) | 83.6 % | 75 % | 80.4 % |
| `S` (shortlist) | 73.5–79.4 % | – | 83.8 % |
| `S-fold` (honest selection) | 51–54 % (k ≥ 5) | – | 66.2 % |

No model beats the reference rule. Part of the ~80 % still comes from the protocol through features with moderate |d|, and with honest selection the accuracy drops to chance: the quality signal within a protocol is real but weak.

---

## Reference
Zou et al. (2024). *Machine learning for battery quality classification and lifetime prediction using formation data.*
