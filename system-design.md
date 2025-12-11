# 🔧 System Design - Tectovia Quiz

> **Comprehensive technical design documentation covering modules, APIs, data flow, and deployment architecture**

---

## 📑 Table of Contents
1. [System Overview](#system-overview)
2. [Module Architecture](#module-architecture)
3. [API Design & Flow](#api-design--flow)
4. [Data Flow Architecture](#data-flow-architecture)
5. [Database Design](#database-design)
6. [Scalability Considerations](#scalability-considerations)
7. [Security Architecture](#security-architecture)
8. [Deployment Setup](#deployment-setup)

---

## 🏛️ System Overview

### Design Philosophy
The Tectovia Quiz system follows a **microservices architecture** with a **voice-first approach**, designed specifically for accessibility and real-time performance. The system prioritizes:

- **Low Latency**: <10ms response time for voice commands
- **Offline Operation**: No internet dependency for core functionality
- **Accessibility**: Complete voice navigation without visual requirements
- **Scalability**: Support for 100+ concurrent users
- **Reliability**: Graceful degradation and error recovery

### Core Design Patterns
- **MVC Architecture**: Separation of concerns in the main application
- **Microservices**: Independent voice processing services
- **Event-Driven**: WebSocket-based real-time communication
- **Repository Pattern**: Database abstraction layer
- **Factory Pattern**: Audio processing service creation

---

## 🧩 Module Architecture

### 1. **Authentication & Session Module**

**Purpose**: Multi-role user management with session persistence

**Components**:
```
AuthenticationModule/
├── middleware/
│   ├── ensureAuth.js          # Session validation
│   ├── roleCheck.js           # Role-based access control
│   └── sessionConfig.js       # Express-session setup
├── controllers/
│   ├── loginController.js     # Login logic for all roles
│   ├── logoutController.js    # Session cleanup
│   └── registerController.js  # User registration
└── models/
    ├── Student.js             # Student schema (batch-wise)
    ├── Staff.js               # Teacher/Staff schema
    └── Admin.js               # Administrator schema
```

**Key Features**:
- Role-based authentication (Admin, Staff, Student)
- Session persistence across browser restarts
- Automatic session cleanup
- Password hashing with bcrypt

### 2. **Quiz Management Module**

**Purpose**: Complete quiz lifecycle management

**Components**:
```
QuizModule/
├── controllers/
│   ├── quizController.js      # CRUD operations
│   ├── staffController.js     # Teacher quiz creation
│   └── resultController.js    # Score calculation & display
├── models/
│   ├── Quiz.js                # Quiz schema with embedded questions
│   ├── QuizAnswer.js          # Temporary answer storage
│   └── QuizResult.js          # Permanent result storage
├── services/
│   ├── quizValidator.js       # Input validation
│   ├── scoreCalculator.js     # Result computation
│   └── audioGenerator.js      # TTS integration
└── utils/
    ├── questionParser.js      # Form data extraction
    └── answerExtractor.js     # A/B/C/D parsing
```

**Data Flow**:
1. Teacher creates quiz via form interface
2. System validates questions and options
3. Kokoro TTS generates audio for each question
4. Quiz saved to MongoDB with audio file paths
5. Students access quiz through voice interface

### 3. **Voice Processing Module**

**Purpose**: Real-time voice command detection and speech transcription

**Components**:
```
VoiceProcessingModule/
├── services/
│   ├── voskService.js         # Keyword spotting integration
│   ├── whisperService.js      # Speech transcription API
│   └── kokoroService.js       # Text-to-speech generation
├── handlers/
│   ├── commandHandler.js      # Voice command processing
│   ├── recordingHandler.js    # Audio recording management
│   └── websocketHandler.js    # Real-time communication
├── utils/
│   ├── audioConverter.js      # FFmpeg integration
│   ├── formatValidator.js     # Audio format checking
│   └── noiseFilter.js         # Audio preprocessing
└── models/
    └── VoiceCommand.js        # Command logging schema
```

**Processing Pipeline**:
```
Microphone Input → Vosk KWS → WebSocket → Browser Action
Student Answer → MediaRecorder → Server → FFmpeg → Whisper → Database
```

### 4. **File Management Module**

**Purpose**: Audio file storage, conversion, and cleanup

**Components**:
```
FileManagementModule/
├── controllers/
│   ├── uploadController.js    # File upload handling
│   ├── audioController.js     # Audio processing
│   └── cleanupController.js   # Temporary file removal
├── services/
│   ├── ffmpegService.js       # Audio format conversion
│   ├── storageService.js      # File system operations
│   └── cacheService.js        # Audio caching strategy
├── middleware/
│   ├── multerConfig.js        # File upload configuration
│   └── fileValidator.js       # File type validation
└── utils/
    ├── pathGenerator.js       # Unique file path creation
    └── compressionUtil.js     # Audio compression
```

**File Organization**:
```
uploads/
├── audio/
│   ├── [timestamp]_[quiz_topic]/
│   │   ├── q1_topic.wav       # Question 1 audio
│   │   ├── q2_topic.wav       # Question 2 audio
│   │   └── ...
│   └── temp/
│       ├── recordings/        # Student answer recordings
│       └── converted/         # FFmpeg output files
├── instructions/
│   ├── welcome.wav           # System audio files
│   ├── confirm.wav
│   └── retry.wav
└── cache/
    └── preloaded/            # Cached audio for performance
```

### 5. **Real-Time Communication Module**

**Purpose**: WebSocket-based real-time voice command handling

**Components**:
```
RealtimeModule/
├── websocket/
│   ├── connectionManager.js   # WebSocket connection handling
│   ├── messageRouter.js       # Message type routing
│   └── broadcastService.js    # Multi-client messaging
├── handlers/
│   ├── voiceCommandHandler.js # Command execution
│   ├── quizStateHandler.js    # Quiz progress sync
│   └── errorHandler.js        # Error recovery
└── utils/
    ├── messageValidator.js    # Message format validation
    └── connectionPool.js      # Connection management
```

**Message Protocol**:
```json
{
  "type": "keyword",
  "value": "next",
  "timestamp": 1640995200000,
  "userId": "student_123",
  "sessionId": "quiz_session_456"
}
```

---

## 🔄 API Design & Flow

### RESTful API Endpoints

#### **Authentication APIs**
```
POST   /api/auth/login          # User login (all roles)
POST   /api/auth/logout         # Session termination
GET    /api/auth/session        # Session validation
POST   /api/auth/register       # New user registration
```

#### **Quiz Management APIs**
```
GET    /api/quiz/list           # Available quizzes for student
GET    /api/quiz/:id            # Quiz details with questions
POST   /api/quiz/create         # Create new quiz (staff only)
PUT    /api/quiz/:id            # Update existing quiz
DELETE /api/quiz/:id            # Delete quiz (admin only)
```

#### **Answer Processing APIs**
```
POST   /api/answer/save         # Save student answer (temp)
POST   /api/answer/submit       # Submit complete quiz
GET    /api/answer/progress     # Current quiz progress
DELETE /api/answer/reset        # Reset quiz attempt
```

#### **Audio Processing APIs**
```
POST   /api/audio/upload        # Upload recorded answer
POST   /api/audio/convert       # Format conversion
GET    /api/audio/:filename     # Serve audio files
POST   /api/audio/transcribe    # Speech-to-text processing
```

#### **Results & Analytics APIs**
```
GET    /api/results/:quizId     # Quiz results for student
GET    /api/results/summary     # Teacher result overview
POST   /api/results/export      # Export results (CSV/PDF)
GET    /api/analytics/stats     # System usage statistics
```

### API Flow Examples

#### **Quiz Creation Flow**
```
1. POST /staff/submit_quiz
   Request Body: {
     topic: "Mathematics Quiz",
     q1: "What is 2+2?",
     q1a: "3", q1b: "4", q1c: "5", q1d: "6",
     q1ans: "B"
   }

2. Server Processing:
   - Validate input data
   - Generate audio using Kokoro TTS
   - Save quiz to MongoDB
   - Return quiz ID and confirmation

3. Response: {
     success: true,
     quizId: "quiz_123456",
     message: "Quiz created with audio!"
   }
```

#### **Answer Submission Flow**
```
1. POST /api/save-answer
   Request Body: {
     userId: "student_123",
     quizId: "quiz_456",
     questionNumber: 1,
     audioData: "base64_encoded_audio"
   }

2. Server Processing:
   - Decode base64 audio
   - Convert WebM to WAV using FFmpeg
   - Send to Whisper API for transcription
   - Extract answer choice (A/B/C/D)
   - Save to QuizAnswer collection

3. Response: {
     success: true,
     transcription: "B",
     confidence: 0.95
   }
```

### WebSocket API Design

#### **Voice Command Protocol**
```javascript
// Client → Server (Voice Command Detected)
{
  type: "voice_command",
  command: "next",
  userId: "student_123",
  quizId: "quiz_456",
  timestamp: Date.now()
}

// Server → Client (Command Acknowledgment)
{
  type: "command_ack",
  command: "next",
  success: true,
  newQuestionIndex: 2
}

// Server → Client (Quiz State Update)
{
  type: "quiz_update",
  currentQuestion: 2,
  totalQuestions: 10,
  answeredQuestions: [1],
  timeRemaining: 1800
}
```

---

## 🌊 Data Flow Architecture

### Complete System Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          QUIZ CREATION FLOW                                 │
└─────────────────────────────────────────────────────────────────────────────┘

Teacher Input → Form Validation → Audio Generation → Database Storage
     ↓               ↓                ↓                 ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ HTML Form   │→│ Express     │→│ Kokoro TTS  │→│ MongoDB     │
│ Questions   │ │ Validation  │ │ WAV Files   │ │ Quiz Doc    │
│ Options     │ │ Parsing     │ │ File System │ │ Audio Paths │
│ Answers     │ │ Sanitization│ │ Storage     │ │ Metadata    │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                          QUIZ TAKING FLOW                                   │
└─────────────────────────────────────────────────────────────────────────────┘

Student Login → Quiz Selection → Audio Playback → Voice Interaction
     ↓               ↓              ↓               ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ Session     │→│ MongoDB     │→│ Browser     │→│ WebSocket   │
│ Auth        │ │ Query       │ │ HTML5 Audio │ │ Real-time   │
│ Role Check  │ │ Quiz Data   │ │ Preloading  │ │ Commands    │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

Voice Commands → Vosk Detection → WebSocket Message → UI Action
     ↓               ↓                ↓               ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ Microphone  │→│ Python      │→│ JSON        │→│ JavaScript  │
│ Audio       │ │ Keyword     │ │ Message     │ │ Handler     │
│ Stream      │ │ Spotting    │ │ Broadcast   │ │ Execution   │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

Answer Recording → Audio Processing → Speech Recognition → Result Storage
     ↓                 ↓                ↓                  ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ MediaRec    │→│ FFmpeg      │→│ Whisper     │→│ MongoDB     │
│ WebM Blob   │ │ Convert     │ │ Transcribe  │ │ Answer      │
│ 5-sec Rec   │ │ WAV 16kHz   │ │ Text Output │ │ Storage     │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
```

### State Management Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          CLIENT STATE MANAGEMENT                            │
└─────────────────────────────────────────────────────────────────────────────┘

Initial Load → Audio Preloading → Quiz State Init → Voice Command Setup
     ↓               ↓                ↓                 ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ Server Data │→│ IndexedDB   │→│ JavaScript  │→│ WebSocket   │
│ Quiz JSON   │ │ Cache       │ │ Variables   │ │ Connection  │
│ Audio URLs  │ │ Audio Blobs │ │ Current Q   │ │ Event Setup │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

User Interaction → State Update → UI Refresh → Server Sync
     ↓               ↓            ↓            ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ Voice Cmd   │→│ Local State │→│ DOM Update  │→│ API Call    │
│ Button Click│ │ Modification│ │ Visual Feed │ │ Data Sync   │
│ Audio End   │ │ Validation  │ │ Audio Play  │ │ Progress    │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
```

---

## 🗄️ Database Design

### MongoDB Collections Schema

#### **Quiz Collection**
```javascript
{
  _id: ObjectId("..."),
  topic: "Mathematics Quiz",
  createdBy: ObjectId("staff_id"),
  createdAt: ISODate("2024-01-15T10:30:00Z"),
  updatedAt: ISODate("2024-01-15T10:30:00Z"),
  isActive: true,
  questions: [
    {
      questionNumber: 1,
      questionText: "What is 2+2?",
      options: {
        a: "3",
        b: "4", 
        c: "5",
        d: "6"
      },
      correctAnswer: "B",
      audioPath: "uploads/audio/1642248600_Mathematics/q1_math.wav",
      difficulty: "easy",
      tags: ["arithmetic", "addition"]
    }
  ],
  attendedStudents: [
    {
      studentId: ObjectId("student_id"),
      attemptDate: ISODate("2024-01-16T14:20:00Z"),
      score: 8,
      totalQuestions: 10,
      completed: true
    }
  ],
  settings: {
    timeLimit: 1800, // 30 minutes in seconds
    allowRetake: false,
    shuffleQuestions: false,
    showResults: true
  }
}
```

#### **QuizResult Collection**
```javascript
{
  _id: ObjectId("..."),
  userId: ObjectId("student_id"),
  quizId: ObjectId("quiz_id"),
  startTime: ISODate("2024-01-16T14:00:00Z"),
  endTime: ISODate("2024-01-16T14:25:00Z"),
  totalTime: 1500, // seconds
  answers: [
    {
      questionNumber: 1,
      selectedAnswer: "B",
      correctAnswer: "B",
      isCorrect: true,
      timeSpent: 45,
      transcription: "Option B",
      confidence: 0.95,
      audioPath: "uploads/temp/student_123/q1_answer.wav"
    }
  ],
  score: 8,
  totalQuestions: 10,
  percentage: 80,
  grade: "B",
  completed: true,
  submittedAt: ISODate("2024-01-16T14:25:00Z")
}
```

#### **Student Collection (Batch-wise)**
```javascript
// Collection name: "batch_2024_cs_a"
{
  _id: ObjectId("..."),
  rollNumber: "CS2024001",
  name: "Student Name",
  email: "student@college.edu",
  password: "$2b$10$hashed_password",
  batch: "2024_CS_A",
  department: "Computer Science",
  year: 2024,
  isActive: true,
  createdAt: ISODate("2024-01-10T09:00:00Z"),
  lastLogin: ISODate("2024-01-16T14:00:00Z"),
  quizHistory: [
    {
      quizId: ObjectId("quiz_id"),
      attempts: 1,
      bestScore: 8,
      lastAttempt: ISODate("2024-01-16T14:25:00Z")
    }
  ],
  preferences: {
    audioSpeed: 1.0,
    confirmationRequired: true,
    autoAdvance: false
  }
}
```

#### **QuizAnswer Collection (Temporary)**
```javascript
{
  _id: ObjectId("..."),
  userId: ObjectId("student_id"),
  quizId: ObjectId("quiz_id"),
  sessionId: "session_uuid",
  questionNumber: 1,
  transcription: "Option B",
  rawTranscription: "I choose option B",
  confidence: 0.95,
  isAnswered: true,
  recordingPath: "uploads/temp/recordings/student_123_q1.wav",
  createdAt: ISODate("2024-01-16T14:05:00Z"),
  expiresAt: ISODate("2024-01-16T16:05:00Z") // TTL index for cleanup
}
```

### Database Relationships

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          RELATIONSHIP DIAGRAM                               │
└─────────────────────────────────────────────────────────────────────────────┘

Staff Collection                    Quiz Collection
┌─────────────────┐               ┌─────────────────┐
│ _id (ObjectId)  │──────────────→│ createdBy       │
│ name            │    1:N        │ topic           │
│ email           │               │ questions[]     │
│ department      │               │ attendedStudents│
└─────────────────┘               └─────────────────┘
                                           │
                                           │ 1:N
                                           ↓
Student Collection                 QuizResult Collection
┌─────────────────┐               ┌─────────────────┐
│ _id (ObjectId)  │──────────────→│ userId          │
│ rollNumber      │    1:N        │ quizId          │
│ name            │               │ answers[]       │
│ batch           │               │ score           │
└─────────────────┘               └─────────────────┘
         │                                 ↑
         │ 1:N                            │
         ↓                                │
QuizAnswer Collection (Temp)              │
┌─────────────────┐                      │
│ userId          │─────────────────────┘
│ quizId          │
│ questionNumber  │
│ transcription   │
│ expiresAt (TTL) │
└─────────────────┘
```

### Indexing Strategy

```javascript
// Quiz Collection Indexes
db.quiz.createIndex({ "createdBy": 1 })
db.quiz.createIndex({ "topic": "text" })
db.quiz.createIndex({ "createdAt": -1 })
db.quiz.createIndex({ "isActive": 1 })

// QuizResult Collection Indexes
db.quizresult.createIndex({ "userId": 1, "quizId": 1 })
db.quizresult.createIndex({ "quizId": 1, "submittedAt": -1 })
db.quizresult.createIndex({ "userId": 1, "submittedAt": -1 })

// Student Collection Indexes (per batch)
db.batch_2024_cs_a.createIndex({ "rollNumber": 1 }, { unique: true })
db.batch_2024_cs_a.createIndex({ "email": 1 }, { unique: true })

// QuizAnswer Collection Indexes (with TTL)
db.quizanswer.createIndex({ "expiresAt": 1 }, { expireAfterSeconds: 0 })
db.quizanswer.createIndex({ "userId": 1, "quizId": 1, "questionNumber": 1 })
```

---

## 📈 Scalability Considerations

### Horizontal Scaling Strategy

#### **Application Layer Scaling**
```
Load Balancer (Nginx)
├── Express Instance 1 (Port 3001)
├── Express Instance 2 (Port 3002)
├── Express Instance 3 (Port 3003)
└── Express Instance 4 (Port 3004)

Session Store: Redis Cluster
├── Redis Node 1 (Master)
├── Redis Node 2 (Slave)
└── Redis Node 3 (Slave)
```

#### **Voice Processing Scaling**
```
Voice Service Load Balancer
├── Vosk Cluster
│   ├── Vosk Instance 1 (GPU Node)
│   ├── Vosk Instance 2 (GPU Node)
│   └── Vosk Instance 3 (CPU Node)
├── Whisper Cluster
│   ├── Whisper Instance 1 (GPU Node)
│   ├── Whisper Instance 2 (GPU Node)
│   └── Whisper Instance 3 (GPU Node)
└── Kokoro TTS Pool
    ├── TTS Instance 1
    ├── TTS Instance 2
    └── TTS Instance 3
```

#### **Database Scaling**
```
MongoDB Replica Set
├── Primary Node (Read/Write)
├── Secondary Node 1 (Read Only)
├── Secondary Node 2 (Read Only)
└── Arbiter Node (Voting Only)

Sharding Strategy:
├── Shard 1: Batches 2020-2021
├── Shard 2: Batches 2022-2023
└── Shard 3: Batches 2024-2025
```

### Performance Optimization

#### **Caching Strategy**
```
Multi-Level Caching:
├── Browser Cache (Audio Files, Quiz Data)
├── CDN Cache (Static Audio Files)
├── Redis Cache (Session Data, Frequent Queries)
├── Application Cache (TTS Models, Quiz Templates)
└── Database Cache (MongoDB WiredTiger Cache)
```

#### **Audio Processing Optimization**
```
Audio Pipeline Optimization:
├── Parallel Processing (Multiple FFmpeg Instances)
├── Queue Management (Bull Queue with Redis)
├── Batch Processing (Multiple Audio Files)
├── Compression (Audio File Size Reduction)
└── Streaming (Real-time Audio Processing)
```

---

## 🔒 Security Architecture

### Authentication & Authorization

#### **Multi-Layer Security**
```
Security Layers:
├── Network Security (HTTPS, WSS)
├── Application Security (Input Validation, CSRF)
├── Session Security (Secure Cookies, Session Timeout)
├── Database Security (Connection Encryption, Access Control)
└── File Security (Upload Validation, Path Traversal Prevention)
```

#### **Role-Based Access Control (RBAC)**
```javascript
const permissions = {
  admin: [
    'user:create', 'user:read', 'user:update', 'user:delete',
    'quiz:create', 'quiz:read', 'quiz:update', 'quiz:delete',
    'system:config', 'system:monitor', 'system:backup'
  ],
  staff: [
    'quiz:create', 'quiz:read', 'quiz:update',
    'student:read', 'result:read', 'result:export'
  ],
  student: [
    'quiz:read', 'quiz:attempt', 'result:read:own'
  ]
};
```

### Data Protection

#### **Encryption Strategy**
```
Data Encryption:
├── In Transit: TLS 1.3 (HTTPS/WSS)
├── At Rest: MongoDB Encryption at Rest
├── Passwords: bcrypt with salt rounds 12
├── Sessions: Encrypted session cookies
└── Audio Files: File system permissions
```

#### **Input Validation & Sanitization**
```javascript
const validation = {
  quiz: {
    topic: { type: 'string', maxLength: 100, required: true },
    questions: { type: 'array', minItems: 1, maxItems: 50 },
    options: { type: 'object', required: ['a', 'b', 'c', 'd'] }
  },
  audio: {
    format: ['wav', 'webm', 'mp3'],
    maxSize: '10MB',
    duration: { min: 1, max: 10 } // seconds
  },
  user: {
    rollNumber: { pattern: /^[A-Z]{2}\d{4}\d{3}$/ },
    password: { minLength: 8, complexity: 'medium' }
  }
};
```

---

## 🚀 Deployment Setup

### Development Environment

#### **Local Development Stack**
```bash
# Terminal 1: Database
mongod --dbpath ./data/db --port 27017

# Terminal 2: Voice Command Service
cd "Vosk_Mode_model"
python vosk_good.py

# Terminal 3: Speech Transcription Service  
cd server/Speech_to_Text
uvicorn whisper_api:app --reload --port 5000

# Terminal 4: Main Application
npm start # Runs on port 3000
```

#### **Docker Development Setup**
```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  mongodb:
    image: mongo:4.14
    ports: ["27017:27017"]
    volumes: ["./data/db:/data/db"]
    
  vosk-service:
    build: ./Vosk_Mode_model
    ports: ["8765:8765"]
    volumes: ["./models:/app/models"]
    
  whisper-service:
    build: ./server/Speech_to_Text
    ports: ["5000:5000"]
    environment: ["MODEL_SIZE=small"]
    
  main-app:
    build: .
    ports: ["3000:3000"]
    depends_on: [mongodb, vosk-service, whisper-service]
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongodb:27017/tectovia_quiz
```

### Production Deployment

#### **AWS Infrastructure**
```
Production Architecture on AWS:
├── Application Load Balancer (ALB)
├── Auto Scaling Group (ASG)
│   ├── EC2 Instance 1 (Express.js + PM2)
│   ├── EC2 Instance 2 (Express.js + PM2)
│   └── EC2 Instance 3 (Express.js + PM2)
├── Voice Processing Cluster
│   ├── EC2 GPU Instance (Whisper)
│   ├── EC2 CPU Instance (Vosk)
│   └── EC2 CPU Instance (Kokoro)
├── Database Layer
│   ├── MongoDB Atlas Cluster (M30)
│   └── ElastiCache Redis (Session Store)
├── Storage Layer
│   ├── S3 Bucket (Audio Files)
│   └── CloudFront CDN (Static Assets)
└── Monitoring & Logging
    ├── CloudWatch (Metrics & Logs)
    ├── X-Ray (Distributed Tracing)
    └── SNS (Alerting)
```

#### **Kubernetes Deployment**
```yaml
# k8s-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tectovia-quiz-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tectovia-quiz
  template:
    metadata:
      labels:
        app: tectovia-quiz
    spec:
      containers:
      - name: main-app
        image: tectovia/quiz-app:latest
        ports:
        - containerPort: 3000
        env:
        - name: MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: mongodb-uri
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: cache-secret
              key: redis-url
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: tectovia-quiz-service
spec:
  selector:
    app: tectovia-quiz
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer
```

### Monitoring & Health Checks

#### **Application Monitoring**
```javascript
// Health check endpoints
app.get('/health', (req, res) => {
  const health = {
    status: 'OK',
    timestamp: new Date().toISOString(),
    services: {
      database: await checkDatabaseConnection(),
      vosk: await checkVoskService(),
      whisper: await checkWhisperService(),
      redis: await checkRedisConnection()
    },
    metrics: {
      uptime: process.uptime(),
      memory: process.memoryUsage(),
      cpu: process.cpuUsage()
    }
  };
  res.json(health);
});
```

#### **Performance Metrics**
```javascript
const metrics = {
  responseTime: {
    voiceCommand: '<10ms',
    audioTranscription: '2-3s',
    quizLoading: '<500ms',
    databaseQuery: '<50ms'
  },
  throughput: {
    concurrentUsers: '100+',
    requestsPerSecond: '1000+',
    audioProcessingRate: '50 files/min'
  },
  availability: {
    uptime: '99.9%',
    errorRate: '<0.1%',
    successRate: '>99.9%'
  }
};
```

This comprehensive system design demonstrates a production-ready, scalable architecture optimized for real-time voice processing with enterprise-level security and monitoring capabilities.