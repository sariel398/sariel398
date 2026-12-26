<p align="center">
  <img src="assets/profile-banner.svg" alt="Ronan Tayou — AI, Data Science & Quantitative Finance" width="100%" />
</p>

<p align="center">
  <a href="README.fr.md">Version française</a> ·
  <a href="https://sariel398.github.io/ronan-tayou-portfolio/">Interactive Portfolio</a> ·
  <a href="https://www.linkedin.com/in/ronan-tayou-3a7915335/">LinkedIn</a> ·
  <a href="https://sariel398.github.io/aether-quant-ai-showcase/">Aether Quant AI Showcase</a>
</p>

# Ronan Tayou

**AI, Data Science & Quantitative Finance**  
**Seeking an internship from April 5, 2027**

I am an AI & Data Science student at **ECE Paris** (Bachelor 3 Informatique — Data & AI), building full-stack local-first AI systems, quantitative finance pipelines, and multimodal computer vision applications. My work focuses on deterministic data engineering (DuckDB, SQLite, `Decimal` accounting), local LLM inference on Apple Silicon (MLX / Ollama), and reproducible software architecture across Python, TypeScript, and Swift.

---

## Featured Projects

### 1. [Aether Quant AI — Engineering Showcase](https://github.com/sariel398/aether-quant-ai-showcase) *(Flagship — V1.5.3)*
Local-first quantitative finance, multi-currency portfolio accounting, and AI engineering platform (`124,059` application LOC across `559` files).

<p align="center">
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.5.3-showcase">
    <img src="https://raw.githubusercontent.com/sariel398/aether-quant-ai-showcase/main/assets/screenshots/desktop/01_global_markets_1920x1080.webp" alt="Aether Quant AI V1.5.3 — Global Markets Workspace" width="760" />
  </a>
</p>

- **Stack:** Python 3.12, FastAPI (`133` OpenAPI paths, `155` HTTP operations), Next.js 16 / TypeScript (`9` languages + RTL Arabic), DuckDB, SQLite, Apple Silicon MLX, Ollama, Swift 6 / SwiftUI.
- **Data & Quant:** `725,605` `market_daily_bars` + `3,895` `market_crypto_daily_bars` across `1,811` cataloged instruments, free institutional connectors (**Eurostat**, **ECB SDMX**, **FRED / ALFRED**, **World Bank**, **SEC EDGAR**, **OpenFIGI**), exact `Decimal` multi-currency FX engine (`GBX`/`GBp`, `KRW`, `JPY`, `EUR`, `USD`), 6 autonomous workspaces (Global Markets, Portfolio Intelligence, Quantitative Research, Risk Management, Sentinel Monitoring, Esoptron Research).
- **Verification (`2026-12-26`):** `1,035` Python backend tests passing (`pytest -q -m "not hardware"`), `44` frontend unit tests passing, `6` Swift `AetherCoreTests` passing, `4/4` GitHub Actions CI jobs passing (`51957865194`), and a 30-minute isolated endurance campaign (`1,800.95s`, `1,655` cycles, `14,734` requests, `0` errors).
- **Links:** [Live Showcase (GitHub Pages)](https://sariel398.github.io/aether-quant-ai-showcase/) · [Official Video (Release v1.5.3)](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_OFFICIAL_SHOWCASE.mp4) · [Showcase Repo](https://github.com/sariel398/aether-quant-ai-showcase)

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
- **Data & Finance:** DuckDB (`725,605` `market_daily_bars` / `1,811` instruments), SQLite, FastAPI, Multi-Currency `Decimal` Accounting, NAV/TWR/XIRR, VaR/CVaR, Event-Driven Backtesting
- **Frontend & Native:** Next.js 16, React, Playwright, SwiftUI

---

## Contact

- **Interactive Portfolio (V1.2.2):** [sariel398.github.io/ronan-tayou-portfolio](https://sariel398.github.io/ronan-tayou-portfolio/)
- **LinkedIn:** [linkedin.com/in/ronan-tayou-3a7915335](https://www.linkedin.com/in/ronan-tayou-3a7915335/)
- **GitHub:** [github.com/sariel398](https://github.com/sariel398)
