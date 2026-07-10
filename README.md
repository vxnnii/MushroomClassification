# Mushroom Classification 🍄

A binary classification project predicting whether mushrooms are edible or poisonous, using the UCI Mushroom dataset (23 species from the Agaricus/Lepiota family, originally from *The Audubon Society Field Guide to North American Mushrooms*, 1981).

## The Problem

Given a set of physical characteristics (odor, cap shape, gill size, etc.), can we predict whether a mushroom is safe to eat? Since misclassifying a poisonous mushroom as edible is the costly mistake here, **recall** on the poisonous class matters just as much as overall accuracy.

## Dataset

- ~8,000 mushroom samples, all categorical features
- Target variable: `class` (edible / poisonous)
- Missing values were present (marked as `?`) and handled during preprocessing

## Process

**1. Exploratory Data Analysis**
Looked at class balance and how individual features relate to edibility — odor turned out to be a strong signal on its own, with foul-smelling mushrooms accounting for the largest share of poisonous samples.

**2. Preprocessing**
- Replaced missing values (`?`) with NA and dropped incomplete rows
- One-hot encoded all categorical features (`drop_first=True` to avoid redundant columns)
- 80/20 train-test split

**3. Feature Engineering**
- Removed low-variance features that weren't contributing useful signal
- No scaling needed since all features were already binary after encoding

**4. Modeling**
Trained and compared four classifiers:
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors

**5. Evaluation**
Compared models on accuracy, precision, recall, and F1-score, with confusion matrices for each. Random Forest and Decision Tree performed best — makes sense given the fully categorical nature of the data. KNN struggled more, likely due to the high dimensionality introduced by one-hot encoding.

## Results

**Random Forest** was the strongest performer overall — high accuracy and more reliable than a single decision tree, though at the cost of more compute/training time compared to simpler models.

## What I'd Try Next

- Hyperparameter tuning to push performance further
- Gradient Boosting as an additional model to compare
- Feature importance analysis to see which characteristics matter most

## Tools

`Python` · `pandas` · `scikit-learn` · `seaborn` · `matplotlib`

---
*Author: Jovanni Elias*
