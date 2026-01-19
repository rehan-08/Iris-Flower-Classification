This repository contains a machine learning project where I built a classification model to identify the species of an iris flower based on its physical dimensions. This project allowed me to practice the full machine learning workflow, from data visualization to model evaluation.

Project Overview
The goal was to use the classic Iris dataset to train a model that can distinguish between three species: Setosa, Versicolor, and Virginica.

I used four key features for the classification:

Sepal Length (cm)

Sepal Width (cm)

Petal Length (cm)

Petal Width (cm)

Methodology
1. Data Exploration (EDA)
Before training the model, I explored the dataset to understand the relationships between features. Using libraries like Seaborn and Matplotlib, I created scatter plots and pair plots. This visualization revealed that the Setosa species is linearly separable, while Versicolor and Virginica have slight overlap in their distributions.

2. Model Training
I experimented with several classification algorithms to compare their performance:

Logistic Regression

K-Nearest Neighbors (KNN)

Decision Trees

3. Evaluation
To measure success, I utilized more than just simple accuracy. I generated a Confusion Matrix and a Classification Report to analyze precision and recall, specifically looking at how well the model handled the overlapping features between the Versicolor and Virginica species.

Tech Stack
Language: Python

Libraries: Pandas, NumPy, Scikit-learn

Visualization: Matplotlib, Seaborn

Results
The final model achieved an accuracy of over 95% on the test set, demonstrating the effectiveness of these algorithms on well-structured numeric data.
