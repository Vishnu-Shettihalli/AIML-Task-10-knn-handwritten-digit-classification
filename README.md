# KNN – Handwritten Digit Classification

## 📌 Internship Task 10 (AI & ML Internship)

This project demonstrates the implementation of the **K-Nearest Neighbors (KNN)** algorithm
for handwritten digit classification using the **Scikit-learn Digits dataset**.
The task focuses on understanding distance-based classification, feature scaling,
hyperparameter tuning, and model evaluation.

---

## 🎯 Objectives
- Understand how KNN works for classification problems
- Learn why feature scaling is critical for distance-based algorithms
- Experiment with different K values and analyze performance
- Evaluate the model using accuracy and confusion matrix
- Visualize predictions for better interpretability

---

## 📊 Dataset
- **Source:** Scikit-learn built-in Digits dataset
- **Samples:** 1797 handwritten digit images
- **Image Size:** 8 × 8 pixels
- **Features:** 64 pixel intensity values per image
- **Classes:** Digits from 0 to 9

---

## 🛠 Tools & Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 🧠 Methodology

1. **Dataset Loading & Understanding**
   - Loaded the digits dataset and verified feature and label shapes
   - Confirmed dataset suitability for supervised classification

2. **Data Visualization**
   - Visualized sample digit images to verify correct labeling

3. **Train-Test Split**
   - Split data into 80% training and 20% testing sets
   - Used stratified sampling to preserve class distribution

4. **Feature Scaling**
   - Applied `StandardScaler` since KNN relies on distance calculations
   - Ensured no data leakage by fitting scaler only on training data

5. **Model Training**
   - Trained KNN with an initial K value of 3
   - Evaluated baseline accuracy

6. **Hyperparameter Tuning**
   - Tested K values: 3, 5, 7, 9
   - Stored accuracy results for comparison

7. **Model Selection**
   - Plotted Accuracy vs K graph to identify optimal K value

8. **Model Evaluation**
   - Generated and analyzed confusion matrix
   - Identified common misclassifications

9. **Prediction Visualization**
   - Displayed test images with predicted and true labels

---

## 📈 Results
- Accuracy varies with different K values
- Optimal K was selected based on highest test accuracy
- Confusion matrix showed strong diagonal dominance, indicating good classification performance

---

## 📂 Project Structure
```
AIML task-10/
│
├── notebook/
│ └── knn_digits_classification.ipynb
│
├── outputs/
│ ├── accuracy_vs_k.png
│ ├── sample_predictions.png
│ ├── sample_dataset.png
│ └── confusion_matrix.png
│
├── README.md
└── Report.txt
```

---

## ✅ Key Learnings
- KNN performance is highly dependent on the choice of K
- Feature scaling is mandatory for distance-based algorithms
- Visual evaluation complements numerical metrics like accuracy
- Proper project structure improves reproducibility and readability

---

## 📌 Conclusion
This task provided hands-on experience with KNN classification and reinforced the
importance of preprocessing, hyperparameter tuning, and model evaluation in
machine learning workflows.
