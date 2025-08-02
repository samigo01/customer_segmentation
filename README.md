
# 🧠 Customer Segmentation – Unsupervised Clustering Project

## 📌 Overview

This project applies **unsupervised machine learning** techniques to segment customers into meaningful groups based on their purchasing behavior and demographics. Clustering helps businesses target marketing efforts effectively and improve customer engagement.

---

## 🎯 Objective

To group similar customers using unsupervised learning (KMeans clustering) and visualize the clusters to gain insights into customer behavior.

---

## 📊 Dataset

- Dataset typically includes features like:
  - `CustomerID`, `Age`, `Annual Income`, `Spending Score`, etc.
- Data source: Mall Customer Segmentation dataset or similar

---

## 🔍 Workflow

### 1. Data Preprocessing
- Cleaned missing values, renamed columns
- Converted data types and removed outliers

### 2. Exploratory Data Analysis (EDA)
- Used seaborn and matplotlib for distributions and bivariate analysis
- Generated correlation heatmaps

### 3. Clustering Models
- KMeans Clustering with Elbow Method to determine optimal clusters
- Visualized clusters using PCA and Yellowbrick

### 4. Interpretation
- Analyzed clusters based on spending and income patterns

---

## ✅ Results

- Customers grouped into clusters like:
  - High income & high spenders
  - Low income & low spenders
  - Young spenders vs mature savers, etc.

---

## 🛠️ Technologies Used

- Python (Jupyter Notebook)
- Libraries:
  - pandas, numpy
  - matplotlib, seaborn
  - scikit-learn, yellowbrick

---

## 📁 Repository Structure

```
customer-segmentation/
│
├── Customer_Segmentation_Unsupervised_Clustering.ipynb  # Main notebook
├── README.md                                            # Project overview
└── requirements.txt                                     # Python dependencies
```

---

## 🚀 How to Run

1. Install required libraries:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the notebook using Jupyter:
   ```bash
   jupyter notebook Customer_Segmentation_Unsupervised_Clustering.ipynb
   ```

---

## 📬 Contact

- 📧 your-email@example.com
- 💼 LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- 🧑‍💻 GitHub: [Your GitHub](https://github.com/yourusername)

---

## ⚠️ Disclaimer

This project is for educational and demonstration purposes. For production use, further optimization and validation is recommended.

---
