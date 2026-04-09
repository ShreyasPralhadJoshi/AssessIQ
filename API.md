# API Documentation

## Overview
This document provides detailed information about all API endpoints available in ASSESSIQ.

## Base URL
```
Development: http://localhost:5000
Production: https://assessiq.example.com
```

## Authentication
Most endpoints require authentication via session cookies. Login first to obtain a session cookie.

## Response Format
All responses are in JSON format:
```json
{
    "status": "success|error",
    "message": "Response message",
    "data": {}
}
```

---

## Authentication Endpoints

### Register User
Create a new user account.

**Endpoint:** `POST /register`

**Request:**
```json
{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "secure_password",
    "confirm_password": "secure_password"
}
```

**Response (Success - 201):**
```json
{
    "status": "success",
    "message": "User registered successfully",
    "data": {
        "user_id": 1,
        "username": "john_doe",
        "email": "john@example.com"
    }
}
```

**Response (Error - 400):**
```json
{
    "status": "error",
    "message": "Username already exists",
    "data": {}
}
```

---

### Login User
Authenticate user and create session.

**Endpoint:** `POST /login`

**Request:**
```json
{
    "username": "john_doe",
    "password": "secure_password"
}
```

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Login successful",
    "data": {
        "user_id": 1,
        "username": "john_doe",
        "role": "candidate"
    }
}
```

**Response (Error - 401):**
```json
{
    "status": "error",
    "message": "Invalid username or password",
    "data": {}
}
```

---

### Logout User
End user session.

**Endpoint:** `GET /logout`

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Logged out successfully",
    "data": {}
}
```

---

## Candidate Endpoints

### Get Dashboard
Retrieve candidate dashboard with interview statistics.

**Endpoint:** `GET /dashboard`

**Requirements:** User must be logged in

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Dashboard loaded",
    "data": {
        "username": "john_doe",
        "total_interviews": 3,
        "total_score": 75,
        "roles_attempted": ["Python Developer", "Full Stack Developer"]
    }
}
```

---

### Get Role Selection Page
Retrieve available roles for selection.

**Endpoint:** `GET /select_role`

**Requirements:** User must be logged in

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Roles loaded",
    "data": {
        "roles": [
            {
                "name": "Python Developer",
                "category": "Backend",
                "icon": "python-icon.png"
            },
            {
                "name": "React Developer",
                "category": "Frontend",
                "icon": "react-icon.png"
            }
        ]
    }
}
```

---

### Upload & Analyze Resume
Upload resume file and get ATS analysis.

**Endpoint:** `POST /upload_resume`

**Requirements:** User must be logged in, selected_role must be provided

**Request (Multipart Form):**
```
selected_role: "Python Developer"
file: <binary file data>
```

**File Formats Supported:**
- PDF (.pdf)
- Word Document (.docx)
- Plain Text (.txt)

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Resume analyzed successfully",
    "data": {
        "ats_score": 85,
        "role": "Python Developer",
        "matched_skills": [
            "Python",
            "Flask",
            "REST APIs",
            "PostgreSQL"
        ],
        "resume_feedback": [
            "You have excellent Python experience with solid Flask framework knowledge...",
            "Your REST API development skills are well-demonstrated...",
            "Consider adding more cloud deployment experience (AWS/Azure)..."
        ],
        "suggestions": [
            "Add AWS or Azure certification",
            "Highlight microservices projects",
            "Include Docker/Kubernetes experience",
            "Demonstrate CI/CD pipeline knowledge"
        ]
    }
}
```

**Response (Error - 400):**
```json
{
    "status": "error",
    "message": "Invalid file format. Supported formats: PDF, DOCX, TXT",
    "data": {}
}
```

---

### Start Interview
Begin interview for selected role with role-specific questions.

**Endpoint:** `GET /interview`

**Requirements:** User must be logged in, resume must be uploaded

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Interview started",
    "data": {
        "role": "Python Developer",
        "total_questions": 5,
        "current_question": 0,
        "questions": [
            {
                "id": 1,
                "question": "Explain the difference between lists and tuples in Python.",
                "type": "text"
            },
            {
                "id": 2,
                "question": "What is middleware in Flask? Provide an example.",
                "type": "text"
            }
        ],
        "ats_score": 85
    }
}
```

---

### Submit Interview Answers
Submit all interview answers.

**Endpoint:** `POST /submit_interview`

**Requirements:** User must be in active interview

**Request:**
```json
{
    "answers": [
        "Lists are mutable whereas tuples are immutable...",
        "Middleware in Flask are functions that process requests and responses..."
    ],
    "emotions": {
        "Happy": 2,
        "Neutral": 3,
        "Concerned": 0
    }
}
```

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Interview submitted successfully",
    "data": {
        "total_score": 75,
        "percentage": 75,
        "answers_details": [
            {
                "question": "Explain the difference between lists and tuples in Python.",
                "user_answer": "Lists are mutable whereas tuples are immutable...",
                "is_correct": true
            }
        ],
        "emotion_analysis": {
            "Happy": 2,
            "Neutral": 3,
            "Total_Emotions": 5
        }
    }
}
```

---

### View Interview Results
Get detailed results of completed interview.

**Endpoint:** `GET /results`

**Requirements:** User must have completed an interview

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Results loaded",
    "data": {
        "role": "Python Developer",
        "score": 75,
        "percentage": 75,
        "results_details": [
            {
                "question_no": 1,
                "question": "Explain the difference between lists and tuples in Python.",
                "is_correct": true,
                "user_answer": "Lists are mutable...",
                "expected_answer": "Lists are mutable..."
            }
        ],
        "emotion_analysis": {
            "Happy": 2,
            "Neutral": 3,
            "Angry": 0,
            "Sad": 0,
            "Surprised": 0,
            "Fearful": 0,
            "Disgusted": 0
        }
    }
}
```

---

### Retry Interview
Start interview again with the same role but new shuffled questions.

**Endpoint:** `GET /retry_interview`

**Requirements:** User must have completed at least one interview

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Interview reset with new questions",
    "data": {
        "role": "Python Developer",
        "total_questions": 5,
        "current_question": 0,
        "ats_score": 85
    }
}
```

---

### Get Aptitude Tests
Get available aptitude test types.

**Endpoint:** `GET /aptitude`

**Requirements:** User must be logged in

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Aptitude tests loaded",
    "data": {
        "tests": [
            {
                "name": "General Aptitude",
                "slug": "general-aptitude",
                "description": "20 questions covering mathematical and logical reasoning",
                "duration": "30 minutes",
                "questions_count": 20
            },
            {
                "name": "Logical Reasoning",
                "slug": "logical-reasoning",
                "description": "10 questions on logical patterns and reasoning",
                "duration": "15 minutes",
                "questions_count": 10
            }
        ]
    }
}
```

---

### Start Aptitude Test
Begin aptitude test with shuffled questions.

**Endpoint:** `GET /aptitude/start/<slug>`

**Parameters:**
- `slug`: Test identifier (e.g., "general-aptitude", "logical-reasoning")

**Requirements:** User must be logged in

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Aptitude test started",
    "data": {
        "test_name": "General Aptitude",
        "total_questions": 20,
        "current_question": 0,
        "questions": [
            {
                "id": 1,
                "question": "What is 25% of 200?",
                "options": ["25", "50", "75", "100"],
                "type": "mcq"
            }
        ]
    }
}
```

---

### Submit Aptitude Answers
Submit aptitude test answers.

**Endpoint:** `POST /aptitude/submit`

**Request:**
```json
{
    "test_slug": "general-aptitude",
    "answers": [
        {"question_id": 1, "selected_option": "B"},
        {"question_id": 2, "selected_option": "C"}
    ]
}
```

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Aptitude test submitted",
    "data": {
        "score": 18,
        "total_questions": 20,
        "percentage": 90,
        "correct_count": 18,
        "incorrect_count": 2,
        "time_taken": "25 minutes"
    }
}
```

---

### View Aptitude Results
Get results of completed aptitude test.

**Endpoint:** `GET /aptitude/result`

**Requirements:** User must have submitted an aptitude test

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Results loaded",
    "data": {
        "test_name": "General Aptitude",
        "score": 18,
        "total_questions": 20,
        "percentage": 90,
        "results": [
            {
                "question_no": 1,
                "question": "What is 25% of 200?",
                "user_answer": "B",
                "correct_answer": "B",
                "is_correct": true
            }
        ]
    }
}
```

---

### Retry Aptitude Test
Restart aptitude test with new shuffled questions.

**Endpoint:** `GET /aptitude/retry`

**Query Parameters:**
- `test_slug`: Test identifier

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Aptitude test reset with new questions",
    "data": {
        "test_name": "General Aptitude",
        "total_questions": 20
    }
}
```

---

## Admin Endpoints

### Admin Dashboard
Get admin dashboard with analytics.

**Endpoint:** `GET /admin`

**Requirements:** User must be logged in as admin

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Admin dashboard loaded",
    "data": {
        "total_users": 150,
        "total_interviews": 450,
        "average_score": 72.5,
        "interviews_today": 25,
        "users_by_role": {
            "Python Developer": 45,
            "React Developer": 38,
            "DevOps Engineer": 22
        }
    }
}
```

---

### User Management
Get list of all users.

**Endpoint:** `GET /admin/users`

**Requirements:** User must be logged in as admin

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Users loaded",
    "data": {
        "users": [
            {
                "user_id": 1,
                "username": "john_doe",
                "email": "john@example.com",
                "role": "candidate",
                "created_at": "2024-01-15T10:30:00Z",
                "interviews_count": 5
            }
        ],
        "total": 150
    }
}
```

---

### Monitor Interviews
Get list of all interviews with status.

**Endpoint:** `GET /admin/interviews`

**Requirements:** User must be logged in as admin

**Response (Success - 200):**
```json
{
    "status": "success",
    "message": "Interviews loaded",
    "data": {
        "interviews": [
            {
                "interview_id": 1,
                "username": "john_doe",
                "role": "Python Developer",
                "status": "completed",
                "score": 85,
                "interview_date": "2024-01-20T14:00:00Z",
                "duration": "15 minutes"
            }
        ],
        "total": 450
    }
}
```

---

### Create Meeting
Create a video interview meeting.

**Endpoint:** `POST /admin/create_meeting`

**Request:**
```json
{
    "title": "Python Developer Interview - John Doe",
    "description": "Technical interview for Python Developer position",
    "start_time": "2024-02-15T14:00:00Z",
    "duration": 60,
    "participants": ["john_doe", "interviewer@example.com"],
    "recording": true
}
```

**Response (Success - 201):**
```json
{
    "status": "success",
    "message": "Meeting created successfully",
    "data": {
        "meeting_id": 1,
        "title": "Python Developer Interview - John Doe",
        "meeting_link": "https://assessiq.example.com/join/abc123xyz",
        "status": "scheduled",
        "created_at": "2024-02-10T10:00:00Z"
    }
}
```

---

## Error Responses

### Common Error Codes

**400 - Bad Request**
```json
{
    "status": "error",
    "message": "Invalid request data",
    "data": {
        "filed": "field_name",
        "error": "Field is required"
    }
}
```

**401 - Unauthorized**
```json
{
    "status": "error",
    "message": "Authentication required. Please login first.",
    "data": {}
}
```

**403 - Forbidden**
```json
{
    "status": "error",
    "message": "You don't have permission to access this resource",
    "data": {}
}
```

**404 - Not Found**
```json
{
    "status": "error",
    "message": "Resource not found",
    "data": {}
}
```

**500 - Internal Server Error**
```json
{
    "status": "error",
    "message": "An unexpected error occurred. Please try again later.",
    "data": {}
}
```

---

## Rate Limiting

API endpoints are rate-limited to prevent abuse:
- **Authentication endpoints**: 5 requests per minute per IP
- **Content upload endpoints**: 2 requests per minute per user
- **Other endpoints**: 100 requests per minute per user

Exceeding limits returns:
```json
{
    "status": "error",
    "message": "Rate limit exceeded. Please try again later.",
    "retry_after": 60
}
```

---

## Pagination

List endpoints support pagination:

**Query Parameters:**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)

**Example:**
```
GET /admin/users?page=2&limit=50
```

**Response includes:**
```json
{
    "data": [...],
    "pagination": {
        "current_page": 2,
        "total_pages": 5,
        "total_items": 250,
        "items_per_page": 50
    }
}
```

---

## WebSocket Events

Real-time updates use WebSocket connections for live interview monitoring.

**Connection:**
```javascript
const socket = io('http://localhost:5000');
```

**Events:**

**interview_started**
```javascript
socket.on('interview_started', (data) => {
    console.log('Interview started:', data);
});
```

**question_changed**
```javascript
socket.on('question_changed', (data) => {
    console.log('Current question:', data.question_number);
});
```

**emotion_detected**
```javascript
socket.on('emotion_detected', (data) => {
    console.log('Emotion:', data.emotion);
});
```

---

## Testing API

### Using cURL
```bash
# Register
curl -X POST http://localhost:5000/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123",
    "confirm_password": "password123"
  }'

# Login
curl -X POST http://localhost:5000/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "password": "password123"
  }'
```

### Using Postman
1. Create new request
2. Set method to POST
3. Enter endpoint URL
4. Add JSON body in "Body" tab
5. Send request

---

<div align="center">

**Need more help?** Check out [ARCHITECTURE.md](ARCHITECTURE.md) for technical details!

[Back to README](README.md)

</div>
