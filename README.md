# User-Oriented Explainable AI for Network Intrusion Detection

> 🚧 **Work in progress:** MSc dissertation, 2026–2027. This repository grows as the research advances.

**Which explainability techniques actually help a security analyst understand why an intrusion detection model raised an alert?**

This dissertation benchmarks Explainable AI (XAI) techniques applied to machine learning and deep learning models that detect threats in network traffic. It evaluates both **how correct** the explanations are and **how useful** they are for the people who act on them, such as analysts in a Security Operations Center (SOC).

*Original title (PT):* Avaliação Comparativa de Técnicas de Explicabilidade de Inteligência Artificial Orientada ao Utilizador: Aplicação à Deteção de Ameaças em Tráfego de Rede

## Motivation

ML-based Intrusion Detection Systems (IDS) achieve high detection performance, but most behave as black boxes: an alert arrives with no justification. Without a justification, analysts struggle to trust and triage alerts, and the EU AI Act makes transparency a requirement for many AI systems.

Current research tends to follow two separate lines:

- **Quantitative XAI evaluation** of explanations, using metrics such as fidelity, sparsity, stability, robustness and efficiency.
- **User-centred studies** showing that explanations must fit the analyst's needs and context.

This work brings them together. It also uses XAI to expose a known weakness of public network-traffic datasets, where labelling and flow-construction errors can lead models to learn artefacts instead of attacks.

## Objectives

1. Analyse how XAI techniques generate explanations (local vs. global, model-agnostic vs. model-specific), for example **SHAP**, **LIME** and **Integrated Gradients**, and relate them to the prediction type: traffic classification, anomaly detection and time-series forecasting.
2. Characterise the case study and the target audience, identifying what an explanation must provide to support alert analysis.
3. Select the XAI techniques best suited to the problem and the audience, with a justified rationale.
4. Define evaluation metrics that combine technical quality (fidelity, robustness, complexity) with user-oriented adequacy.
5. Build and run a **reproducible benchmark** across multiple ML and DL models and datasets.

## Expected contributions

- A **systematic literature review** of XAI techniques and evaluation metrics for network traffic data, to be submitted as a scientific article.
- **Selection criteria** for XAI techniques grounded in the domain and the analyst's requirements.
- A **reproducible benchmark** combining quantitative explanation-quality metrics with user-oriented criteria.
- **Practical recommendations** on which XAI techniques best support cybersecurity alert analysis.

## Roadmap

| Milestone | Target date | Status |
|---|---|---|
| M1: Systematic review protocol approved | Nov 2026 | 🔄 In progress |
| M2: Review article submitted | Jan 2027 | ⏳ |
| M3: Benchmark implemented | Mar 2027 | ⏳ |
| M4: Results and user-oriented validation | May 2027 | ⏳ |
| M5: Dissertation submitted | Jun/Jul 2027 | ⏳ |

## Reading list (in progress)

Key studies identified so far for the systematic review:

| Year | Title | Authors | |
|---|---|---|---|
| 2026 | Explaining Intrusion Alert Decisions of Deep Learning-based Network Intrusion Detection Systems for Security Analysts | Ayush Kumar et al. | [link](https://doi.org/10.48550/arXiv.2607.12203) |
| 2025 | A systematic review on the integration of explainable artificial intelligence in intrusion detection systems to enhancing transparency and interpretability in cybersecurity | Vincent Zibi Mohale et al. | [link](https://doi.org/10.3389/frai.2025.1526221) |
| 2024 | Evaluation of XAI Algorithms in IoT Traffic Anomaly Detection | Uyen Do et al. | [link](https://doi.org/10.1109/ICAIIC60209.2024.10463357) |
| 2024 | Unsupervised Anomaly Detection and Explanation in Network Traffic with Transformers | André Kummerow et al. | [link](https://doi.org/10.3390/electronics13224570) |
| 2024 | Anomaly Detection With Quantified Explanations for Multivariate Time Series Networking Data | Panagiotis Marantis et al. | [link](https://doi.org/10.1109/GLOBECOM52923.2024.10901585) |
| 2024 | AIChronoLens: Advancing Explainability for Time Series AI Forecasting in Mobile Networks | Claudio Fiandrino et al. | [link](https://doi.org/10.1109/INFOCOM52122.2024.10621134) |
| 2022 | Human-Centered Efficient Explanation on Intrusion Detection Prediction | Yongsoo Lee et al. | [link](https://doi.org/10.3390/electronics11132082) |
| 2021 | Utilizing XAI technique to improve autoencoder based model for computer network anomaly detection with SHAP | Khushnaseeb Roshan et al. | [link](https://doi.org/10.5121/ijcnc.2021.13607) |

The exploratory framework on ML-based network intrusion detection that led to this topic is in [`docs/`](docs/exploratory-framework-ids-ml_pt.pdf) (Portuguese).

## Planned repository structure

```
├── docs/        # literature review, protocol and research notes
├── src/         # benchmark code: models, XAI techniques, metrics
├── notebooks/   # experiments and analysis
└── results/     # benchmark tables and figures
```

## Planned tech stack

Python · scikit-learn · PyTorch · SHAP · LIME · Captum (Integrated Gradients) · pandas

## Context

MSc in Data Science and Engineering, Universidade de Trás-os-Montes e Alto Douro (UTAD), in collaboration with **GECAD**, Instituto Superior de Engenharia do Porto (ISEP), which proposed the topic and provides the detection models.

- **Supervisor:** Prof. Tiago Pinto (UTAD)
- **Co-supervisor:** Prof. Isabel Praça (GECAD/ISEP)

**Author:** Rodrigo Cardoso
