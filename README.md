# AI Voice Agent - BUJII

A highly capable AI voice assistant built using LiveKit Agents and Google's Realtime API. This intelligent assistant provides real-time voice interactions with a natural, confident tone and is designed to deliver accurate, efficient, and practical responses.

## 🌟 Features

- **Real-time Voice Interaction**: Powered by LiveKit's real-time communication infrastructure
- **Google Realtime Model Integration**: Leverages Google's advanced AI for natural language understanding
- **Advanced Noise Cancellation**: Implements BVC (Background Voice Cancellation) for clear audio
- **Intelligent Response System**: Adapts to user communication style and provides concise, practical answers
- **SIP Support**: Built-in telephony support with specialized noise cancellation for phone calls
- **Personalized Experience**: Customized to greet and address the user by name (Akash)

## 📋 Prerequisites

Before running this project, ensure you have:

- **Python 3.8+** installed
- A **LiveKit account** and project credentials
- **Google Cloud API** credentials
- Basic understanding of async Python programming

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd "ai voice agent"
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirement.txt
```

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root directory with the following variables:

```env
# LiveKit Configuration
LIVEKIT_URL=<your-livekit-url>
LIVEKIT_API_KEY=<your-api-key>
LIVEKIT_API_SECRET=<your-api-secret>

# Google Cloud Configuration
GOOGLE_APPLICATION_CREDENTIALS=<path-to-your-credentials-file>
# or
GOOGLE_API_KEY=<your-google-api-key>
```

**Note**: Ensure you never commit your `.env` file to version control. It's already included in `.gitignore`.

## 🎯 Usage

### Running the Agent

To start the AI voice agent server:

```bash
python agent.py
```

The agent will:
1. Initialize the LiveKit Agent Server
2. Connect to your LiveKit room
3. Start listening for voice interactions
4. Greet the user upon connection

### Testing the Agent

1. Connect to your LiveKit room using the LiveKit client
2. Speak naturally to interact with BUJII
3. The agent will respond with voice in real-time

## 🏗️ Project Structure

```
ai voice agent/
│
├── agent.py              # Main agent server implementation
├── prompt.py             # Agent instructions and response templates
├── requirement.txt       # Project dependencies
├── .env                  # Environment variables (not in version control)
├── README.md            # Project documentation
├── venv/                # Virtual environment
└── bujii/               # Additional resources/modules
```

## 🛠️ Key Components

### Agent Instructions (prompt.py)

The agent is configured with two main instruction sets:

- **AGENT_INSTRUCTION**: Defines the core behavior and personality of BUJII
- **AGENT_RESPONSE**: Structures how responses should be formatted and delivered

### Voice Configuration

- **Voice Model**: "Puck" (Google Realtime)
- **Temperature**: 0.8 (balanced creativity and consistency)
- **Noise Cancellation**: BVC for standard calls, BVCTelephony for SIP calls

## 📦 Dependencies

- `livekit-agents[silero,turn-detector]~=1.3` - Core LiveKit agents framework
- `livekit-agents[google]~=1.3` - Google AI integration
- `livekit-plugins-noise-cancellation~=0.2` - Noise cancellation plugin
- `python-dotenv` - Environment variable management

## 🎨 Agent Personality

BUJII is designed to be:

- **Calm and Confident**: Natural tone without being robotic or overly polite
- **Efficient**: Concise answers with expansion on demand
- **Intelligent**: Understands context and user intent
- **Adaptive**: Matches tone and depth to user's communication style
- **Practical**: Focuses on usefulness over verbosity

## 🔧 Customization

### Changing Voice

Edit `agent.py` line 23 to use a different voice:

```python
voice="Puck",  # Options: Puck, Charon, Kore, Fenrir, Aoede
```

### Adjusting Temperature

Modify the temperature parameter (0.0-1.0) for different response styles:

```python
temperature=0.8,  # Higher = more creative, Lower = more focused
```

### Modifying Instructions

Update `prompt.py` to change the agent's behavior, tone, or response format.

## 🐛 Troubleshooting

### Common Issues

1. **Connection Errors**
   - Verify your `.env` file contains correct LiveKit credentials
   - Check network connectivity

2. **Audio Not Working**
   - Ensure microphone permissions are granted
   - Check audio input/output device settings

3. **Import Errors**
   - Confirm all dependencies are installed: `pip install -r requirement.txt`
   - Make sure virtual environment is activated

## 📝 License

This project is private and proprietary.

## 👤 Author

**Akash**

## 🤝 Contributing

This is a personal project. If you have suggestions or find issues, please reach out directly.

## 📞 Support

For issues or questions, please contact the project maintainer.

---

**Built with ❤️ using LiveKit and Google AI**
