# W-Interp for Deep kNN (anonymous code for review)

Notebook: `D_kNNs_Paper_Implementation___Enhancements.ipynb`
Reproduces all tables of the paper (5 seeds: 0-4). It was run on Google Colab (T4 GPU).

## Run order
Execute the cells top to bottom (Parts 1-6). Per-seed results are cached;
`SAVE_DIR` in the setup cell points to the cache folder (change it to a local path).
Attacks: FGSM, BIM, PGD, AutoAttack (standard), CW-L2, all crafted on the DNN.

## Saved results
`results/*.csv`: mean/std/min/max/95% CI over 5 seeds for every table
(including AutoAttack accuracy for all methods, `part4_methods_*`, `part4_pareto_*`, `part4_ablation_*`).
