# Build Guide - BigMart Sales Prediction

## Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

## Installation

1.  Clone the repository:
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  Install required dependencies:
    The project relies on standard data science libraries.
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn kagglehub
    ```

## Running the Project

1.  Open the Jupyter Notebook:
    ```bash
    jupyter notebook BigMart_Sales_Regression.ipynb
    ```

2.  Execute the Cells:
    - Run all cells sequentially from top to bottom.
    - Note: The notebook is configured to automatically download the dataset using the kagglehub library. No manual data download is required.
    - The execution flow will cover:(Refer README.md for details)
        1.  Data Loading
        2.  Data Cleaning & Preprocessing
        3.  Exploratory Data Analysis (EDA)
        4.  Feature Engineering (Encoding & Scaling)
        5.  Model Training (Linear Regression)
        6.  Evaluation (R² & RMSE)
