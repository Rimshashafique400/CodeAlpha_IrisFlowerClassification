# 🌸 Iris Flower Classification
### CodeAlpha Data Science Internship — Task 1
---

## 📌 Project Overview
This project classifies Iris flowers into 3 species — Setosa, 
Versicolor, and Virginica — based on their sepal and petal 
measurements using a Random Forest Classifier.

---

## 📊 Dataset
- Total Records: 150 flowers
- Total Species: 3 (50 each — perfectly balanced)
- Source: CodeAlpha Internship Dataset

### Features:
| Column | Description |
|--------|-------------|
| SepalLengthCm | Length of sepal in cm |
| SepalWidthCm | Width of sepal in cm |
| PetalLengthCm | Length of petal in cm |
| PetalWidthCm | Width of petal in cm |
| Species | Flower species (Target) |

---

## 🛠️ Libraries Used
```python
pandas
numpy
matplotlib
seaborn
scikit-learn
```

---

## 🔄 Project Workflow
```
1. Import Libraries
2. Load & Explore Dataset
3. Data Visualization
4. Data Preprocessing & Encoding
5. Train Random Forest Classifier
6. Model Evaluation
7. Confusion Matrix Visualization
8. Feature Importance Analysis
```

---

## 📈 Model Performance

| Metric | Result |
|--------|--------|
| Algorithm | Random Forest Classifier |
| Trees | 100 |
| Train Size | 120 flowers |
| Test Size | 30 flowers |
| Accuracy | **High** |

---

## 🔍 Key Insights
- **Petal measurements** are more important than Sepal measurements
- **Iris Setosa** is the easiest species to identify
- **Versicolor & Virginica** have some similarity
- Dataset is perfectly balanced with 50 flowers per species

---

## 🚀 How to Run
1. Clone the repository
2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
3. Open `iris_classification.ipynb` in VS Code
4. Run all cells 

---
##   Repositery structure
CodeAlpha_IrisFlowerClassification/
├── iris_classification.ipynb   # Main notebook with all code
├── Iris.csv                    # Dataset (150 flowers)
├── README.md                   # Project documentation
├── Iris flower data analysis.png       # 4 graphs of data exploration
├── confusion matrix.png    # Confusion matrix heatmap
└── imporatnce score.png  # Feature importance bar chart

---

## 👨‍💻 Author- Rimsha Shafique
- Internship: CodeAlpha Data Science Internship
- **Task:** Task 1 — Iris Flower Classification

---
