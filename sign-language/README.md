# sign-language-detector-using-machine-learning
A real-time system for translating American Sign Language (ASL) gestures into text and speech, empowering individuals with speech impairments to communicate effectively.

FEATURES:-
Real-Time Translation: Converts ASL gestures into text/audio within 2 seconds.
Custom Dataset: Utilizes 21 hand landmarks (X, Y coordinates) for gesture recognition.
High Accuracy: Achieves 96% accuracy with the Random Forest Classifier.
Multi-Model Comparison: Includes evaluation of multiple machine learning models for optimal performance.

TECH STACK:-
Programming Language:- Python
Libraries:-
Mediapipe: Hand landmark detection
OpenCV: Video frame processing
Scikit-learn: Model training and evaluation
NumPy: Data normalization and manipulation

PROJECT OVERVIEW:-
This project implements a machine learning pipeline to detect and translate ASL gestures in real-time. The system leverages Mediapipe to extract hand landmarks, which are normalized and passed to a trained Random Forest model for classification. The output is displayed as text and converted to speech.

FILES IN THIS REPOSITORY:-
Coll_data.py => This file collects data, from the user using the "cv2" library in python. 
Creat_Data.py => The data which is created from the previous file, is then processed and the data is saved and labelled as a pickle file.
Test.py => This is the test file that needs to be run whenever the program needs to be tested, after this file runs it then pops a camera and whatever sign the user shows, it detects and gives the corresponding sound for that.
Train_Data.py => This file is used for training the data using Random Forest Classifier.

"Sound" folder => This contains sound for corresponding alphabets upto the letter 'L'.
"data" folder => This folder contains the data for the letters upto the letter 'L'.
