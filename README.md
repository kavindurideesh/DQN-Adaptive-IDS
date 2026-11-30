# Adaptive Network Intrusion Detection with Deep Q-Learning

A reproducible research project comparing a Deep Q-Network (DQN) based adaptive Network Intrusion Detection System (NIDS) with conventional machine-learning baselines on **NSL-KDD** and **CICIDS2017**.

## Method Overview

- Baseline models: Random Forest, XGBoost, Decision Tree, Gaussian Naive Bayes, MLP, and RBF-SVM
- Adaptive model: PyTorch DQN with epsilon-greedy exploration, experience replay, and a target network
- Optional variants: Double DQN and Dueling DQN
- Evaluation: 5-fold stratified cross-validation for tuning, repeated seeded runs, and held-out test evaluation
- Adaptivity: online adaptation experiments for zero-day attack classes
- Metrics: accuracy, macro/weighted precision and recall, F1, false-positive rate, false-negative rate, timing, and paired statistical tests

## Repository Structure

```text
.
├── Baselines_Full.ipynb       # Baseline preprocessing, tuning, training, and evaluation
├── DQN_Adaptive_NIDS.ipynb    # DQN training, adaptation, and comparative analysis
├── dataset/
│   ├── nsl-kdd/               # NSL-KDD training and test files
│   └── cic-ids-2017/          # CICIDS2017 CSV files
├── results/                   # Generated tables and experiment outputs
├── requirements.txt
└── README.md
```

## Environment Setup

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

## Reproducing the Experiments

1. Open `Baselines_Full.ipynb`.
2. Set `QUICK`, `SEEDS`, `CIC_FRAC`, and sampling parameters consistently with the intended experiment.
3. Run all baseline cells first. This creates seeded result files and aggregate tables in `results/`.
4. Open `DQN_Adaptive_NIDS.ipynb` and keep `QUICK`, `SEEDS`, and `CIC_FRAC` identical to the baseline run.
5. Run all cells to train/evaluate the DQN and perform comparative and adaptation analyses.

For a quick smoke test, set `QUICK = True` in both notebooks. The full configuration uses 10 seeds and substantially larger datasets, so runtime and memory requirements will be much higher.

> Run the notebooks from the repository root. The configured relative paths (`dataset/`, `results/`) assume this working directory.

## Dataset Setup

### NSL-KDD

Place the NSL-KDD files under `dataset/nsl-kdd/`. The project expects KDDTrain and KDDTest text/ARFF files.

### CICIDS2017

Place the CICIDS2017 Machine Learning CSV files under `dataset/cic-ids-2017/`.

The raw dataset files are not guaranteed to be redistributable; verify and follow the licensing/usage terms provided by the original dataset publishers before redistribution.

## Results

Generated files are stored in `results/`, including:

- Baseline and DQN cross-validation/tuning summaries
- Seed-level and aggregate comparisons
- Per-class recall
- Paired statistical tests
- Zero-day adaptation comparisons and controls
- Real-time feasibility measurements
- Thesis-ready summary tables

## Reproducibility Notes

- Use fixed seeds for each experimental run.
- Keep the same dataset fractions and seed configuration across baseline and DQN notebooks.
- Store final package versions in a pinned environment for publication.
- The held-out test set must be evaluated only after model selection is complete.
- GPU acceleration is optional; enable it only for supported XGBoost builds.

## Citation

If this repository supports an academic publication, add the title, authors, venue, DOI, and BibTeX citation here before release.

## License

Choose and add a license (for example, MIT or Apache-2.0) before publishing the repository. Dataset and third-party package licenses remain separate.
