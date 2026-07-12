# 🏏 IPL Winning Team Prediction using Machine Learning

## 📌 Overview

This project is a Machine Learning-based **IPL Winning Team Predictor** that estimates the winning probability of the chasing team during the second innings of an IPL match. The model is trained on historical IPL match and ball-by-ball datasets and is deployed as an interactive **Streamlit** web application, allowing users to enter live match details and receive instant winning probability predictions.

🌐 **Live Demo:** https://ipl-winning-team-predictor.streamlit.app/

---

## 🎯 Features

The prediction is based on the following live match attributes:

- Batting Team
- Bowling Team
- Match City
- Target Score
- Current Score
- Overs Completed
- Wickets Fallen

From these inputs, the application automatically calculates:

- Runs Left
- Balls Left
- Wickets Remaining
- Current Run Rate (CRR)
- Required Run Rate (RRR)

The model then predicts:

- 🟢 Winning Probability
- 🔴 Losing Probability

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Streamlit
- Logistic Regression
- One-Hot Encoding
- ColumnTransformer
- Pipeline
- Pickle

---

## 🔄 Project Workflow

- Imported the required Python libraries.
- Loaded and explored the IPL matches and deliveries datasets.
- Calculated first innings scores for each match.
- Merged match-level and ball-by-ball datasets.
- Standardized IPL team names and removed discontinued franchises.
- Filtered matches between selected IPL teams.
- Removed DLS-affected matches to ensure data consistency.
- Selected only second innings data for live chase prediction.
- Performed feature engineering by calculating:
  - Current Score
  - Runs Left
  - Balls Left
  - Wickets Remaining
  - Current Run Rate (CRR)
  - Required Run Rate (RRR)
- Created the target variable indicating whether the chasing team won or lost.
- Cleaned and prepared the final dataset.
- Split the dataset into training and testing sets.
- Encoded categorical features using One-Hot Encoding.
- Built a Machine Learning Pipeline using ColumnTransformer and Logistic Regression.
- Trained and evaluated the model using Accuracy Score.
- Saved the trained model using Pickle.
- Developed an interactive Streamlit web application for real-time IPL winning probability prediction.

---

## 📊 Learning Outcomes

This project helped me understand the complete Machine Learning workflow, including:

- Data preprocessing and cleaning
- Ball-by-ball sports data analysis
- Feature engineering
- Feature encoding using One-Hot Encoding
- Machine Learning Pipeline creation
- Logistic Regression for classification
- Model evaluation using Accuracy Score
- Probability prediction using `predict_proba()`
- Model serialization using Pickle
- Streamlit web application development

---

## 🚀 Future Enhancements

- Improve prediction accuracy using advanced Machine Learning algorithms such as Random Forest, XGBoost, or Gradient Boosting.
- Integrate live IPL match data using sports APIs.
- Display over-by-over winning probability charts during live matches.
- Add player-level statistics and recent team form for more accurate predictions.
- Enhance the user interface with animations, team logos, and dark mode.
- Deploy future versions with real-time match tracking and live score updates.

---
