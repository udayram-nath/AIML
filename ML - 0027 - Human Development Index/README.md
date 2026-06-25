# ML-0027: A Comprehensive Measure of Well-Being
## Human Development Index (HDI) Prediction System

> **SkillWallet | SmartBridge | AI & ML Program**

---

## 📌 Project Overview

The **Human Development Index (HDI)** is a statistical composite index of life expectancy, education, and per capita income indicators, used to rank countries into four tiers: **Very High, High, Medium, and Low** human development.

This project builds a **Machine Learning web application** using **Linear Regression** to predict the HDI score of a country based on key indicators, deployed via a **Flask** web framework.

---

## 👥 Team Members

| Name | Role |
|------|------|
| Uday Ramnath Reddy Kandhula | Member |
| Shaik Mohammed Arif | Member |
| P. Tanuj | Member |
| Chakali Venumadhav | Team Lead |

---

## 🗂️ Project Structure

```
ML - 0027 - Human Development Index/
├── Dataset/
│   └── HDI.csv                    # Human Development Index dataset (195 rows × 82 columns)
├── Flask/
│   ├── app.py                     # Flask web application backend
│   ├── HDI.pkl                    # Saved trained model (generated after training)
│   └── templates/
│       ├── home.html              # Home page
│       ├── indexnew.html          # Prediction input form
│       └── resultnew.html         # Prediction result page
├── Training/
│   └── HumDevIndex.ipynb          # Jupyter Notebook with full ML pipeline
├── requirements.txt
└── README.md
```

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3 |
| IDE | Jupyter Notebook / PyCharm |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| ML Model | Scikit-learn (LinearRegression) |
| Model Storage | Pickle |
| Web Framework | Flask |

---

## 📊 Epics / Project Workflow

| Epic | Description |
|------|-------------|
| Epic 1 | Environment Setup & Package Installation |
| Epic 2 | Importing Required Libraries |
| Epic 3 | Dataset Download and Understanding (Read, Understand, Visualize) |
| Epic 4 | Data Preprocessing and Label Encoding |
| Epic 5 | Dividing Dataset into Train and Test Data |
| Epic 6 | Fitting the Linear Regression Model |
| Epic 7 | Saving the Model with Pickle |
| Epic 8 | Building the Flask Web Application |

---

## 🚀 How to Run

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Download Dataset
Download `HDI.csv` from: https://github.com/Guided-Labs/HumanDevelopmentIndex/tree/main/Dataset  
Place it in the `Dataset/` folder.

### 3. Train the Model
Open and run `Training/HumDevIndex.ipynb` in Jupyter Notebook.  
This will generate `Flask/HDI.pkl`.

### 4. Run Flask App
```bash
cd Flask
python app.py
```

Visit `http://localhost:5000` in your browser.

---

## 🔮 HDI Prediction Categories

| HDI Score Range | Category |
|----------------|----------|
| 0.80 – 0.94 | Very High HDI |
| 0.70 – 0.80 | High HDI |
| 0.40 – 0.70 | Medium HDI |
| 0.30 – 0.40 | Low HDI |

---

## 📈 Use Case Scenarios

**Scenario 1 – Very High Human Development:**  
A user selects a country with high life expectancy, strong mean years of schooling, and high GNI per capita → model predicts **Very High HDI**.

**Scenario 2 – Identifying Development Gaps:**  
A policymaker inputs mid-range values representing a developing nation → model returns **Medium HDI**, highlighting areas for improvement.

**Scenario 3 – Assessing Countries Requiring Intervention:**  
A researcher evaluates a country with low life expectancy and limited educational opportunities → model predicts **Low HDI**.

---

## 🧩 ER Diagram Entities

- **User** – user_id (PK), name, email, role, created_at
- **Country** – country_id (PK), country_name, region, population
- **HDI_Input_Data** – input_id (PK), user_id, country_id, life_expectancy, mean_years_schooling, expected_years_schooling, gni_per_capita
- **ML_Model** – model_id (PK), model_name, algorithm_used, accuracy_score, r2_score, model_file_path, trained_at
- **HDI_Prediction** – prediction_id (PK), input_id, model_id, predicted_hdi_score, hdi_category
- **Dataset** – dataset_id (PK), dataset_name, source, total_rows, total_columns
- **Visualization_Report** – report_id (PK), prediction_id, graph_path, report_type
- **Session** – session_id (PK), user_id, login_time, logout_time, status

---

*Built as part of the SkillWallet AI & ML Program — SmartBridge*
