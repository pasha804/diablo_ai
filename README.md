# Diablo AI Assistant

**Diablo** is a real-time, multilingual AI voice assistant for Windows. It listens for your voice, understands natural language commands (Urdu, English, and more), executes system tasks, and responds in spoken voice. Diablo runs in the background, can be activated by hotword ("Hey Diablo") or hotkey, and leverages OpenAI's GPT API for smart, contextual conversations.

---

## Features
- **Speech Recognition:** Vosk or Whisper for multilingual voice input
- **Text-to-Speech:** pyttsx3 or Edge TTS for fast, local voice output
- **Wake Word Activation:** Porcupine, Snowboy, or keyboard shortcut
- **System Task Automation:** Open/close apps, control browser, play music, tell time/date, shutdown/restart, jokes, translation, file/folder control
- **OpenAI GPT Integration:** Smart chat, knowledge answers, context understanding
- **Runs in Background:** Minimized/system tray, optional auto-start on boot

---

## Project Structure
```
diablo_ai/
├── main.py                # Start AI assistant
├── voice/
│   ├── listener.py        # Speech input
│   └── responder.py       # Text-to-speech
├── ai/
│   └── brain.py           # GPT-4 interaction
├── tasks/
│   └── actions.py         # System commands
├── wake_word/
│   └── detector.py        # Wake word logic
├── requirements.txt
├── README.md
├── background_launcher.py # Background process launcher
```

---

## Installation
1. **Clone the repository:**
   ```
   git clone https://github.com/yourusername/diablo_ai.git
   cd diablo_ai
   ```
2. **Install dependencies:**
   ```
   pip install -r requirements.txt
   ```
3. **Download Vosk/Whisper models** (see [Vosk Models](https://alphacephei.com/vosk/models) or [OpenAI Whisper](https://github.com/openai/whisper))

---

## How to Run Diablo
- **Start assistant:**
  ```
  python main.py
  ```
- **Run in background:**
  ```
  python background_launcher.py
  ```
- **(Optional) Bundle to .exe:**
  ```
  pyinstaller --onefile --noconsole main.py
  ```

---

## Usage
- Say "Hey Diablo" or press the hotkey to activate
- Speak your command (e.g., "Open YouTube", "Translate 'how are you' into Urdu")
- Diablo will listen, process, and respond in voice

---

## Example Commands
- "Hey Diablo, open YouTube."
- "Search for Elon Musk news."
- "Play music."
- "Tell me a joke."
- "Shutdown the PC."
- "Translate 'how are you' into Urdu."

---

## Dependencies
- Python 3.8+
- Vosk or Whisper
- pyttsx3 or Edge TTS
- OpenAI (GPT-3.5/4)
- Porcupine/Snowboy (wake word)
- pygetwindow, pyautogui, keyboard, etc.

See `requirements.txt` for full list.

---

## Security
- **IMPORTANT:** Store your OpenAI API key securely (use environment variables in production).

---

## Contributing
Pull requests are welcome! For major changes, please open an issue first.

---

## License
MIT