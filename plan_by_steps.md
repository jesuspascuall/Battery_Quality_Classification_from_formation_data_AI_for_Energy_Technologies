# Step-by-step plan: Exercise 1, Battery Quality Classification

**Assignment goal:** predict the cycle-life category of each cell (`good`/A or `bad`/B) using only formation data. We derive the features and the labels ourselves.

**How we work:** one step at a time. At the end of each step I show you the result, you decide the items under "Your call", and I don't move on until you give the OK. Every recommendation is only a proposal.

**Progress**

- [x] Step 0. Setup (`notebooks/exercise1.ipynb`)
- [x] Step 1. Data understanding and EDA
- [x] Step 2. Labels (global 45/10/45; per-protocol labels discarded; "fast → good" rule kept only as a reference)
- [x] Step 3. Feature extraction (first charge + diagnostic cycle only; 49 features, 14 protocol shortcuts excluded from models; new figures 3.1, 3.4–3.6)
- [x] Step 4. Feature justification and selection (on all 40 cells; shortlist: `diff_dis_shoulder_3.8V`, `vtime_diagdis_3.8_4.0`, `cap_CE_form`)
- [x] Step 5. Split and first model (kNN; test = 20 %, seed 42, stratified by protocol × label)
- [x] Step 6. Cross-validation and model comparison (sets S, S-fold, A + PCA(2); no protocol input)
- [x] Step 7. Final evaluation and errors (final: A + PCA(2), k = 11)
- [x] Step 8. Discussion and interpretation (draft in the notebook, to review)
- [x] Step 9. Deliverable (checklist at the end of the notebook)

---

## What we already know about the data

Checked with a first inspection of the files. None of this is implemented yet.

| Fact | Detail |
|---|---|
| Size | 86,222 rows, 40 cells, about 2,100-2,200 rows per cell, no missing values or duplicates |
| Structure | **A single sheet with a `cell_id` column**, although the assignment says "one sheet per cell" |
| File join | The `cell_id` values in `Dataset.xlsx` and `CycleOfLife.xlsx` match |
| Cycle life | Between 221 and 483 cycles, mean 372.6 |
| Cut-offs | 45th percentile = 359.45 and 55th percentile = 383.45, giving 18 `bad`, 4 excluded and 18 `good` |
| Excluded cells | 6, 14, 24 and 35 |
| Sampling | Irregular: median 60 s, with 59 gaps longer than 1 h (the largest, 24 h) |
| Environment | Python 3.13 with pandas, scikit-learn, scipy and matplotlib. `jupyter` and `seaborn` are missing |

### Two protocols in the data

Based on the currents and cycles, the groups match those in the Zou et al. paper. This is our own inference, because the dataset has no protocol column.

| | Cells 1-20 (baseline, C/10) | Cells 21-40 (fast, C/5) |
|---|---|---|
| Charge current | 0.28 A | 2.8 A at first, then 0.56 A |
| Cycles recorded | 0 to 2 | 0 to 6 or 7 |
| Diagnostic cycle | Cycle 2, steps 10-13 | Cycle 6, steps 11-14 |
| Mean life | 330 cycles | 415 cycles |

Cycle and step numbers **do not mean the same thing** in the two groups, so we have to align by process phase. The diagnostic cycle is the only directly comparable part.

### ⚠️ The main risk: the protocol almost determines the label

| | `bad` | excluded | `good` |
|---|---|---|---|
| Cells 1-20 | 17 | 2 | 1 (cell 3) |
| Cells 21-40 | 1 (cell 22) | 2 | 17 |

- **A trivial rule scores 94.4 %:** "if fast, then `good`" correctly classifies 34 of 36 cells without learning anything about quality.
- **High accuracy proves nothing on its own:** any model may simply be detecting the protocol. That rule is the baseline to compare against and discuss.
- **We cannot evaluate within each protocol with these labels:** each group has only one cell of the minority class.
- **Temperature is missing:** the paper ages cells at 25 °C and 45 °C, but that information is not in the files. It is another possible cause of cycle-life variation that we cannot control.

---

## Step 0. Setup

**I do:** create the project structure and install whatever you choose.

**I show you:** the folders created and a working data load.

**Your call:**
1. **Working format.** I recommend a notebook, because it keeps code, figures and discussion together, although `jupyter` needs to be installed. The alternative is `.py` scripts plus a report.
2. **Deliverable format.** The assignment doesn't specify it: notebook, PDF report, presentation? Worth confirming if the course states it elsewhere.
3. **Language** of the deliverable. I recommend English, like the course material.

---

## Step 1. Data understanding and EDA

*Assignment: "Data Understanding".*

**I do:**
- Explain each variable and the inconsistencies between the assignment and the data.
- Plot voltage and current vs time, with one cell from each protocol.
- Plot the cycle-life distribution, overall and by protocol.
- Review time gaps and odd cells, such as cell 9 (221 cycles, the shortest life).

**I show you:** the figures, a phase table per protocol and the relevant variables.

**Your call:**
- Whether the mapping of steps to phases (charge, CV, rest, discharge, diagnostic) looks right.
- What to do with cell 9. I recommend keeping it, since nothing suggests a measurement error, and watching its influence.

---

## Step 2. Labels

*Assignment: section 3.*

**I do:** compute the distribution cut-offs, assign `good` = class A and `bad` = class B, exclude the middle 10 % and check that 18/18 remain.

**I show you:** the histogram with the cut-offs, the label table and the cross-tab with the protocol.

**Your call:**
- **Global or per-protocol cut-offs.** I recommend global as the main analysis, because that is what the assignment asks for. Optionally, add per-protocol cut-offs only as a sensitivity analysis, since they would show whether there is signal beyond the protocol.

---

## Step 3. Feature extraction

*Assignment: section 4. Only formation data is used.*

The whole dataset is formation data (maximum cycle 7), so the real decision is which phases to use.

| Family | Examples | Strongly protocol-dependent? |
|---|---|---|
| Time in voltage ranges | Time above 3.9 V, between 3.9 and 4.0 V (FA75 and FA73 in the paper) | Yes |
| Signal statistics | Mean, variance and extremes of voltage and current | Yes |
| Capacity and energy | First charge and discharge, final capacity, consumed lithium, efficiency | Partly |
| Charge/discharge asymmetry | Capacity or energy ratio | Partly |
| Rest and relaxation | Voltage at 1/10/60 s and drop during the 6 h rest | Little, it is the same diagnostic |
| Differentials | dQ/dV and dE/dV peaks in the diagnostic | Little, it is the same diagnostic |

**Technical criteria:**
- Compute times by integrating `dt`, not by counting rows, because sampling is irregular.
- Handle long gaps so they are not counted as time in a voltage range.
- Don't use `cell_id` or the number of rows as features.
- Compute dQ/dV and dE/dV with smoothing and check the peaks in a figure.

**I show you:** the cell × features table, checks that there are no empty values, and example figures.

**Your call:**
- **Which families to include.**
- **Which sets to compare.** I recommend three: A, all features; B, only the diagnostic cycle, less tied to the protocol; C, the protocol as the only feature (the baseline).

---

## Step 4. Feature justification and selection

*Assignment: feature "Justification" and "Interpretation"; the paper's method.*

**I do:**
- Compute the Pearson correlation and its p-value with cycle life, as in the paper.
- Repeat it **within each protocol**, which is the most direct test of real signal, using continuous cycle life.
- Look at redundancy between features and the variance explained by PCA.
- Give a physical interpretation of the best features (SEI, lithium consumption, relaxation).

**I show you:** the heatmap, scatter plots colored by protocol, and a shortlist of candidates.

**Your call:**
- **Which features make the final list.**
- **Selection, PCA or both.** I recommend filter + PCA to 2 components, like the paper, compared with no PCA.

> At this step the selection is exploratory. For evaluation, it is repeated inside each fold (see step 6) to avoid data leakage.

---

## Step 5. Split and first model (kNN)

*Assignment: section 5; cell-level split.*

**I do:**
- Split train and test **at the cell level**, stratified by class.
- Build a `Pipeline` with scaling, selection or PCA, and kNN.
- Train and give a first reading, without using the test set to tune anything.

**I show you:** which cells fall into each set, with their protocol, and the train and validation accuracy.

**Your call:**
- **Test size.** I recommend 20 %, about 8 cells. With so few, each cell is worth 12.5 accuracy points, so the result relies mostly on cross-validation.
- **Seed** for the split, fixed before seeing results.

---

## Step 6. Cross-validation and model comparison

*Assignment: "Cross-validation results"; question "are simple models enough?".*

**I do:**
- Validate with repeated stratified k-fold within the training set, with all preprocessing inside the pipeline.
- Tune kNN's `k` (the paper uses K = 5) and compare with 1 or 2 simple models.
- Compare each feature set with the protocol-only baseline.

**I show you:** a table with the mean and standard deviation per model and set, plus the accuracy curve as a function of `k`.

**Your call:**
- **Models to compare.** I recommend kNN, regularized logistic regression and linear SVM.
- **Final model and set**, before opening the test set.

---

## Step 7. Final evaluation and errors

*Assignment: "Accuracy", "Confusion matrix", "Interpretation of misclassifications".*

**I do:**
- Evaluate **only once** on the test set: accuracy and confusion matrix.
- Repeat random cell subsampling, as in the paper (4 test cells per iteration), to check stability.
- Review each misclassified cell: cycle life, distance to the cut-offs and protocol.
- Pay special attention to cells 3 and 22, the only ones that contradict their protocol.

**I show you:** the confusion matrix, the comparison with the baseline and with the paper (89.74 % and 89.47 %), and the error table.

**Your call:** how you read the results and which errors are worth highlighting. If anything forces us to go back, the test set is no longer clean and the report must say so.

> The comparison with the paper is only indicative: there, classification is by temperature and with different classes (EOL80).

---

## Step 8. Discussion and interpretation

*Assignment: section 6 and the research questions in the slides.*

**I draft** the following points and we review them together:

- **Overfitting:** gap between train and validation, number of features vs 36 cells, effect of `k`.
- **Data leakage:**
  - Label cut-offs computed using all cells.
  - Scaling and selection, which must be fitted on train only.
  - Protocol as a confounding variable.
  - Model selection on the same data.
- **Can quality be classified reliably from formation data?**
- **How does the formation protocol influence the result?**
- **Are simple models enough?**
- **Physics:** what the best features mean.
- **Limitations:** few cells, unknown temperature, a single production batch.

**Your call:** the final conclusions and the main message. The reasoning must be yours, because that is what you will be assessed on.

---

## Step 9. Deliverable

**I do:** clean up and re-run everything from scratch to confirm it is reproducible, and assemble the document in the chosen format, citing Zou et al. (2024).

**I show you:** the complete deliverable, with a checklist of what the assignment asks for and where it is covered.

| Assignment requirement | Where it is covered |
|---|---|
| Structure and variables, EDA | Step 1 |
| Derived labels (45/10/45) | Step 2 |
| Extracted features | Step 3 |
| Justification and physical interpretation | Step 4 |
| Cell-level train/test split | Step 5 |
| Trained model | Steps 5 and 6 |
| Cross-validation | Step 6 |
| Accuracy and confusion matrix | Step 7 |
| Error interpretation | Step 7 |
| Overfitting and data leakage | Step 8 |
| Research questions | Step 8 |

**Your call:** the final version and any last-minute changes.

> **Optional reading:** the additional papers (Weng 2021, Zhang 2022, Li 2021) are not in the folder. Only Zou et al. is required; if you want to cite the others, you'll need to provide them.
