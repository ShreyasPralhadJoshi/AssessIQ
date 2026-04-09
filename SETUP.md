# Installation & Setup Guide

## Table of Contents
- [System Requirements](#system-requirements)
- [Installation Steps](#installation-steps)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [Verification Checklist](#verification-checklist)
- [Troubleshooting](#troubleshooting)

---

## System Requirements

### Minimum Requirements
- **OS**: Windows 10+, macOS 10.15+, or Ubuntu 18.04+
- **Python**: 3.8 or higher
- **RAM**: 4GB minimum (8GB recommended)
- **Disk Space**: 2GB (for models and dependencies)
- **Internet**: Required for downloading models on first run

### Recommended Setup
- Python 3.10 or 3.11
- 8GB+ RAM
- SSD storage
- Modern browser (Chrome, Firefox, Safari, Edge)

---

## Installation Steps

### Step 1: Clone the Repository

```bash
# Using HTTPS
git clone https://github.com/yourusername/assessiq.git
cd assessiq

# OR using SSH
git clone git@github.com:yourusername/assessiq.git
cd assessiq
```

### Step 2: Create Virtual Environment

**Windows:**
```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
# Create virtual environment
python3 -m venv .venv

# Activate virtual environment
source .venv/bin/activate
```

You should see `(.venv)` prefix in your terminal.

### Step 3: Upgrade pip

```bash
# Windows/macOS/Linux
python -m pip install --upgrade pip
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

Expected installation time: 5-15 minutes (first run downloads ML models).

**Key packages installed:**
- Flask 2.3+
- Flask-SocketIO
- PyPDF2, python-docx
- transformers (FLAN-T5)
- scikit-learn
- deepface
- opencv-python
- werkzeug

### Step 5: Download Pre-trained Models

```bash
# The models are automatically downloaded on first app run
# But you can pre-download them:

python -c "from transformers import AutoTokenizer, AutoModelForSeq2SeqLM; AutoTokenizer.from_pretrained('google/flan-t5-small'); AutoModelForSeq2SeqLM.from_pretrained('google/flan-t5-small')"
```

Expected download: ~500MB

---

## Configuration

### Step 1: Create Environment File

Create `.env` file in the project root:

```bash
# .env file
FLASK_ENV=development
FLASK_APP=app.py
SECRET_KEY=your-super-secret-key-change-this-in-production
DATABASE_URL=sqlite:///assessiq.db
DEBUG=True
```

### Step 2: Generate Secret Key (Production)

For production deployment, generate a secure secret key:

```python
python -c "import secrets; print(secrets.token_hex(32))"
```

Copy the output and paste into `.env`:
```
SECRET_KEY=<your-generated-key>
```

### Step 3: Update Configuration

Edit `app.py` configuration section (if needed):

```python
app.config['SECRET_KEY'] = os.getenv('SECRET_KEY', 'dev-key')
app.config['SESSION_PERMANENT'] = False
app.config['SESSION_TYPE'] = 'filesystem'
```

---

## Database Setup

### Automatic Setup

The database is created automatically on first run. Tables include:
- `users` - User accounts and authentication
- `interviews` - Interview records
- `meetings` - Video meeting sessions
- `candidates` - Candidate information

### Manual Database Initialization (Optional)

If you need to manually initialize:

```bash
python -c "
from app import app, db
with app.app_context():
    db.create_all()
    print('Database initialized successfully')
"
```

### Database Location

- **Development**: `instance/assessiq.db` (SQLite file)
- **Custom**: Set `DATABASE_URL` in `.env`

### Database Backup

```bash
# Make a backup copy
cp instance/assessiq.db instance/assessiq_backup.db

# Daily backups (recommended for production)
# Use your system scheduler (cron on Unix, Task Scheduler on Windows)
```

---

## Running the Application

### Development Mode

```bash
# Make sure virtual environment is activated (.venv)
python app.py
```

Expected output:
```
 * Serving Flask app 'app'
 * Environment: development
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

### Access the Application

Open your browser and navigate to:
- **Homepage**: http://localhost:5000/
- **Login**: http://localhost:5000/login
- **Register**: http://localhost:5000/register

### Working with Python

- **Path Issues**: Always run from project root directory
- **Virtual Environment**: Always activate `.venv` before running
- **Port**: Default is 5000; change with `-p` flag if needed

```bash
python app.py -p 8000  # Use port 8000
```

### Production Deployment

For production, use a production WSGI server:

```bash
# Install gunicorn
pip install gunicorn

# Run with gunicorn
gunicorn --workers 4 --bind 0.0.0.0:8000 app:app
```

---

## Verification Checklist

After installation, verify everything works:

### ✅ Python & Virtual Environment
```bash
# Check Python version
python --version  # Should be 3.8+

# Verify virtual environment is active
which python  # Should show .venv path
```

### ✅ Dependencies
```bash
# Check key packages
pip list | grep flask
pip list | grep transformers
pip list | grep deepface
```

### ✅ Models Downloaded
```bash
# Check if models directory exists
ls models/flan-t5-small/  # Should show config.json, etc.
```

### ✅ Application Import
```bash
# Verify app loads without errors
python -c "from app import app; print('✓ App loads successfully')"
```

### ✅ Database
```bash
# Verify database is created
ls -la instance/assessiq.db
```

### ✅ Run the App
```bash
# Start the app and let it run for 10 seconds
python app.py
# Press Ctrl+C to stop
```

---

## Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'flask'"

**Solution:**
```bash
# Virtual environment not activated
# On Windows:
.venv\Scripts\activate

# On macOS/Linux:
source .venv/bin/activate

# Then install dependencies
pip install -r requirements.txt
```

### Issue: "Permission denied" when running scripts

**Solution:**
```bash
# On Unix/macOS, make script executable
chmod +x app.py
python app.py  # Then run normally
```

### Issue: Port 5000 already in use

**Solution:**
```bash
# Use different port
python app.py -p 5001

# Or kill process using port 5000
# Windows:
netstat -ano | findstr 5000
taskkill /PID <PID> /F

# macOS/Linux:
lsof -ti:5000 | xargs kill -9
```

### Issue: Models not downloading

**Solution:**
```bash
# Download manually
python -c "
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM
print('Downloading FLAN-T5...')
AutoTokenizer.from_pretrained('google/flan-t5-small')
AutoModelForSeq2SeqLM.from_pretrained('google/flan-t5-small')
print('✓ Models downloaded successfully')
"
```

### Issue: "TemplateNotFound" error

**Solution:**
- Ensure you're running from project root directory
- Check templates/ folder exists
- Verify file names match exactly (case-sensitive on Unix)

### Issue: Database locked error

**Solution:**
```bash
# Delete corrupted database and restart
rm instance/assessiq.db
python app.py  # Will recreate database
```

### Issue: ImportError with OpenCV

**Solution:**
```bash
# OpenCV sometimes needs system libraries
# macOS:
brew install opencv

# Ubuntu/Debian:
sudo apt-get install libgl1-mesa-glx libsm6 libxext6

# Then reinstall:
pip install --force-reinstall opencv-python
```

---

## Next Steps

After successful installation:

1. **Create Admin Account** (if applicable)
2. **Add Question Banks** - Import from `questions.json`
3. **Configure Roles** - Customize 37+ role descriptions
4. **Test User Flow**:
   - Register as candidate
   - Select a role
   - Upload sample resume
   - Take aptitude test
   - Complete mock interview

---

## Getting Help

- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues
- Review [README.md](README.md) for overview
- Check GitHub Issues: https://github.com/yourusername/assessiq/issues
- See specific module docs in [API.md](API.md)

---

## FAQ

**Q: Can I use Python 3.7?**
A: Officially supported from 3.8+. Older versions may have compatibility issues.

**Q: How much disk space do I need?**
A: ~2GB for models and dependencies, additional space for uploaded resumes.

**Q: Is internet required?**
A: First run needs internet to download models. After that, internet optional for offline mode.

**Q: Can I run on Windows?**
A: Yes! All commands work on Windows with `.venv\Scripts\activate` instead of `source`.

**Q: How do I update dependencies?**
A: Run `pip install --upgrade -r requirements.txt`

---

<div align="center">

**Installation Complete!** 🎉

Ready to start the application? Run: `python app.py`

[Back to README](README.md)

</div>
