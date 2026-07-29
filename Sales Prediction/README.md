# 📈 Sales Prediction

## 📌 Project Overview

Sales prediction is the process of forecasting future product sales based on various advertising expenditures. In this project, a **Linear Regression** model is developed to predict sales using advertising budgets spent on **TV, Radio, and Newspaper** platforms.

The project demonstrates the complete Machine Learning workflow, including data exploration, visualization, model training, evaluation, and prediction.

---

## 🎯 Objective

The main objective of this project is to build a machine learning model that accurately predicts product sales based on advertising investments. These predictions can help businesses optimize their marketing budgets and improve decision-making.

---

## 📂 Dataset

The dataset contains **200 observations** with the following features:

| Feature   | Description                     |
| --------- | ------------------------------- |
| TV        | TV advertising budget           |
| Radio     | Radio advertising budget        |
| Newspaper | Newspaper advertising budget    |
| Sales     | Product sales (Target Variable) |

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

* Distribution of numerical features using Histograms
* Pair Plot to understand feature relationships
* Correlation Heatmap
* Box Plots for Outlier Detection
* Scatter Plots between advertising budgets and Sales

### Key Insights

* TV advertising has the strongest positive relationship with Sales.
* Radio advertising also contributes positively to Sales.
* Newspaper advertising has the weakest influence on Sales.
* No missing values were found in the dataset.
* The dataset is clean and suitable for Linear Regression.

---

## 📊 Visualizations

### Feature Distribution

![Feature Distribution](images/feature_distribution.png)

### Pair Plot

![Pair Plot](images/pairplot.png)

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

### Box Plot Analysis

![Box Plot](images/boxplot.png)

### TV Advertising vs Sales

![TV vs Sales](images/tv_vs_sales_scatterplot.png)

### Radio Advertising vs Sales

![Radio vs Sales](images/radio_vs_sales_scatterplot.png)

### Newspaper Advertising vs Sales

![Newspaper vs Sales](images/newspaper_vs_sales_scatterplot.png)

---

## 🤖 Machine Learning Model

**Algorithm Used**

* Linear Regression

### Workflow

* Data Loading
* Data Exploration
* Exploratory Data Analysis
* Feature Selection
* Train-Test Split
* Model Training
* Model Evaluation
* Sales Prediction
* Model Saving

The trained Linear Regression model is saved as `sales_prediction_model.pkl` using Joblib for future predictions.

---

## 📈 Model Evaluation

The model was evaluated using the following metrics:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

### 📊 Model Performance

| Metric | Score |
|--------|-------|
| MAE | 1.2748262109549344 |
| MSE | 2.9077569102710923 |
| RMSE | 1.7052146229349232 |
| R² Score | 0.9059011844150826 |

### Actual vs Predicted Sales

![Actual vs Predicted Sales](images/actual_vs_predicted_sales.png)

The Linear Regression model achieved an R² score of 0.90, indicating that the model explains approximately 90% of the variation in sales based on advertising expenditure.

---

## 📁 Project Structure

```text
Sales-Prediction/
│
├── Sales_Prediction.ipynb
├── README.md
├── requirements.txt
├── sales_prediction_model.pkl   # Trained Linear Regression model
│
├── dataset/
│   └── sales.csv
│
└── images/
    ├── feature_distribution.png
    ├── pairplot.png
    ├── correlation_heatmap.png
    ├── boxplot.png
    ├── tv_vs_sales_scatterplot.png
    ├── radio_vs_sales_scatterplot.png
    ├── newspaper_vs_sales_scatterplot.png
    └── actual_vs_predicted_sales.png
```

---

## 🚀 How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/deepthireddy2605/Sales-Prediction.git
```

2. Navigate to the project directory

```bash
cd Sales-Prediction
```

3. Install the required libraries

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook

```bash
jupyter notebook
```

5. Open **Sales_Prediction.ipynb** and run all the cells.

---

## 📷 Project Results

The notebook includes:

* Data Exploration
* Data Visualization
* Correlation Analysis
* Linear Regression Model
* Performance Evaluation
* Sales Prediction for New Advertising Budgets

---

## 🎯 Conclusion

This project demonstrates how Linear Regression can be used to predict product sales based on advertising expenditures. The analysis shows that TV advertising has the greatest impact on sales, while Newspaper advertising contributes the least. The trained model provides reliable predictions and can assist businesses in making data-driven marketing decisions.

---

## 📌 Future Improvements

* Implement multiple regression algorithms for comparison.
* Perform feature engineering to improve model performance.
* Build a web application using Flask or Streamlit for real-time sales prediction.
* Deploy the trained model on a cloud platform.

---

## 👩‍💻 Author

**Deepthi Kalluri**

If you found this project useful, feel free to ⭐ the repository and connect with me on LinkedIn.
