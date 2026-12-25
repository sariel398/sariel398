<p align="center">
  <img src="assets/profile-banner.svg" alt="Ronan Tayou — AI, Data Science & Quantitative Finance" width="100%" />
</p>

<p align="center">
  <a href="README.fr.md">Version française</a> ·
  <a href="https://www.linkedin.com/in/ronan-tayou-3a7915335/">LinkedIn</a> ·
  <a href="https://sariel398.github.io/aether-quant-ai-showcase/">Aether Quant AI Showcase</a>
</p>

# Ronan Tayou

**AI, Data Science & Quantitative Finance**  
**Seeking an internship from April 5, 2027**

I am an AI & Data Science student at **ECE Paris** (Bachelor 3 Informatique — Data & AI), building full-stack local-first AI systems, quantitative finance pipelines, and multimodal computer vision applications. My work focuses on deterministic data engineering (DuckDB, SQLite, `Decimal` accounting), local LLM inference on Apple Silicon (MLX / Ollama), and reproducible software architecture across Python, TypeScript, and Swift.

---

## Featured Projects

### 1. [Aether Quant AI — Engineering Showcase](https://github.com/sariel398/aether-quant-ai-showcase) *(Flagship)*
Local-first quantitative finance, multi-currency portfolio accounting, and AI engineering platform (`121,382` application LOC across `543` files).
- **Stack:** Python 3.12, FastAPI (`129` OpenAPI paths, `151` HTTP operations), Next.js 16 / TypeScript (`9` languages + RTL Arabic), DuckDB, SQLite, Apple Silicon MLX, Ollama, Swift 6 / SwiftUI.
- **Data & Quant:** `725,360` valid daily market observations (`close_price > 0`) across `1,795` financial symbols (`2016–2026`), exact `Decimal` multi-currency FX engine (`GBX`/`GBp`, `KRW`, `JPY`, `EUR`, `USD`), NAV/TWR/XIRR/Sharpe/VaR/CVaR, simulated paper trading, Global Market Pulse, Heatmap, 3-view Screener, Scenario Studio, and tool-grounded Esoptron AI copilot (3-tier adaptive routing, human-in-the-loop basket orders).
- **Verification (`2026-12-25`):** `1,020` Python backend tests passing (`pytest -q -m "not hardware"`), `40` frontend unit tests passing, `6/6` local services supervised, Playwright E2E, and SwiftUI `AetherCoreTests`.
- **Links:** [Live Showcase (GitHub Pages)](https://sariel398.github.io/aether-quant-ai-showcase/) · [Demo Video (Release v1.4.0)](https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.4.0-showcase)

### 2. [Multimodal Facial Expression & Monocular Depth](https://github.com/sariel398/multimodal-facial-expression-depth) *(Featured)*
Multimodal computer vision classifier on FER2013 (`7` classes) fusing **CLIP ViT-L/14** (`1,024`-D + `20`-D depth = `1,044`-D) and **SigLIP2 B/16** (`768`-D + `20`-D depth = `788`-D) embeddings with **20-D monocular depth relief features** (Apple Depth Pro 2) and OpenCV YuNet multi-face detection.
- **Stack:** Python, PyTorch, Apple MLX, scikit-learn, OpenCV YuNet, Depth Pro 2.
- **Highlights:** Leakage-free `StandardScaler` fit strictly on `X_train`, safe checkpoint loading (`weights_only=True` / `.safetensors`), ethical [Model Card](https://github.com/sariel398/multimodal-facial-expression-depth/blob/main/MODEL_CARD.md), and passing GitHub Actions CI (`2 passed`).

### 3. [Le Dôme — Ticket Sales Forecasting & Price Elasticity](https://github.com/angelol707/Le_Dome) *(Featured — Collaborative Data Mining)*
Academic Data Mining project analyzing event attendance, pricing elasticity, and 3-month ticket sales forecasting (`92` valid events).
- **Verified Contributions (`sariel398`):** `9` commits + `3` merged Pull Requests (`#1`, `#2`, `#3`) (`12` commits total on `main` including merges) across dedicated feature branches (`feature/q3-q4-cours`, `feature/q3-q4-organisation`, `travail-ronan`).
- **Statistical Results:** 3-month leak-free temporal regression achieving **`R² = 0.692`** and **`40.48%` MAE reduction** (`827` vs. `1,390` tickets baseline); price elasticity `-0.11` pt/€ (`-1.5%` tickets for +10% price); Logistic Regression occupancy classifier `F1 = 0.69` (5-fold stratified CV).

---

## Peer & Academic Ecosystem

Public repositories from my academic cohort (transparent attribution — no direct code commits attributed to `sariel398` on `main`):
- **[AntoineBleuze/Flow](https://github.com/AntoineBleuze/Flow)** — Real-time Île-de-France / SNCF transit app in SwiftUI & Rust (`7` repository branches; `0` commits, `0` PRs by `sariel398` on `main`).
- **[angelol707/LLM-WMDP-Evaluation](https://github.com/angelol707/LLM-WMDP-Evaluation)** — Automated LLM safety & latency evaluation pipeline on the `3,668`-question WMDP benchmark with Elasticsearch / Kibana (`1` branch; `0` commits, `0` PRs by `sariel398` on `main`).

---

## Core Technologies & Interests

- **Languages:** Python 3.12, TypeScript / JavaScript, SQL, Swift, Bash
- **AI & ML:** PyTorch, Apple MLX, Ollama, scikit-learn, Multimodal Vision (CLIP ViT-L/14 `1,024`-D / SigLIP2 B/16 `768`-D), Tool-Grounded LLM Agents
- **Data & Finance:** DuckDB (`725,360` observations / `1,795` symbols), SQLite, FastAPI, Multi-Currency `Decimal` Accounting, NAV/TWR/XIRR, VaR/CVaR, Event-Driven Backtesting
- **Frontend & Native:** Next.js 16, React, Playwright, SwiftUI

---

## Contact

- **LinkedIn:** [linkedin.com/in/ronan-tayou-3a7915335](https://www.linkedin.com/in/ronan-tayou-3a7915335/)
- **GitHub:** [github.com/sariel398](https://github.com/sariel398)
