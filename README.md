# EPL Match Prediction

## Overview

EPL Match Prediction is a machine learning project that predicts the outcome and score of English Premier League matches using historical match data. The program allows a user to input two teams and the home team, then predicts the expected scoreline and match result.

The system trains machine learning models on historical match data and uses them to estimate the number of goals scored by each team and the likely winner.

## Technologies

Python
pandas
scikit-learn

## Models Used

Logistic Regression for predicting the match outcome
Linear Regression for predicting home team goals
Linear Regression for predicting away team goals

## Dataset

The dataset used in this project is stored as epl_final.csv and contains historical English Premier League match results.

Columns used include

HomeTeam
AwayTeam
FullTimeResult
FullTimeHomeGoals
FullTimeAwayGoals

## Installation

Clone the repository

git clone https://github.com/yourusername/epl-match-prediction.git

Navigate to the project directory

cd epl-match-prediction

Install dependencies

pip install pandas scikit-learn

## Usage

Run the program using Python

python match_prediction.py

The program will prompt the user to enter two teams and the home team.

Example input

Choose team A: Arsenal
Choose team B: Chelsea
Home team name: Arsenal

Example output

Predicted score: Arsenal 2 - 1 Chelsea
Predicted winner: Arsenal

## Project Structure

match_prediction.py
epl_final.csv
README.md

## Limitations

Team names must match the dataset exactly
Predictions are based only on team identity and do not include advanced statistics
Linear regression predictions are rounded to produce realistic goal values

## Future Improvements

Add team form and recent match statistics
Include more advanced machine learning models
Add evaluation metrics for model performance
Build a web interface for easier use

## License

This project is intended for educational purposes.
