# Vercel Deployment Guide

This guide will help you deploy ASSESSIQ to Vercel.

## ⚠️ Important Considerations

### Limitation 1: Database Persistence
- **Problem:** Vercel serverless has ephemeral storage (doesn't persist between requests)
- **Solution:** Use a cloud database instead of SQLite
- **Options:** PostgreSQL (Railway, Heroku), MongoDB, Firebase

### Limitation 2: File Uploads
- **Problem:** Uploaded resumes won't persist
- **Solution:** Use cloud storage
- **Options:** AWS S3, Cloudinary, Azure Blob Storage, Google Cloud Storage

### Limitation 3: Model Loading
- **Problem:** Models like FLAN-T5 are large (~500MB), can exceed serverless limits
- **Solution:** Use pre-loaded models or smaller alternatives

---

## 📋 Pre-Deployment Checklist

### ✅ Local Testing
```bash
# Make sure app runs locally
python app.py

# Test key features:
- User registration
- Login
- Resume upload
- Interview start
- Results page
```

### ✅ Git Commit
```bash
git add .
git commit -m "Add Vercel configuration"
git push origin main
```

---

## 🚀 Deployment Steps

### Step 1: Create Vercel Account

1. Go to https://vercel.com
2. Click "Sign Up"
3. Choose GitHub (recommended, already connected)
4. Follow the setup

### Step 2: Import Repository

1. Go to https://vercel.com/dashboard
2. Click "Add New..." → "Project"
3. Select "Import Git Repository"
4. Search for `assessiq` repository
5. Click "Import"

### Step 3: Configure Environment Variables

1. In Vercel dashboard, go to **Settings** → **Environment Variables**
2. Add these variables:

```
FLASK_ENV = production
SECRET_KEY = (generate a secure random key)
DATABASE_URL = postgresql://user:pass@host/dbname
AWS_ACCESS_KEY_ID = your_key (if using S3)
AWS_SECRET_ACCESS_KEY = your_secret (if using S3)
S3_BUCKET_NAME = your_bucket_name
```

**⚠️ Important:** Use production-grade values, not test data

### Step 4: Deploy

1. Vercel will automatically detect `vercel.json`
2. Click "Deploy"
3. Wait for deployment to complete (2-5 minutes)

---

## 🗄️ Database Setup (PostgreSQL Example)

### Option A: Railway (Recommended)

1. Go to https://railway.app
2. Click "Create New Project" → "Provision PostgreSQL"
3. Copy the database connection string
4. Add to Vercel environment variables as `DATABASE_URL`

### Option B: Supabase (Free tier)

1. Go to https://supabase.com
2. Create new project
3. Get connection string: Settings → Database
4. Add to Vercel environment variables

### Option C: Heroku Postgres (Paid)

1. Create Heroku account and app
2. Add PostgreSQL addon
3. Copy DATABASE_URL
4. Add to Vercel environment variables

### Update app.py for PostgreSQL

Replace this:
```python
conn = sqlite3.connect('assessiq.db')
```

With this:
```python
import psycopg2
from psycopg2 import sql

DATABASE_URL = os.getenv('DATABASE_URL')
conn = psycopg2.connect(DATABASE_URL)
```

---

## 💾 File Storage Setup (AWS S3 Example)

### Create S3 Bucket

1. Go to https://aws.amazon.com
2. Search for **S3**
3. Click **Create Bucket**
4. Name: `assessiq-uploads-[yourname]`
5. Region: Closest to you
6. Create bucket

### Get AWS Credentials

1. Go to **IAM** → **Users**
2. Create new user: `assessiq-app`
3. Attach policy: `AmazonS3FullAccess`
4. Create access key
5. Copy Access Key ID and Secret

### Update app.py for S3

```python
import boto3

s3_client = boto3.client(
    's3',
    aws_access_key_id=os.getenv('AWS_ACCESS_KEY_ID'),
    aws_secret_access_key=os.getenv('AWS_SECRET_ACCESS_KEY')
)

# Upload file
s3_client.put_object(
    Bucket=os.getenv('S3_BUCKET_NAME'),
    Key=filename,
    Body=file_content
)

# Download file
response = s3_client.get_object(
    Bucket=os.getenv('S3_BUCKET_NAME'),
    Key=filename
)
```

### Add to Vercel Environment Variables

```
AWS_ACCESS_KEY_ID = your_access_key
AWS_SECRET_ACCESS_KEY = your_secret_key
S3_BUCKET_NAME = assessiq-uploads-yourname
AWS_REGION = us-east-1
```

---

## 🔑 Environment Variables Guide

Create `.env` file locally (for testing):

```
FLASK_ENV=production
SECRET_KEY=your-secret-key-generate-with-secrets.token_hex(32)
DATABASE_URL=postgresql://user:password@localhost/assessiq
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
S3_BUCKET_NAME=your-bucket-name
AWS_REGION=us-east-1
```

Generate secret key safely:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

---

## ✅ Post-Deployment Verification

After deployment, test these on Vercel URL:

1. **Homepage loads:** `https://your-app.vercel.app/`
2. **Registration works:** Create account
3. **Login works:** Login with new account
4. **Resume upload works:** Upload a test resume
5. **Results page loads:** Check interview results
6. **Database persists:** Create data, refresh page → data still there

---

## 🐛 Troubleshooting

### Issue: "Module not found" error

**Solution:** Add missing packages to requirements.txt
```bash
pip freeze > requirements.txt
```

### Issue: "Database connection refused"

**Cause:** DATABASE_URL environment variable not set
**Solution:** 
1. Check Vercel environment variables
2. Verify PostgreSQL credentials
3. Check database IP whitelist (allow Vercel IPs)

### Issue: "Can't upload files"

**Cause:** S3 bucket not configured
**Solution:**
1. Check AWS credentials in environment variables
2. Verify bucket permissions (IAM policy)
3. Check S3 bucket exists and is in same region

### Issue: "Model loading timeout"

**Cause:** FLAN-T5 model too large for serverless
**Solution:** Use smaller model or pre-load on startup

---

## 🔄 Continuous Deployment

Vercel automatically redeploys when you push to GitHub:

```bash
# Make changes locally
git add .
git commit -m "Update feature"
git push origin main

# Vercel automatically deploys
# Check deployment at https://vercel.com/dashboard
```

---

## 📊 Monitoring

Access Vercel dashboard:
1. https://vercel.com/dashboard
2. Click your project
3. View metrics:
   - **Build logs:** Deployment errors
   - **Function logs:** Runtime errors
   - **Errors:** Real-time error tracking
   - **Bandwidth:** Usage statistics

---

## 🆘 Getting Help

### Vercel Support
- Docs: https://vercel.com/docs
- Community: https://github.com/vercel/vercel/discussions

### Database Support
- Railway: https://railway.app/support
- Supabase: https://supabase.com/help
- AWS: https://aws.amazon.com/support

### ASSESSIQ Issues
- GitHub Issues: https://github.com/ShreyasPralhadJoshi/AssessIQ/issues

---

## 💡 Production Best Practices

### Security
- ✅ Use strong SECRET_KEY (min 32 chars)
- ✅ Enable HTTPS (Vercel does by default)
- ✅ Use environment variables for secrets
- ✅ Never commit .env file

### Performance
- ✅ Enable caching headers
- ✅ Compress static assets
- ✅ Use CDN for images (Vercel includes)
- ✅ Optimize database queries

### Monitoring
- ✅ Set up error tracking (Sentry)
- ✅ Monitor performance (Vercel analytics)
- ✅ Log errors properly
- ✅ Regular backups of database

---

## 📝 Advanced Configuration

### Custom Domain

1. Vercel dashboard → Settings → Domains
2. Add your domain (eg. assessiq.com)
3. Follow DNS instructions
4. Wait for propagation (24 hours)

### Custom Email

1. Add MX records to domain
2. Configure email service (Sendgrid, etc)
3. Add API key to environment variables

### SSL Certificate

Vercel provides free SSL certificates automatically for:
- `*.vercel.app` subdomains
- Custom domains (Let's Encrypt)

---

## 🎯 Summary

| Step | Action | Time |
|------|--------|------|
| 1 | Set up Vercel account | 5 min |
| 2 | Import GitHub repo | 2 min |
| 3 | Configure database | 15 min |
| 4 | Configure storage | 10 min |
| 5 | Add environment variables | 5 min |
| 6 | Deploy | 3 min |
| 7 | Test functionality | 10 min |
| **Total** | | **50 min** |

---

<div align="center">

**Your ASSESSIQ is now live on Vercel!** 🚀

Visit: https://your-app.vercel.app

[Back to README](README.md)

</div>
