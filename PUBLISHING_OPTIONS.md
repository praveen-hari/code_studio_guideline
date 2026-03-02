# 🚀 Publishing Options for Code Studio Guideline

Since Gitea doesn't have native Pages support, here are **6 proven alternatives**:

---

## 1. 🎯 **Netlify** (⭐ Recommended - Easiest)

**Pros:** Free tier, auto-deploys, custom domain support, fast CDN  
**Setup time:** 2-3 minutes  
**Cost:** Free (generous limits)

### Steps:

```bash
# 1. Go to https://netlify.com
# 2. Click "Add new site" → "Import an existing project"
# 3. Choose Gitea as provider
# 4. Authorize Gitea and select your repo
# 5. Netlify auto-detects MkDocs
# 6. Click "Deploy"
```

**Your site:** `https://code-studio-guideline.netlify.app` (auto-generated name)

**Custom domain:** Add in Netlify settings (supports CNAME)

---

## 2. ⚡ **Vercel** (Fastest deployment)

**Pros:** Blazing fast, serverless, free tier  
**Setup time:** 3-5 minutes  
**Cost:** Free (generous limits)

### Steps:

```bash
# Create vercel.json
cat > vercel.json << 'EOF'
{
  "buildCommand": "pip install -r requirements.txt && mkdocs build",
  "outputDirectory": "site"
}
EOF

# Commit and push
git add vercel.json
git commit -m "Add Vercel config"
git push origin main

# Then:
# 1. Go to https://vercel.com
# 2. Click "Add new" → "Project"
# 3. Import from Gitea
# 4. Select your repo
# 5. Click "Deploy"
```

**Your site:** `https://code-studio-guideline.vercel.app`

---

## 3. 🐳 **Docker + Google Cloud Run** (Scalable)

**Pros:** Fully managed, auto-scales, professional  
**Setup time:** 10-15 minutes  
**Cost:** Free tier (up to 2M requests/month)

### Steps:

```bash
# Create Dockerfile
cat > Dockerfile << 'EOF'
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
RUN mkdocs build

# Serve with simple HTTP server
EXPOSE 8080
CMD ["python", "-m", "http.server", "8080", "--directory", "site"]
EOF

# Create .dockerignore
cat > .dockerignore << 'EOF'
.git
.venv
site/
.vscode
.DS_Store
EOF

# Commit
git add Dockerfile .dockerignore
git commit -m "Add Docker config for Cloud Run"
git push origin main

# Deploy to Cloud Run:
# 1. Go to https://console.cloud.google.com
# 2. Cloud Run → Create Service
# 3. Deploy from source
# 4. Select Gitea repository
# 5. Select main branch
# 6. Region: us-central1
# 7. Click Deploy
```

**Your site:** `https://code-studio-guideline-RANDOM.run.app`

---

## 4. 📦 **AWS Amplify** (AWS ecosystem)

**Pros:** Free tier, GitHub/Gitea integration, custom domains  
**Setup time:** 5-10 minutes  
**Cost:** Free tier generous

### Steps:

```bash
# 1. Go to https://aws.amazon.com/amplify/
# 2. Click "Get started" → "Amplify Hosting"
# 3. Connect repository (Gitea)
# 4. Configure build:
#    Build command: pip install -r requirements.txt && mkdocs build
#    Build output directory: site
# 5. Click "Save and deploy"
```

**Your site:** `https://main.RANDOMID.amplifyapp.com`

**Custom domain:** Easy setup in Amplify console

---

## 5. 🌐 **GitHub Pages** (GitHub ecosystem)

**Pros:** Simple, free, widely known  
**Setup time:** 10 minutes  
**Cost:** Free

### Steps:

```bash
# Mirror your Gitea repo to GitHub
git push --mirror https://github.com/syncfusion/code_studio_guideline.git

# In GitHub repo settings:
# 1. Go to Settings → Pages
# 2. Source: Deploy from a branch
# 3. Branch: gh-pages
# 4. Save

# Setup GitHub Actions to auto-build from Gitea:
mkdir -p .github/workflows
cat > .github/workflows/deploy.yml << 'EOF'
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: mkdocs build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./site
EOF

git add .github/workflows/deploy.yml
git commit -m "Add GitHub Pages workflow"
git push --mirror https://github.com/syncfusion/code_studio_guideline.git
```

**Your site:** `https://syncfusion.github.io/code_studio_guideline/`

---

## 6. 🖥️ **Self-hosted with Docker** (Full control)

**Pros:** Complete control, can use internal servers  
**Setup time:** 15-20 minutes  
**Cost:** Your infrastructure

### Steps:

```bash
# Build Docker image
docker build -t code-studio-guideline:latest .

# Run locally
docker run -p 8080:8080 code-studio-guideline:latest

# Or push to your Docker registry and deploy to Kubernetes/Docker Swarm
docker tag code-studio-guideline:latest your-registry/code-studio-guideline:latest
docker push your-registry/code-studio-guideline:latest

# Deploy with docker-compose
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  docs:
    image: your-registry/code-studio-guideline:latest
    ports:
      - "8080:8080"
    restart: always
EOF

docker-compose up -d
```

**Your site:** `http://your-server:8080/` (or with reverse proxy: `https://docs.your-domain.com/`)

---

## 📊 **Comparison Table**

| Platform | Effort | Cost | Speed | Uptime | Custom Domain |
|----------|--------|------|-------|--------|---------------|
| **Netlify** | ⭐ Easiest | Free | ⚡ Fast | 99.9% | ✅ Yes |
| **Vercel** | ⭐ Easiest | Free | ⚡⚡ Fastest | 99.95% | ✅ Yes |
| **Cloud Run** | ⭐⭐ Medium | Free tier | ⚡ Fast | 99.95% | ✅ Yes |
| **Amplify** | ⭐⭐ Medium | Free tier | ⚡ Fast | 99.99% | ✅ Yes |
| **GitHub Pages** | ⭐⭐ Medium | Free | ⚡ Fast | 99.9% | ✅ Yes |
| **Self-hosted** | ⭐⭐⭐ Complex | $$ | Variable | Your SLA | ✅ Yes |

---

## 🎯 **My Recommendation**

### **For quick launch (< 5 min):**
→ **Netlify** (least setup, free, reliable)

### **For highest performance:**
→ **Vercel** (blazing fast builds and deployments)

### **For enterprise/internal use:**
→ **Cloud Run** or **Self-hosted Docker**

### **For GitHub ecosystem:**
→ **GitHub Pages** (familiar, free)

---

## ✅ **Quick Start - Netlify** (Recommended)

```bash
# 1. Make sure your code is pushed
git push origin main

# 2. Go to: https://netlify.com
# 3. Sign up (GitHub, GitLab, or email)
# 4. Click "Add new site" → "Import existing project"
# 5. Choose Gitea
# 6. Authorize Gitea
# 7. Select: Syncfusion-Code-Studio/code_studio_guideline
# 8. Build settings:
#    - Build command: mkdocs build
#    - Publish directory: site
# 9. Click "Deploy"

# Done! ✅ Site live in ~2 minutes
```

---

## 🚀 **Next Steps**

Choose your preferred platform and let me know if you need help with any specific setup!

**Most popular choice: Netlify** (easiest, fastest setup, free tier is generous)

