<div align="center">

<!-- Banner / Hero -->
<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=BUJII&fontSize=90&fontColor=ffffff&fontAlignY=50&desc=AI%20Voice%20Agent&descAlignY=70&descSize=22&animation=fadeIn" width="100%"/>

<br/>

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![LiveKit](https://img.shields.io/badge/LiveKit-Agents_v1.3-00D4AA?style=for-the-badge&logo=webrtc&logoColor=white)](https://livekit.io)
[![Google AI](https://img.shields.io/badge/Google-Realtime_API-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://cloud.google.com)
[![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)](https://github.com)
[![License](https://img.shields.io/badge/License-Private-red?style=for-the-badge)](LICENSE)

<br/>

> **BUJII** is a real-time AI voice assistant — calm, confident, and built to understand you.  
> Powered by LiveKit Agents + Google Realtime API for ultra-low latency voice conversations.

<br/>

---

</div>

## ✨ Features

| Feature | Description |
|---|---|
| 🎙️ **Real-time Voice** | Sub-second voice interaction via LiveKit's WebRTC infrastructure |
| 🧠 **Google Realtime AI** | Natural, context-aware conversations using Google's advanced model |
| 🔇 **Noise Cancellation** | BVC (Background Voice Cancellation) for crystal-clear audio |
| 📞 **SIP / Telephony** | Built-in support for phone call integration with BVCTelephony |
| 🎭 **Adaptive Personality** | Matches your communication style — concise or detailed, on demand |
| 👤 **Personalized Greet** | Custom greeting experience tailored to the user |

---

## 🏗️ Project Structure

```
📦 ai-voice-agent/
│
├── 🤖 agent.py           # Core LiveKit agent server
├── 💬 prompt.py          # Personality & response instructions
├── 📄 requirement.txt    # Dependencies
├── 🔒 .env               # Secrets (never committed)
├── 📁 bujii/             # Additional modules
└── 📖 README.md          # You're here!
```

---

## 🚀 Quick Start

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/ai-voice-agent.git
cd "ai voice agent"
```

### 2️⃣ Set Up Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate — Windows
venv\Scripts\activate

# Activate — macOS/Linux
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirement.txt
```

### 4️⃣ Configure Environment

Create a `.env` file in the project root:

```env
# ─── LiveKit ──────────────────────────────
LIVEKIT_URL=<your-livekit-url>
LIVEKIT_API_KEY=<your-api-key>
LIVEKIT_API_SECRET=<your-api-secret>

# ─── Google Cloud ─────────────────────────
GOOGLE_APPLICATION_CREDENTIALS=<path-to-credentials.json>
# OR
GOOGLE_API_KEY=<your-google-api-key>
```

> ⚠️ **Important:** Never commit your `.env` file. It is already listed in `.gitignore`.

### 5️⃣ Launch BUJII

```bash
python agent.py
```

BUJII will:
1. Initialize the LiveKit Agent Server
2. Connect to your LiveKit room
3. Begin listening for voice
4. Greet you upon connection 🎤

---

## 🛠️ Key Components

### `agent.py` — Voice Configuration

```python
# Voice options: Puck | Charon | Kore | Fenrir | Aoede
voice="Puck"

# 0.0 = focused/deterministic | 1.0 = creative/expressive
temperature=0.8
```

### `prompt.py` — Personality Engine

| Constant | Role |
|---|---|
| `AGENT_INSTRUCTION` | Core behavior, tone, and personality of BUJII |
| `AGENT_RESPONSE` | Response formatting and delivery structure |

---

## 🎭 BUJII's Personality

BUJII is engineered to feel less like a bot and more like a capable assistant:

- 🧘 **Calm & Confident** — Natural speech, never robotic
- ⚡ **Efficient** — Concise by default, expands on request
- 🎯 **Contextual** — Understands intent, not just keywords
- 🔄 **Adaptive** — Matches your energy and depth
- 🛠️ **Practical** — Usefulness over wordiness

---

## 📦 Dependencies

```txt
livekit-agents[silero,turn-detector]~=1.3   # Core agent framework
livekit-agents[google]~=1.3                  # Google AI integration
livekit-plugins-noise-cancellation~=0.2      # BVC noise cancellation
python-dotenv                                 # .env loader
```

---

## 🐛 Troubleshooting

<details>
<summary><b>🔴 Connection Errors</b></summary>

- Verify your `.env` file has correct LiveKit credentials
- Check your internet / firewall settings
- Confirm your LiveKit project is active and the room exists

</details>

<details>
<summary><b>🔴 Audio Not Working</b></summary>

- Grant microphone permissions to your browser/OS
- Check your default audio input/output devices
- Try a different browser if using LiveKit's web client

</details>

<details>
<summary><b>🔴 Import Errors</b></summary>

- Make sure the virtual environment is **activated**
- Re-run: `pip install -r requirement.txt`
- Confirm your Python version: `python --version` (3.8+ required)

</details>

---

## 🗺️ Roadmap

- [ ] Multi-language voice support
- [ ] Memory across sessions
- [ ] Custom wake word detection
- [ ] Dashboard UI for conversation history
- [ ] Tool integrations (calendar, search, weather)

---

## 👤 Author

<div align="center">

**Built by Akash**  
B.Tech AI & Data Science | Mahendra Engineering College  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-username)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,100:302b63&height=100&section=footer" width="100%"/>

**Built with ❤️ using LiveKit and Google AI**

*"The best interface is your voice."*

</div>
