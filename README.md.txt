 🧠 Task 4: Logistic Regression (Classification)

 🎯 Objective
Build and evaluate a binary classification model using Logistic Regression.  
Understand how logistic regression works, how to evaluate the model, and how to tune decision thresholds.

 🧰 Tools Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

 📌 Steps Performed

 1. Data Cleaning & Preprocessing
- Dropped irrelevant columns (e.g., ID columns)
- Removed empty or unnamed columns
- Converted categorical labels (e.g., `M/B`, `yes/no`) into numeric values
- Performed One-Hot Encoding for non-binary categorical features
- Standardized numerical features for better model convergence

 2. Train–Test Split
- Split data into training and testing sets (80–20 split)
- Ensured target column was binary (0/1)

 3. Logistic Regression Model
- Trained model using `sklearn.linear_model.LogisticRegression`
- Used standardized features for optimal performance

 4. Model Evaluation
Evaluated performance using:

- **Accuracy**
- **Precision**
- **Recall**
- **Confusion Matrix**
- **Classification Report (Precision, Recall, F1-Score)**
- **ROC Curve & AUC Score**
- **Threshold tuning** to understand the Recall–Precision trade-off

5. Sigmoid Function
Visualized the sigmoid curve to understand how logistic regression converts linear output into probabilities between 0 and 1.

 📝 Key Insights
- Logistic regression is ideal for binary classification tasks.
- Standardization significantly improves model stability.
- ROC-AUC is a strong indicator of model performance on imbalanced datasets.
- Lowering threshold increases recall (fewer false negatives) but reduces precision.
- Feature scaling and proper encoding are essential for accurate predictions.

 ✅ Final Output
A fully trained and evaluated Logistic Regression classifier with:

- Confusion Matrix  
- ROC Curve  
- Precision–Recall evaluation  
- Coefficient analysis  
- Threshold tuning  
- Sigmoid visualization  

The model is ready for deployment or further optimization.
