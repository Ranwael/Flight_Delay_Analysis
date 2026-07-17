# ✈️ Flight Delay Prediction & Data Mining Analysis

A data mining and machine learning project focused on analyzing airline flight delays, discovering hidden patterns in flight operations, and building predictive models to classify flight delay outcomes.

The project applies a complete data mining workflow, including data preprocessing, exploratory data analysis (EDA), clustering, association rule mining, and classification using machine learning algorithms.

---

## 📌 Project Objectives

- Analyze historical flight delay data
- Identify factors affecting flight delays
- Discover hidden relationships using association rule mining
- Cluster flights based on operational characteristics
- Build predictive models for delay classification
- Compare machine learning algorithms for performance

---

# 🛠 Technologies Used

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Environment | Jupyter Notebook |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Data Mining | MLxtend |

---

# 📊 Dataset

The project uses an airline flight delay dataset containing operational flight information such as departure times, arrival delays, airline information, airports, and other flight-related attributes.

> **Note:** The dataset is not currently included in this repository. When available, place it in:

```text
data/MainFlight-Dataset.csv
```

---

# 🔍 Project Workflow

## 1. Data Exploration

- Dataset inspection
- Missing value analysis
- Duplicate detection
- Data type validation

## 2. Data Preprocessing

- Handling missing values
- Removing duplicates
- Outlier detection
- Data cleaning
- Feature preparation

## 3. Exploratory Data Analysis

- Delay distribution analysis
- Flight statistics visualization
- Correlation analysis
- Feature relationships

## 4. Clustering

The project applies clustering techniques to group flights with similar operational characteristics and identify hidden patterns in the dataset.

---

## 5. Association Rule Mining

Frequent pattern mining is performed to discover relationships between flight attributes and delay occurrences.

---

## 6. Machine Learning Models

### 🌳 Decision Tree Classifier

Used to classify flight delay outcomes based on multiple flight characteristics.

### 📈 Naive Bayes Classifier

Implemented to compare classification performance with Decision Trees.

---

# 📈 Results

The project demonstrates a complete end-to-end data mining workflow by combining:

- Data preprocessing
- Exploratory analysis
- Clustering
- Association rule mining
- Machine learning classification

The comparison of different analytical techniques provides insights into factors influencing airline delays and highlights the strengths of different predictive approaches.

---

# 🚀 Getting Started

## Clone the repository

```bash
git clone git@github.com:Ranwael/Flight_Delay_Analysis.git
cd Flight_Delay_Analysis
```

## Install dependencies

```bash
pip install -r requirements.txt
```

## Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
AirlineDelayAnalysis_DataMining.ipynb
```

---

# 📁 Project Structure

```
Flight_Delay_Analysis/
│
├── AirlineDelayAnalysis_DataMining.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
```

---

# 🔮 Future Improvements

- Train additional machine learning models
- Hyperparameter optimization
- Flight delay prediction using ensemble methods
- Interactive dashboard for flight analytics
- Automated model evaluation pipeline

---

# 👩‍💻 Author

**Raneem Wael**

Developed as part of a Data Mining & Machine Learning academic project.

---

# 📄 License

This project is shared for educational and portfolio purposes.
