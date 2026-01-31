# AI-Voice-Assistant-Python-Gemini
A Python-based voice assistant that listens to user speech, processes input using Google Gemini AI, and responds using text-to-speech on macOS.


# AI Voice Assistant using Python & Gemini AI

A voice-based AI assistant developed using **Python**, **Speech Recognition**, and **Google Gemini AI**.  
The assistant listens to user voice input, processes it using Gemini AI, and responds back using macOS text-to-speech.

---

## 🚀 Features
- Voice input using microphone
- Speech-to-text using Google Speech Recognition
- Intelligent response generation using Google Gemini AI
- Text-to-speech output using macOS `say` command
- Continuous conversation loop with exit command

---

## 🛠 Technologies Used
- Python
- Google Gemini AI
- SpeechRecognition library
- macOS Text-to-Speech (`say`)
- Subprocess module

---

## 🔄 How It Works
1. User speaks through microphone
2. Speech is converted to text
3. Text is sent to Gemini AI
4. AI-generated response is received
5. Response is spoken back to the user

---

## ▶️ How to Run the Project

### 1️⃣ Install dependencies
```bash
pip install speechrecognition google-generativeai pyaudio
Note: On macOS, PyAudio may require additional setup.
2️⃣ Set up Gemini API Key

Do NOT hardcode API keys in production.

Recommended way:

export GEMINI_API_KEY="your_api_key_here"


Then update code:

genai.configure(api_key=os.getenv("GEMINI_API_KEY"))

3️⃣ Run the program
python ai_voice_assistant.py
