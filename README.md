## Wine Quality Classification with KNN and PCA

This project analyzes the Wine Quality dataset to classify wine types using a K-Nearest Neighbors (KNN) classifier. The workflow includes:

- **Data Cleaning:** Removed missing values and duplicate rows from the dataset.
- **Feature Scaling:** Standardized the features using `StandardScaler`.
- **Model Training (Without PCA):** Trained a KNN classifier on the full set of features and measured both accuracy and computation time.
- **Dimensionality Reduction (With PCA):** Applied Principal Component Analysis (PCA) to reduce the number of features, then trained a KNN classifier on the reduced dataset. Measured accuracy and computation time.
- **Comparison:** Compared the classification accuracy and time taken for KNN with and without PCA to demonstrate the optimization achieved by reducing dimensionality.

All code and results are available in the Jupyter notebook (`code.ipynb`). This project demonstrates the impact of PCA on both model performance and computational efficiency.
