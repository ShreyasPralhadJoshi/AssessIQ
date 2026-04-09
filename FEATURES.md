# Features Overview

## Table of Contents
- [Candidate Features](#candidate-features)
- [Admin Features](#admin-features)
- [Technical Features](#technical-features)
- [Question Bank](#question-bank)
- [Performance Metrics](#performance-metrics)

---

## Candidate Features

### 🏠 Homepage & Authentication

**Landing Page**
- Professional hero section with CTA buttons
- Feature highlights with icons
- About ASSESSIQ section
- Team information cards
- Responsive design with glass-morphism UI

**Login & Registration**
- Separate dedicated login page
- Secure registration form
- Email and username validation
- Password hashing with werkzeug
- Remember me functionality (optional)

### 👤 Dashboard

**Candidate Dashboard**
- Welcome message with username
- 3-step process visual indicator:
  1. Select Role
  2. Upload Resume
  3. Start Interview
- Feature cards showing interview statistics
- Quick action buttons to start interview
- Progress tracking across attempts

### 🎯 Role Selection

**Features:**
- 37+ technology roles across categories:
  - Backend: Python Dev, Node.js Dev, Java Dev, Go Dev, etc.
  - Frontend: React Dev, Vue Dev, Angular Dev, etc.
  - Full Stack: Full Stack Engineer, Mean Stack Dev, etc.
  - DevOps: DevOps Engineer, Cloud Engineer, etc.
  - Data: Data Scientist, ML Engineer, Data Engineer, etc.
  - Mobile: iOS Dev, Android Dev, React Native Dev, etc.
  - QA: QA Engineer, Automation Engineer, etc.
  
- **Search & Filter**:
  - Real-time search using JavaScript
  - Filter by keyword
  - Category-based organization
  - Responsive grid layout (3 columns on desktop, 1 on mobile)

- **Role Selection Interface**:
  - Interactive role cards with hover effects
  - Role description on hover
  - SessionStorage persistence (survives page refresh)
  - Smooth transitions and animations

### 📄 Resume Upload & Analysis

**Upload Features**
- Drag-and-drop file upload
- Click to browse file selector
- Multiple file format support:
  - PDF (.pdf)
  - Word (.docx)
  - Plain text (.txt)
- File validation (size, type)
- Progress indicator during upload

**ATS Score Analysis**
- **Calculation Method**: TF-IDF based skill matching
- **Score Range**: 0-100
- **Real-time Display**:
  - Animated progress bar
  - Color-coded feedback (Red: <40, Yellow: 40-60, Orange: 60-80, Green: 80+)
  - Qualitative assessment (Needs Improvement, Fair, Good, Excellent)

**Resume Feedback**
- **AI-Generated Feedback**: Using FLAN-T5 transformer model
- **Role-Specific Analysis**:
  - Relevance to selected role
  - Skill alignment assessment
  - Experience level evaluation
- **Improvement Suggestions**:
  - Up to 5 dynamic recommendations
  - Actionable suggestions for role match
  - Skills to add or emphasize

**Matched Skills Display**
- Extraction of matched keywords
- Mapping to role requirements
- Visual skill badges
- Missing critical skills highlighted

### 🎬 Interview Module

**Interview Interface**
- **Question Display**:
  - Role-specific questions (32+ role categories)
  - Question progress indicator
  - Randomized question order on each attempt
  - Clear question text with context

- **Real-Time Emotion Detection**:
  - Live video feed from camera
  - DeepFace emotion analysis
  - Emotion types detected:
    - Happy / Smile
    - Sad
    - Angry
    - Surprised
    - Neutral
    - Fearful
    - Disgusted
  - Emotion counter throughout interview

- **Answer Recording**:
  - Text-based answer input
  - Multi-line textarea
  - Character count
  - Auto-save functionality
  - Next/Previous navigation

- **Navigation**:
  - Progress bar showing current question
  - Previous/Next buttons
  - Submit button (end interview)
  - Go Back to Dashboard button

### 📊 Interview Results

**Performance Display**
- Total score with percentage
- Question-by-question breakdown:
  - Correct/incorrect indicators
  - Color-coded answers (Green: correct, Red: incorrect)
  - Expected vs user answers comparison

- **Emotion Analysis**:
  - Emotion distribution chart
  - Most common emotions
  - Emotion data per question

- **Statistics**:
  - Correct answer count
  - Percentage of correct answers
  - Time taken (if tracking enabled)

- **Action Buttons**:
  - "Try Again with New Questions" - `/retry_interview` (shuffled questions)
  - "Go to Dashboard" - Returns to main dashboard
  - "View Previous Interviews" - Access interview history

### 📝 Aptitude Tests

**Test Types** (Common for all users)
- **General Aptitude**: 20 questions covering:
  - Mathematical reasoning
  - Logical operations
  - Pattern recognition
  - Verbal ability
  - Problem-solving

- **Logical Reasoning**: 10 questions covering:
  - Series patterns
  - Analogies
  - Seating arrangements
  - Coding-decoding
  - Relationship analysis

**Features**
- **Question Randomization**:
  - Questions shuffled on each attempt
  - New order on "Try Again"
  - Ensures variety for practice
  - Uses Python `random.shuffle()`

- **Test Interface**:
  - Multiple choice questions (MCQ)
  - 4 options per question
  - Single selection mode
  - Progress indicator
  - Time display (optional)

- **Results Display**:
  - Score and percentage
  - Question-by-question review
  - Correct/incorrect indicators
  - Answer explanations (if available)

- **Retry Functionality**:
  - "Try Again" button generates new shuffled questions
  - Track all attempts
  - Compare scores across attempts

---

## Admin Features

### 👥 User Management

**Admin Dashboard**
- View all registered users
- User statistics (total candidates, interviews taken, etc.)
- User filtering and search
- Candidate profile information
- User roles management (candidate, recruiter, admin)

**Features:**
- Export user data
- User activity logs
- Bulk actions support
- User status indicators

### 📅 Interview Management

**Monitor Interviews**
- View all scheduled interviews
- Interview status tracking:
  - Scheduled
  - In Progress
  - Completed
  - Cancelled
- Interview details:
  - Candidate name
  - Role applied for
  - Interview date/time
  - Interviewer details
  - Status and notes

**Interview Analytics**
- Interview completion rates
- Average candidate performance
- Role-wise interview metrics
- Time taken per interview
- Pass/fail statistics

### 🎙️ Meeting Management

**Create Meetings**
- Schedule video interview meetings
- Meeting configuration:
  - Meeting title
  - Start time and duration
  - Participant list
  - Meeting description
  - Recording options

**Meeting Features**
- Video call interface with WebRTC
- Screen sharing capability
- Chat messaging
- Recording functionality
- Meeting link sharing
- Participant controls
- Audio/video controls

**Join Meeting**
- Generate shareable meeting links
- One-click join
- Browser-based (no installation needed)
- Participant list display
- Meeting statistics

### 📈 Analytics Dashboard

**Metrics Tracked**
- Total candidates
- Total interviews conducted
- Average interview score
- Role-wise candidate distribution
- Candidate success rate
- Emotion analysis across interviews

**Reports**
- Interview performance by role
- Candidate skill distribution
- Time-based interview trends
- Emotion distribution patterns
- Historical data analysis

---

## Technical Features

### 🔐 Security

**Authentication**
- Werkzeug password hashing (PBKDF2 with SHA-256)
- Session-based authentication
- CSRF protection
- SQL Injection prevention
- XSS protection

**Data Protection**
- Encrypted password storage
- Secure session tokens
- HTTPOnly cookies
- Secure headers
- Rate limiting on login attempts

### 🎨 User Interface

**Design System**
- Glass-morphism aesthetic
- Gradient overlays and shadows
- Smooth transitions and animations
- Consistent spacing and layout
- Professional color scheme

**Color Scheme**
- **Light Mode**:
  - Primary: Purple (#A855F7)
  - Secondary: Cyan (#06B6D4)
  - Accent: Pink (#EC4899)
  - Background: White (#FFFFFF)

- **Dark Mode**:
  - Primary: Light Purple (#C084FC)
  - Secondary: Light Cyan (#22D3EE)
  - Accent: Light Pink (#F472B6)
  - Background: Dark Navy (#0F172A)

**Responsive Design**
- Mobile-first approach
- Bootstrap 5 grid system
- Touch-friendly interfaces
- Adaptive layouts
- Device-optimized interfaces

### 🌙 Theme Support

**Features**
- Automatic detection of system preference
- Manual theme toggle
- LocalStorage persistence
- Smooth theme transitions
- CSS variable-based theming

### 🤖 AI/ML Integration

**Resume Analysis**
- **TF-IDF Vectorization**: Text analysis and skill extraction
- **FLAN-T5 Model**: AI-powered feedback generation
- **Skill Matching**: Advanced keyword matching algorithm
- **ATS Scoring**: Proprietary scoring algorithm

**Emotion Detection**
- **DeepFace Integration**: Real-time facial emotion analysis
- **Video Processing**: OpenCV for video stream handling
- **Emotion Categories**: 7 distinct emotions detected
- **Analytics**: Emotion distribution and trends

### 💾 Data Management

**Session Management**
- Persistent session storage
- Session timeout after inactivity
- Role-based access control
- Session data encryption

**File Handling**
- Resume file upload and parsing
- PDF, DOCX, TXT support
- File validation and scanning
- Secure file storage
- Automatic file cleanup

### 📱 Frontend Features

**Client-Side Functionality**
- SessionStorage for state management
- Real-time form validation
- AJAX requests (no page reload)
- LocalStorage for preferences
- Web APIs:
  - Camera access (for emotion detection)
  - File API (for uploads)
  - WebSockets (for real-time updates)

### ⚡ Performance

**Optimization**
- Question caching
- Model caching (FLAN-T5)
- Lazy loading of heavy components
- Compressed static assets
- Database query optimization

---

## Question Bank

### Interview Questions
- **32+ Role-Specific Categories**:
  - Each role has 5-10 interview questions
  - Role-specific technical questions
  - Behavioral questions
  - Problem-solving scenarios
  - Experience-based questions

### Aptitude Questions
- **General Aptitude**: 20 questions
  - All candidates see these
  - Questions randomized per attempt
  - Multiple choice format

- **Logical Reasoning**: 10 questions
  - All candidates see these
  - Questions randomized per attempt
  - Different question types

### Answer Database
- Expected answers for each question
- Multiple correct answer variations
- Score calculation logic
- Explanation for each answer

---

## Performance Metrics

### Individual Interview Metrics
- **Score Calculation**:
  - Correct answers: +10 points each
  - Incorrect answers: 0 points
  - Percentage: (Total Score / Total Questions) × 100

- **Performance Categories**:
  - 80-100: Excellent
  - 60-79: Good
  - 40-59: Fair
  - <40: Needs Improvement

### Emotion Metrics
- **Tracking**:
  - Emotion type and count
  - Duration of each emotion
  - Emotion progression during interview
  - Most common emotion per question

- **Analysis**:
  - Emotional stability indicator
  - Positive emotion percentage
  - Stress level assessment
  - Confidence assessment

### Skillset Analysis
- **Skill Matching Score**: 0-100%
- **Matched Skills**: Count of role-specific skills found
- **Missing Skills**: Critical skills not found
- **Skill Improvement**: Suggestions for skill development

---

## Future Features (Roadmap)

- 🎥 Live video recording and playback
- 📧 Email notifications and reports
- 🏆 Achievement badges and certificates
- 📊 Advanced analytics dashboard
- 🌐 Multi-language support
- 📱 Mobile native app
- 🔗 Integration with job boards
- 💬 AI chatbot for interview prep
- 📚 Learning resources and tutorials
- 🎓 Certification programs

---

<div align="center">

**Ready to explore all features?** Start with [SETUP.md](SETUP.md) to get started!

[Back to README](README.md)

</div>
