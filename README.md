# RitmaGula Multimodal AI Services

Machine learning pipeline and inference services (isk-api and ood-api) for **RitmaGula** — a research-only multimodal screening prototype (Semi-Finalist, DATATHON 2026) combining meal photo analysis, 14-day activity/nutrition journals, and baseline health profiles.

> **Research & honesty notice:** All model artifacts are strictly non-clinical (clinical_use_allowed=false) and non-commercial. Models that do not pass release quality gates remain experimental and intentionally report 
ot_ready / bstained rather than serving unreliable estimates.

---

## How the Pipeline Works

1. **Food Analysis (ood-api)** — Runs an image quality gate, food segmentation, top-3 recognition, and nutrition estimation with 90% uncertainty intervals before user confirmation.
2. **Risk Screening (isk-api)** — Evaluates two 7-day observation windows from confirmed journals and profile metrics using a calibrated weighted ensemble with conformal prediction and abstention.
3. **CPU-Friendly Serving** — Training uses PyTorch and scikit-learn/LightGBM, while live inference runs lightweight ONNX Runtime services over FastAPI and Docker Compose.

---

## Tech Stack

Python 3.12, FastAPI, ONNX Runtime, LightGBM, scikit-learn, PyTorch, Docker Compose

---

## Companion Repositories & Technical Docs

- **Application Backend:** [ritmagula-backend](https://github.com/Nama-Kelompoknya-Nanti-Aja/ritmagula-backend)
- **Mobile / Web Client:** [ritmagula-frontend](https://github.com/Nama-Kelompoknya-Nanti-Aja/ritmagula-frontend)
- **Checksums, Evaluation Metrics, Docker & Training Commands:** [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)
