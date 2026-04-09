# Troubleshooting Guide

## Common Issues & Solutions

### Table of Contents
- [Installation Issues](#installation-issues)
- [Runtime Issues](#runtime-issues)
- [Database Issues](#database-issues)
- [AI/ML Issues](#aiml-issues)
- [Frontend Issues](#frontend-issues)
- [Performance Issues](#performance-issues)

---

## Installation Issues

### Issue: "ModuleNotFoundError: No module named 'flask'"

**Problem:** Flask is not installed or virtual environment not activated.

**Solutions:**

1. **Check if virtual environment is activated**
   ```bash
   # Windows - should show (.venv) prefix
   .venv\Scripts\activate
   
   # macOS/Linux
   source .venv/bin/activate
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify Flask installation**
   ```bash
   python -c "import flask; print(flask.__version__)"
   ```

---

### Issue: "pip: command not found" or "pip is not recognized"

**Problem:** pip is not in system PATH or Python not installed properly.

**Solutions:**

1. **Reinstall Python**
   - Download from https://www.python.org/
   - During installation, check "Add Python to PATH"
   - Restart terminal

2. **Use python -m pip instead**
   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

3. **Check Python location**
   ```bash
   # Windows
   where python
   
   # macOS/Linux
   which python3
   ```

---

### Issue: "Permission denied" when creating virtual environment

**Problem:** User doesn't have write permissions in the directory.

**Solutions:**

1. **Run terminal as administrator** (Windows)
   - Right-click terminal → "Run as administrator"

2. **Change directory permissions** (Unix-like)
   ```bash
   sudo chmod 755 /path/to/directory
   ```

3. **Create venv in different location**
   ```bash
   cd /tmp  # or another writable location
   python -m venv assessiq_venv
   ```

---

### Issue: "version GLIBCXX_3.4.29 not found" (Linux)

**Problem:** System libraries are outdated.

**Solutions:**

1. **Update system libraries**
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get upgrade
   
   # CentOS/RHEL
   sudo yum update
   ```

2. **Install required libraries**
   ```bash
   # Ubuntu/Debian
   sudo apt-get install libgl1-mesa-glx libsm6 libxext6
   
   # CentOS/RHEL
   sudo yum install mesa-libGL libsm libxext
   ```

---

## Runtime Issues

### Issue: "Address already in use" (Port 5000)

**Problem:** Port 5000 is already occupied by another process.

**Solutions:**

1. **Use different port**
   ```bash
   flask run --port 8000
   # or
   python app.py -p 8000
   ```

2. **Kill process using port 5000**
   
   **Windows:**
   ```bash
   netstat -ano | findstr 5000
   # Note the PID from output
   taskkill /PID <PID> /F
   ```
   
   **macOS/Linux:**
   ```bash
   lsof -ti:5000 | xargs kill -9
   ```

3. **Find what's using the port**
   ```bash
   # macOS/Linux
   lsof -i :5000
   
   # Windows (PowerShell)
   netstat -ano | Select-String "5000"
   ```

---

### Issue: App crashes on startup with "ModuleNotFoundError"

**Problem:** Required dependencies are missing.

**Solutions:**

1. **Reinstall all dependencies**
   ```bash
   pip install --upgrade -r requirements.txt
   ```

2. **Check for missing packages**
   ```bash
   python -c "from app import app; print('✓ App loads successfully')"
   ```

3. **Install specific package**
   ```bash
   pip install transformers
   pip install opencv-python
   pip install deepface
   ```

4. **Reset virtual environment**
   ```bash
   # Deactivate current environment
   deactivate
   
   # Remove and recreate
   rm -rf .venv  # or rmdir .venv on Windows
   python -m venv .venv
   .venv\Scripts\activate  # or source .venv/bin/activate
   pip install -r requirements.txt
   ```

---

### Issue: "TemplateNotFound" error

**Problem:** App is not running from the correct directory.

**Solutions:**

1. **Run from project root**
   ```bash
   # Wrong
   cd templates
   python ../app.py
   
   # Correct
   cd assessiq  # project root
   python app.py
   ```

2. **Verify templates directory exists**
   ```bash
   # Should show list of template files
   ls templates/
   # or on Windows
   dir templates
   ```

3. **Check template file names** (case-sensitive on Unix)
   ```bash
   # File should be named exactly: base.html
   # Not: Base.html or BASE.html
   ```

---

### Issue: "Jinja2 Security Error" when rendering templates

**Problem:** Template contains unsafe content or incorrect syntax.

**Solutions:**

1. **Check template syntax**
   ```html
   <!-- Good -->
   {{ variable }}
   {% for item in items %} ... {% endfor %}
   
   <!-- Bad -->
   ${variable}
   <% for item %>
   ```

2. **Escape user input properly**
   ```html
   <!-- Auto-escaped (safe) -->
   {{ user_input }}
   
   <!-- If HTML needed -->
   {{ html_content | safe }}
   ```

---

## Database Issues

### Issue: "database is locked" error

**Problem:** Another process is accessing the database, or corrupted database.

**Solutions:**

1. **Close all database connections**
   - Make sure app is not running
   - Check no other processes are running

2. **Delete and recreate database**
   ```bash
   # Make sure app is not running
   rm instance/assessiq.db
   
   # Restart app (database will be recreated)
   python app.py
   ```

3. **Check database file exists**
   ```bash
   # Should show database file
   ls -la instance/assessiq.db
   ```

4. **Check file permissions**
   ```bash
   # Should be readable/writable
   chmod 644 instance/assessiq.db
   ```

---

### Issue: "OperationalError: no such table"

**Problem:** Database tables haven't been created.

**Solutions:**

1. **Initialize database**
   ```bash
   python -c "
   from app import app, db
   with app.app_context():
       db.create_all()
       print('✓ Database initialized')
   "
   ```

2. **Check database configuration in app.py**
   ```python
   # Should point to correct database
   app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///assessiq.db'
   ```

3. **Verify instance directory exists**
   ```bash
   # Should exist or Flask will create it
   mkdir -p instance
   ```

---

### Issue: "IntegrityError: UNIQUE constraint failed"

**Problem:** Duplicate entry for unique field (username or email).

**Solutions:**

1. **Delete corrupted database**
   ```bash
   rm instance/assessiq.db
   python app.py  # Recreate
   ```

2. **Use different username/email** when registering

3. **Check database for duplicates**
   ```bash
   sqlite3 instance/assessiq.db
   SELECT DISTINCT username FROM users;
   .quit
   ```

---

## AI/ML Issues

### Issue: "ModuleNotFoundError: No module named 'transformers'"

**Problem:** FLAN-T5 model library not installed.

**Solutions:**

1. **Install transformers**
   ```bash
   pip install transformers
   ```

2. **Install specific version**
   ```bash
   pip install transformers==4.30.0
   ```

3. **Verify installation**
   ```bash
   python -c "from transformers import AutoTokenizer; print('✓ Transformers installed')"
   ```

---

### Issue: Model not downloading / "Connection refused"

**Problem:** Can't download FLAN-T5 model from Hugging Face.

**Solutions:**

1. **Check internet connection**
   ```bash
   ping huggingface.co  # or ping google.com
   ```

2. **Manual model download**
   ```bash
   python -c "
   from transformers import AutoTokenizer, AutoModelForSeq2SeqLM
   print('Downloading model...')
   tokenizer = AutoTokenizer.from_pretrained('google/flan-t5-small')
   model = AutoModelForSeq2SeqLM.from_pretrained('google/flan-t5-small')
   print('✓ Model downloaded successfully')
   "
   ```

3. **Set download directory**
   ```bash
   export HF_HOME=/path/to/cache
   python app.py
   ```

4. **Use offline mode** (if model cached)
   ```bash
   export TRANSFORMERS_OFFLINE=1
   python app.py
   ```

---

### Issue: "ModuleNotFoundError: No module named 'opencv'"

**Problem:** OpenCV not installed or version mismatch.

**Solutions:**

1. **Install opencv-python**
   ```bash
   pip install opencv-python
   ```

2. **Install system dependencies** (Linux)
   ```bash
   sudo apt-get install libgl1-mesa-glx libsm6 libxext6
   ```

3. **Reinstall with requirements**
   ```bash
   pip install --force-reinstall opencv-python
   ```

4. **Use alternative version**
   ```bash
   pip install opencv-contrib-python
   ```

---

### Issue: "ModuleNotFoundError: No module named 'deepface'"

**Problem:** DeepFace library not installed.

**Solutions:**

1. **Install deepface**
   ```bash
   pip install deepface
   ```

2. **Install TensorFlow separately** (required by DeepFace)
   ```bash
   pip install tensorflow
   ```

3. **Reinstall all ML dependencies**
   ```bash
   pip install deepface opencv-python tensorflow scikit-learn
   ```

---

### Issue: DeepFace model download fails

**Problem:** Emotion detection models can't download.

**Solutions:**

1. **Download models manually**
   ```bash
   python -c "
   from deepface import DeepFace
   DeepFace.build_model('Emotion')
   print('✓ Emotion model loaded')
   "
   ```

2. **Set model cache directory**
   ```bash
   export CACHE_DIR=/path/to/cache
   python app.py
   ```

3. **Use CPU instead of GPU** (if GPU issues)
   ```python
   # In app.py
   DeepFace.analyze(frame, actions=['emotion'], enforce_detection=False, device='cpu')
   ```

---

### Issue: Slow model inference / "CUDA out of memory"

**Problem:** Model running on GPU but insufficient memory.

**Solutions:**

1. **Use CPU instead of GPU**
   ```python
   import os
   os.environ['CUDA_VISIBLE_DEVICES'] = '-1'  # Force CPU
   ```

2. **Reduce batch size**
   ```python
   # In app.py
   # Reduce number of simultaneous inferences
   ```

3. **Clear GPU cache**
   ```python
   import torch
   torch.cuda.empty_cache()
   ```

4. **Use quantized models**
   ```bash
   # Use smaller models
   pip install quantization-tools
   ```

---

## Frontend Issues

### Issue: CSS styles not loading / page looks broken

**Problem:** Static files (CSS, JS) not being served correctly.

**Solutions:**

1. **Check static directory exists**
   ```bash
   ls static/
   ls static/js/
   ls static/js/css/
   ```

2. **Clear browser cache**
   - Press Ctrl+Shift+Delete (or Cmd+Shift+Delete on Mac)
   - Select "Cached images and files"
   - Click "Clear"

3. **Hard refresh browser**
   - Ctrl+F5 (or Cmd+Shift+R on Mac)

4. **Check Flask static file configuration**
   ```python
   app = Flask(__name__, static_folder='static', static_url_path='/static')
   ```

---

### Issue: Dark/Light mode toggle not working

**Problem:** Theme switch functionality broken or CSS not applied.

**Solutions:**

1. **Check CSS variables defined**
   ```css
   /* Should exist in base.html or style.css */
   :root {
       --primary: #A855F7;
       --secondary: #06B6D4;
       /* ... other variables ... */
   }
   ```

2. **Check localStorage**
   - Open browser DevTools (F12)
   - Go to Application → LocalStorage
   - Check if theme preference is saved

3. **Clear localStorage**
   ```javascript
   // In browser console
   localStorage.clear();
   location.reload();
   ```

4. **Check theme toggle JavaScript**
   - Verify app.js has theme switching code
   - Check event listeners are attached

---

### Issue: File upload not working / "File too large"

**Problem:** Upload functionality broken or file size limit exceeded.

**Solutions:**

1. **Check file size limit**
   ```python
   # In app.py
   app.config['MAX_CONTENT_LENGTH'] = 16 * 1024 * 1024  # 16MB
   ```

2. **Check upload directory exists and is writable**
   ```bash
   mkdir -p uploads
   chmod 755 uploads
   ```

3. **Test with smaller file** (for debugging)
   - Try uploading smaller PDF/DOCX

4. **Check file format**
   - Only PDF, DOCX, TXT supported
   - Verify file extension

---

### Issue: Emotion detection camera not working

**Problem:** Camera access denied or browser permission issue.

**Solutions:**

1. **Grant camera permission**
   - Browser will ask permission when accessing camera
   - Click "Allow" when prompted
   - Check browser settings if blocked

2. **Check browser console for errors** (F12)
   - May show "NotAllowedError" or similar
   - Fix permission issue from browser settings

3. **Test camera in other apps** first
   - Verify webcam works with other applications

4. **Check for HTTPS requirement**
   - Some browsers require HTTPS for camera access
   - Local testing: http://localhost:5000 should work
   - Production: Must use HTTPS

---

## Performance Issues

### Issue: App is slow / pages loading slowly

**Problem:** Performance degradation, slow database queries, or model latency.

**Solutions:**

1. **Check database is not corrupted**
   ```bash
   sqlite3 instance/assessiq.db "PRAGMA integrity_check;"
   ```

2. **Optimize database queries**
   - Add database indexes
   - Use lazy loading for large objects
   - Cache frequently accessed data

3. **Profile Python code** (find slow functions)
   ```python
   import cProfile
   cProfile.run('app.run()', sort='cumtime')
   ```

4. **Reduce AI model inference time**
   - Cache model in memory
   - Use smaller models
   - Batch process submissions

---

### Issue: Memory usage increasing over time

**Problem:** Memory leak or inefficient resource usage.

**Solutions:**

1. **Monitor memory usage**
   ```bash
   # While app is running
   # Windows (PowerShell)
   Get-Process python | Select-Object WS
   
   # macOS/Linux
   ps aux | grep python
   ```

2. **Profile memory usage**
   ```python
   from memory_profiler import profile
   
   @profile
   def slow_function():
       # Your code
       pass
   ```

3. **Close idle connections**
   ```python
   # In app.py
   app.config['SQLALCHEMY_ENGINE_OPTIONS'] = {
       'pool_recycle': 3600,  # Recycle connections every hour
       'pool_pre_ping': True,  # Verify connections before use
   }
   ```

---

### Issue: Long response times for resume analysis

**Problem:** ATS analysis or AI feedback generation is slow.

**Solutions:**

1. **Cache model separately**
   ```python
   # Load model once at startup
   model = None
   
   @app.before_first_request
   def load_models():
       global model
       model = load_model()
   ```

2. **Optimize resume parsing**
   - Use faster PDF parser
   - Limit text extraction to first N pages

3. **Use async task queue** (for production)
   ```bash
   pip install celery redis
   # Process heavy tasks asynchronously
   ```

---

### Issue: Many concurrent users cause crashes

**Problem:** Flask dev server can't handle multiple users.

**Solutions:**

1. **Use production server**
   ```bash
   pip install gunicorn
   gunicorn --workers 4 --bind 0.0.0.0:8000 app:app
   ```

2. **Enable connection pooling**
   ```python
   # In app.py
   SQLALCHEMY_POOL_SIZE = 10
   SQLALCHEMY_POOL_RECYCLE = 3600
   SQLALCHEMY_POOL_PRE_PING = True
   ```

3. **Add reverse proxy** (Nginx)
   - Load balance between multiple app instances
   - Cache static files

---

## Getting Help

### Debug Checklist

Before reporting an issue:
- [ ] App loads without errors: `python -c "from app import app; print('✓')"`
- [ ] Database is not corrupted: `sqlite3 instance/assessiq.db "PRAGMA integrity_check;"`
- [ ] All dependencies installed: `pip list | grep flask`
- [ ] Browser console has no errors: F12
- [ ] Tried clearing cache and restarting: Ctrl+Shift+Del, restart app
- [ ] Read error message carefully
- [ ] Searched existing [Issues](https://github.com/yourusername/assessiq/issues)

### Getting More Help

1. **Check existing issues**: https://github.com/yourusername/assessiq/issues
2. **Create detailed issue** with:
   - Error message (full text)
   - Python version
   - OS (Windows/Mac/Linux)
   - Steps to reproduce
   - What you already tried
3. **Join discussions**: https://github.com/yourusername/assessiq/discussions

---

<div align="center">

**Still having issues?** Check [SETUP.md](SETUP.md) or create an issue on GitHub!

[Back to README](README.md)

</div>
