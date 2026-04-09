# ASSESSIQ - AI-Powered Interview Assessment Platform

<div align="center">

**A comprehensive platform for conducting technical interviews with ATS resume analysis and emotion detection.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.0%2B-green)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](#license)
[![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen)]()

[Features](#features) • [Quick Start](#quick-start) • [Documentation](#documentation) • [Architecture](#architecture)

</div>

---

## 📋 Overview

ASSESSIQ is an intelligent interview assessment platform designed for recruiters and candidates. It combines:
- **Resume Analysis**: Automated ATS scoring and role-specific feedback
- **Adaptive Testing**: Common aptitude tests with role-based interview questions
- **Emotion Detection**: Real-time candidate emotion analysis during interviews
- **Interview Management**: Admin dashboard for creating meetings and managing candidates

### Who It's For
- **Recruiters**: Streamline candidate screening with automated resume analysis and structured interviews
- **Candidates**: Practice interviews with instant feedback and performance analytics
- **Organizations**: Build a scalable interview assessment system

---

## ✨ Key Features

### For Candidates
- 🎯 **Role Selection**: Choose from 37+ tech roles
- 📄 **Resume Analysis**: Get ATS scores and role-specific feedback
- 📝 **Common Aptitude Tests**: General Aptitude and Logical Reasoning with new questions on each attempt
- 🎬 **AI Interviews**: Answer role-specific interview questions with real-time emotion detection
- 📊 **Performance Analytics**: Track scores, emotions, and improvement areas
- 🔄 **Unlimited Retries**: Practice with randomized questions each time

### For Recruiters/Admins
- 👥 **Candidate Management**: View and manage all candidates
- 📅 **Meeting Scheduling**: Create and manage interview meetings
- 👀 **Interview Monitoring**: Monitor live interviews and meetings
- 📈 **Analytics Dashboard**: Track hiring metrics and candidate performance
- 🎙️ **Video Interviews**: Live video call functionality for interviews

### Technical Highlights
- 🔐 **Secure Authentication**: Werkzeug password hashing and session management
- 🌙 **Dark/Light Mode**: Automatic theme detection with localStorage persistence
- 📱 **Responsive Design**: Bootstrap 5 with glass-morphism UI
- 🤖 **AI-Powered**: FLAN-T5 transformer model for resume feedback generation
- 😊 **Emotion Detection**: DeepFace integration for real-time emotion analysis
- 📊 **TF-IDF Analysis**: Advanced resume-to-role matching

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip or conda package manager
- 2GB disk space (for models)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/assessiq.git
   cd assessiq
   ```

2. **Create a virtual environment**
   ```bash
   # Windows
   python -m venv .venv
   .venv\Scripts\activate
   
   # macOS/Linux
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

   The app will start on `http://localhost:5000`

5. **Accessing the Platform**
   - **Homepage**: `http://localhost:5000/`
   - **Login**: `http://localhost:5000/login`
   - **Register**: `http://localhost:5000/register`

---

## 📁 Project Structure

```
assessiq/
├── app.py                          # Main Flask application
├── train.py                        # Model training script
├── requirements.txt                # Python dependencies
├── questions.json                  # Interview question bank
├── aptitude_questions.json         # Aptitude test questions
├── answer.json                     # Answer verification data
│
├── templates/                      # Jinja2 HTML templates
│   ├── base.html                  # Base template with CSS/JS
│   ├── index.html                 # Landing page
│   ├── login.html                 # Login page
│   ├── register.html              # Registration page
│   ├── dashboard.html             # Candidate dashboard
│   ├── select_role.html           # Role selection interface
│   ├── resume_upload.html         # Resume upload & ATS analysis
│   ├── interview.html             # Interview interface
│   ├── results.html               # Interview results
│   ├── aptitude_test.html         # Aptitude test interface
│   ├── aptitude_result.html       # Aptitude test results
│   ├── interview_details.html     # Interview details page
│   ├── previous_interviews.html   # Previous interviews history
│   ├── self_intro.html            # Self introduction page
│   ├── join_meeting.html          # Join video meeting
│   ├── meeting.html               # Video meeting interface
│   ├── admin_dashboard.html       # Admin dashboard
│   ├── admin_users.html           # User management
│   ├── admin_interviews.html      # Interview management
│   ├── admin_create_meeting.html  # Create meetings
│   └── aptitude_roles.html        # Aptitude roles view
│
├── static/                         # Static assets
│   ├── images/                    # Logo and icons
│   └── js/
│       └── app.js                 # Client-side JavaScript
│       └── css/
│           └── style.css          # Global stylesheet
│
├── models/                         # Pre-trained AI models
│   └── flan-t5-small/             # FLAN-T5 model for feedback
│
├── uploads/                        # Uploaded resumes
│
└── __pycache__/                   # Python cache (ignored in git)
```

---

## 🔧 Configuration

### Environment Variables
Create a `.env` file in the root directory:
```bash
FLASK_ENV=development
FLASK_APP=app.py
SECRET_KEY=your-secret-key-here
DATABASE=sqlite:///assessiq.db
```

### Database
- SQLite3 is used by default
- Database file: `instance/assessiq.db` (created automatically)
- Tables: users, interviews, meetings, candidates

---

## 👥 User Workflows

### Candidate Workflow
```
Homepage → Login/Register → Dashboard 
  → Select Role 
  → Upload Resume (Get ATS Score)
  → Take Interview (Role-specific questions)
  → View Results & Analytics
  → Retry with New Questions
```

### Aptitude Testing Workflow
```
Dashboard → Aptitude Tests
  → Choose Test Type (General Aptitude or Logical Reasoning)
  → Take Test (Questions randomized)
  → View Results
  → Retry with Different Questions
```

### Admin Workflow
```
Admin Dashboard 
  → Manage Users
  → Monitor Interviews
  → Create/Manage Meetings
  → View Analytics
```

---

## 🎨 Design & Theme

### Color Scheme
- **Light Theme**: White background with dark text
- **Dark Theme**: Dark navy background with light purple accents
- **Primary Color**: Purple (#A855F7)
- **Secondary Color**: Cyan (#06B6D4)
- **Accent Color**: Pink (#EC4899)

### UI Features
- Glass-morphism card design
- Smooth gradient borders and shadows
- Responsive Bootstrap 5 grid
- Automatic dark/light mode detection
- Theme persistence via localStorage

---

## 🤖 AI & ML Components

### Resume Analysis
- **ATS Scoring**: TF-IDF based skill matching
- **Feedback Generation**: FLAN-T5 transformer model
- **Skill Extraction**: Keyword-based extraction from role database
- **Score Range**: 0-100 with qualitative feedback

### Emotion Detection
- **Engine**: DeepFace (Real-time emotion analysis)
- **Emotions Detected**: Happy, Sad, Angry, Surprised, Neutral, Fearful, Disgusted
- **Recording**: Emotion data stored per interview session
- **Analytics**: Emotion distribution shown in results

### Question Generation
- **Interview Questions**: Role-specific from questions.json
- **Randomization**: Questions shuffled on each attempt
- **Variety**: New question selection from 32+ role-specific categories
- **Aptitude Tests**: Common tests with new questions per attempt

---

## 📊 Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    username VARCHAR(80) UNIQUE NOT NULL,
    email VARCHAR(120) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'candidate',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Session Data Structure
```python
session = {
    'username': str,
    'selected_role': str,
    'ats_score': int (0-100),
    'matched_skills': list,
    'questions': list,
    'user_answers': list,
    'scores': list,
    'emotion_counts': dict,
    'resume_uploaded': bool
}
```

---

## 🧪 Testing

### Running Tests
```bash
# To add tests, create a tests/ directory with test_*.py files
python -m pytest tests/ -v
```

### Validation
- Python syntax: `python -m py_compile app.py`
- JSON validation: Verify all .json files are valid
- Flask import check: `python -c "from app import app; print('✓ App loads')"'`

---

## 📦 Dependencies

### Core Framework
- Flask 2.0+
- Flask-SocketIO
- Werkzeug

### Data Processing
- PyPDF2 (PDF parsing)
- python-docx (DOCX parsing)
- pandas (Data analysis)
- numpy (Numerical computing)

### AI/ML
- transformers (FLAN-T5 model)
- scikit-learn (TF-IDF, text analysis)
- deepface (Emotion detection)
- opencv-python (Image/video processing)

### Frontend
- Bootstrap 5
- Jinja2 (Template engine)
- JavaScript (Vanilla)

See [requirements.txt](requirements.txt) for complete list with versions.

---

## 🚦 API Endpoints

### Authentication
- `POST /register` - Register new user
- `POST /login` - Login user
- `GET /logout` - Logout user

### Candidate Endpoints
- `GET /` - Homepage
- `GET /dashboard` - Candidate dashboard
- `GET /select_role` - Role selection interface
- `GET /resume_upload` - Resume upload page
- `POST /upload_resume` - Upload and analyze resume
- `GET /interview` - Interview interface
- `POST /submit_interview` - Submit interview answers
- `GET /results` - View interview results
- `GET /retry_interview` - Retry interview with new questions
- `GET /aptitude` - Aptitude test selection
- `GET /aptitude/start/<slug>` - Start aptitude test
- `POST /aptitude/submit` - Submit aptitude answers
- `GET /aptitude/result` - View aptitude results
- `GET /aptitude/retry` - Retry aptitude test

### Admin Endpoints
- `GET /admin` - Admin dashboard
- `GET /admin/users` - Manage users
- `GET /admin/interviews` - Monitor interviews
- `GET /admin/create_meeting` - Create meeting
- `POST /admin/create_meeting` - Save new meeting

See [API.md](API.md) for complete endpoint documentation.

---

## 🐛 Troubleshooting

### Issue: App won't start
- Check Python version: `python --version` (3.8+)
- Verify dependencies: `pip list | grep flask`
- Check port 5000 availability

### Issue: Models not loading
- Ensure models/ directory exists
- Download model: `python train.py` (if needed)
- Check disk space: 2GB recommended

### Issue: Database errors
- Delete corrupted database: `rm instance/assessiq.db`
- Restart app to recreate database
- Check file permissions

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for more solutions.

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/your-feature`
3. **Make your changes** and test thoroughly
4. **Commit with clear messages**: `git commit -m "Add: Description of changes"`
5. **Push to your fork**: `git push origin feature/your-feature`
6. **Submit a Pull Request** with description

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📧 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/yourusername/assessiq/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/assessiq/discussions)
- **Email**: support@assessiq.com

---

## 🙏 Acknowledgments

- **FLAN-T5** for resume feedback generation
- **DeepFace** for emotion detection capabilities
- **Bootstrap 5** for responsive UI framework
- **Flask** for web framework
- All contributors and users

---

<div align="center">

**Made with ❤️ for better hiring**

[Back to Top](#-assessiq---ai-powered-interview-assessment-platform)

</div>
