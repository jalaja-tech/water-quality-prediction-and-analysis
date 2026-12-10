<!-- ==================== HEADER WAVE BANNER ==================== -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:023e8a,50:0096c7,100:48cae4&height=220&section=header&text=Water%20Quality%20Prediction%20and%20Analysis&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=End-to-End%20Machine%20Learning%20Classification&descAlignY=58&descSize=18" width="100%" />

  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=0096C7&center=true&vCenter=true&width=760&lines=Predicting+Drinking+Water+Potability+with+Machine+Learning;Leak-Free+Scikit-Learn+Pipelines+and+Visual+EDA;Built+in+Google+Colab+by+Jalaja+Sunil+Borkar" alt="Typing SVG" />
  </a>

  <p>
    <a href="https://colab.research.google.com/github/jalaja-tech/water-quality-prediction-and-analysis/blob/main/Water_Quality_Prediction_and_Analysis.ipynb">
      <img src="https://img.shields.io/badge/Open%20In-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Open In Colab"/>
    </a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
    <img src="https://img.shields.io/badge/Scikit--Learn-ML%20Pipelines-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-Learn"/>
    <img src="https://img.shields.io/badge/Task-Binary%20Classification-0096C7?style=for-the-badge" alt="Binary Classification"/>
    <img src="https://img.shields.io/badge/Status-Completed-2ECC71?style=for-the-badge" alt="Status"/>
  </p>

  <p>
    <a href="#project-overview"><b>Overview</b></a> •
    <a href="#author"><b>Author</b></a> •
    <a href="#dataset-parameters"><b>Dataset</b></a> •
    <a href="#ml-pipeline-architecture"><b>Pipeline</b></a> •
    <a href="#results--visual-outputs"><b>Results</b></a> •
    <a href="#tech-stack"><b>Tech Stack</b></a> •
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

| Field | Details |
| :--- | :--- |
| **Name** | Jalaja Sunil Borkar |
| **College** | Datta Meghe College of Engineering |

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
```
---

## Results & Visual Outputs

### 1. Data Exploration & Missing Values Audit

| Dataset Shape & Column Info | Missing Values & Target Class Distribution |
| :---: | :---: |
| ![Data Exploration Part A](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/1_data_exploration_a.png?raw=true) | ![Data Exploration Part B](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/1_data_exploration_b.png?raw=true) |

---

### 2. Exploratory Data Analysis (EDA)

| Class Balance & Missing Feature Counts | Feature Correlation Heatmap |
| :---: | :---: |
| ![Class Balance and Missing Values Chart](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/2_class_balance_missing.png?raw=true) | ![Feature Correlation Heatmap](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/3_correlation_heatmap.png?raw=true) |

![Feature Distributions](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/4_feature_distributions.png?raw=true)

*Feature distributions across all nine water quality parameters.*

| Class-Wise Parameter Boxplots (Part A) | Class-Wise Parameter Boxplots (Part B) |
| :---: | :---: |
| ![Potability Boxplots Part A](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/5_potability_boxplots_a.png?raw=true) | ![Potability Boxplots Part B](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/5_potability_boxplots_b.png?raw=true) |

---

### 3. Model Evaluation & Confusion Matrices

![Confusion Matrices Comparison](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/6_confusion_matrices.png?raw=true)

*Side-by-side Confusion Matrices for Logistic Regression, Decision Tree, and Random Forest on the unseen test split.*

![Model Metrics Comparison Table](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/7_model_comparison_table.png?raw=true)

*Test-set Accuracy, Precision, Recall, and F1-Score summary across all three classifiers.*

---

### 4. Feature Importance & Sample Water Prediction

| Random Forest Feature Importance | Sample Reading Inference & Model Export |
| :---: | :---: |
| ![Random Forest Feature Importance](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/8_feature_importance.png?raw=true) | ![Sample Prediction Output](https://github.com/jalaja-tech/water-quality-prediction-and-analysis/blob/main/images/9_sample_prediction.png?raw=true) |


## Tech Stack

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Joblib-Model%20Export-2ECC71?style=for-the-badge" />
</div>

---

## Key Observations & Limitations

<details open>
<summary><b>1. How Missing Values Are Handled Without Data Leakage</b></summary>
<br/>
Three columns contain missing values: <code>Sulfate</code> (~23.8%), <code>ph</code> (~15.0%), and <code>Trihalomethanes</code> (~4.9%). By placing <code>SimpleImputer(strategy="median")</code> inside a <code>scikit-learn</code> <code>Pipeline</code> fitted strictly after <code>train_test_split</code>, imputation medians are learned exclusively from training samples—preventing test-set leakage.
</details>

<details>
<summary><b>2. Class Imbalance & Metric Selection</b></summary>
<br/>
The dataset has an uneven split (~61% Non-Potable <code>0</code> vs. ~39% Potable <code>1</code>). Using <code>class_weight="balanced"</code> and evaluating <b>Precision, Recall, F1-Score, and Confusion Matrices</b> ensures balanced potability detection rather than relying solely on raw accuracy.
</details>

<details>
<summary><b>3. Top Influential Water Quality Features</b></summary>
<br/>
Because water parameters interact non-linearly, ensemble tree models (<b>Random Forest</b>) capture complex thresholds better than linear models, with <code>ph</code>, <code>Sulfate</code>, <code>Hardness</code>, <code>Solids</code>, and <code>Chloramines</code> ranking as the strongest predictors.
</details>

<details>
<summary><b>4. Real-World Safety Disclaimer (Important)</b></summary>
<br/>
This dataset only measures 9 chemical and physical metrics and omits critical biological contaminants (such as <i>E. coli</i>, coliform bacteria, viruses, and heavy metals). Model outputs must be used strictly as an <b>early data-driven screening aid</b>—never as a substitute for certified laboratory water testing.
</details>

---

## Run in Google Colab

1. Click the badge below to launch the notebook directly in **Google Colab**:
   <br/>
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_GITHUB_USERNAME/water-quality-prediction-analysis/blob/main/Water_Quality_Prediction_and_Analysis.ipynb)
2. Upload `water_potability.csv` into the left **Files** panel in Colab.
3. Click **`Runtime` → `Run all`** to generate all EDA charts, evaluation tables, and the exported `water_potability_best_model.joblib` file.

---

<!-- ==================== FOOTER WAVE BANNER ==================== -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:48cae4,50:0096c7,100:023e8a&height=120&section=footer" width="100%" />
  <p>Developed with Python by <b>Jalaja Sunil Borkar</b></p>
</div>

