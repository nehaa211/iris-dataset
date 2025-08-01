Iris Classification using Random Forest

 Overview
This Python script trains a Random Forest model to classify Iris flower species using training data and then predicts classifications on test data.
It utilizes pandas for data manipulation and scikit-learn for model training.

 Files
- iris-train.xlsx: Excel file containing training features and labels.
- iris-test.xlsx: Excel file for testing the model’s predictions.

 Dependencies
Make sure to install the following libraries before running the script:
pip install pandas scikit-learn openpyxl


 How It Works
- Data Loading
- Reads training data from iris-train.xlsx
- Splits into features (X) and labels (y)
- Model Training
- Initializes a RandomForestClassifier
- Fits the model on training data
- Prediction
- Loads test data from iris-test.xlsx
- Predicts labels using the trained model
- Results
- Displays predicted vs actual labels
- Combines them into a DataFrame (ans) for analysis

 
 Sample Output
Predicted: ['setosa', 'versicolor', 'virginica', ...]
Actual: ['setosa', 'versicolor', 'virginica', ...]


 Notes
- Ensure .xlsx files are correctly formatted with feature columns followed by a label column.
- You may want to save ans to an Excel or CSV file for record-keeping or analysis.
ans.to_excel("results.xlsx", index=False)



