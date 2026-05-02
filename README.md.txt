Mental Health Chatbot using NLP

This project is an NLP-based chatbot designed to understand user input and provide supportive responses. It uses machine learning to classify user intent and generate appropriate replies.

Objective
To build a compassionate chatbot that can detect user intent and respond with supportive messages using Natural Language Processing.

Key Features
Intent classification using trained ML model
Text preprocessing using NLTK
Bag-of-Words (BoW) representation
Real-time chatbot interaction (Flask web app)
Stores user interactions in MySQL database
Sends alerts via SMS using Twilio (for critical cases)

Technologies Used
Python
Flask (Web Framework)
TensorFlow / Keras
NLTK (NLP processing)
MySQL (Database)
Twilio API (SMS alerts)

Workflow
User inputs message via web interface
Text preprocessing (tokenization, lemmatization)
Convert input to Bag-of-Words
Predict intent using trained model
Generate response from predefined intents
Store conversation in database
Send SMS alert (if required)

Project Components
app.py → Main chatbot application
app1.py → Extended version with database & SMS integration
bot.json → Intents and responses
words.pkl, classes.pkl → NLP model data
Health_chat_bot.h5 → Trained model

Unique Features
Login system for access control
Database storage of conversations
SMS notification system for monitoring user interactions

Disclaimer
This chatbot is for educational purposes only and does not replace professional mental health support.

Future Improvements
Use advanced NLP models (BERT, LSTM)
Improve emotion detection
Deploy as a full-scale web application
Add voice interaction

Author
Sukaina Maryam