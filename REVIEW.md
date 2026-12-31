# Assessment evidence map

Page numbers refer to the printed report pages, after the cover and contents.

| Assessment item | Report | Notebook and evidence |
| --- | --- | --- |
| Dataset and environmental decision | Introduction, pp. 1, 6–7 | §2.1 identifies UCI, explains all eight inputs and both continuous outcomes, and checks the 768-row grid. Y2 is reserved for review. |
| 1. Need for explanations | p. 2 | §1.1–1.3 distinguishes the envelope driving the estimate from editable windows. |
| 1. Users and strategy | pp. 2–3 | Tables 1.1–1.2 assign the modeller, architect, owner and assessor specific actions. The regulator needs a signed calculation. |
| 1. Workflow and interface | p. 4 | Figures 1.1 and 1.2 show corrections, escalation and a worked design review. |
| 1. Trust and safety | p. 5 | A proposed pilot measures both missed errors and unjustified overrides. Rows 740 and 356 show an exaggerated saving. |
| 1. Fairness | pp. 5, 16 | Compare height error, coverage and option quality. The heating-only ranking reverses under the cooling check. Building groups cannot establish demographic fairness. |
| 1. Compliance and decision support | pp. 4–5, 19 | The assessor checks the applicable procedure and logs exceptions. Plan 626 has a preferred option and a daylight caveat. |
| 2. One deep regressor | pp. 6–8 | §§2.1–2.3 cover block splits, training-only scaling, 3,201 parameters, validation stopping and a linear comparator. |
| 2. Metrics and interpretation | pp. 9–10, 21 | §§2.4–2.5 compare MAE, RMSE, R², maximum error, paired uncertainty and twelve held-out shapes. |
| 3A. Architecture challenges | p. 11 | §3.1 relates two SiLU layers to input-dependent slopes and invalid edits. |
| 3B. Method classification | p. 11 | Table 3.1 covers scope, timing and model access for both methods. |
| 3C. Suitability | p. 11 | Table 3.2 connects grouped coalitions and finite enumeration to the physical grid. |
| 3D. Feature importance | p. 12 | §3.4.1 checks exact reconstruction and shows global and local effects, including the worst error. |
| 3D. Counterfactuals | p. 13 | §3.4.2 fixes X1–X6 and ranks three alternatives without seeing simulation outcomes. |
| 3E. Interpretation and evaluation | pp. 14–16 | §§3.5–3.9 compare removal controls, reference stability, package results and 180 choices. The stricter screens filter the same shortlist. |
| 4. Concept versus counterfactual | p. 17 | §§4.1–4.1.1 compare a paired hidden-layer direction with one concrete window edit. Sign-flip controls expose a limitation of sign alone. |
| 4. Complex interpretable models | p. 18 | §4.2 explains GAM and NAM terms and interaction limits. GNNExplainer needs a graph absent here. |
| Reproduction | pp. 20–21 | Source links, execution settings, data references and per-fold results. |

## Verification boundaries

On 30 December 2026 a fresh Colab Tesla T4 session ran all 16 code cells in order. The saved execution metadata records success for every cell. CUDA trained the network and evaluated the predictions. Section 4.1.1 intentionally copies the fitted model to CPU for the gradient check within Colab.

The final export contains 19 CSV files, ten plots, the weights and the settings. Compared with commit 6184bbb, 30 of the 31 files match byte for byte. In checkpoint_audit.csv the absolute differences in linear_shift_sd and placebo_975_sd were 1.72 × 10⁻⁹ and 1.67 × 10⁻⁹. Neither changes the rounded report values. The training cell including plotting took 1.841 seconds. The report links to the executed notebook at dcdfcd8.

Independent checks reproduced the holdout and unseen-shape metrics, reconstructed the 192 test predictions from grouped contributions, and checked all 180 alternatives and the three screening thresholds against the simulator rows.

The study uses simulated designs. Reviewer trials, certification, daylight measurements and occupied-building validation remain outside the experiment. The submission date is blank pending submission.
