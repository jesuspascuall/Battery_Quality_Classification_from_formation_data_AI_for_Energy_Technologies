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

## 5. Feature extraction

Each cell is reduced to **one row of 49 features**. They are grouped into six families, and each family's prefix is part of the feature name.

### 5.1 Which cycles are used, and why

Only two parts of the formation go into the features:

- **The first charge (cycle 0)**, from ~0 V to 4.2 V plus CV. It is needed to measure how much charge goes in for the first time, and therefore how much lithium is lost to the SEI.
- **The diagnostic cycle** (cycle 2 in `baseline`, cycle 6 in `fast`). It is identical in both protocols, so it is the fairest place to compare cells.

The **intermediate cycles are discarded**. `baseline` runs two full C/10 cycles there, while `fast` runs four shallow C/5 cycles and a 2.8 A discharge. Any feature summed or averaged over the whole formation would add up 3 cycles for one group and 8 for the other, so it would measure the protocol rather than the cell.

### 5.2 Extraction rules

- **Time is integrated, not counted.** Each Δt within a step is assigned to the mean voltage of its two endpoints, so the gaps between steps never count as time in a voltage window.
- The **diagnostic charge is only used above 3.6 V**, because charging starts at different voltages in the two protocols (~3.10 V vs ~3.39 V).
- **dQ/dV**: Q(V) is interpolated on a 5 mV grid (the logging resolution) and smoothed with Savitzky–Golay (31 points, order 3).
- Voltage limits set by the cycler (4.2 V max, 3.0 V min) are left out because they are the same for every cell. `cell_id`, row counts and cycle life are never features.
- Checks: no NaN, no inf and no constant feature in the 40 × 49 table.

### 5.3 The six families

The **|d|** column is the |Cohen's d| between protocols: how many pooled standard deviations apart the `baseline` and `fast` means are. It measures how much a feature "knows" the protocol (see 5.4). **✗ = protocol shortcut (|d| > 2), excluded from every model.**

#### `cap_`: capacity, energy and efficiency
What it represents: how much charge and energy the cell stores, and how much of the first charge is lost for good during formation.

| Feature | What it is | \|d\| |
|---|---|---|
| `cap_Q_first_chg` | Ah put in during the first charge | 0.58 |
| `cap_E_first_chg` | Wh put in during the first charge | 1.48 |
| `cap_Q_diag_dis` | Ah delivered by the diagnostic discharge (4.2 → 3.0 V at 0.28 A) | 0.07 |
| `cap_E_diag_dis` | Wh delivered by the diagnostic discharge | 0.06 |
| `cap_Vmean_diag_dis` | Mean voltage of the diagnostic discharge (E / Q) | 0.19 |
| `cap_Q_irrev` | First-charge Ah − diagnostic discharge Ah: **lithium consumed** in the SEI and side reactions | 0.80 |
| `cap_CE_form` | Diagnostic discharge Ah / first-charge Ah (≈ 0.87): **formation coulombic efficiency** | 0.81 |
| `cap_EE_form` | Same ratio in energy | 2.09 ✗ |
| `cap_Q_diag_cv` | Ah charged during the CV step of the diagnostic | 2.85 ✗ |
| `cap_t_diag_cv_h` | Duration of the diagnostic CV step (h) | 2.28 ✗ |

#### `asym_`: charge/discharge hysteresis
What it represents: polarization (resistance plus overpotential). The charge and discharge voltages are compared at the same state of charge, measured as Ah from the top of charge.

| Feature | What it is | \|d\| |
|---|---|---|
| `asym_hyst_V_0.5Ah` / `_1.0Ah` / `_1.5Ah` | V(charge) − V(discharge) in the diagnostic, 0.5 / 1.0 / 1.5 Ah below 4.2 V | 0.72 / 0.13 / 0.71 |

#### `vstat_`: voltage and current statistics
What it represents: the overall shape of the signals, weighted by time, over the first charge and the diagnostic. Because the first charge uses a different current in each protocol, most of these features mainly encode the protocol.

| Feature | What it is | \|d\| |
|---|---|---|
| `vstat_V_mean` / `vstat_V_std` | Time-weighted mean / standard deviation of voltage | 17.6 ✗ / 13.5 ✗ |
| `vstat_Iabs_mean` / `vstat_Iabs_std` | Time-weighted mean / standard deviation of \|current\| | 30.7 ✗ / 16.0 ✗ |
| `vstat_I_max_chg` | Maximum charge current (0.28 A vs 2.8 A: this is the protocol itself) | 1534 ✗ |
| `vstat_I_max_dis` | Maximum discharge current | 0.27 |
| `vstat_V_ocv_init` | Voltage before the first charge | 0.39 |

#### `vtime_`: time spent in voltage windows
What it represents: at constant current, time in a window is proportional to the capacity stored or delivered in that window. This is the same idea as the paper's FA75/FA73 features.

| Feature | What it is | \|d\| |
|---|---|---|
| `vtime_chg1_3.9_4.0`, `_4.0_4.1`, `_4.1_4.2`, `_above_3.9` | Hours of the first CC charge in each window | 7.0 / 8.4 / 6.8 / 11.5 ✗ |
| `vtime_diagchg_3.6_3.8`, `_3.8_4.0`, `_4.0_4.2` | Hours of the diagnostic CC charge in each window | 1.34 / 0.59 / 0.83 |
| `vtime_diagdis_3.0_3.4`, `_3.4_3.6`, `_3.6_3.8`, `_3.8_4.0`, `_4.0_4.2` | Hours of the diagnostic discharge in each window | 0.11 / 0.37 / 0.54 / 0.27 / 0.30 |

In the first charge, `fast` charges at 0.56 A instead of 0.28 A, so it spends about half the time in every window. That is why all four `vtime_chg1_*` features are shortcuts.

#### `relax_`: relaxation during the 6 h rest
What it represents: how the voltage settles once the current stops after the diagnostic charge. This reflects diffusion, self-discharge and internal resistance.

| Feature | What it is | \|d\| |
|---|---|---|
| `relax_V_0min`, `_1min`, `_10min`, `_60min`, `_360min` | Voltage at 0, 1, 10, 60 and 360 min of rest | 0.45–0.89 |
| `relax_dV_0_60min`, `_60_360min`, `_0_360min` | Voltage drop between those instants | 0.86–0.95 |
| `relax_slope_logt` | Slope of V vs log₁₀(t) between 10 min and 6 h (V per decade) | 0.97 |
| `relax_R_dis_ohm` | Voltage drop at the start of the discharge / current ≈ internal resistance | 0.36 |

#### `diff_`: differential capacity (dQ/dV)
What it represents: the position and height of the electrode phase-transition peaks. A shift in position means polarization; a change in height means a change in active material.

| Feature | What it is | \|d\| |
|---|---|---|
| `diff_dis_pk_V` / `diff_dis_pk_h` | Position / height of the main discharge peak (~3.61 V) | 0.64 / 0.53 |
| `diff_dis_shoulder_3.8V` | dQ/dV of the discharge at 3.8 V (a shoulder, not a separate peak) | 1.70 |
| `diff_chg_pk1_V` / `diff_chg_pk1_h` | Position / height of charge peak 1 (3.60–3.72 V) | 0.12 / 3.53 ✗ |
| `diff_chg_pk2_V` / `diff_chg_pk2_h` | Position / height of charge peak 2 (3.75–3.90 V) | 0.82 / 2.34 ✗ |

**How much each family is tied to the protocol** (number of features per class):

| Family | low (\|d\| < 0.8) | moderate (0.8–2) | high (> 2) ✗ |
|---|---|---|---|
| `cap_` | 4 | 3 | 3 |
| `asym_` | 3 | 0 | 0 |
| `vstat_` | 2 | 0 | 5 |
| `vtime_` | 6 | 2 | 4 |
| `relax_` | 4 | 6 | 0 |
| `diff_` | 3 | 2 | 2 |
| **Total** | **22** | **13** | **14** |

---

## 6. Removing protocol shortcuts

**The problem:** the label is ~95 % the protocol. A feature that separates the two protocols well will look like an excellent quality predictor even though it knows nothing about quality, and a model fed with it simply relearns the rule "fast → good".

**The criterion:** |Cohen's d| between protocols **> 2**. At that distance the two distributions barely overlap, so the feature on its own identifies the protocol. The threshold uses only the features and the protocol, never the labels, so applying it to all 40 cells does not leak the labels.

**The 14 excluded features:**

| Family | Shortcuts | Why they encode the protocol |
|---|---|---|
| `vstat_` | `V_mean`, `V_std`, `Iabs_mean`, `Iabs_std`, `I_max_chg` | They summarize the first-charge current (0.28 A vs 2.8 A + 0.56 A) |
| `vtime_` | `chg1_3.9_4.0`, `chg1_4.0_4.1`, `chg1_4.1_4.2`, `chg1_above_3.9` | `fast` crosses each window about twice as fast |
| `cap_` | `EE_form`, `Q_diag_cv`, `t_diag_cv_h` | First-charge energy depends on the overpotential of the charge current; the diagnostic CV step differs systematically between groups |
| `diff_` | `chg_pk1_h`, `chg_pk2_h` | The heights of the charge peaks differ systematically between groups |

**What happens if they are kept:**
- With the paper's method (global Pearson correlation), the strongest features are these shortcuts (|r| ≈ 0.8). `vstat_V_mean` is even **positive globally and negative within both protocols** (Simpson's paradox).

**What remains:** 35 features that the selection (section 7) may choose from. Several still carry part of the protocol through a **moderate** |d| (for example `diff_dis_shoulder_3.8V`, |d| = 1.7, which ends up in the shortlist). Removing them all would leave almost nothing, so they are kept, and this is the main reason the model still scores ~80 % (see 10).

---

## 7. Feature selection

**The question:** which features carry information about cycle life **beyond the protocol**?

### 7.1 Why the paper's correlation is not enough, and what is used instead

| Measure | How it is computed | What it tells us |
|---|---|---|
| `r_global` | Pearson over the 40 cells (the paper's method) | Mixes quality and protocol: 26 of 49 features have p < 0.05, mostly shortcuts |
| `rho_baseline`, `rho_fast` | Spearman within each protocol (n = 20) | The signal inside each group. Ranks are used because in `baseline` cell 9 (221 cycles, −4σ) creates 28 significant Pearson correlations, and only 1 survives without it |
| **`rho_partial`** | Ranks taken **within** each protocol, centred, and pooled (n = 40) | The signal left once the protocol is removed: **8 features with p < 0.05, against ~2.5 expected by chance** |

So there is **some signal beyond the protocol, but it is weak.** After the Benjamini–Hochberg correction, the shortlisted features have q ≈ 0.11–0.19.

### 7.2 Selection rules (fixed before seeing which features pass)

1. **Signal beyond the protocol:** |`rho_partial`| ≥ 0.35 and p < 0.05.
2. **Same sign in both protocols:** the effect must point the same way in `baseline` and `fast`.
3. **Not a shortcut:** |d| ≤ 2.
4. **Enough resolution:** ≥ 10 distinct values across the 40 cells, so that a quantized feature does not turn the correlation into a comparison of 2 or 3 groups.
5. **No redundancy:** if two candidates have |ρ| > 0.8 within the protocol, keep the one with the larger |`rho_partial`|.

### 7.3 Candidates and decisions

| Feature | ρ baseline | ρ fast | partial ρ (p) | \|d\| | Decision |
|---|---|---|---|---|---|
| `vstat_Iabs_mean` | 0.38 | 0.78 | 0.58 (< 0.001) | 30.7 | ✗ shortcut |
| `diff_chg_pk1_V` | 0.47 | 0.48 | 0.47 (0.002) | 0.12 | ✗ quantized (2 values) |
| **`diff_dis_shoulder_3.8V`** | 0.35 | 0.49 | **0.42 (0.007)** | 1.70 | ✅ **shortlist** |
| `diff_dis_pk_h` | 0.29 | 0.47 | 0.38 (0.016) | 0.53 | ✗ redundant with the shoulder |
| **`vtime_diagdis_3.8_4.0`** | 0.28 | 0.44 | **0.36 (0.023)** | 0.27 | ✅ **shortlist** |
| **`cap_CE_form`** | 0.12 | 0.59 | **0.35 (0.025)** | 0.81 | ✅ **shortlist** |
| `cap_t_diag_cv_h` | 0.22 | 0.49 | 0.35 (0.027) | 2.28 | ✗ shortcut |

**`diff_chg_pk1_V` was a grid artifact:** the peak position only took two values on the 5 mV grid. With a sub-grid parabolic fit it becomes continuous (40 values), and its partial ρ drops from 0.47 to 0.15 (p = 0.34).

### 7.4 The shortlist and its physics

| Feature | What it measures | Physical meaning | Relation to cycle life |
|---|---|---|---|
| `diff_dis_shoulder_3.8V` | dQ/dV of the slow diagnostic discharge at 3.8 V (Ah/V) | Capacity accessible in the cathode's upper region; higher = more active material, less polarization | + in both protocols (partial ρ = 0.42) |
| `vtime_diagdis_3.8_4.0` | Hours the diagnostic discharge spends between 4.0 and 3.8 V | At constant 0.28 A, the capacity in that window: the same information as the shoulder, but summed over the window rather than read at one point | + in both (partial ρ = 0.36) |
| `cap_CE_form` | Q diagnostic discharge / Q first charge (≈ 0.87) | The missing ~13 % is lithium trapped in the SEI. Less lithium lost → larger lithium reserve → longer life | + mainly in `fast` (ρ = 0.59; `baseline` 0.12) |

All three come from the diagnostic cycle and have the same sign in both protocols. They match the mechanisms in Zou et al. (SEI formation, lithium inventory), but here they explain the **ranking within a protocol**, not the difference between protocols. Note that formation efficiency goes the "wrong" way between protocols: `baseline` cells lose less lithium yet live shorter lives.

### 7.5 Candidates vs cycle life: why the plot shows 6 features

The scatter plot of cycle life vs each candidate (notebook step 4.4) shows **6 features, not 3**. Next to the 3 shortlisted ones it also plots 3 **rejected** candidates, so the reason for each rejection can be seen:

| Shown in the plot | Features | Why it is there |
|---|---|---|
| Shortlist (3) | `diff_dis_shoulder_3.8V`, `vtime_diagdis_3.8_4.0`, `cap_CE_form` | The selected features |
| Quantized (1) | `diff_chg_pk1_V` | Shows the grid artifact: the points fall in only two columns (3.640 / 3.645 V) |
| Shortcuts (2) | `vstat_Iabs_mean`, `cap_t_diag_cv_h` | Show what a shortcut looks like: two separate clouds, one per protocol |

Each panel has one trend line per protocol, and the rejected panels are tagged `[quantized]` or `[shortcut]` in the title. What the plot shows:
- **Shoulder and 3.8–4.0 V time:** positive slope in both protocols. In `baseline` the slope leans on cell 9; in `fast` it does not.
- **`cap_CE_form`:** positive in `fast`, flat in `baseline`.
- **Shortcuts:** a global correlation only measures the distance between the two clouds, not quality within a protocol.

### 7.6 Redundancy

Globally there are 27 near-duplicate pairs (|ρ| > 0.9); within the protocol, 18 remain. Real redundant blocks exist (`relax_*`, `asym_hyst_*`, `cap_Q/E_diag_dis`, `cap_CE_form` / `cap_Q_irrev`), so the 49 features have far fewer effective dimensions.

**Design decision:** the selection was made on all 40 cells, test cells included. That makes the model's scores optimistic (selection leakage); how much is not quantified, and it is stated as a limitation.

---

## 8. Machine-learning model and setup

### 8.1 Model: k-nearest neighbours (kNN)

- **Why kNN:** it is the model Zou et al. use (K = 5) and the one the assignment asks for. It has a single hyperparameter (`k`) and no fitted parameters, which suits 36 labelled cells.
- **Its weak point:** it is distance-based, so (a) **scaling is mandatory**, and (b) the distance is dominated by whatever varies most. If the protocol varies most, kNN finds neighbours of the same protocol.
- **Input:** only the 3 shortlisted features (`S`, section 7.4). The pipeline is `StandardScaler → kNN`, fitted only on the training cells of each fold.

### 8.2 Split

- Only the **36 labelled cells**; the 4 `excluded` cells (6, 14, 24, 35) take no part in training or testing.
- Split **at the cell level** (one row = one cell, so no cell can be in both sets), **80/20** → 28 train / 8 test, seed `42`.
- **Stratified by protocol × label.** `baseline/good` (cell 3) and `fast/bad` (cell 22) have one cell each, so they are merged into a `minority` stratum. With 8 test cells their share rounds to 0, so **cells 3 and 22 always end up in train**. They are evaluated in the repeated subsampling instead.
- Test cells: 5, 9, 13, 16 (`baseline/bad`) and 23, 30, 34, 37 (`fast/good`).

### 8.3 What is compared

| | Features | Pipeline | Purpose |
|---|---|---|---|
| **kNN on `S`** | Shortlist (3), none is the protocol | `StandardScaler → kNN` | The model; optimistic because the features were selected on all cells |
| *Rule fast → good* | *Protocol only* | *No training* | *Reference to beat* |

### 8.4 Validation and hyperparameter

- **Repeated stratified 5-fold CV**, 20 repeats (100 fits per `k`), within the 28 training cells. The kNN and the rule use exactly the same splits.
- `k ∈ {1, 3, 5, 7, 9, 11}`: odd values avoid ties, and with ~22 cells per training fold, k > 11 would average a third of the data.
- **Final-model rule, written before opening the test set:** take the `k` with the highest mean CV accuracy. If several are within 1 point, take the larger `k` (smoother boundary).
- **Repeated random subsampling** (as in the paper): 500 iterations × 4 test cells (2 `good` + 2 `bad`, stratified by label only, so that cells 3 and 22 can be drawn), refitting the scaling and the kNN on the other 32 cells each time.

---

## 9. Results

### 9.1 Cross-validation (train, 20 × 5-fold)

| | k = 1 | 3 | 5 | 7 | 9 | 11 |
|---|---|---|---|---|---|---|
| Rule fast → good (reference) | 93.3 | 93.3 | 93.3 | 93.3 | 93.3 | 93.3 |
| **kNN on `S`** | 78.7 | 73.5 | 75.3 | 77.4 | 77.9 | **79.4** |
| Train accuracy of `S` | 100 | 87.7 | 84.8 | 84.9 | 86.1 | 85.3 |

- **Final model: `S`, k = 11** (CV 79.4 % ± 17.5 %, train 85.3 %, gap 5.9 points).
- `k = 1` overfits (train = 100 %, gap 21 points). From k = 7 the train–CV gap is ≤ 8 points.

### 9.2 Main results

| | CV (train, 20×5-fold) | Test (8 cells) | Repeated subsampling (500 × 4 cells) |
|---|---|---|---|
| Rule fast → good (reference) | 93.3 % | 100 % | 94.8 % |
| **`S` (final, k = 11)** | 79.4 % | 100 % | 80.2 % |
| `S` (paper's K = 5) | 75.3 % | 87.5 % | – |

- **Test:** the final model gets all 8 cells right, like the rule. With k = 5 it misses cell 30 (`fast/good`, 434 cycles). The test set has, by construction, neither cell 3 nor cell 22, so it only contains cells that follow their protocol and cannot tell the kNN from the rule. With 8 cells, each one is worth 12.5 points, so the subsampling is the more stable estimate.
- **Subsampling:** 80.2 % for `S` against 94.8 % for the rule; only 38 % of the iterations are perfect for `S` (81 % for the rule). The spread is large (std ≈ 18 points per iteration).
- Zou et al. report 89.74 % / 89.47 %, but with different classes (temperature, EOL80), so the comparison is only indicative.

### 9.3 Misclassified cells (repeated subsampling)

- **Cell 3** (`baseline`, 394 cycles, `good`) and **cell 22** (`fast`, 340 cycles, `bad`), the two cells that contradict their protocol, are misclassified **every time**, by `S` and by the rule. 10 of the 11 nearest neighbours of cell 3 are `baseline/bad`; most neighbours of cell 22 are `fast/good`.
- The other errors of `S` are `baseline/bad` cells it calls `good` (18, 20, 19: ≥ 94 %; 7, 1, 5: 42–58 %) and one `fast/good` cell it calls `bad` (21: 72 %).
- Errors are **not** concentrated next to the cut-offs (cell 20 is 56 cycles away). They follow how a cell looks compared with the rest of its protocol.

---

## 10. Conclusions

- **The model does not beat the reference rule.** Without the protocol as an input, the kNN on the 3 shortlisted features reaches ~79–80 %, against 93–95 % for "fast → good".
- **Part of that ~80 % is still the protocol**, entering through moderate-|d| features (e.g. the shoulder, |d| = 1.7).
- **And it is optimistic:** the 3 features were selected with all 40 cells. The quality signal within a protocol is real (lithium consumed in the SEI, capacity at 3.8–4.0 V) but weak, and 36 cells are not enough to exploit it. Neither cell that contradicts its protocol (3 and 22) is ever recognized.
- **Simple models are not the bottleneck; the information is.** The protocol-free features barely separate the classes, so a more flexible model would not help.

### Data-leakage control

| Source | Risk | What was done |
|---|---|---|
| Protocol as a confounder | **Highest** | Never an input; 14 shortcuts removed; rule kept only as a reference |
| Feature selection on all 40 cells | **High** | Kept by design; stated as a limitation (the scores of `S` are optimistic) |
| Scaling | High if fitted on all data | Inside the `Pipeline`, fitted on training cells only |
| Model selection (k) | Medium | Train CV with a rule fixed beforehand |
| Test set seen in earlier versions | Medium | Stated in the notebook |
| Label cut-offs / shortcut list on all cells | Low | They use only cycle life, or only features and protocol |
| Same cell in train and test | None | Split at the cell level |

### Limitations
- 40 cells (36 labelled), one production batch: every number has wide uncertainty.
- The protocol is inferred from the current, and the aging temperature (25 °C / 45 °C in the paper) is unknown and could be confounded with it.
- The most informative part of the problem rests on two cells (3 and 22).
- Feature selection used all cells, so the model's scores are optimistic by an unknown amount.
- dQ/dV peak positions are limited by the 5 mV grid.

---

## Reference
Zou et al. (2024). *Machine learning for battery quality classification and lifetime prediction using formation data.*
