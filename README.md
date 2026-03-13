# 📚 StudyAssistant – AI Learning Helper

StudyAssistant is a Flask-based AI application that helps students understand study material using language translation, text-to-speech, and speech-to-text capabilities powered by Sarvam AI APIs.

This project allows users to convert spoken lectures into text, translate study content into regional languages, and listen to text as audio.


---

**🔗 Project Repository**

GitHub Repository:
https://github.com/yogithap475-coder/studyassistant


---

**🚀 Features**

🌍 Text Translation using Sarvam AI

🔊 Text to Speech Conversion

🎤 Speech to Text Conversion

⚡ AI-powered language processing

🌐 REST API endpoints built with Flask

## 📚 Useful for multilingual learning



---

**🛠 Tech Stack**

Python

Flask

Sarvam AI API

Requests

Python-dotenv



---

### 📁 Project Structure

StudyAssistant
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md


---

▶ How to Run the Project

**1️⃣ Clone the Repository**

git clone https://github.com/yogithap475-coder/studyassistant.git

cd studyassistant


---

**2️⃣ Create Virtual Environment**

python -m venv venv

Activate it (Windows)

venv\Scripts\activate


---

**3️⃣ Install Dependencies**

pip install -r requirements.txt


---

**4️⃣ Add Environment Variables**

Create a .env file in the project folder and add your Sarvam API key.

SARVAM_API_KEY=your_api_key_here


---

**5️⃣ Run the Application**

python app.py


---

**6️⃣ Open in Browser**

http://127.0.0.1:5001/


---

**🌐 API Endpoints**

Home

GET /

Returns API status.


---

**Translate Text**

POST /translate

Parameters:

text – text to translate
source_language – source language code
target_language – target language code


---

**Text to Speech**

POST /tts

Parameters:

text – text to convert to speech
language – output language code


---

**Speech to Text**

POST /stt

Upload one or more audio files to convert speech into text.


---

🧠 Example Use Cases

Convert classroom lectures to text

Translate English study material to Telugu

Listen to text-based study materials

Support multilingual learning



---

👩‍💻 Author

Yogitha Pulletikurthi


---

**⭐ Future Improvements**

Web interface for users

Support more languages

PDF document translation

AI-generated study summaries

Mobile application integration



---
