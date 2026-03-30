# Final Project: Emotion Detection Application

## 📌 Project Overview
This project is an Emotion Detection Application that analyzes text input and identifies the emotions expressed using the IBM Watson NLP API. The application processes user input and returns emotion scores along with the dominant emotion.

## 🚀 Features
- Detects emotions: anger, disgust, fear, joy, and sadness
- Identifies the dominant emotion
- Handles invalid or blank input gracefully
- Provides REST API using Flask
- Includes unit testing and error handling

## 🛠️ Technologies Used
- Python
- Flask
- IBM Watson NLP API
- unittest (for testing)
- pylint (for code quality)

## 📂 Project Structure

EmotionDetection/
│
├── emotion_detection.py
├── init.py
├── test_emotion_detection.py
├── server.py


## ▶️ How to Run
1. Install dependencies:
   ```bash
   pip install flask requests

Run the server:

python3 server.py

Open in browser:

http://localhost:5000/emotionDetector?textToAnalyze=I am happy
✅ Example Output
For the given statement, the system response is 
'anger': 0.01, 'disgust': 0.00, 'fear': 0.01, 'joy': 0.95 and 'sadness': 0.03. 
The dominant emotion is joy.
🧪 Testing

Run unit tests using:

python3 test_emotion_detection.py
⚠️ Error Handling

If the input is invalid:

Invalid text! Please try again!
📊 Code Quality

Static code analysis performed using pylint with a score of 10/10.