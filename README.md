# House Price Prediction

## Overview

House Price Prediction is a Machine Learning project that predicts residential property prices based on various housing features such as area, number of bedrooms, bathrooms, parking availability, and other property characteristics.

The project uses Regression techniques to analyze housing data and estimate property values, helping buyers, sellers, and real estate professionals make data-driven decisions.

---

## Features

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Categorical feature encoding
- Feature selection
- House price prediction using Regression
- Model evaluation and performance analysis
- Real estate price estimation

---

## Dataset

The dataset contains housing-related features such as:

| Feature | Description |
|----------|------------|
| area | Property area in square feet |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| stories | Number of floors |
| parking | Parking spaces available |
| mainroad | Access to main road |
| guestroom | Guest room availability |
| basement | Basement availability |
| hotwaterheating | Hot water heating availability |
| airconditioning | Air conditioning availability |
| furnishingstatus | Furnishing status |
| price | House price (Target Variable) |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/house-price-prediction.git
cd house-price-prediction
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

## Project Workflow

1. Load the housing dataset
2. Explore and analyze the data
3. Handle missing values
4. Encode categorical variables
5. Split the dataset into training and testing sets
6. Train the regression model
7. Generate house price predictions
8. Evaluate model performance
9. Analyze prediction results

---

## Data Preprocessing

### Encoding Categorical Features

```python
X_encoded = pd.get_dummies(X)
```

### Train-Test Split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X_encoded,
    y,
    test_size=0.2,
    random_state=42
)
```

---

## Model Training

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```

---

## Prediction

```python
predictions = model.predict(X_test)
```

---

## Model Evaluation

The model performance is evaluated using:

### Mean Squared Error (MSE)

```python
from sklearn.metrics import mean_squared_error

mse = mean_squared_error(y_test, predictions)
```

### R² Score

```python
from sklearn.metrics import r2_score

r2 = r2_score(y_test, predictions)
```

---

## Example Results

```text
MSE: 1902773099.37
R² Score: 0.77
```

The model explains approximately 77% of the variance in house prices, indicating good predictive performance.

---

## Project Structure

```text
house price prediction.ipynb
Housing.csv
README.md
```

---

## Applications

- Real estate valuation
- Property investment analysis
- Housing market forecasting
- Automated pricing systems
- Property recommendation platforms

---

## Future Improvements

- Polynomial Regression
- Random Forest Regressor
- XGBoost Regressor
- Hyperparameter tuning
- Feature engineering
- Interactive web application
- Real-time property valuation system

---

## License

This project is intended for educational and learning purposes.
