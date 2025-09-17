# E-commerce Furniture Dataset Analysis and ML

This project analyzes an E-commerce furniture dataset from AliExpress. It focuses on data cleaning, exploratory data analysis (EDA), feature engineering, and machine learning modeling to predict the number of furniture items sold.

## 📂 Project Files

- **ecommerce_furniture_analysis.ipynb** – Jupyter Notebook containing the data analysis and ML workflow.
- **ecommerce_furniture_dataset_2024.csv** – Dataset with product details and sales information.
- **requirements.txt** – List of Python libraries needed to run the notebook.

## ✅ Features

- Data cleaning and handling missing values
- Price and discount feature engineering
- Encoding of categorical features
- Exploratory Data Analysis (EDA) with plots and insights
- Machine learning models:
  - Linear Regression
  - Random Forest Regressor
- Model evaluation with metrics like Mean Squared Error (MSE) and R² score
- Feature importance visualization

## 📦 Setup Instructions

1. **Clone this repository**

   ```bash
   git clone https://github.com/ansh12639/ecommerce-furniture-analysis.git
   cd ecommerce-furniture-analysis
   ```

2. **Create and activate a virtual environment (optional but recommended)**

   ```bash
   python -m venv env
   env\Scripts\activate      # Windows
   source env/bin/activate   # macOS/Linux
   ```

3. **Install the required libraries**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the notebook**

   ```bash
   jupyter notebook
   ```

5. Open **ecommerce_furniture_analysis.ipynb** and run all cells.

## 📂 Dataset Description

The dataset includes the following columns:

- `productTitle`: Name of the product
- `originalPrice`: Original price before discount
- `price`: Current selling price
- `sold`: Number of units sold
- `tagText`: Additional tags like “Free shipping”

## 📊 Results

- Distribution of sold items
- Relationship between price and sales
- Effect of discounts on sales volume
- Model performance evaluation
- Feature importance insights

## 📢 Contributions

Feel free to fork this repository, add new features, improve models, or share insights!

## 📜 License

This project is open for learning and educational purposes.
