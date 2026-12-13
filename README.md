# 🚚 ML Delivery Time Prediction

A Machine Learning project that predicts the estimated delivery time of food orders based on delivery distance, weather conditions, traffic levels, vehicle type, and number of ordered items.

The objective of this project is to develop a predictive model using historical delivery data and demonstrate a complete Machine Learning pipeline, from raw data processing to model training and evaluation.

---

# 🎯 Project Objectives

- Predict estimated food delivery time using Machine Learning.
- Understand the relationship between delivery factors and delivery duration.
- Perform data cleaning and preprocessing.
- Explore the dataset using Exploratory Data Analysis (EDA).
- Train and evaluate a Linear Regression model.
- Demonstrate an end-to-end Machine Learning workflow.

---

# ✨ Key Features

- 📊 **Data Exploration:** Analyze delivery data and identify important patterns.
- 🧹 **Data Cleaning:** Handle missing values and remove duplicate records.
- 📈 **Exploratory Data Analysis:** Visualize relationships between delivery features and delivery time.
- ⚙️ **Data Preprocessing:** Prepare numerical and categorical variables for model training.
- 🤖 **Machine Learning:** Train a Linear Regression model.
- 📉 **Model Evaluation:** Evaluate predictions using Mean Squared Error (MSE) and R² Score.
- 🚀 **Prediction:** Estimate delivery time based on input delivery characteristics.

---

# 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab / Jupyter Notebook |
| Data Manipulation | Pandas |
| Numerical Computing | NumPy |
| Data Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Version Control | Git & GitHub |

---

# 📂 Dataset Information

**Dataset:** Food Delivery Time Prediction

**Source:** Kaggle

Dataset link: https://www.kaggle.com/datasets/denkuznetz/food-delivery-time-prediction

The dataset contains information about food delivery orders and their corresponding delivery times.

### Dataset Features

| Feature | Description | Type |
|---|---|---|
| DistanceKM | Distance between restaurant/store and customer | Numerical |
| Weather | Weather conditions | Categorical |
| TrafficLevel | Traffic congestion level | Categorical |
| VehicleType | Delivery vehicle type | Categorical |
| NumItems | Number of items in an order | Numerical |
| DeliveryTimeMin | Actual delivery duration in minutes | Target |

### Dataset Statistics

| Description | Records |
|---|---:|
| Original dataset | 355 |
| Duplicate records removed | 5 |
| Cleaned dataset | 350 |
| Missing values initially found | 7 |

The seven missing values were handled using numerical column mean imputation.

---

# 🔄 Machine Learning Workflow

The project follows a structured Machine Learning pipeline.

### 1. Data Collection
Load the food delivery dataset from a CSV file using Pandas.

### 2. Data Understanding
- Inspect dataset dimensions.
- Identify column names and data types.
- Examine statistical summaries.
- Understand numerical and categorical variables.

### 3. Data Cleaning
- Identify missing values.
- Detect duplicate records.
- Remove duplicate rows.
- Fill missing numerical values using column means.

### 4. Exploratory Data Analysis (EDA)

Analyze the relationship between delivery time and different input variables.

Key variables include:
- Delivery distance.
- Weather conditions.
- Traffic levels.
- Vehicle types.
- Number of ordered items.

### 5. Feature Preparation

Prepare the independent variables and target variable for the regression model.

- Independent variables: DistanceKM, Weather, TrafficLevel, VehicleType, NumItems.
- Target variable: DeliveryTimeMin.

Categorical features must be appropriately encoded before fitting Linear Regression.

### 6. Train-Test Split

Separate the dataset into training and testing subsets using Scikit-learn's `train_test_split`.

### 7. Model Training

Train a Linear Regression model using Scikit-learn.

### 8. Model Evaluation

Evaluate the trained model using:

- Mean Squared Error (MSE)
- R² Score

These metrics help assess prediction error and how well the model explains variation in delivery time.

---

# 🤖 Machine Learning Model

The project uses **Linear Regression**, a supervised Machine Learning algorithm for predicting continuous numerical values.

### Model Implementation

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# Initialize the model
model = LinearRegression()

# Train the model
model.fit(X_train, y_train)

# Generate predictions
y_pred = model.predict(X_test)

# Evaluate the model
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)
```

### Evaluation Metrics

**Mean Squared Error (MSE)**

Measures the average squared difference between actual and predicted delivery times.

\[
MSE = \frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
\]

**R² Score**

Measures how much of the variation in the target variable is explained by the regression model.

\[
R^2 = 1-\frac{\sum(y_i-\hat{y}_i)^2}{\sum(y_i-\bar{y})^2}
\]

**TODO:** Add the actual MSE and R² values obtained from the executed notebook.

---

# 📁 Project Structure

```text
ML-Delivery-Time-Prediction/
│
├── data/
│   └── delivery_times.csv
│
├── Delivery_Time_Pipeline_Lab1.ipynb
│
└── README.md
```

---

# 🚀 Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook or Google Colab

### 1. Clone the Repository

```bash
git clone https://github.com/anishadhikari7/ML-Delivery-Time-Prediction.git

cd ML-Delivery-Time-Prediction
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### 3. Dataset Setup

Ensure the dataset is placed in the following location:

```text
data/delivery_times.csv
```

The notebook expects this relative file path.

### 4. Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Delivery_Time_Pipeline_Lab1.ipynb
```

Alternatively, upload the notebook to Google Colab and upload or mount the dataset in the expected directory.

Execute the notebook cells sequentially to reproduce the Machine Learning workflow.

---

# 📊 Results and Evaluation

The trained Linear Regression model is evaluated using Mean Squared Error and R² Score.

**TODO: Add verified results from the final model execution.**

Recommended visualizations:
- Actual vs Predicted Delivery Time.
- Feature correlation heatmap.
- Delivery distance vs delivery time.
- Residual distribution.

---

# 🔮 Future Improvements

- Experiment with Random Forest Regression.
- Explore Decision Tree and Gradient Boosting models.
- Perform feature importance analysis.
- Apply cross-validation.
- Improve feature engineering.
- Compare different regression algorithms.
- Develop an interactive web application for real-time delivery time prediction.
- Deploy the trained model as an API.

---

# 👨‍💻 Developer

**Anish Adhikari**

Computer Engineering Student

GitHub: https://github.com/anishadhikari7

---

# 🙏 Acknowledgements

- Kaggle for providing the food delivery prediction dataset.
- Scikit-learn for Machine Learning tools.
- Pandas and NumPy for data processing.
- Matplotlib for data visualization.

