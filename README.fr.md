<p align="center">
  <img src="assets/profile-banner.svg" alt="Ronan Tayou — IA, Data Science & Finance Quantitative" width="100%" />
</p>

<p align="center">
  <a href="README.md">English version</a> ·
  <a href="https://www.linkedin.com/in/ronan-tayou-3a7915335/">LinkedIn</a> ·
  <a href="https://sariel398.github.io/aether-quant-ai-showcase/">Vitrine Aether Quant AI</a>
</p>

# Ronan Tayou

**IA, Data Science & Finance Quantitative**  
**À la recherche d'un stage à partir du 5 avril 2027**

Étudiant en Intelligence Artificielle et Data Science à l'**ECE Paris** (Bachelor 3 Informatique — Data et IA), je conçois des systèmes d'IA *local-first*, des pipelines Data Engineering et des applications de finance quantitative et de vision par ordinateur multimodale. Mes travaux privilégient l'ingénierie de données déterministe (DuckDB, SQLite, comptabilité `Decimal`), l'inférence LLM locale sur Apple Silicon (MLX / Ollama) et une architecture logicielle reproductible en Python, TypeScript et Swift.

---

## Projets principaux

### 1. [Aether Quant AI — Vitrine d'Ingénierie](https://github.com/sariel398/aether-quant-ai-showcase) *(Projet phare)*
Plateforme *local-first* de finance quantitative, de comptabilité multidevise et d'intelligence artificielle (`121 382` lignes applicatives sur `543` fichiers).
- **Stack :** Python 3.12, FastAPI (`129` chemins OpenAPI, `151` opérations HTTP), Next.js 16 / TypeScript (`9` langues dont arabe RTL), DuckDB, SQLite, Apple Silicon MLX, Ollama, Swift 6 / SwiftUI.
- **Données & Finance Quantitative :** `725 360` observations financières journalières valides (`close_price > 0`) sur `1 795` symboles (`2016–2026`), moteur FX multidevise exact en `Decimal` (`GBX`/`GBp`, `KRW`, `JPY`, `EUR`, `USD`), NAV/TWR/XIRR/Sharpe/VaR/CVaR, *paper trading* simulé, Global Market Pulse, Heatmap, Screener 3 vues, Studio de scénarios et assistant Esoptron ancré sur outils déterministes (routage adaptatif à 3 niveaux, paniers d'ordres avec confirmation humaine).
- **Vérification (`25/12/2026`) :** `1 020` tests backend Python réussis (`pytest -q -m "not hardware"`), `40` tests unitaires frontend réussis, `6/6` services locaux supervisés, tests E2E Playwright et `AetherCoreTests` SwiftUI.
- **Liens :** [Site vitrine (GitHub Pages)](https://sariel398.github.io/aether-quant-ai-showcase/) · [Vidéo démo (Release v1.4.0)](https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.4.0-showcase)

### 2. [Multimodal Facial Expression & Monocular Depth](https://github.com/sariel398/multimodal-facial-expression-depth) *(Projet phare)*
Classifieur multimodal d'expressions faciales sur FER2013 (`7` classes) fusionnant les embeddings **CLIP ViT-L/14** (`1 024`-D + `20`-D profondeur = `1 044`-D) et **SigLIP2 B/16** (`768`-D + `20`-D profondeur = `788`-D) avec **20 caractéristiques 3D de relief facial** (Apple Depth Pro 2) et détection multi-visages OpenCV YuNet.
- **Stack :** Python, PyTorch, Apple MLX, scikit-learn, OpenCV YuNet, Depth Pro 2.
- **Points clés :** `StandardScaler` ajusté strictement sur `X_train` (sans fuite de données), chargement sécurisé (`weights_only=True` / `.safetensors`), [Model Card](https://github.com/sariel398/multimodal-facial-expression-depth/blob/main/MODEL_CARD.md) éthique et CI GitHub Actions verte (`2 passed`).

### 3. [Le Dôme — Prévision de billetterie & Élasticité prix](https://github.com/angelol707/Le_Dome) *(Projet phare — Data Mining collaboratif)*
Projet académique de Data Mining portant sur l'analyse du taux de remplissage, l'élasticité tarifaire et la prévision des ventes à 3 mois (`92` événements exploitables).
- **Contributions vérifiées (`sariel398`) :** `9` commits + `3` Pull Requests fusionnées (`#1`, `#2`, `#3`) (`12` commits au total sur `main` en incluant les merges) sur des branches dédiées (`feature/q3-q4-cours`, `feature/q3-q4-organisation`, `travail-ronan`).
- **Résultats statistiques :** Régression chronologique à 3 mois sans fuite atteignant **`R² = 0,692`** et une **réduction de MAE de `40,48 %`** (`827` billets contre `1 390` pour la baseline) ; élasticité prix de `-0,11` pt/€ (`-1,5 %` de billets pour +10 % de prix) ; classification du remplissage par régression logistique `F1 = 0,69` (CV stratifiée 5 tours).

---

## Écosystème collaboratif & académique

Dépôts publics issus de ma promotion académique (attribution transparente — aucun commit de code attribué à `sariel398` sur `main`) :
- **[AntoineBleuze/Flow](https://github.com/AntoineBleuze/Flow)** — Application de mobilité Île-de-France / SNCF temps réel en SwiftUI & Rust (`7` branches ; `0` commit, `0` PR de `sariel398` sur `main`).
- **[angelol707/LLM-WMDP-Evaluation](https://github.com/angelol707/LLM-WMDP-Evaluation)** — Pipeline d'évaluation automatisée de LLM (sécurité et latence) sur les `3 668` questions du benchmark WMDP avec Elasticsearch / Kibana (`1` branche ; `0` commit, `0` PR de `sariel398` sur `main`).

---

## Technologies principales

- **Langages :** Python 3.12, TypeScript / JavaScript, SQL, Swift, Bash
- **IA & ML :** PyTorch, Apple MLX, Ollama, scikit-learn, Vision multimodale (CLIP ViT-L/14 `1 024`-D / SigLIP2 B/16 `768`-D), Agents LLM ancrés sur outils
- **Data & Finance :** DuckDB (`725 360` observations / `1 795` symboles), SQLite, FastAPI, Comptabilité multidevise `Decimal`, NAV/TWR/XIRR, VaR/CVaR, Backtesting
- **Frontend & Natif :** Next.js 16, React, Playwright, SwiftUI

---

## Contact

- **LinkedIn :** [linkedin.com/in/ronan-tayou-3a7915335](https://www.linkedin.com/in/ronan-tayou-3a7915335/)
- **GitHub :** [github.com/sariel398](https://github.com/sariel398)
