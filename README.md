# Digital Marketing Ad Click Prediction
## Logistic Regression 

A machine learning classification project that predicts whether a user will click on a digital advertisement. The project uses Logistic Regression as the primary model and explores class-imbalance handling techniques and a K-Nearest Neighbors (KNN) model for comparison.


**Business Problem**
AdVantage Analytics, a digital advertising platform, wants to improve the relevance and effectiveness of its ad placements. Showing advertisements to users who are unlikely to click can waste advertising spend and reduce campaign performance.

The objective is to use historical user, advertisement, and interaction data to predict the probability of an ad click. These predictions can help the platform make more informed ad-delivery decisions and work toward improving Click-Through Rate (CTR).


**Project Objectives**
- Build a binary classification model to predict whether an advertisement will be clicked.
- Explore user, demographic, device, advertisement, and interaction-related features.
- Identify and prepare the data for machine learning.
- Evaluate the model using classification metrics.
- Address class imbalance and compare model behavior.


**Dataset**
The notebook reads a CSV file named ad_click_data - LMS.csv. The target column is:
- Clicked: 1 means the user clicked the advertisement; 0 means the user did not click.
The notebook excludes User_ID and Ad_ID from the predictors because they are unique identifiers.

The analysis covers features such as:
- Age and gender
- Geographic location
- Time spent on site
- Ad position, device type, and ad category
- Time of day and day of week
- Previous clicks
- Other interaction-related fields available in the dataset

**Note:** The CSV dataset is included in this repository.  Update the file path in the notebook to match your local dataset location.
**Technologies and Librarie**s
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (imblearn)


**Project Workflow**

1. **Import and inspect data** – Load the CSV and review its shape, data types, descriptive statistics, missing values, and duplicate records.

2.**Exploratory Data Analysis (EDA)** – Explore the target distribution, numerical features, and potential outliers using summary statistics and visualizations.

3.**Define features and target** – Set Clicked as the target and remove User_ID and Ad_ID from the input features.

4. **Train-test split** – Split the data into training and testing sets using an 80:20 ratio (random_state=17).

5.**Data preprocessing**
   - Fill missing numerical values using the median.
   - Fill missing categorical values using the mode.
   - Replace the Other category in Gender with the training-set mode.
   - Encode categorical variables using one-hot encoding.
   - Scale selected numerical features using StandardScaler; Previous_Clicks is excluded from scaling in the notebook.

6. **Logistic Regressio**n – Train a baseline Logistic Regression classifier and generate class predictions and click probabilities.

7.**Model evaluation** – Evaluate predictions with confusion matrices, classification reports, accuracy, precision, recall, F1-score, ROC-AUC, and other metrics.

8. **Class imbalance handling** – Explore class_weight='balanced', Random Undersampling, Random Oversampling, and SMOTE.

9. **SMOTE-based model** – Train another Logistic Regression model using SMOTE-resampled training data and evaluate it on the original test set.

10.**KNN comparison** – Apply K-Nearest Neighbors to the SMOTE-resampled training data and examine different values of K.


**Model Evaluation**
The notebook reports the following results for the baseline Logistic Regression model on the test set:
Metric	Result
Accuracy	0.88
Precision (Clicked = 1)	0.99
Recall (Clicked = 1)	0.83
F1-score (Clicked = 1)	0.91
ROC-AUC (as calculated in the notebook)	0.9097


The test classification report shows that the model identifies clicked ads with high precision, while recall indicates that some actual clicks are still missed. This is important for the business objective because missing likely ad clicks may reduce opportunities to improve CTR.

After SMOTE, the notebook reports a test-set accuracy of approximately 0.87, with precision of 0.99 and recall of 0.83 for the clicked class. Results should be interpreted using the untouched test set rather than the resampled training data.

Metrics are taken from the notebook's saved outputs and may vary if the dataset, preprocessing, or model settings change.

**Repository Structure**
Digital-Marketing-Ad-Click-Prediction/
│
├── Logistic Regression Project(Digital Marketing).ipynb
├── ad_click_data - LMS.csv
|__
└── README.md


**How to Run the Project**
1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
4. Place ad_click_data - LMS.csv in your project folder, if you have permission to use and share it.
5. Open the notebook:
   jupyter notebook
6. Open Logistic Regression Project(Digital Marketing).ipynb.
7. Update the pd.read_csv() path in the notebook to point to your dataset.
8. Run the notebook cells in order.


**Key Takeaways**
- Logistic Regression provides a useful baseline for predicting ad-click behavior.
- Accuracy alone does not describe classification performance; precision, recall, F1-score, and the confusion matrix are also important.
- Class-imbalance techniques such as class weighting, undersampling, oversampling, and SMOTE can be explored to understand their effect on model performance.
- The model's predictions could support more data-driven ad targeting, subject to further validation and deployment testing.


**Future Improvements**
  - Use a preprocessing pipeline to keep training and test transformations consistent.
- Tune the classification threshold according to the business cost of false positives and false negatives.
- Compare Logistic Regression and KNN using cross-validation and consistent test-set metrics.
- Evaluate probability-based ROC-AUC and PR-AUC using predicted probabilities.
- Test the model on new campaign data and monitor performance over time.
- Develop a simple application or API for making ad-click predictions.

**Author
Aniket Yadav**
