 # Implementation-of-Simple-Linear-Regression-Model-for-Predicting-the-Marks-Scored 

## AIM:
To write a program to predict the marks scored by a student using the simple linear regression model.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1.Load the dataset into a DataFrame and explore its contents to understand the data structure.

2.Separate the dataset into independent (X) and dependent (Y) variables, and split them into training and testing sets.

3.Create a linear regression model and fit it using the training data.

4.Predict the results for the testing set and plot the training and testing sets with fitted lines.

5.Calculate error metrics (MSE, MAE, RMSE) to evaluate the model’s performance.

## Program:
```

import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

# Study hours and marks scored
X = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)
y = np.array([20, 30, 40, 50, 60])

# Create and train the model
model = LinearRegression()
model.fit(X, y)

# Predict marks for 6 hours of study
predicted_marks = model.predict([[6]])

print("Slope:", model.coef_[0])
print("Intercept:", model.intercept_)
print("Predicted marks for 6 hours:", predicted_marks[0])

# Plot the graph
plt.scatter(X, y, color="blue", label="Actual Marks")
plt.plot(X, model.predict(X), color="red", label="Regression Line")
plt.xlabel("Study Hours")
plt.ylabel("Marks Scored")
plt.title("Study Hours vs Marks Scored")
plt.legend()
plt.grid(True)
plt.show()

```

## Output:
<img width="758" height="514" alt="image" src="https://github.com/user-attachments/assets/d1e1f68f-6533-4ce9-ba96-80441dc9d967" />



## Result:
Thus the program to implement the simple linear regression model for predicting the marks scored is written and verified using python programming.
