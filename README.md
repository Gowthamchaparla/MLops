# MLops
# CSE Graduate Employability Skill Gap Analysis

## 📌 Project Overview

The **CSE Graduate Employability Skill Gap Analysis** project is a machine learning and feature-store-based system designed to identify the gap between the skills possessed by Computer Science and Engineering (CSE) graduates and the skills expected by the IT industry.

The project uses a synthetic dataset containing student skill scores and industry requirements across important employability skills. The dataset is processed and integrated with **Feast**, an open-source feature store, to demonstrate historical feature retrieval and online feature retrieval.

A **Decision Tree Classifier** is then used to classify students into three employability skill-gap categories:

* 🟢 **Low Skill Gap**
* 🟡 **Medium Skill Gap**
* 🔴 **High Skill Gap**

The project can help institutions identify areas where students require additional training and can support placement preparation and curriculum improvement.

---

## 🎯 Objectives

The main objectives of this project are:

1. Identify important employability skills required for CSE graduates.
2. Analyse student skill levels across multiple technical and professional skills.
3. Compare student skills with industry expectations.
4. Identify employability skill gaps.
5. Classify students into Low, Medium, and High skill-gap categories.
6. Use Feast to manage and retrieve machine learning features.
7. Train a basic machine learning classification model.
8. Generate skill-development recommendations based on identified gaps.
9. Demonstrate online feature retrieval and prediction.

---

## 🧠 Skills Considered

The project considers the following seven major employability skills:

| Skill           | Description                                     |
| --------------- | ----------------------------------------------- |
| Programming     | Programming and coding ability                  |
| Databases       | Knowledge of database concepts and technologies |
| Problem Solving | Analytical and problem-solving ability          |
| Communication   | Technical and professional communication        |
| Cloud Computing | Knowledge of cloud platforms and concepts       |
| Teamwork        | Ability to work effectively in teams            |
| Aptitude        | Logical, quantitative, and reasoning ability    |

These skills are aligned with the project scope defined for CSE graduate employability analysis.

---

## 📊 Dataset

A synthetic dataset containing **300 CSE students** is used for the initial implementation.

### Dataset Features

The dataset contains:

* `Student_ID`
* `Graduation_Year`
* `Internship_Experience`
* `Projects_Completed`
* `Programming`
* `Databases`
* `Problem_Solving`
* `Communication`
* `Cloud_Computing`
* `Teamwork`
* `Aptitude`

The dataset also contains industry requirement scores and calculated skill-gap information.

### Target Variable

The target variable is:

```text
Skill_Gap_Category
```

It contains three classes:

```text
Low
Medium
High
```

The classification is based on the difference between the student's overall skill level and the average industry requirement.

> **Note:** The dataset is synthetic and is intended for academic/project demonstration purposes. It does not represent real student performance.

---

## 🏗️ Project Architecture

```text
                    ┌─────────────────────────┐
                    │   Synthetic Dataset     │
                    │        Excel File       │
                    └────────────┬────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │     Data Preprocessing  │
                    │                         │
                    │ • Missing values        │
                    │ • Encoding              │
                    │ • Feature engineering   │
                    └────────────┬────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │     Feast Feature Store │
                    │                         │
                    │ • Entity                │
                    │ • Feature View          │
                    │ • Feature Service       │
                    └────────────┬────────────┘
                                 │
                   ┌─────────────┴─────────────┐
                   ▼                           ▼
        ┌─────────────────────┐     ┌─────────────────────┐
        │ Historical Features │     │  Online Features    │
        │     Retrieval       │     │     Retrieval       │
        └──────────┬──────────┘     └──────────┬──────────┘
                   │                           │
                   ▼                           ▼
        ┌─────────────────────┐     ┌─────────────────────┐
        │ Training Dataset    │     │ Real-time Student   │
        │                     │     │ Feature Retrieval   │
        └──────────┬──────────┘     └──────────┬──────────┘
                   │                           │
                   ▼                           ▼
        ┌──────────────────────────────────────────────┐
        │          Decision Tree Classifier            │
        └──────────────────────┬───────────────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │ Skill Gap Classification│
                  │                         │
                  │ Low / Medium / High     │
                  └─────────────────────────┘
```

---

## ⚙️ Technologies Used

* **Python**
* **Google Colab / Jupyter Notebook**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Matplotlib**
* **Feast**
* **PyArrow**
* **Parquet**
* **Excel**

The project requirements specifically identify Python, Google Colab/Jupyter, Pandas, NumPy, Matplotlib, Scikit-learn, and a synthetic student skill dataset as the main resources.

---

## 📁 Project Structure

```text
CSE-Graduate-Employability-Skill-Gap/
│
├── README.md
│
├── CSE_Graduate_Employability_Skill_Gap_Dataset.xlsx
│
├── CSE_Employability_Feast_Exact_Adapted.ipynb
│
├── features.py
│
├── feature_store.yaml
│
├── data/
│   └── cse_employability_features.parquet
│
└── feast/
    ├── registry.db
    └── online_store.db
```

---

## 🔄 Project Workflow

### 1. Dataset Creation

A synthetic dataset containing student employability skill scores is created.

The dataset represents realistic skill ranges for CSE graduates.

### 2. Data Loading

The Excel dataset is loaded using Pandas:

```python
df = pd.read_excel(
    "CSE_Graduate_Employability_Skill_Gap_Dataset.xlsx",
    sheet_name="Student_Dataset"
)
```

### 3. Data Examination

The dataset is inspected for:

* Columns
* Data types
* Missing values
* Dataset dimensions

```python
print(df.columns)
print(df.info())
print(df.isnull().sum())
```

### 4. Data Preprocessing

The preprocessing stage includes:

* Handling missing values
* Converting data types
* Encoding internship experience
* Creating student identifiers
* Preparing skill features
* Encoding the target variable

The target encoding is:

```text
Low    → 0
Medium → 1
High   → 2
```

### 5. Feature Engineering

The following features are prepared for machine learning:

```text
Graduation_Year
internship_encoded
Projects_Completed
programming
databases
problem_solving
communication
cloud_computing
teamwork
aptitude
```

### 6. Timestamp Creation

Because the student dataset is not naturally a time-series dataset, artificial timestamps are created for demonstrating Feast's point-in-time historical feature retrieval.

```python
base_time = pd.Timestamp(
    "2026-01-01",
    tz="UTC"
)
```

### 7. Feast Feature Store

Feast is used to manage the project's machine learning features.

The project defines:

* Student Entity
* File Data Source
* Feature View
* Feature Service

### 8. Historical Feature Retrieval

Feast retrieves historical features for model training.

```python
training_data = store.get_historical_features(
    entity_df=entity_df,
    features=feature_service
).to_df()
```

### 9. Model Training

A Decision Tree Classifier is used as the basic machine learning model.

```python
from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier(
    max_depth=4,
    random_state=42
)

model.fit(
    X_train,
    y_train
)
```

### 10. Model Evaluation

The model is evaluated using classification accuracy.

```python
from sklearn.metrics import accuracy_score

accuracy = accuracy_score(
    y_test,
    predictions
)

print(
    "Accuracy:",
    round(accuracy * 100, 2),
    "%"
)
```

### 11. Online Feature Retrieval

After training, Feast features are materialized into the online store.

The system can then retrieve features for an individual student.

Example:

```text
CSE025
```

### 12. Online Prediction

The retrieved student features are passed to the trained model.

Example output:

```text
Predicted skill-gap category: Medium
```

---

## 🧪 Machine Learning Model

### Decision Tree Classifier

The project uses a **Decision Tree Classifier** because it is simple, interpretable, and suitable for demonstrating a basic classification workflow.

Configuration:

```python
DecisionTreeClassifier(
    max_depth=4,
    random_state=42
)
```

The model predicts one of three categories:

```text
0 → Low
1 → Medium
2 → High
```

---

## 🔐 Avoiding Data Leakage

The model does **not** use the following calculated columns as input features:

```text
Skill_Gap_Score
Skill_Gap_Category
Overall_Skill_Score
Individual Skill Gap columns
```

These fields already contain information derived from the target or from the final skill-gap calculation.

Using them as model inputs would allow the model to indirectly see the answer before making its prediction.

Instead, the model learns from the student's underlying characteristics and skill scores:

```text
Programming
Databases
Problem Solving
Communication
Cloud Computing
Teamwork
Aptitude
Internship Experience
Projects Completed
Graduation Year
```

---

## 📈 Expected Output

The system produces:

### Student Classification

```text
Student ID    Predicted Category
--------------------------------
CSE010        Medium
CSE020        Low
CSE030        High
CSE040        Medium
```

### Skill Gap Categories

**Low**

Students whose skill levels are relatively close to industry expectations.

**Medium**

Students who have noticeable skill gaps and would benefit from additional training.

**High**

Students with significant gaps between their current skills and industry requirements.

---

## 🎓 Use Cases

This project can be used by:

### Universities

* Identify common student skill gaps
* Improve curriculum planning
* Design industry-oriented courses

### Placement Cells

* Identify students requiring additional training
* Plan placement preparation programs
* Prioritize technical and soft-skill training

### Students

* Understand their employability strengths
* Identify weak skill areas
* Plan personalized learning

### Training Departments

* Create targeted training programs
* Allocate training resources
* Monitor student skill development

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CSE-Graduate-Employability-Skill-Gap.git
```

```bash
cd CSE-Graduate-Employability-Skill-Gap
```

### Step 2: Open Google Colab

Upload:

```text
CSE_Employability_Feast_Exact_Adapted.ipynb
```

### Step 3: Upload the Dataset

Upload:

```text
CSE_Graduate_Employability_Skill_Gap_Dataset.xlsx
```

### Step 4: Install Dependencies

Run:

```python
!pip -q install feast==0.64.0 pyarrow
```

### Step 5: Execute the Notebook

Run the cells sequentially from top to bottom.

The notebook will:

```text
Load Dataset
      ↓
Preprocess Data
      ↓
Create Features
      ↓
Create Feast Repository
      ↓
Define Feature View
      ↓
Apply Feast
      ↓
Retrieve Historical Features
      ↓
Train Decision Tree
      ↓
Evaluate Model
      ↓
Materialize Features
      ↓
Retrieve Online Features
      ↓
Make Prediction
```

---

## 📦 Dataset Files

The repository contains:

### `CSE_Graduate_Employability_Skill_Gap_Dataset.xlsx`

Contains:

* 300 synthetic students
* Student skill scores
* Industry requirements
* Skill-gap calculations
* Skill-gap classifications
* Employability readiness
* Training recommendations

### `CSE_Employability_Feast_Exact_Adapted.ipynb`

Contains the complete implementation covering:

* Data preprocessing
* Feature engineering
* Feast setup
* Feature views
* Feature services
* Historical retrieval
* Machine learning
* Model evaluation
* Online feature retrieval
* Online prediction

---

## ⚠️ Limitations

The current implementation has some limitations.

### Synthetic Dataset

The dataset contains synthetic student records and therefore does not represent actual student populations.

### Industry Requirements

Industry expectations can change over time, so the requirement values should be updated periodically.

### Basic Machine Learning Model

The project uses a Decision Tree as an initial model. More advanced models can be evaluated in future work.

### Artificial Timestamps

The dataset does not naturally contain event timestamps, so timestamps are artificially generated for demonstrating Feast's historical feature retrieval.

These limitations are consistent with the project's original risk and mitigation discussion.

---

## 🔮 Future Enhancements

Possible future improvements include:

* Use a real student employability dataset
* Collect industry skill requirements from multiple sources
* Add more CSE technical skills
* Add soft skills and professional skills
* Use Random Forest
* Use XGBoost
* Compare multiple classification algorithms
* Hyperparameter tuning
* Cross-validation
* Feature importance analysis
* Build a student dashboard
* Add personalized training recommendations
* Integrate real-time industry skill requirements
* Deploy the model as an API
* Build a web application for students and placement officers

---

## 📊 Expected Benefits

The project aims to provide:

* Identification of employability skill gaps
* Improved placement training
* Better curriculum planning
* Personalized skill-development recommendations
* Improved alignment between academic learning and industry requirements

These benefits are part of the expected outcomes defined in the project reference.

---

## 👨‍💻 Author

**Gowtham Chaparla**

### Project

**CSE Graduate Employability Skill Gap Analysis using Machine Learning and Feast**

---

## 📜 License

This project is intended for **educational and academic purposes**.

The synthetic dataset included in this repository is created for demonstration and machine learning experimentation.

---

## ⭐ If You Find This Project Useful

If this project helped you understand:

* Machine Learning
* Feature Engineering
* Feast Feature Store
* Historical Feature Retrieval
* Online Feature Retrieval
* Employability Analytics

consider giving the repository a ⭐ on GitHub.
