# 🏗️ System Architecture - Tectovia Quiz

> **Comprehensive architectural overview of the voice-enabled quiz system**

---

## 📑 Table of Contents
1. [High-Level Architecture](#high-level-architecture)
2. [Component Breakdown](#component-breakdown)
3. [Data Flow Architecture](#data-flow-architecture)
4. [Voice Processing Pipeline](#voice-processing-pipeline)
5. [Network Architecture](#network-architecture)
6. [Deployment Architecture](#deployment-architecture)

---

## 🏛️ High-Level Architecture

### Three-Tier Architecture with Voice Processing Layer

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           PRESENTATION LAYER                                │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐         │
│  │   Student UI     │  │    Teacher UI    │  │    Admin UI      │         │
│  │  (Voice-First)   │  │  (Quiz Creator)  │  │  (Management)    │         │
│  │                  │  │                  │  │                  │         │
│  │ • Voice Commands │  │ • Form Interface │  │ • User Management│         │
│  │ • Audio Playback │  │ • Quiz Builder   │  │ • System Config  │         │
│  │ • Recording UI   │  │ • Result Viewer  │  │ • Analytics      │         │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘         │
│                    EJS Templates + JavaScript + CSS                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↕
┌─────────────────────────────────────────────────────────────────────────────┐
│                          APPLICATION LAYER                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Express.js Server (Port 3000)                    │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │Controllers  │  │Middleware   │  │   Routes    │  │  WebSocket  │ │   │
│  │  │             │  │             │  │             │  │   Handler   │ │   │
│  │  │• Quiz CRUD  │  │• Auth       │  │• /api/*     │  │• Voice Cmds │ │   │
│  │  │• User Mgmt  │  │• Session    │  │• /staff/*   │  │• Real-time  │ │   │
│  │  │• File Proc  │  │• Upload     │  │• /admin/*   │  │  Updates    │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↕
┌─────────────────────────────────────────────────────────────────────────────┐
│                        VOICE PROCESSING LAYER                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐             │
│  │  Vosk Server    │  │ Kokoro TTS      │  │ Whisper Server  │             │
│  │  Port: 8765     │  │ (Node.js)       │  │ Port: 5000      │             │
│  │                 │  │                 │  │                 │             │
│  │• Keyword Spot   │  │• Text→Speech    │  │• Speech→Text    │             │
│  │• Real-time      │  │• Natural Voice  │  │• High Accuracy  │             │
│  │• WebSocket      │  │• Question Audio │  │• FastAPI        │             │
│  │• <10ms Latency  │  │• WAV Output     │  │• 2-3s Process   │             │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘             │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↕
┌─────────────────────────────────────────────────────────────────────────────┐
│                            DATA LAYER                                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐             │
│  │   MongoDB       │  │  File System    │  │  Browser Cache  │             │
│  │  Port: 27017    │  │  (uploads/)     │  │  (IndexedDB)    │             │
│  │                 │  │                 │  │                 │             │
│  │• Quiz Data      │  │• Audio Files    │  │• Offline Data   │             │
│  │• User Accounts  │  │• Temp Files     │  │• Audio Blobs    │             │
│  │• Results        │  │• Generated TTS  │  │• Answer Cache   │             │
│  │• Sessions       │  │• Recordings     │  │• State Mgmt     │             │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔧 Component Breakdown

### 1. **Main Application Server** (Express.js - Port 3000)

**Purpose**: Central hub for all HTTP requests and WebSocket connections

**Key Components**:
- **Authentication Middleware**: Session-based auth with role management
- **File Upload Handler**: Multer for audio file processing
- **WebSocket Manager**: Real-time voice command communication
- **Route Controllers**: Separate logic for admin, staff, and student flows

**Responsibilities**:
- Serve EJS templates with dynamic data
- Handle user authentication and session management
- Process audio file uploads and conversions
- Coordinate between voice services and database
- Manage real-time WebSocket connections

### 2. **Vosk Keyword Spotting Server** (Python - Port 8765)

**Purpose**: Real-time voice command detection for navigation

**Architecture**:
```
┌─────────────────────────────────────────────────────────────┐
│                    Vosk Server Process                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ PyAudio     │  │ Vosk Model  │  │ WebSocket   │         │
│  │ Capture     │  │ Recognizer  │  │ Broadcaster │         │
│  │             │  │             │  │             │         │
│  │• Mic Input  │→ │• Keyword    │→ │• Send to    │         │
│  │• 16kHz      │  │  Detection  │  │  All Clients│         │
│  │• Continuous │  │• JSON Output│  │• <10ms      │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

**Detected Keywords**: start, stop, submit, next, previous, answer, yes, no, repeat

### 3. **Whisper Transcription Server** (Python FastAPI - Port 5000)

**Purpose**: High-accuracy speech-to-text for student answers

**Processing Pipeline**:
```
Audio Input (WAV) → librosa Load → Preprocessing → Whisper Model → Text Output
     ↓                    ↓             ↓              ↓             ↓
  16kHz Mono         Numpy Array    Normalize      Transcribe    Clean Text
```

**API Endpoints**:
- `POST /transcribe` - Convert audio file to text
- `GET /health` - Service health check

### 4. **Kokoro Text-to-Speech** (Node.js Integration)

**Purpose**: Generate natural-sounding audio for quiz questions

**Generation Process**:
```
Question Text → Template Format → Kokoro Model → WAV File → File Path
     ↓               ↓               ↓            ↓          ↓
"What is 2+2?"  "Question 1.    Natural Speech  Audio File  Database
+ Options       What is 2+2?    Generation      Storage     Reference
                Option A. 3..."
```

---

## 🌊 Data Flow Architecture

### Complete System Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          QUIZ CREATION FLOW                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
Teacher Input → Express Server → Kokoro TTS → Audio Files → MongoDB Storage
     ↓               ↓              ↓            ↓             ↓
Form Data      Validation      Text→Speech   WAV Files    Quiz Document
Questions      Processing      Generation    File System   with Audio Paths

┌─────────────────────────────────────────────────────────────────────────────┐
│                          QUIZ TAKING FLOW                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
Student Login → Quiz Selection → Audio Playback → Voice Commands → Answer Recording
     ↓               ↓              ↓               ↓                ↓
Session Start   MongoDB Query   Browser Audio   Vosk Detection   MediaRecorder
Authentication  Quiz Data       HTML5 Player   WebSocket Msg    5-sec Recording

                                      ↓
Answer Processing → Whisper API → Text Extraction → Database Save → Result Display
        ↓               ↓              ↓               ↓              ↓
FFmpeg Convert    Speech→Text    A/B/C/D Parse   MongoDB Update   Score Calculation
WebM→WAV         Transcription   Answer Choice   QuizResult       Audio Feedback
```

### Database Relationships

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          MongoDB Collections                                │
└─────────────────────────────────────────────────────────────────────────────┘

Quiz Collection                    QuizResult Collection
┌─────────────────┐               ┌─────────────────┐
│ _id             │               │ _id             │
│ topic           │               │ userId          │
│ createdBy       │──────────────→│ quizId          │
│ questions[]     │               │ answers[]       │
│ audioPath       │               │ score           │
│ createdAt       │               │ completedAt     │
└─────────────────┘               └─────────────────┘
         ↓                                 ↑
         ↓                                 ↑
Student Collections                QuizAnswer Collection (Temp)
┌─────────────────┐               ┌─────────────────┐
│ _id             │               │ userId          │
│ rollNumber      │──────────────→│ quizId          │
│ name            │               │ questionNumber  │
│ batch           │               │ transcription   │
│ password        │               │ isAnswered      │
└─────────────────┘               └─────────────────┘
```

---

## 🎤 Voice Processing Pipeline

### Real-Time Voice Command Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 1: Continuous Audio Capture                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  PyAudio Stream (16kHz, Mono) → 4000-byte chunks → Vosk Recognizer │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 2: Keyword Detection                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Vosk Model → JSON Result → Keyword Match → WebSocket Broadcast     │   │
│  │  "next" detected → {"type":"keyword","value":"next","timestamp":...} │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 3: Browser Command Execution                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  WebSocket Message → JavaScript Handler → UI Action                  │   │
│  │  keywordActions["next"]() → currentQuestion++ → playAudio()          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Answer Recording & Transcription Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 1: Voice Command "answer"                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Vosk Detection → WebSocket → enterAnswerMode() → UI Changes         │   │
│  │  Red border animation + "Recording..." status                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 2: 5-Second Audio Recording                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  MediaRecorder API → WebM Blob → Playback → Voice Confirmation       │   │
│  │  "Say yes to confirm or no to re-record"                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 3: Server Processing                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Base64 Upload → FFmpeg Convert → Whisper API → Answer Extraction    │   │
│  │  WebM → WAV (16kHz) → "Option B" → "B" → Database Save               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🌐 Network Architecture

### Port Configuration & Communication

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Network Topology                                   │
└─────────────────────────────────────────────────────────────────────────────┘

Browser Client                    Server Infrastructure
┌─────────────────┐              ┌─────────────────────────────────────────┐
│ Student UI      │              │                                         │
│ Port: Dynamic   │──────────────│  Express.js Server                      │
│                 │   HTTP/WS    │  Port: 3000                             │
│• WebSocket      │              │  • HTTP Routes                          │
│• MediaRecorder  │              │  • WebSocket Handler                    │
│• Audio Playback │              │  • Session Management                   │
└─────────────────┘              │  • File Processing                      │
                                 └─────────────────────────────────────────┘
                                                  ↓
                                 ┌─────────────────────────────────────────┐
                                 │  Voice Processing Services              │
                                 │                                         │
                                 │  Vosk Server        Whisper Server      │
                                 │  Port: 8765         Port: 5000          │
                                 │  Protocol: WS       Protocol: HTTP      │
                                 │                                         │
                                 │  Kokoro TTS         MongoDB             │
                                 │  (Embedded)         Port: 27017         │
                                 │  Protocol: Local    Protocol: TCP       │
                                 └─────────────────────────────────────────┘
```

### Communication Protocols

| Service | Port | Protocol | Purpose | Latency |
|---------|------|----------|---------|---------|
| Express Server | 3000 | HTTP/WebSocket | Main application | <50ms |
| Vosk KWS | 8765 | WebSocket | Voice commands | <10ms |
| Whisper API | 5000 | HTTP (FastAPI) | Speech transcription | 2-3s |
| MongoDB | 27017 | TCP (MongoDB Wire) | Database operations | <20ms |
| Kokoro TTS | N/A | Local Function | Audio generation | 1-2s |

---

## 🚀 Deployment Architecture

### Development Environment

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Development Setup                                    │
└─────────────────────────────────────────────────────────────────────────────┘

Terminal 1: MongoDB          Terminal 2: Vosk Server
┌─────────────────┐         ┌─────────────────┐
│ mongod          │         │ cd Vosk_Model   │
│ Port: 27017     │         │ python vosk.py  │
│ Local Database  │         │ Port: 8765      │
└─────────────────┘         └─────────────────┘

Terminal 3: Whisper API     Terminal 4: Main App
┌─────────────────┐         ┌─────────────────┐
│ cd Speech_to_Text│        │ npm start       │
│ uvicorn app     │         │ Port: 3000      │
│ Port: 5000      │         │ Nodemon Watch   │
└─────────────────┘         └─────────────────┘
```

### Production Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Production Deployment                              │
└─────────────────────────────────────────────────────────────────────────────┘

Load Balancer (Nginx)
┌─────────────────────────────────────────────────────────────────────────────┐
│  Port: 80/443 (HTTPS)                                                      │
│  • SSL Termination                                                         │
│  • Static File Serving                                                     │
│  • Request Routing                                                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
Application Servers (PM2 Cluster)
┌─────────────────────────────────────────────────────────────────────────────┐
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │
│  │ Express.js  │  │ Express.js  │  │ Express.js  │  │ Express.js  │       │
│  │ Instance 1  │  │ Instance 2  │  │ Instance 3  │  │ Instance 4  │       │
│  │ Port: 3001  │  │ Port: 3002  │  │ Port: 3003  │  │ Port: 3004  │       │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘       │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
Voice Processing Cluster
┌─────────────────────────────────────────────────────────────────────────────┐
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                         │
│  │ Vosk Server │  │ Whisper API │  │ Kokoro TTS  │                         │
│  │ Cluster     │  │ Cluster     │  │ Service     │                         │
│  │ (Multiple)  │  │ (GPU Nodes) │  │ (Embedded)  │                         │
│  └─────────────┘  └─────────────┘  └─────────────┘                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
Database & Storage Layer
┌─────────────────────────────────────────────────────────────────────────────┐
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                         │
│  │ MongoDB     │  │ File System │  │ Redis Cache │                         │
│  │ Replica Set │  │ (NFS/S3)    │  │ (Sessions)  │                         │
│  │ (3 Nodes)   │  │ Audio Files │  │ Temp Data   │                         │
│  └─────────────┘  └─────────────┘  └─────────────┘                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Scalability Considerations

**Horizontal Scaling**:
- Multiple Express.js instances behind load balancer
- Separate voice processing servers for different regions
- MongoDB replica sets for read scaling
- CDN for static audio file delivery

**Performance Optimization**:
- Audio file caching at multiple levels
- WebSocket connection pooling
- Database query optimization with indexes
- Lazy loading of audio content

**Monitoring & Health Checks**:
- Application performance monitoring (APM)
- Voice service health endpoints
- Database connection monitoring
- Real-time error tracking and alerting

---

This architecture demonstrates a production-ready, scalable system designed for real-time voice processing with high availability and performance optimization.