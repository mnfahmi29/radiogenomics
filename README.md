**⚠️⚠️Desclaimer: due to my new step in Github, I will post my code as soon as possible⚠️⚠️**
# 🧬 Radiogenomics Pipeline (Python)

**A reproducible end-to-end pipeline for radiomics and genomics integration**, designed for neuro-oncology and translational imaging research.

This repository provides a **modular, transparent, and extensible** workflow to:

* preprocess medical images,
* extract radiomics features,
* ingest and preprocess genomics / molecular data,
* fuse multimodal features at the patient level,
* train and evaluate baseline machine-learning models.

> **Philosophy:**
> *Images → structured features → modality fusion → interpretable modeling*
> (no end-to-end black-box shortcuts)

---

## 📌 Project Scope

This repository is intended for:

* **Radiomics-only** studies (baseline)
* **Radiogenomics** studies (radiomics × genomics × clinical)
* Educational / workshop pipelines
* Paper-grade reproducible experiments

**Not included**

* Raw data (kept outside Git)
* End-to-end deep learning on images
* Clinical decision support systems

---

## 🧠 Supported Modalities

### Imaging

* NIfTI / DICOM (converted)
* Binary or multi-label masks
* Typical neuro-oncology workflows (bias correction, skull stripping, resampling)

### Radiomics

* PyRadiomics (first-order, shape, texture)
* YAML-based configuration
* Deterministic feature extraction

### Genomics / Molecular

* Tabular genomics (CSV / TSV / Excel)
* Molecular markers (e.g. **IDH**, **MGMT**, CNV-derived features)
* Expression / variant-derived features (extensible)

---

## 📂 Repository Structure

```
radiogenomics-python/
├─ README.md
├─ requirements.txt
├─ pyproject.toml
├─ .gitignore
├─ configs/
│  └─ pyradiomics.yaml
├─ data/
│  ├─ raw/
│  │  └─ README.md
│  └─ processed/
├─ notebooks/
│  └─ 00_original/
│     └─ radiomics_2.ipynb
├─ src/
│  └─ radiogenomics/
│     ├─ io/
│     ├─ preprocess/
│     ├─ radiomics/
│     ├─ genomics/
│     ├─ fusion/
│     ├─ modeling/
│     └─ utils/
├─ scripts/
│  ├─ run_preprocess.py
│  ├─ run_radiomics.py
│  ├─ run_merge.py
│  └─ run_model.py
├─ results/
└─ tests/
```

---

## 🔄 Pipeline Overview

1. **Image preprocessing**

   * Registration
   * N4 bias-field correction
   * Skull stripping
   * Resampling & normalization

2. **Radiomics extraction**

   * Configurable PyRadiomics features
   * Output: `radiomics_features.csv`

3. **Genomics preprocessing**

   * Load tabular genomics / molecular data
   * QC + normalization
   * Output: `genomics_features.csv`

4. **Feature fusion**

   * Patient-level merge
   * Leakage-safe joins
   * Output: `radiogenomics_merged.csv`

5. **Modeling & evaluation**

   * Baseline ML (RF / Logistic / XGBoost-ready)
   * Cross-validation
   * Metrics + figures

---

## 📑 Dataset Contract (Critical)

All modalities **must share a canonical identifier**:

| Column       | Required | Description               |
| ------------ | -------- | ------------------------- |
| `patient_id` | ✅        | Unique patient identifier |
| `sample_id`  | Optional | Imaging / omics sample    |
| `label`      | Optional | Outcome / class           |

This prevents silent merge errors — the most common radiogenomics failure.

---

## 🚀 Quick Start

### 1. Environment

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Prepare data

Follow instructions in:

```
data/raw/README.md
```

### 3. Run pipeline

```bash
python scripts/run_preprocess.py
python scripts/run_radiomics.py --config configs/pyradiomics.yaml
python scripts/run_merge.py
python scripts/run_model.py --target idh
```

Outputs are saved under:

```
data/processed/
results/
```

---

## 📊 Outputs

* Feature tables (`.csv`)
* Trained models (`.pkl`)
* Performance metrics (ROC / PR curves)
* Reproducible artifacts for publication

---

## 🧪 Reproducibility Principles

* No hard-coded paths
* YAML-based configuration
* Deterministic radiomics extraction
* Patient-level data splitting
* Notebook preserved as reference, not execution engine

---

## 🧭 Design Decisions

* **Notebooks** → exploration & teaching
* **Scripts** → reproducible execution
* **src/** → reusable logic
* **configs/** → experimental control

See `docs/decisions.md` (recommended).

---

## ⚠️ Limitations

* Not designed for real-time clinical use
* Not a regulatory-approved pipeline
* Requires careful curation of genomics inputs

---

## 📚 References

* PyRadiomics documentation
* IBSI Radiomics guidelines
* Radiogenomics literature in neuro-oncology

---

## 👤 Author

**Muhammad Nur Fahmi, MD**
* **create a minimal dummy dataset for public GitHub release**.

