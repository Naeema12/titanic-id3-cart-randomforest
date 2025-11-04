# Titanic Survival Prediction
This project applies **Decision Tree (ID3 & CART)** and **Random Forest** classification algorithms to the Titanic dataset in order to predict whether a passenger survived or not.

## 📌 About the Dataset
The Titanic dataset contains information about passengers onboard the Titanic such as:
- Passenger class (Pclass)
- Gender (Sex)
- Age
- Ticket Fare
- Survival status (0 = Died, 1 = Survived)

### Dataset Example
| Survived | Pclass | Sex | Age | Fare |
|----------|--------|-----|-----|------|
| 0        | 3      | male   | 22  | 7.25 |
| 1        | 1      | female | 38  | 71.28 |

---

## 🧹 Data Preprocessing
1. Selected key features
2. Converted categorical variable (**Sex**) into numeric (male = 0, female = 1)
3. Filled missing **Age** values with dataset mean

---

## 🔧 Model Training
Three models were trained:

| Model | Criterion | Purpose |
|------|----------|---------|
| **ID3 Decision Tree** | entropy | Information Gain based decision tree |
| **CART Decision Tree** | gini | Default sklearn decision tree |
| **Random Forest** | many trees | Ensemble learning for improved accuracy |

---

## 📈 Model Performance
| Model | Accuracy Score |
|------|---------------|
| ID3 (Entropy) | ~0.74 |
| CART (Gini) | ~0.76 |
| Random Forest | **~0.82+** |

Random Forest performed best because it combines multiple trees and reduces overfitting.

---

## 🧠 Code
You can find all training and evaluation code inside the notebook / script included in this repository.

---

## 🔥 Conclusion
- Decision Trees are simple to interpret but may overfit the training data.
- Random Forest improves accuracy and generalization by combining multiple decision trees.
- The Titanic dataset is a great example for understanding classification models.

---

## 📜 Dependencies
To run the project, install:
```bash
pip install pandas scikit-learn
