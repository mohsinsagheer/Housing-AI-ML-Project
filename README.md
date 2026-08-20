# Housing Price Prediction — Machine Learning

A machine learning regression project that predicts housing prices using different supervised learning algorithms. The project focuses on understanding the complete machine learning workflow, from data preprocessing and exploratory analysis to model training, evaluation, comparison, and hyperparameter tuning.

## 📌 Project Overview

The goal of this project is to build machine learning models capable of predicting house prices based on features available in a housing dataset.

Multiple regression algorithms are trained and evaluated to determine which model performs best for the given dataset.

## 🧠 Machine Learning Workflow

The project currently follows this workflow:

1. Load and inspect the housing dataset
2. Data preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature selection
5. Train-test split
6. Multiple Linear Regression
7. Model evaluation using:

   * Mean Squared Error (MSE)
   * Root Mean Squared Error (RMSE)
   * Mean Absolute Error (MAE)
   * R² Score
8. Residual analysis
9. Decision Tree Regression
10. Random Forest Regression
11. Model comparison
12. Random Forest hyperparameter tuning

## 🤖 Models Used

### Multiple Linear Regression

Used as the baseline regression model to establish a performance benchmark.

### Decision Tree Regression

A tree-based regression algorithm capable of learning nonlinear relationships between housing features and prices.

### Random Forest Regression

An ensemble learning algorithm that combines multiple decision trees to improve prediction performance and reduce overfitting.

### Hyperparameter Tuning

`GridSearchCV` is used to search for better Random Forest hyperparameters using cross-validation.

## 📊 Model Evaluation

The models are evaluated using the following metrics:

| Metric | Description                  | Better Value |
| ------ | ---------------------------- | ------------ |
| MSE    | Mean Squared Error           | Lower        |
| RMSE   | Root Mean Squared Error      | Lower        |
| MAE    | Mean Absolute Error          | Lower        |
| R²     | Coefficient of Determination | Higher       |

A model comparison is performed to determine which algorithm provides the best prediction performance.

## 📈 Visualizations

The project includes visualizations such as:

* Exploratory data analysis plots
* Actual vs. predicted house prices
* Residual plots
* Model performance comparisons

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## 📁 Project Structure

```text

House-Pricing-Agent/

    <!-- Files containing Data -->
    ── Housing_Data_CLR.csv
    ── Housing_Data_Downloaded.csv

    <!-- Jupyter Code Files -->
    ── Linear_Regression.ipynb
    ── Multiple_Linear_Regression.ipynb

    ── README.md
```

> The exact structure can be modified depending on how your project files are currently organized.

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/housing-price-prediction.git
```

Navigate into the project:

```bash
cd housing-price-prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ Running the Project

If the project uses Jupyter Notebook:

```bash
jupyter notebook
```

Open the housing price prediction notebook and run the cells sequentially.

## 📋 Current Results

The project currently evaluates:

| Model                      | MSE | RMSE | MAE | R² |
| -------------------------- | --: | ---: | --: | -: |
| Multiple Linear Regression |   — |    — |   — |  — |
| Decision Tree Regression   |   — |    — |   — |  — |
| Random Forest Regression   |   — |    — |   — |  — |
| Tuned Random Forest        |   — |    — |   — |  — |

The final values can be added after completing model evaluation.

## 🔍 Future Improvements

Potential future improvements include:

* Feature importance analysis
* Additional feature engineering
* Testing additional regression algorithms
* Further hyperparameter optimization
* Cross-validation comparison
* Error analysis
* Model deployment
* Creating a simple web interface for predictions

## 🎯 Learning Objectives

This project was created to practice the fundamentals of supervised machine learning and regression, including:

* Data preprocessing
* Exploratory Data Analysis
* Feature selection
* Regression algorithms
* Model evaluation
* Residual analysis
* Ensemble learning
* Hyperparameter tuning
* Model comparison

## 👨‍💻 Author

**Mohsin Sagheer**

---

⭐ This project is part of my journey in learning Artificial Intelligence and Machine Learning.
