Aryana Kabir
991714079
Final Project
Project 9: Parkinson's Telemonitoring: Predicting total_UPDRS with PyCaret 4

(https://archive.ics.uci.edu/dataset/189/parkinsons+telemonitoring).

Abstract
This project uses PyCaret 4 to predict the UPDRS total score of 42 Parkinson’s patients from their voice measurements (5,875 recordings from such patients). I removed the attributes subject# (ID) and motor_UPDRS, and used the remaining 19 attributes as features. PyCaret compared many regression models using cross-validation. The best performing model was the Extra Trees Regressor (CV RMSE 1.8354, R2 0.9702). on the held-out test set, it got to RMSE 1.6287, MAE 0.9502 and R2 0.9764. The model did worse with the hyperparameters tuned (test RMSE 4.6737) so I kept the non-tuned model . The split is random for each row, so the same patient could be in both train and test. Also, the scores may be best for new patients.

Video presentation:




