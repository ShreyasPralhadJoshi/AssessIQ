# Architecture & Technical Documentation

## Table of Contents
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Application Flow](#application-flow)
- [Database Schema](#database-schema)
- [API Architecture](#api-architecture)
- [AI/ML Pipeline](#aiml-pipeline)
- [Security Architecture](#security-architecture)
- [Deployment Architecture](#deployment-architecture)

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                         │
│  (Browser - HTML/CSS/JavaScript)                        │
└────────────────────┬────────────────────────────────────┘
                     │ HTTP/WebSocket
                     ▼
┌─────────────────────────────────────────────────────────┐
│                APPLICATION LAYER                        │
│  (Flask Web Framework)                                  │
│  - Route Handlers                                       │
│  - Session Management                                   │
│  - Authentication                                       │
└────────┬──────────────────────────────┬──────────────────┘
         │                              │
    HTTP │                   WebSocket │
         │                              │
         ▼                              ▼
    ┌────────────────────────────────────────────┐
    │     BUSINESS LOGIC LAYER                   │
    │  - Resume Analysis (ATS)                   │
    │  - Question Generation                     │
    │  - Emotion Detection                       │
    │  - Answer Evaluation                       │
    └────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│               DATA ACCESS LAYER                         │
│  - Database (SQLite)                                    │
│  - File Storage (Uploads)                               │
│  - Model Cache                                          │
└─────────────────────────────────────────────────────────┘
```

### Component Architecture

```
ASSESSIQ
│
├── Frontend (Client-Side)
│   ├── Templates (Jinja2)
│   ├── Static Assets
│   │   ├── CSS (Bootstrap 5 + Custom)
│   │   ├── JavaScript (Vanilla)
│   │   └── Images
│   └── Theme System
│
├── Backend (Flask Application)
│   ├── Route Handlers
│   │   ├── Auth Routes
│   │   ├── Candidate Routes
│   │   ├── Interview Routes
│   │   └── Admin Routes
│   ├── Business Logic
│   │   ├── Resume Analysis
│   │   ├── Question Management
│   │   ├── Answer Evaluation
│   │   └── Emotion Detection
│   └── Utilities
│       ├── File Processing
│       ├── AI/ML Models
│       └── Data Validation
│
├── Data Layer
│   ├── SQLite Database
│   ├── JSON Question Banks
│   └── File Uploads
│
└── ML/AI Models
    ├── FLAN-T5 (Resume Feedback)
    ├── DeepFace (Emotion Detection)
    ├── scikit-learn (TF-IDF)
    └── OpenCV (Video Processing)
```

---

## Technology Stack

### Backend
```python
Framework: Flask 2.3+
  ├── Flask-SocketIO      # Real-time communication
  ├── Werkzeug            # WSGI utilities & security
  ├── Jinja2              # Template engine
  └── Flask-CORS          # Cross-origin handling

Database: SQLite3 (ORM: SQLAlchemy - optional)
  └── Query and transaction management

Web Server Options:
  ├── Development: Flask built-in server
  ├── Production: Gunicorn 4+ workers
  └── Reverse Proxy: Nginx (optional)
```

### Frontend
```
HTML5 & CSS3
├── Bootstrap 5          # Responsive grid & components
├── Jinja2 Templating   # Server-side rendering
├── Vanilla JavaScript  # DOM manipulation
├── CSS Variables       # Theme system
└── LocalStorage API    # Client-side persistence

Features:
├── Responsive Design
├── Glass-morphism UI
├── Dark/Light Theme
├── Real-time Updates (WebSocket)
└── File Drag-and-Drop
```

### AI/ML Libraries
```python
Data Processing:
├── PyPDF2              # PDF parsing
├── python-docx        # DOCX parsing
├── pandas              # Data manipulation
└── numpy               # Numerical operations

Machine Learning:
├── transformers        # FLAN-T5 model (google/flan-t5-small)
├── scikit-learn        # TF-IDF vectorization
│   ├── TfidfVectorizer
│   └── cosine_similarity
└── deepface            # Facial emotion detection

Vision & Audio:
├── opencv-python       # Video processing
└── Pillow              # Image processing
```

### Development Tools
```
Version Control: Git
Package Manager: pip
Environment: virtualenv
Testing: pytest (optional)
Code Quality: pylint, flake8 (optional)
```

---

## Application Flow

### Candidate User Flow

```
START
  │
  ▼
┌──────────────────┐
│  Visit Homepage  │
└────────┬─────────┘
         │
    [Login? / Register?]
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐  ┌──────────┐
│ Login  │  │ Register │
└────┬───┘  └────┬─────┘
     │           │
     └──────┬────┘
            │
            ▼
     ┌─────────────┐
     │  Dashboard  │  ← Main hub
     └────┬────────┘
          │
          ▼
     ┌────────────────┐
     │ Select Role    │  ← Choose from 37+ roles
     └────┬───────────┘
          │
          ▼
     ┌────────────────────┐
     │ Upload Resume      │  ← Parse & Analyze
     │ (Get ATS Score)    │
     └────┬───────────────┘
          │
     [ATS Analysis]
     ├── Score (0-100)
     ├── Matched Skills
     └── Feedback
          │
          ▼
     ┌──────────────────┐
     │ Start Interview  │  ← Role-specific questions
     │ (5-10 questions) │
     └────┬─────────────┘
          │
     [Emotion Detection Active]
          │
          ▼
     ┌──────────────┐
     │ View Results │  ← Performance metrics
     │ & Analytics  │
     └────┬─────────┘
          │
    ┌─────┴──────┐
    ▼            ▼
┌────────┐   ┌───────────┐
│ Retry  │   │ Aptitude  │
└────┬───┘   └───────────┘
     │             │
  New Qs       New Test
     │             │
     └──────┬──────┘
            │
            ▼
         [Loop or EXIT]
```

### Resume Analysis Flow

```
┌───────────────────┐
│ Upload Resume     │
│ (PDF/DOCX/TXT)    │
└────────┬──────────┘
         │
         ▼
┌──────────────────────┐
│ Parse File           │
│ - Extract text       │
│ - Clean content      │
└────────┬─────────────┘
         │
         ▼
┌──────────────────────────┐
│ Extract Skills           │
│ TF-IDF + Keyword Match   │
│ Against ROLE_KEYWORDS    │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ Calculate ATS Score      │
│ matched_skills /         │
│ total_role_keywords * 100│
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ Generate AI Feedback     │
│ FLAN-T5 Model            │
│ - Role alignment         │
│ - Suggestions            │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────┐
│ Return Results       │
│ - Score              │
│ - Matched Skills     │
│ - Feedback           │
│ - Suggestions        │
└──────────────────────┘
```

### Interview Flow

```
┌──────────────────────┐
│ Start Interview      │
│ Load Role Questions  │
└────────┬─────────────┘
         │
         ▼
┌──────────────────────────┐
│ Shuffle Questions        │
│ random.shuffle(questions)│
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ For Each Question:       │
│ 1. Display Question      │
│ 2. Activate Emotion Detect
│ 3. Record Answer         │
│ 4. Next Question         │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ Calculate Score          │
│ Match Answers            │
│ Track Emotions           │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ Display Results          │
│ - Score %                │
│ - Emotion Distribution   │
│ - Feedback               │
└──────────────────────────┘
```

---

## Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username VARCHAR(80) UNIQUE NOT NULL,
    email VARCHAR(120) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'candidate',
    full_name VARCHAR(120),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Interviews Table
```sql
CREATE TABLE interviews (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER FOREIGN KEY REFERENCES users(id),
    role VARCHAR(100),
    ats_score INTEGER,
    interview_score INTEGER,
    emotion_data JSON,
    answers JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Meetings Table
```sql
CREATE TABLE meetings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    start_time TIMESTAMP,
    duration INTEGER,
    created_by INTEGER FOREIGN KEY REFERENCES users(id),
    participants JSON,
    recording_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Session Data Structure (In-Memory)
```python
{
    'username': str,                    # Logged-in user
    'selected_role': str,               # Chosen tech role
    'ats_score': int (0-100),           # Resume analysis score
    'matched_skills': [str],            # Extracted skills
    'resume_text': str,                 # Raw resume content
    'resume_feedback': [str, str, str], # AI-generated feedback
    'questions': [str],                 # Shuffled interview questions
    'user_answers': [str],              # User's answers
    'scores': [int],                    # Score per answer
    'emotion_counts': {                 # Emotion tracking
        'Happy': int,
        'Sad': int,
        'Angry': int,
        'Neutral': int,
        'Surprised': int,
        'Fearful': int,
        'Disgusted': int
    },
    'current_question_index': int       # Current question position
}
```

---

## API Architecture

### RESTful Endpoints

#### Authentication
```
POST   /register          Create new user account
POST   /login             Authenticate user
GET    /logout            End user session
```

#### Candidate Operations
```
GET    /                  Homepage
GET    /dashboard         Candidate dashboard
GET    /select_role       Role selection interface
GET    /resume_upload     Resume upload page
POST   /upload_resume     Upload & analyze resume
GET    /interview         Interview page
POST   /submit_interview  Submit interview answers
GET    /results           View interview results
GET    /retry_interview   Retry with new questions
GET    /aptitude          Aptitude test selection
GET    /aptitude/start/<slug>   Start test
POST   /aptitude/submit   Submit answers
GET    /aptitude/result   View results
GET    /aptitude/retry    Retry with new questions
```

#### Admin Operations
```
GET    /admin                    Admin dashboard
GET    /admin/users              User management
GET    /admin/interviews         Interview management
GET    /admin/create_meeting     Create meeting page
POST   /admin/create_meeting     Save new meeting
```

### Request/Response Format

**Resume Upload Request:**
```json
{
    "selected_role": "Python Developer",
    "file": <binary>
}
```

**Resume Analysis Response:**
```json
{
    "ats_score": 85,
    "matched_skills": ["Python", "Flask", "REST APIs"],
    "resume_feedback": ["Excellent Python experience...", "..."],
    "role": "Python Developer"
}
```

**Interview Submission Request:**
```json
{
    "answers": ["Answer 1", "Answer 2", ...],
    "emotions": {"Happy": 3, "Neutral": 2, ...}
}
```

---

## AI/ML Pipeline

### Resume Analysis Pipeline

```
Resume File
    │
    ▼
[File Parser]
    ├─ PDF: PyPDF2
    ├─ DOCX: python-docx
    └─ TXT: Raw text
    │
    ▼
[Text Cleaning]
    ├─ Remove special chars
    ├─ Convert to lowercase
    └─ Tokenization
    │
    ▼
[TF-IDF Vectorization]
    ├─ Vectorize resume
    ├─ Vectorize role keywords
    └─ scikit-learn TfidfVectorizer
    │
    ▼
[Skill Extraction]
    ├─ Cosine similarity
    ├─ Threshold matching
    └─ ROLE_KEYWORDS lookup
    │
    ▼
[ATS Scoring]
    ├─ Score = (matched / total) * 100
    └─ Return: 0-100
    │
    ▼
[AI Feedback Generation]
    ├─ Input: Resume + Role
    ├─ Model: FLAN-T5 (google/flan-t5-small)
    ├─ Prompt Engineering
    └─ Output: 3 feedback paragraphs
    │
    ▼
[Results Assembly]
    ├─ ATS Score
    ├─ Matched Skills
    └─ AI Feedback
```

### Emotion Detection Pipeline

```
Video Stream (Browser Camera)
    │
    ▼
[OpenCV Capture]
    ├─ Frame extraction
    ├─ Resolution: 640x480
    └─ FPS: 30
    │
    ▼
[DeepFace Analysis]
    ├─ Model: VGG-Face
    ├─ Face Detection: MTCNN
    └─ Emotion Categories: 7
    │
    ▼
[Emotion Classification]
    ├─ Happy
    ├─ Sad
    ├─ Angry
    ├─ Surprising
    ├─ Neutral
    ├─ Fearful
    └─ Disgusted
    │
    ▼
[Emotion Tracking]
    ├─ Count per emotion
    ├─ Duration tracking
    └─ Session storage
    │
    ▼
[Analytics]
    ├─ Emotion distribution
    ├─ Confidence scores
    └─ Visualization
```

### Question Generation

```
Selected Role
    │
    ▼
[Load Questions]
    └─ From questions.json (role-specific)
    │
    ▼
[Shuffle Questions]
    ├─ random.shuffle(questions)
    ├─ First 5 questions shuffled
    └─ Ensures randomization
    │
    ▼
[On Retry]
    ├─ Load same questions
    ├─ Shuffle again
    └─ Different order
    │
    ▼
[Question Display]
    └─ MCQ or Text input
```

---

## Security Architecture

### Authentication & Authorization
```
┌─────────────┐
│ User Input  │
└────┬────────┘
     │
     ▼
┌──────────────────────┐
│ Input Validation     │
│ - Email format       │
│ - Password strength  │
│ - Username length    │
└────┬───────────────┘
     │
     ▼
┌──────────────────────┐
│ Password Hashing     │
│ - Werkzeug: PBKDF2   │
│ - SHA-256 algorithm  │
│ - Salted hashes      │
└────┬───────────────┘
     │
     ▼
┌──────────────────────┐
│ Session Creation     │
│ - Unique session ID  │
│ - Encrypted tokens   │
│ - HTTPOnly cookies   │
└────┬───────────────┘
     │
     ▼
┌──────────────────────┐
│ Route Protection     │
│ - Check session      │
│ - Verify role        │
│ - Redirect if invalid
└──────────────────────┘
```

### Data Protection
- **File Upload**: Validation before processing
- **SQL Injection**: Parameterized queries
- **XSS Protection**: Template auto-escaping
- **CSRF**: Token verification on forms

---

## Deployment Architecture

### Development Environment
```
Local Machine
    │
    ├── Virtual Environment (.venv)
    ├── Flask Dev Server (port 5000)
    ├── SQLite Database
    └── Model Cache
```

### Production Environment
```
┌────────────────────────────────────┐
│        Internet / Users            │
└────────────────┬───────────────────┘
                 │
                 ▼
        ┌─────────────────┐
        │  Nginx (Reverse │
        │   Proxy, SSL)   │
        └────────┬────────┘
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│Gunicorn  │  │Gunicorn  │  │Gunicorn  │ (Multiple workers)
│ Worker 1 │  │ Worker 2 │  │ Worker N │
└──────────┘  └──────────┘  └──────────┘
    │            │            │
    └────────────┼────────────┘
                 │
                 ▼
        ┌─────────────────┐
        │  PostgreSQL /   │
        │  MySQL Database │
        └─────────────────┘
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│  Models  │ │  Uploads │ │  Backups │
│  Cache   │ │ (S3/NFS) │ │(separate)│
└──────────┘ └──────────┘ └──────────┘
```

### Scaling Considerations
- **Database**: Migrate to PostgreSQL for production
- **File Storage**: Use S3 or NFS for distributed storage
- **Model Caching**: Redis for ML model caching
- **Load Balancing**: Nginx for load distribution
- **API Rate Limiting**: Implement per-user request limits
- **Monitoring**: Log aggregation and application monitoring

---

## Performance Optimization

### Caching Strategy
```
Level 1: Application Cache
    └─ FLAN-T5 model in memory
    └─ Question bank in memory

Level 2: Browser Cache
    └─ Static assets (CSS, JS, images)
    └─ Session data (localStorage)

Level 3: Database Cache (Production)
    └─ Redis for frequently accessed data
    └─ Query result caching
```

### Database Optimization
- Index on frequently queried columns
- Connection pooling for multiple requests
- Lazy loading of related data
- Query optimization for large result sets

### Frontend Optimization
- Minified CSS and JavaScript
- Image optimization and lazy loading
- Lightweight Bootstrap implementation
- Efficient DOM manipulation

---

## Monitoring & Logging

### Application Logging
```python
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('app.log'),
        logging.StreamHandler()
    ]
)
```

### Key Metrics to Monitor
- API response times
- Error rates and types
- Database query performance
- Model inference time
- User session statistics
- File upload success rate

---

<div align="center">

**Understanding the Architecture?** Check out [FEATURES.md](FEATURES.md) for implementation details!

[Back to README](README.md)

</div>
