# HireGround 19 🎧🧑‍💼

**HireGround 19** is a VR job fair experience built with Unity for Android + VR Cardboard.  
Players explore a virtual hall, visit company booths, and converse with AI-assisted recruiter NPCs using voice (STT → text → LLM → text → TTS).

This project is developed as part of an AR/VR assignment.

---

## 🚀 Unity Version

This repository uses:

**Unity Version: `6000.0.58f2` (Unity 6)**  
_All collaborators must use this exact version to avoid compatibility issues._

---

## ✨ Implemented Features

### 🎮 VR Interaction System
- **Gaze-based Interaction:** Players use head gaze to interact with objects and NPCs
- **Dwell-time Selection:** Visual reticle loading system with configurable dwell time (1.5s default)
- **Raycast Detection:** Distance-based interaction system with layered detection
- **Visual Feedback:** Highlight meshes and UI prompts when gazing at interactables

### 🗣️ Voice System (Android Native)
- **Speech-to-Text (STT):** Android SpeechRecognizer integration with Indonesian language support
- **Text-to-Speech (TTS):** Android TextToSpeech engine with Indonesian locale
- **Voice Controller:** Unified manager for voice input/output with event-based architecture
- **Main Thread Dispatcher:** Ensures Android callbacks execute on Unity main thread

### 💬 Dialogue System
- **Conversation Manager:** State machine-based dialogue handling (Idle, Listening, Processing, Speaking)
- **Distance-based Exit:** Automatic conversation termination when player moves away
- **NPC Profiles:** Each NPC has configurable ID, name, and interaction properties
- **UI Integration:** Dynamic dialogue canvas with NPC name, status, and response text display

### 🌐 Backend Integration
- **LLM Service Connection:** HTTPS communication with Hugging Face-hosted backend
- **Session Management:** Automatic session creation and ID tracking
- **API Client:** `UnityWebRequest`-based HTTP client with retry logic
- **Data Models:** Structured request/response JSON serialization
- **Mock Server Mode:** Toggle for offline testing without backend

### 🎯 Player Systems
- **First-Person Controller:** WASD movement with mouse look
- **Advanced Movement:** Sprint, jump, crouch mechanics
- **Physics Interaction:** Push, grab, and throw objects with configurable force
- **Dynamic Crosshair:** Color-coded feedback (white/red/cyan) based on interaction state

### 📦 Project Architecture
```
Assets/Scripts/
├── Player/
│   ├── GazeInteractor.cs       (VR gaze raycast & dwell interaction)
│   ├── GazeMovement.cs         (VR gyroscope movement)
│   ├── GerakanPlayer.cs        (FPS controller with physics)
│   └── EditorCameraControl.cs  (Editor testing controls)
├── Interaction/
│   └── NPCInteractable.cs      (NPC interaction component)
├── Dialogue/
│   └── DialogueManager.cs      (Conversation state machine)
├── Voice/
│   ├── VoiceController.cs      (Voice system manager)
│   └── SimpleAndroidVoice.cs   (Android STT/TTS bridge)
├── Network/
│   ├── ApiClient.cs            (Backend HTTP client)
│   └── LLMDataModels.cs        (Request/response models)
└── Utils/
    └── MainThreadDispatcher.cs (Android callback threading)
```

---

## 🧩 Tech Stack

### 🎮 Client (Unity / VR / Android)

- **Unity 6000.0.58f2** (3D Core)
- **Target Platform:** Android (VR Cardboard)
- **Language:** C#
- **Implemented Components:**
  - VR gaze-based interaction with dwell-time selection
  - Gyroscope-based head tracking
  - Android native STT/TTS integration (Indonesian language)
  - First-person character controller with physics
  - Distance-based conversation management
  - HTTP/HTTPS communication with session handling

### 🌐 Backend (LLM Service)

- **Platform:** Hugging Face Spaces (fajarramadhan-hireground19-llm-service.hf.space)
- **LLM:** Google Gemini (free tier)
- **API Endpoints:**
  - `GET /api/create-session` - Initialize conversation session
  - `POST /api/llm-query` - Send user query and receive AI response
- **Features:**
  - Session-based conversation tracking
  - NPC profile context injection
  - Gemini LLM integration

---

## 🏛 High-Level Architecture

### 1. Unity (Client)

- Player speaks → STT converts speech → text
- Unity sends:

```json
{
  "session_id": "UUID"
  "npc_id": "booth_01",
  "user_text": "What does a backend engineer do here?"
}
```

### 2. Backend (LLM)

- Reads NPC profile
- Builds Gemini prompt + sends to LLM
- Returns answer:

```json
{
  "npc_id": "booth_01",
  "answer_text": "Our backend engineers design APIs, work with databases, and ensure system performance."
}
```

### 3. Unity (Client)

- Displays answer text
- Uses TTS to speak the answer aloud
- DialogueManager returns to idle

---

## 📁 Project Structure

```text
HireGround19/
├─ Assets/
│  ├─ Scripts/
│  │  ├─ Player/
│  │  ├─ Interaction/
│  │  ├─ Dialogue/
│  │  ├─ Network/
│  │  ├─ Voice/
│  │  └─ Utils/
│  ├─ Scenes/
│  ├─ Prefabs/
│  ├─ UI/
│  └─ Resources/
├─ Packages/
├─ ProjectSettings/
└─ README.md
```

---

## 🧵 Git Workflow

Default branch: `main`

Recommended workflow:

```bash
git checkout -b "feature/<feature-name>"
git commit -m "feat: description"
git push origin "feature/<feature-name>"
```

---

## 🧠 LLM Service Repository
The LLM service used to respond to questions can be viewed in this repository [hireground19-llm-service](https://github.com/FajarRamadhanBBX/hireground19-LLM-service).
