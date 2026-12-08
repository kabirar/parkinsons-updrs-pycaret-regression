Aryana Kabir
991714079
Final Project
Project 9: Parkinson's Telemonitoring: Predicting total_UPDRS with PyCaret 4

(https://archive.ics.uci.edu/dataset/189/parkinsons+telemonitoring).

Abstract
This project uses PyCaret 4 to predict the total UPDRS score of Parkinson's patients from their voice measurements (5,875 recordings from 42 patients). I removed the attributes subject# (ID) and motor_UPDRS, and used the remaining 19 attributes as features. PyCaret compared many regression models using cross-validation. The best model was the Extra Trees Regressor (CV RMSE 1.8354, R2 0.9702). On the held-out test set, it got an RMSE of 1.6287, an MAE of 0.9502 and an R2 of 0.9764. The model did worse with tuned hyperparameters (test RMSE 4.6737), so I kept the untuned model. The split is random by row, so the same patient could be in both train and test. Because of this, the scores may be optimistic for new patients.

Video presentation:
https://youtu.be/gPPLCeKjJQ4




