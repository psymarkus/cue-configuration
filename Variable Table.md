# Variable Table — Cue Configuration Model

> **Analyst:** Markus Gödker  
> **Date:** 2026-12-02
> **Purpose:** Lists all concepts from the VAST display (Element Table) that are **not** higher-order concepts (HOCs), with their scale level, possible range of values, and semantic anchors. Higher-order concepts (e.g., diagnostic performance as a composite of multiple phases) are excluded because they are not reducible to a single metric.  
> **Derived from:** Schönbrodt's FOMO-Psy formalization step 7; VAST coefficient conventions (Leising et al., 2023).

---

## 1. Exogenous (Input) Variables

These are the primitive variables — the ones directly manipulable or measurable in an experimental design.

| Label | Name                | ID  | Concept Type      | Scale  | Range                                                                                                                         | Semantic Anchors                    | Default Coefficient                            | Notes |
| ----- | ------------------- | --- | ----------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ---------------------------------------------- | ----- |
| S     | Prominence          | E1  | Continuous metric | [0, 1] | 0 = Completely indistinguishable from background; 1 = Maximally prominent (e.g., full contrast, largest size, highest motion) | *c* = +1 (default positive)         | Bottom-up; independent of cue content          |       |
| F     | Access Effort       | E2  | Continuous metric | [0, 1] | 0 = Zero cost (instant access); 1 = Maximum cost (maximal spatial/navigational/interface distance)                            | *c* = −1 (negative effect on A)     | Inverted: higher effort reduces attention      |       |
| E     | Expectancy          | E3  | Continuous metric | [0, 1] | 0 = No expectation the cue is relevant; 1 = Maximum expectation (e.g., explicit instruction, strong prior belief)             | *c* = +1 (default positive)         | Top-down; indexed by learner *j* and cue *i*   |       |
| V     | Perceived Value     | E4  | Continuous metric | [0, 1] | 0 = Completely useless for decision; 1 = Maximally useful / decisive for decision                                             | *c* = +1 (default positive)         | Subjective; indexed by learner *j* and cue *i* |       |
| Q     | Ecological Validity | E5  | Continuous metric | [0, 1] | 0 = No predictive relationship to criterion (r = 0); 1 = Perfect predictor (r = 1.0)                                          | *c* = +1 (default positive)         | Objective; environment-defined                 |       |
| N     | Number of Cues      | E6  | Discrete (count)  | [1, ∞) | 1 = Single cue; higher = more cues/distractors in the environment                                                             | *c* = −1 (negative effect on M_eff) | Case-level; not indexed by cue                 |       |

---

## 2. Endogenous (Computed) Variables

These are derived variables — functions of exogenous variables and other endogenous variables.

| ID | Variable | Name | Formula / Functional Form | Scale | Range | Semantic Anchors | Derived From |
|----|----------|------|--------------------------|-------|-------|-----------------|-------------|
| A | Attention Allocation | E7 | Softmax: A_i = exp(α_S·S_i − α_F·F_i + α_E·E_i) / Σ_j exp(α_S·S_j − α_F·F_j + α_E·E_j) | Continuous | [0, 1]; Σ_i A_i = 1 | 0 = No attention allocated; 1 = All attention to single cue | S, F, E (exogenous); α_S, α_F, α_E (parameters) |
| W | Cue Weight | E8 | Multiplicative: W_i = A_i × V_i | Continuous | [0, 1] | 0 = No influence on decision; 1 = Maximum influence | A, V (endogenous + exogenous) |
| M | Valid Information Uptake (Σ) | E9 | Summation: M = Σ_i W_i × Q_i | Continuous | [0, N] | 0 = No valid information used; max = Σ_i 1 (all cues maximally weighted and valid) | W, Q (endogenous + exogenous) |
| M_eff | Load-Adjusted Information Uptake | E10 | Ratio: M_eff = M / (1 + γ · N) | Continuous | [0, ∞); practically [0, 1] | 0 = No effective information; higher = better; asymptotes at 1/γ as N → 0 | M, N (endogenous + exogenous); γ (parameter) |
| P | Diagnostic Performance | E11 | Exponential: P_correct = 1 − exp(−λ · M_eff) | Continuous | [0, 1] | 0 = Chance performance; 1 = Perfect diagnostic accuracy | M_eff (endogenous); λ (parameter) |

---

## 3. Free Parameters (Bending / Shape Parameters)

These are not variables per se, but parameters that can "bend" the functions. They are not reducible to a single measured quantity in the theory but may be empirically estimated or set by convention.

| Parameter | Name | Role | Plausible Range | Semantic Anchors |
|-----------|------|------|----------------|-----------------|
| α_S | Attention–Prominence sensitivity | Controls how strongly prominence drives attention allocation | [0, ∞) | 0 = Prominence irrelevant to attention; higher = more responsive |
| α_F | Attention–Effort sensitivity | Controls how strongly access effort reduces attention allocation | [0, ∞) | 0 = Effort irrelevant; higher = more deterred by cost |
| α_E | Attention–Expectancy sensitivity | Controls how strongly expectancy drives attention allocation | [0, ∞) | 0 = Expectancy irrelevant; higher = more guided by priors |
| γ | Cognitive-load decay rate | Controls how strongly the number of cues reduces effective information uptake | [0, ∞) | 0 = No load effect; higher = steep decline in M_eff as N increases |
| λ | Performance–Information rate | Controls the steepness of the P_correct vs. M_eff curve | [0, ∞) | 0 = No information improves performance; higher = steeper learning curve |

---

## 4. Scale Justification

| Principle | Application |
|-----------|------------|
| **Normalization** | All continuous variables are normalized to [0, 1] following VAST convention (Leising et al., 2023, §Relationship Strength). This enables comparison across constructs with different operationalizations. |
| **Range justification** | [0, 1] is justified because each construct has a natural 0 (absent / minimum) and 1 (maximum / ideal) anchor point (see semantic anchors above). |
| **Discrete vs. continuous** | N (Number of Cues) is discrete by nature (count of cues), but the model treats it as continuous in the denominator for mathematical convenience. |
| **Higher-order exclusion** | Diagnostic performance (P) as a composite outcome is included because it is a single scalar metric (probability). Other HOCs (e.g., the full "Cue Configuration" as a latent construct) are excluded. |

---
