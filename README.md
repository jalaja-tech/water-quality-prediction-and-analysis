<!-- ==================== HEADER WAVE BANNER ==================== -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:023e8a,50:0096c7,100:48cae4&height=220&section=header&text=Water%20Quality%20Prediction%20and%20Analysis&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=End-to-End%20Machine%20Learning%20Classification&descAlignY=58&descSize=18" width="100%" />

  <!-- ANIMATED TYPING SUBTITLE -->
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=0096C7&center=true&vCenter=true&width=760&lines=Predicting+Drinking+Water+Potability+with+Machine+Learning;Leak-Free+Scikit-Learn+Pipelines+and+Visual+EDA;Built+in+Google+Colab+by+Jalaja+Sunil+Borkar" alt="Typing SVG" />
  </a>

  <br/>

  <!-- COLORFUL TOP BADGES -->
  <p>
    <a href="https://colab.research.google.com/github/YOUR_GITHUB_USERNAME/water-quality-prediction-analysis/blob/main/Water_Quality_Prediction_and_Analysis.ipynb">
      <img src="https://img.shields.io/badge/Open%20In-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Open In Colab"/>
    </a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
    <img src="https://img.shields.io/badge/Scikit--Learn-ML%20Pipelines-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-Learn"/>
    <img src="https://img.shields.io/badge/Task-Binary%20Classification-0096C7?style=for-the-badge" alt="Binary Classification"/>
    <img src="https://img.shields.io/badge/Status-Completed-2ECC71?style=for-the-badge" alt="Status"/>
  </p>

  <!-- QUICK NAVIGATION BAR -->
  <p>
    <a href="#project-overview"><b>Overview</b></a> •
    <a href="#author"><b>Author</b></a> •
    <a href="#dataset-parameters"><b>Dataset</b></a> •
    <a href="#ml-pipeline-architecture"><b>Pipeline</b></a> •
    <a href="#results--visual-outputs"><b>Results</b></a> •
    <a href="#key-observations--limitations"><b>Insights</b></a> •
    <a href="#run-in-google-colab"><b>Run Colab</b></a>
  </p>
</div>

---

## Project Overview

> **"Safe drinking water shouldn't be a guessing game—data-driven screening helps flag water quality risks faster."**

**Water Quality Prediction and Analysis** is an end-to-end machine learning classification workflow developed in **Google Colab**. It evaluates **9 chemical, physical, and treatment-related water parameters** to classify water samples as **Potable (`1`)** or **Non-Potable (`0`)**.

* **Audits & Cleans Raw Data:** Handles missing chemical measurements (`Sulfate`, `ph`, `Trihalomethanes`) without test-set leakage.
* **Visualizes Patterns:** Explores class imbalance, feature distributions, correlations, and class-wise boxplots.
* **Compares Classifiers:** Evaluates **Logistic Regression**, **Decision Tree**, and **Random Forest** inside unified `scikit-learn` pipelines.
* **Provides Early Screening:** Ranks top water quality predictors and exports a ready-to-use `.joblib` inference pipeline.

---

## Author

<table>
  <tr>
    <td><b>Name</b></td>
    <td>Jalaja Sunil Borkar</td>
    <td><b>College</b></td>
    <td>Datta Meghe College of Engineering</td>
  </tr>
</table>

---

## Dataset Parameters

The model trains on `water_potability.csv`, mapping **9 numerical water measurements** to a binary potability target:

| # | Feature | Unit / Scale | Role in Water Quality |
| :---: | :--- | :---: | :--- |
| 1 | **`ph`** | `0 – 14` | Measures acidity or alkalinity balance of drinking water |
| 2 | **`Hardness`** | `mg/L` | Capacity of water to precipitate soap (calcium & magnesium) |
| 3 | **`Solids`** | `ppm` | Total Dissolved Solids (TDS) indicating mineral content |
| 4 | **`Chloramines`** | `ppm` | Disinfectant concentration used in public water treatment |
| 5 | **`Sulfate`** | `mg/L` | Naturally occurring minerals dissolved in groundwater |
| 6 | **`Conductivity`** | `μS/cm` | Electrical conductivity driven by dissolved ionic concentration |
| 7 | **`Organic_carbon`** | `ppm` | Total Organic Carbon (TOC) from decaying natural organic matter |
| 8 | **`Trihalomethanes`** | `μg/L` | Chemical disinfection byproducts formed during chlorination |
| 9 | **`Turbidity`** | `NTU` | Cloudiness / suspended particulate matter affecting light transmission |
| Target | **`Potability`** | **`0` / `1`** | **`1` = Potable (Safe Screening) \| `0` = Non-Potable (Unsafe Screening)** |

---

## ML Pipeline Architecture

```mermaid
flowchart LR
    A[water_potability.csv] --> B[EDA & Duplicate Check]
    B --> C[Stratified 80/20 Split]
    C --> D[SimpleImputer: Median]
    D --> E[StandardScaler]
    E --> F1[Logistic Regression]
    E --> F2[Decision Tree]
    E --> F3[Random Forest]
    F1 & F2 & F3 --> G[F1, Precision, Recall & Confusion Matrix]
    G --> H[best_model.joblib + Sample Inference]

    style A fill:#0077b6,stroke:#023e8a,color:#fff
    style C fill:#0096c7,stroke:#023e8a,color:#fff
    style D fill:#48cae4,stroke:#0077b6,color:#000
    style F3 fill:#2ecc71,stroke:#1e8449,color:#fff
    style H fill:#f39c12,stroke:#b9770e,color:#fff
