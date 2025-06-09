# Atlas AI Assistant

Atlas is a voice-activated AI assistant built with Python that provides natural language interaction through speech recognition and text-to-speech capabilities. The assistant features a modern GUI interface and supports various commands including weather queries, Wikipedia searches, translations, and system controls.

## 🚀 Features

### Core Functionality
- **Voice Activation**: Wake word detection ("atlas") for hands-free operation
- **Speech Recognition**: Real-time voice command processing using Google Speech Recognition
- **Text-to-Speech**: Natural voice responses with customizable speech rate and volume
- **GUI Interface**: Clean, scrollable conversation log with user-friendly design

### Supported Commands
- **Greetings & Conversations**: Basic social interactions and queries
- **Time & Date**: Current time and date information
- **Weather Information**: Real-time weather data for any location
- **Wikipedia Search**: Quick information lookup from Wikipedia
- **Translation Services**: Text translation between multiple languages
- **Dictionary Lookup**: Word definitions and meanings
- **Entertainment**: Jokes and interesting facts
- **System Control**: Windows workstation lock functionality

## 📋 Prerequisites

- Python 3.7 or higher
- Windows operating system (for system lock functionality)
- Microphone for voice input
- Internet connection for external API services

## 🛠️ Installation

### 1. Clone or Download the Project
```bash
# Download the project files to your local machine
```

### 2. Install Required Libraries
Install the required dependencies using pip:

```bash
pip install speechrecognition
pip install pyttsx3
pip install requests
pip install googletrans==4.0.0rc1
pip install wikipedia-api
```

### 3. API Configuration
- Get a free API key from [OpenWeatherMap](https://openweathermap.org/api)
- Replace the API key in `main.py` on line 87:
  ```python
  api_key = 'your_api_key_here'
  ```

## 🎯 Usage

### Starting the Assistant
1. Run the main application:
   ```bash
   python main.py
   ```

2. The GUI window will open, and the assistant will start listening for the wake word.

3. Say **"Atlas"** to activate the assistant.

4. Give your command after hearing the activation beep.

5. Say **"stop"** to deactivate voice listening mode.

### Voice Commands Examples

| Command Type | Example Usage |
|--------------|---------------|
| Weather | "weather in London" |
| Wikipedia | "wikipedia artificial intelligence" |
| Translation | "translate hello to French" |
| Dictionary | "meaning of serendipity" |
| Time/Date | "what time is it" / "what's the date" |
| Entertainment | "tell me a joke" / "give me a fact" |
| System | "lock windows" |

## 🏗️ Project Structure

```
AI ASSISTANT PROJECT/
├── main.py              # Main application file
├── test.py              # Testing and configuration file
├── required-Lib.txt     # List of required libraries
└── README.md           # Project documentation
```

## 🔧 Configuration

### Speech Settings
You can customize the voice settings in `main.py`:

```python
# Speech rate (words per minute)
engine.setProperty('rate', 145)

# Volume level (0.0 to 1.0)
engine.setProperty('volume', 1.0)
```

### Adding New Commands
To add new commands, modify the `intents` and `responses` dictionaries in `main.py`:

```python
intents = {
    'your_intent': ['keyword1', 'keyword2'],
    # ... existing intents
}

responses = {
    'your_intent': ['Response 1', 'Response 2'],
    # ... existing responses
}
```

## 🌐 APIs Used

- **Google Speech Recognition**: For voice-to-text conversion
- **OpenWeatherMap API**: For weather information
- **Wikipedia API**: For encyclopedia searches
- **Google Translate API**: For text translation
- **Dictionary API**: For word definitions

## 🎨 GUI Features

- **Scrollable Conversation Log**: View complete conversation history
- **User-friendly Interface**: Clean design with proper text formatting
- **Real-time Updates**: Live conversation display
- **Threading**: Non-blocking GUI operations

## 🔊 Audio Features

- **Wake Word Detection**: Responds to "Atlas"
- **Audio Feedback**: Beep sounds for interaction confirmation
- **Continuous Listening**: Background voice recognition
- **Speech Synthesis**: Natural-sounding voice responses

## 🚨 Troubleshooting

### Common Issues

1. **Microphone not working**:
   - Check microphone permissions
   - Ensure microphone is properly connected
   - Test with other applications

2. **Speech recognition errors**:
   - Speak clearly and at moderate pace
   - Ensure stable internet connection
   - Check for background noise

3. **API errors**:
   - Verify your OpenWeatherMap API key
   - Check internet connectivity
   - Ensure API quotas are not exceeded

### Error Messages
- `"Could not understand audio"`: Speak more clearly or check microphone
- `"Could not request results"`: Check internet connection
- `"Sorry, I couldn't fetch the weather"`: Verify location name and API key

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is created for educational purposes as part of a Python AI Assistant tutorial.

## 🙏 Acknowledgments

- Built as part of "Building AI Assistant with Python: A Beginner's Guide 2024" course
- Thanks to the open-source community for the amazing libraries used
- Special thanks to Google Speech Recognition, pyttsx3, and other API providers

## 📞 Support

If you encounter any issues or have questions:
1. Check the troubleshooting section
2. Review the documentation
3. Create an issue in the project repository

---

**Atlas AI Assistant** - Your personal voice-activated assistant! 🤖✨
