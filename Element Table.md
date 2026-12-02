# Element Table — Cue Configuration Model

> **Creator:** Markus Gödker  
> **Date:** 2026-12-02
> **Scope:** Single-diagnostic-decision context; no feedback loops, no iterative hypothesis testing, no cue interrelations. Model predicts diagnostic performance, not learning.  
> **Literature base:** Machts et al. (2024); Wickens et al. (2015); Fischer et al. (2022); Leising et al. (2023)

---

## 1. Element Concepts Definitions

Elements are the constructs that appear in the VAST display. Each element has a unique ID, an abstract label, a natural-language name, a definition, its level (case-level or cue-level), its directional origin (bottom-up or top-down), and the literature it derives from.

| ID  | Label | Name                               | Definition                                                                                                                                                                 | Level              | Origin                | Literature Source                                                               |
| --- | ----- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | --------------------- | ------------------------------------------------------------------------------- |
| E1  | S     | Prominence                         | The degree to which a cue stands out perceptually relative to its context and automatically attracts attention, independent of the number or content of other information. | Cue                | Bottom-up             | Wickens et al. (2015) — Salience; Machts et al. (2024) — Prominence             |
| E2  | F     | Access Effort                      | The cognitive and/or physical cost required to attend to and process a cue.                                                                                                | Cue                | Bottom-up             | Wickens et al. (2015) — Effort; Machts et al. (2024) — Access                   |
| E3  | E     | Expectancy                         | The learner's (j) prior belief that a cue (i) contains task-relevant information, guiding top-down attention allocation.                                                   | Cue (indexed by j) | Top-down              | Wickens et al. (2015) — Expectancy; Machts et al. (2024) — Salience             |
| E4  | V     | Perceived Value                    | The learner's (j) subjective usefulness assigned to a cue (i) after it is attended, reflecting how strongly it is used for the decision.                                   | Cue (indexed by j) | Top-down              | Wickens et al. (2015) — Value; Fischer et al. (2022)                            |
| E5  | Q     | Ecological Validity                | The objective statistical relationship (predictive validity) between a cue and the diagnostic criterion in the environment.                                                | Cue                | Bottom-up             | Brunswik's Lens Model (1952); Machts et al. (2024) — Clarity                    |
| E6  | N     | Number of Cues                     | The total amount of information (cue) available in the environment; represents overall task complexity and cognitive load.                                                 | Case               | Bottom-up             | Machts et al. (2024) — Simplicity; Fischer et al. (2022) — Complexity Scaffolds |
| E7  | A     | Attention Allocation               | The proportion of attentional resources directed to a cue, computed as a softmax of prominence, access effort, and expectancy across all available cues.                   | Cue                | Computed (endogenous) | —                                                                               |
| E8  | W     | Cue Weight                         | The extent to which a cue influences the diagnostic decision, computed as the product of attention allocated to the cue and its perceived value.                           | Cue                | Computed (endogenous) | Brunswik's Lens Model (1952); Machts et al. (2024)                              |
| E9  | M     | Valid Information Uptake (Σ)       | The total amount of ecologically valid information used, computed as the sum of cue weights multiplied by their ecological validities.                                     | Case               | Computed (endogenous) | Brunswik's Lens Model (1952)                                                    |
| E10 | M_eff | Load-Adjusted Information Uptake   | The cognitive-load-adjusted effective information uptake, computed as valid information uptake divided by a function of the number of cues.                                | Case               | Computed (endogenous) | —                                                                               |
| E11 | P     | Diagnostic Performance (P_correct) | The probability of a correct diagnostic decision, computed as a monotonic increasing function of load-adjusted information uptake.                                         | Case               | Computed (endogenous) | — (model construct)                                                             |

---

## 2. Synonyms & Alternative Terminology

| Label                   | Synonyms in Literature                                                                | Notes                                                    |
| ----------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| S (Prominence)          | Salience (Wickens 2015), Prominence (Machts et al. 2024)                              | Visual/physical salience — size, color, contrast, motion |
| F (Access Effort)       | Ease of Access (reversed), Effort (Wickens 2015), Access (Machts et al. 2024)         | Inverse relationship: high effort → low accessibility    |
| E (Expectancy)          | Expectancy (Wickens 2015), Prior belief                                               | Top-down hypothesis-driven factor                        |
| V (Perceived Value)     | Value (Wickens 2015), Usefulness, Relevance                                           | Subjective weighting after comprehension                 |
| Q (Ecological Validity) | Clarity (Machts et al. 2024), Cue validity (Brunswik)                                 | Objective, environment-defined                           |
| N (Number of Cues)      | Simplicity (Machts et al. 2024), Information amount (Fischer et al. 2022), Complexity | Inverse of simplicity                                    |
