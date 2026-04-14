# EV Battery Cell Quality Classification Dataset

## Overview

This dataset simulates end-of-line quality inspection data from a lithium-ion battery cell
manufacturing facility producing cylindrical cells for electric vehicle (EV) applications.

The dataset supports binary classification tasks — predicting whether a manufactured
cell is a **Pass** or **Fail** — using Logistic Regression as a baseline and Deep
Learning (Neural Network) as an enhanced model in Orange Data Mining, Python, R, or MATLAB.

The classification target (`Cell\_Quality`) was generated via a logistic probability
function driven by physically meaningful manufacturing parameters and electrochemical
measurements, creating clear improvement opportunities from Logistic Regression to
Neural Network classifiers.

\---

## Process Background

**Lithium-ion battery cell manufacturing** involves several precision stages:

1. **Electrode preparation** — mixing active material, coating onto metal foil,
drying, and calendering (compression) to target porosity
2. **Cell assembly** — winding or stacking electrodes with separator, inserting
into casing, and welding tabs
3. **Electrolyte filling** — injecting precise amounts of electrolyte under vacuum
4. **Formation cycling** — the first charge/discharge cycles that form the SEI
(Solid Electrolyte Interphase) layer; a critical quality-determining step
5. **End-of-line testing** — measuring capacity, internal resistance, coulombic
efficiency, and self-discharge before grading

Four cell chemistries are represented: **NMC811**, **NMC622**, **NCA**, and **LFP**.

\---

## Dataset Structure

|Property|Value|
|-|-|
|Number of samples|500|
|Number of variables|21|
|Target variable|`Cell\_Quality` (Pass / Fail)|
|Class distribution|\~57 % Fail, \~43 % Pass|
|Missing values|None|
|File format|CSV (.csv)|

\---

## Variable Descriptions

### Metadata

|Variable|Type|Description|
|-|-|-|
|`Sample\_ID`|Integer|Unique cell identifier (1–500)|
|`Batch`|Integer|Production batch number (1–50)|
|`Run\_No`|Integer|Run order within each batch (1–10)|
|`Cell\_Chemistry`|String|Cathode chemistry: NMC811 / NMC622 / NCA / LFP|

\---

### Manufacturing Process Parameters (Independent / Feature Variables)

|Variable|Unit|Range|Description|
|-|-|-|-|
|`Formation\_Temperature\_C`|°C|20 – 45|Ambient temperature during formation cycling|
|`Formation\_Current\_Crate`|C-rate|0.05 – 0.50|Current rate used during formation (lower = gentler SEI)|
|`Formation\_Voltage\_End\_V`|V|4.10 – 4.22|Upper cutoff voltage during formation|
|`Electrolyte\_Fill\_g`|g|1.80 – 2.20|Mass of electrolyte injected into the cell|
|`Electrode\_Thickness\_um`|µm|80 – 160|Thickness of coated electrode after calendering|
|`Calendering\_Pressure\_MPa`|MPa|50 – 200|Compression pressure applied to electrode during calendering|
|`Active\_Material\_Ratio`|–|0.88 – 0.97|Fraction of active material in electrode coating|
|`Moisture\_Content\_ppm`|ppm|5 – 120|Residual moisture inside cell before sealing (critical defect driver)|
|`Tab\_Weld\_Resistance\_mOhm`|mΩ|0.5 – 5.0|Electrical resistance at tab-to-terminal weld joint|
|`Separator\_Thickness\_um`|µm|12 – 25|Thickness of the porous polymer separator|

\---

### Electrochemical Quality Measurements (Continuous Output Variables)

|Variable|Unit|Description|
|-|-|-|
|`Nominal\_Capacity\_Ah`|Ah|Measured discharge capacity at C/5 rate after formation|
|`Internal\_Resistance\_mOhm`|mΩ|DC internal resistance measured via pulse test at 50 % SOC|
|`Coulombic\_Efficiency\_pct`|%|First-cycle coulombic efficiency (charge returned / charge input)|
|`Capacity\_Retention\_pct`|%|Retained capacity after 100 charge/discharge cycles|
|`Self\_Discharge\_pct\_month`|%/month|Capacity lost per month at rest (open circuit voltage decay)|
|`Energy\_Density\_Wh\_kg`|Wh/kg|Gravimetric energy density of the assembled cell|

\---

### Classification Target (Dependent Variable)

|Variable|Type|Classes|Description|
|-|-|-|-|
|`Cell\_Quality`|Categorical|Pass / Fail|Binary quality label derived from logistic model|

A cell is labelled **Pass** when logistic probability ≥ 0.50 under:

```
log-odds(Pass) =  0.30
    − 2.20 × z(Moisture\_Content\_ppm)
    − 1.80 × z(Internal\_Resistance\_mOhm)
    + 2.00 × z(Capacity\_Retention\_pct)
    + 1.20 × z(Coulombic\_Efficiency\_pct)
    − 1.00 × z(Self\_Discharge\_pct\_month)
    − 0.80 × z(Tab\_Weld\_Resistance\_mOhm)
    + ε    \[Gaussian noise, σ = 0.7]

where z(x) = standardised score of variable x.
```

**Physical interpretation of defect drivers:**

|Driver|Effect|Physical Mechanism|
|-|-|-|
|↑ Moisture (ppm)|→ Fail|Reacts with electrolyte to produce HF, causing SEI damage and gassing|
|↑ Internal Resistance|→ Fail|Poor tab welds or electrode contact → heat generation → degradation|
|↓ Capacity Retention|→ Fail|Irreversible lithium loss during cycling → shortened lifespan|
|↓ Coulombic Efficiency|→ Fail|Excess electrolyte decomposition on first cycle → capacity fade|
|↑ Self-Discharge|→ Fail|Internal micro-shorts or impurities causing passive discharge|
|↑ Tab Weld Resistance|→ Fail|High contact resistance → localised heating → thermal risk|

\---

## Recommended Orange Data Mining Workflow

```
CSV File Reader
      │
      ▼
Select Columns          ← remove Sample\_ID, Batch, Run\_No from features
      │
      ▼
Preprocess              ← Normalize (Z-score) all numeric features
      │
      ├────────────────────────────────────────┐
      ▼                                        ▼
Logistic Regression                      Neural Network
  (Baseline)                       (Layers: 128 → 64 → 32)
      │                                        │
      └──────────────────┬─────────────────────┘
                         ▼
                   Test \& Score
              (10-fold Cross-Validation)
                  CA | AUC | F1 | MCC
                         │
               ┌─────────┴──────────┐
               ▼                    ▼
         ROC Analysis         Confusion Matrix
               │
               ▼
         Calibration Plot
```

### Suggested Orange Widgets

|Step|Widget|
|-|-|
|Load data|CSV File Reader|
|Explore data|Data Table, Distributions|
|Feature correlations|Heat Map, Rank (Feature Selection)|
|Remove ID columns|Select Columns|
|Normalise features|Preprocess|
|Baseline classifier|Logistic Regression|
|Enhanced classifier|Neural Network|
|Evaluate both|Test and Score|
|Visualise performance|ROC Analysis|
|Error breakdown|Confusion Matrix|
|Prediction inspection|Predictions|

\---

## Expected Performance (Indicative)

|Model|Expected Accuracy|Expected AUC|
|-|-|-|
|Logistic Regression|74 – 82 %|0.80 – 0.87|
|Neural Network|85 – 93 %|0.90 – 0.97|

The Neural Network advantage comes from capturing:

* Non-linear interactions between **moisture × internal resistance** (compounding degradation)
* The threshold effect of **tab weld resistance** at specific impedance levels
* Chemistry-specific (NMC811 vs LFP) sensitivity to formation parameters
* Combined effect of **capacity retention × self-discharge** on long-term cell viability

\---

## Logistic Regression Equation (General Form)

```
P(Cell\_Quality = Pass) =
    1 / (1 + exp(−(β₀ + β₁·Moisture + β₂·InternalResistance
                  + β₃·CapacityRetention + β₄·CoulombicEfficiency
                  + β₅·SelfDischarge + β₆·TabWeldResistance + ...)))
```

\---

## Applications

* EV battery manufacturing quality control
* End-of-line pass/fail classification
* Defect root-cause analysis in cell production
* Predictive quality systems in gigafactory environments
* Smart manufacturing and Industry 4.0 research
* Comparing logistic regression and deep learning on electrochemical data
* Academic assignments in manufacturing analytics and data science

\---

## Software Compatibility

|Software|Notes|
|-|-|
|Orange Data Mining|Native CSV import; Logistic Regression + Neural Network widgets|
|Python|pandas, scikit-learn, TensorFlow / Keras|
|R|`glm()`, `nnet`, `keras`|
|MATLAB|Classification Learner App|
|Minitab|Binary Logistic Regression|

\---

## Dataset Generation Details

|Property|Value|
|-|-|
|Dataset type|Synthetic (physics-informed simulation)|
|Random seed|13|
|Generator|Python 3 / NumPy|
|Noise model|Gaussian additive noise (ε)|
|Class balance|\~57 % Fail / \~43 % Pass|
|Domain|EV Lithium-ion Battery Cell Manufacturing|

\---

## Suggested deep learning approach in fine-tuning the model (sequence)

## &#x20;

1. Step 1 → Normalise features (Z-score)
2. Step 2 → Try layers: 100,50 with ReLU + Adam
3. Step 3 → Switch solver to L-BFGS — compare AUC
4. Step 4 → Increase layers to 100,50,25 — check if AUC improves
5. Step 5 → Tune Alpha: try 0.001, 0.01
6. Step 6 → Increase Max Iterations to 500
7. Step 7 → Pick the best combo and lock it in

