# 📈 Experience vs Salary Prediction (Linear Regression)

A simple and clean Machine Learning project demonstrating **Linear Regression** using Python, NumPy, Scikit-Learn, and Matplotlib.  
This project predicts an employee's **salary (in lakhs)** based on their **years of experience** and visualizes the regression line.

---

## 🚀 Project Overview

This project covers:
- Preparing input and output data  
- Training a Linear Regression model  
- Generating predictions  
- Calculating important regression evaluation metrics  
- Visualizing actual vs predicted salary using a graph  

This is a great project for beginners starting with Machine Learning.

---

## 📂 Project Structure

Experience-Salary-Regression/
│
├── experience_salary.py # Main Python file
├── README.md # Project Documentation
└── requirements.txt # Dependencies

yaml
Copy code

---

## 🧠 Concepts Used

- Linear Regression  
- Training ML Models  
- Evaluation Metrics  
  - Mean Squared Error (MSE)  
  - Mean Absolute Error (MAE)  
  - Root Mean Squared Error (RMSE)  
  - R² Score  
- Data Visualization (Matplotlib)

---

## 🛠️ Technologies Used

- Python 3.8+
- NumPy
- Matplotlib
- Scikit-Learn

---

## 📊 Output Metrics (Example)

| Metric | Description | Value (Example) |
|--------|-------------|-----------------|
| **MSE** | Mean Squared Error | 0.0000 |
| **MAE** | Mean Absolute Error | 0.0000 |
| **RMSE** | Root Mean Square Error | 0.0000 |
| **R²** | Goodness of Fit | 1.0 |

*(In this dataset the line is perfectly linear, so accuracy = 100%)*

---

## 🖥️ How to Run the Project

### **1. Clone the repository**
```bash
git clone https://github.com/your-username/Experience-Salary-Regression.git
cd Experience-Salary-Regression
2. Install dependencies
bash
Copy code
pip install -r requirements.txt
3. Run the program
bash
Copy code
python experience_salary.py
📷 Visualization
The project generates a graph showing:

🔵 Actual Salary values (scatter points)

🔴 Predicted regression line

This helps visually understand how well the model fits the data.

📦 requirements.txt
nginx
Copy code
numpy
matplotlib
scikit-learn
📝 Code Summary
This project:

Trains a regression model

Predicts salary from experience

Evaluates using 4 metrics

Shows a clean graph

🤖 Future Improvements
You can extend this project by adding:

Predicting salary for new inputs (user input)

Train/Test split

Polynomial Regression (curved line)

Saving model using Pickle
