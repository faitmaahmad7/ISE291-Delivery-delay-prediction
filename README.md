# ISE291-Delivery-delay-prediction
Predicting Delivery Delays in E-Commerce

Project Objectives

The objective of this project is to predict whether an e-commerce order will arrive late at the time of purchase. The project aims to help sellers and logistics teams identify risky orders and take early action.

Dataset

The project uses the Brazilian Olist E-Commerce Dataset from Kaggle. After combining five data files, the dataset contained 96,470 eligible orders and 18 predictors.

Dataset source:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Methodology

* Combined and cleaned the data files.
* Handled missing values using the median and “Unknown” categories.
* Removed training outliers using the IQR method.
* Applied one-hot encoding, standardization, and feature engineering.
* Excluded information that could cause data leakage.
* Split the data into 80% training and 20% testing.
* Applied three-fold stratified cross-validation.
* Compared Decision Tree, Random Forest, and AdaBoost using F1-score.

Key Findings

Random Forest achieved the highest validation F1-score of 0.2563 and was selected as the final model.

The final model achieved:

* Accuracy: 76.51%
* Recall: 59.98%
* Precision: 16.36%
* F1-score: 0.2570

The model successfully identified 784 late orders. Promised delivery lead time was the most important individual predictor.

Conclusion

The model can help logistics teams identify orders at risk of delay. However, further improvements are needed to reduce false alerts and improve prediction performance.

How to Run

1. Download the dataset from Kaggle.
2. Place the CSV files in the required directories.
3. Open the Jupyter Notebook.
4. Run all cells.

Author

Fatimah Alabdullatif

