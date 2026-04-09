# Contributing to ASSESSIQ

First off, thank you for considering contributing to ASSESSIQ! It's people like you that make ASSESSIQ such a great platform.

## Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)
- [Report Bugs](#report-bugs)
- [Suggest Features](#suggest-features)

---

## Code of Conduct

### Our Pledge
We are committed to providing a welcoming and inspiring community for all. Please read and adhere to our Code of Conduct:

- Be respectful and inclusive
- Welcome newcomers and help them get started
- Focus on what is best for the community
- Show empathy towards other community members
- Be patient and understanding with different perspectives

### Enforcement
Instances of abusive, harassing, or otherwise unacceptable behavior may be reported by opening an issue or contacting the maintainers privately.

---

## Getting Started

### Prerequisites
- Python 3.8 or higher
- Git and GitHub account
- Familiarity with Flask and Python
- Basic knowledge of databases and REST APIs

### Fork & Clone
```bash
# Fork the repository on GitHub
# Click "Fork" in the top-right corner

# Clone your fork
git clone https://github.com/YOUR-USERNAME/assessiq.git
cd assessiq

# Add upstream remote
git remote add upstream https://github.com/original-owner/assessiq.git
```

### Setup Development Environment
```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Development tools
```

### Create Feature Branch
```bash
# Keep your fork synced
git fetch upstream
git checkout upstream/main

# Create feature branch
git checkout -b feature/your-feature-name

# Example feature branch names:
# feature/add-user-profile
# fix/resolve-login-bug
# docs/update-readme
# refactor/optimize-resume-analysis
```

---

## Development Workflow

### 1. **Before You Start**
- Check existing [Issues](https://github.com/yourusername/assessiq/issues) to avoid duplicates
- Discuss major changes in an issue first
- Follow coding standards from the beginning

### 2. **Make Your Changes**
```bash
# Make your code changes
# Run tests frequently
pytest tests/

# Check code quality
pylint assessiq/
flake8 assessiq/
```

### 3. **Test Your Changes**
```bash
# Run all tests
pytest tests/ -v

# Run specific test
pytest tests/test_auth.py -v

# Check test coverage
pytest --cov=assessiq tests/
```

### 4. **Commit Changes**
```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "feat: add user profile page with edit capability"

# Push to your fork
git push origin feature/your-feature-name
```

### 5. **Create Pull Request**
- Go to the original repository
- Click "New Pull Request"
- Select your branch
- Fill in PR template
- Submit PR

---

## Coding Standards

### Python Code Style
- Follow **PEP 8** style guide
- Use 4 spaces for indentation
- Maximum line length: 100 characters
- Use type hints where appropriate

```python
# Good
def calculate_ats_score(resume_text: str, role_keywords: list[str]) -> int:
    """Calculate ATS score for resume against role keywords.
    
    Args:
        resume_text: The resume content as string
        role_keywords: List of keywords for the role
        
    Returns:
        ATS score between 0-100
    """
    matched = sum(1 for keyword in role_keywords if keyword.lower() in resume_text.lower())
    return int((matched / len(role_keywords)) * 100)

# Bad
def calculate_ats_score(rt,kw):
    m=sum(1 for k in kw if k.lower() in rt.lower())
    return int((m/len(kw))*100)
```

### Function Documentation
```python
def upload_resume(user_id: int, file_path: str) -> dict:
    """Upload and analyze a resume.
    
    This function uploads a resume file, parses its content,
    extracts skills, and calculates an ATS score based on
    the user's selected role.
    
    Args:
        user_id: Unique user identifier
        file_path: Path to the resume file (PDF, DOCX, or TXT)
        
    Returns:
        Dictionary containing:
        - ats_score (int): Score 0-100
        - matched_skills (list): Extracted skills
        - feedback (str): AI-generated feedback
        
    Raises:
        FileNotFoundError: If resume file doesn't exist
        ValueError: If file format is not supported
    """
```

### Variable Naming
```python
# Good
user_answers = []
interview_score = 85
is_emotion_detected = True
MAX_QUESTION_COUNT = 10

# Bad
ua = []
s = 85
ed = True
m = 10
```

### HTML/Template Style
- Use semantic HTML
- Proper indentation (2 spaces)
- Bootstrap classes for styling
- Comments for complex sections

```html
<!-- Good -->
<div class="container mt-4">
    <div class="row">
        <div class="col-md-6">
            <h2 class="text-primary">Interview Results</h2>
            <!-- Score display -->
            <div class="card">
                <div class="card-body">
                    <p class="score-value">{{ score }}</p>
                </div>
            </div>
        </div>
    </div>
</div>
```

### JavaScript Style
- Use `const` and `let` instead of `var`
- Use arrow functions when appropriate
- Add comments for complex logic

```javascript
// Good
const handleFileUpload = (event) => {
    const file = event.target.files[0];
    const validFormats = ['pdf', 'docx', 'txt'];
    
    if (!validFormats.includes(file.type)) {
        showError('Invalid file format');
        return;
    }
    
    uploadFile(file);
};

// Bad
var handle_file_upload = function(e) {
    var f = e.target.files[0];
    if (f) upload(f);
};
```

---

## Testing

### Writing Tests
```python
# tests/test_resume_analysis.py
import pytest
from assessiq.resume_analysis import calculate_ats_score

class TestResumeAnalysis:
    """Test suite for resume analysis module."""
    
    def test_calculate_ats_score_perfect_match(self):
        """Test ATS calculation with perfect keyword match."""
        resume = "Python Flask REST API"
        keywords = ["Python", "Flask", "REST API"]
        
        score = calculate_ats_score(resume, keywords)
        
        assert score == 100
    
    def test_calculate_ats_score_partial_match(self):
        """Test ATS calculation with partial match."""
        resume = "Python Developer with SQL experience"
        keywords = ["Python", "JavaScript", "React"]
        
        score = calculate_ats_score(resume, keywords)
        
        assert 0 <= score <= 100
        assert score == 33  # 1 out of 3 keywords
    
    def test_calculate_ats_score_case_insensitive(self):
        """Test that ATS calculation is case insensitive."""
        resume = "PYTHON flask api"
        keywords = ["python", "Flask", "API"]
        
        score = calculate_ats_score(resume, keywords)
        
        assert score == 100
```

### Running Tests
```bash
# Run all tests
pytest

# Run with verbose output
pytest -v

# Run specific file
pytest tests/test_resume_analysis.py

# Run with coverage
pytest --cov=assessiq tests/

# Run tests matching pattern
pytest -k "test_ats" -v
```

---

## Commit Messages

### Format
```
<type>: <subject>

<body>

<footer>
```

### Types
- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code reorganization without feature change
- **perf**: Performance improvement
- **test**: Adding or updating tests
- **chore**: Maintenance tasks

### Examples
```bash
# Feature
git commit -m "feat: add emotion detection to interview module"

# Bug fix
git commit -m "fix: resolve crash when uploading invalid resume format"

# Documentation
git commit -m "docs: update installation guide for Windows users"

# Refactor
git commit -m "refactor: optimize resume parsing performance"

# With detailed body
git commit -m "feat: implement dark mode theme

- Added CSS variables for theme colors
- Implemented localStorage persistence
- Added theme toggle button to navbar
- Updated all components for dark mode compatibility

Closes #123"
```

---

## Pull Request Process

### Before Submitting
1. **Sync with upstream**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Run tests locally**
   ```bash
   pytest tests/ -v
   ```

3. **Check code quality**
   ```bash
   pylint assessiq/
   flake8 assessiq/
   ```

4. **Update documentation**
   - Update README.md if needed
   - Add docstrings to new functions
   - Update CHANGELOG

### PR Template
```markdown
## Description
Brief description of what this PR does

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement

## Changes Made
- Change 1
- Change 2
- Change 3

## Testing
- Test 1 (Results: ✓ Passed)
- Test 2 (Results: ✓ Passed)

## Screenshots (if applicable)
[Add screenshots for UI changes]

## Checklist
- [ ] Code follows style guidelines
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] All tests passing locally
- [ ] No breaking changes
```

### Review Process
- 2+ maintainers must review
- All feedback must be addressed
- All tests must pass
- No merge conflicts

---

## Report Bugs

### Submitting Bug Reports

Click "New Issue" and provide:

```markdown
## Description
Clear description of the bug

## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Screenshots
[if applicable]

## Environment
- OS: [Windows/macOS/Linux]
- Python: [version]
- Browser: [if applicable]

## Additional Context
Any other context about the problem
```

### Bug Report Example
```markdown
## Description
Login page crashes when entering special characters in password field

## Steps to Reproduce
1. Go to login page
2. Enter username: testuser
3. Enter password: p@$$w0rd!
4. Click Sign In button

## Expected Behavior
User should be logged in

## Actual Behavior
JavaScript error: "Unexpected token" in console, page doesn't submit

## Screenshots
[Screenshot of error]

## Environment
- OS: Windows 10
- Python: 3.10
- Browser: Chrome 120
```

---

## Suggest Features

### Feature Requests

Click "New Issue", select "Feature Request":

```markdown
## Feature Description
Clear description of the feature

## Problem It Solves
What problem does this feature solve?

## Proposed Solution
How do you envision this working?

## Alternative Approaches
Other ways to solve this problem?

## Additional Context
Any other context like screenshots, examples, etc.
```

### Feature Request Example
```markdown
## Feature Description
Add certificate generation for candidates who score >80 in interviews

## Problem It Solves
Candidates want proof of their successful interview completion to share with peers/employers

## Proposed Solution
- Generate PDF certificate after successful interview (score >80)
- Include candidate name, role, score, date
- Add Download Certificate button in results page
- Email certificate to candidate

## Alternative Approaches
- Email certificate automatically instead of download
- Generate badges in dashboard

## Additional Context
Similar platforms like Coursera and LinkedIn provide certificates
```

---

## Repository Structure

When contributing, respect the following structure:

```
assessiq/
├── app.py                 # Main Flask application
├── train.py              # Model training
├── templates/            # Jinja2 templates
│   ├── base.html
│   └── [other templates]
├── static/               # CSS, JS, images
├── models/               # Pre-trained models
├── tests/                # Unit and integration tests
│   ├── test_auth.py
│   ├── test_resume.py
│   └── [other tests]
├── docs/                 # Additional documentation
├── requirements.txt      # Production dependencies
├── requirements-dev.txt  # Development dependencies
└── README.md
```

---

## Questions?

- **Discussions**: [GitHub Discussions](https://github.com/yourusername/assessiq/discussions)
- **Issues**: [GitHub Issues](https://github.com/yourusername/assessiq/issues)
- **Email**: dev@assessiq.com

---

## Recognition

Contributors who make meaningful contributions will be:
- Added to [CONTRIBUTORS.md](CONTRIBUTORS.md)
- Mentioned in release notes
- Featured in our community highlights

Thank you for contributing! 🎉

---

<div align="center">

**Have questions about contributing?** Check out [GitHub Discussions](https://github.com/yourusername/assessiq/discussions)

[Back to README](README.md)

</div>
