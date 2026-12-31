# WQF7009 · Alternative Assessment

[**Open synced notebook in Colab**](https://colab.research.google.com/drive/1vrXDKvXodB8OAv8imPyW9GoRjmjaymTE) · [View on GitHub](WQF7009_AA.ipynb) · [Open GitHub snapshot in Colab](https://colab.research.google.com/github/wang03-git/WQF7009_AA/blob/main/WQF7009_AA.ipynb)

## Final Colab run

[Executed notebook](https://github.com/wang03-git/WQF7009_AA/blob/dcdfcd85dfaeac045c116c689e539db93b5d94fe/WQF7009_AA.ipynb) · 30 December 2026 · Tesla T4 · CUDA 13.0 · 16 of 16 code cells completed in order. The full run reproduced all 768 predictions and all seven package scores.

## Report and evidence

[Report PDF](report/WANG_TAOWEN_WQF7009_AA_Report.pdf) · [Editable Word file](report/WANG_TAOWEN_WQF7009_AA_Report.docx) · [Assessment evidence map](REVIEW.md) · [Download results](experiments/WQF7009_AA_reviewed.zip)

- [Dataset](dataset) contains the UCI workbook and original archive. See [credit, licence and hashes](dataset/SOURCE.txt).
- [Colab T4 outputs](experiments/t4) include the model, preprocessing settings, ten plots and seventeen tables. [Earlier exports](experiments/history) preserve the three original runs.
- [Colab checkpoint and subgroup checks](experiments/review) cover hidden activations, group error scaling and the height audit. Notebook §4.1.1 uses a CPU copy of the CUDA-trained model in the same session. The combined results ZIP includes both sets of tables.
- See [verification notes](REVIEW.md#verification-boundaries) for the difference between the saved GPU outputs and the subsequent CPU run.

## Working notebook

Use the original **WQF7009_AA/WQF7009_AA.ipynb** in Google Drive for automatic sync. The GitHub snapshot is for inspection. Saving a separate copy creates a different file outside the sync.

1. Edit and save the tracked notebook on the Mac. Wait for a successful sync before switching editors. Reopen the Drive notebook if Colab was already open.
2. In Colab choose **Runtime → Change runtime type → GPU** and choose **Run all**. Save changes with **File → Save**. Wait for the Mac to sync before resuming local work.
3. Only the named notebook, including saved cell outputs, is automatically committed to main. Keep private data, credentials, model weights and large outputs outside it. The notebook downloads the original workbook from UCI and checks its SHA-256 digest.

## Mac sync

The Mac checks every minute while logged in, awake and online. Check the latest result with `cat ~/.local/share/wqf7009-aa/status`. If two versions change independently, save a backup of each and reconcile the differences before continuing. Avoid concurrent edits, staged changes and renaming or duplicating the file. The size limit is 50 MiB.

Pause with `launchctl bootout gui/$(id -u)/local.wqf7009.aa`. Resume with `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.wqf7009.aa.plist`. The agent and account credentials stay on the original Mac.

## Heating load and window design

[UCI Energy Efficiency](https://doi.org/10.24432/C51307) · Tsanas and Xifara (2012) · CC BY 4.0

One PyTorch MLP predicts heating load (Y1). The test set holds out 12 shape–orientation combinations with 16 layouts each. The notebook explains the frozen model with exact grouped Shapley values and searches the design grid for alternatives that preserve geometry and orientation. Cooling load (Y2) is reserved for a trade-off audit.

On a Colab Tesla T4, the selected checkpoint at epoch 91 achieved test MAE 1.788, RMSE 2.654 and R² 0.931. Of 180 shortlisted alternatives, 176 met the 5% reduction in the underlying simulations. These figures describe the simulated design grid only.

## Extended validation

Holding out one shape at a time increases pooled MLP MAE to 4.333 compared with 3.093 for Ridge. Use the MLP for comparisons within familiar geometries and re-simulate unfamiliar shapes. Across 100 training-background resamples, the envelope ranks first every time. Of 180 suggestions, 165 meet the heating target without increasing simulated cooling. All 60 original plans retain a choice at the 5% margin.

The last cell requests a download of **WQF7009_AA_benchmarks.zip** (published as **WQF7009_AA_reviewed.zip**). If blocked, download it from Colab’s Files pane. It contains ten figures, nineteen CSV tables, model weights and preprocessing settings. See unseen_summary.csv, reference_stability.csv and policy_sensitivity.csv for the additional tests.


## Direct package benchmarks

Sections 3.8 and 3.9 run BEExAI 0.0.6 and [XAIB 0.4.0](https://github.com/oxid15/xai-benchmark/tree/e5770ca244b0f0ee5cc941e1086b3ff22a3a5d28) on 192 held-out explanations. The notebook installs the metric dependencies and checks the scores against independent calculations. See package_metrics.csv for seven rows including the self-comparison. XAIB normalises a single batch before Gini scoring. Its disagreement helper computes Euclidean distance per row. Counterfactual performance remains a separate simulation audit.
