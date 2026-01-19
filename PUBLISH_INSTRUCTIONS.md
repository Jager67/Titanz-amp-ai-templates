# Quick Publish to GitHub

## Step 1: Create GitHub Repository

Go to: https://github.com/new

- **Repository name:** `amp-ai-templates`
- **Description:** "Professional AI infrastructure templates for CubeCoders AMP by Titanztv"
- **Public** (recommended for sharing)
- **Do NOT initialize** with README (we have one)

Click "Create repository"

---

## Step 2: Open Terminal/PowerShell

**Navigate to the folder:**
```bash
cd "C:\Users\info\OneDrive\Videos\SteelSeries Moments\titanztv-amp-ai-templates"
```

---

## Step 3: Run These Commands

**Copy and paste these one by one:**

```bash
# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Titanztv AMP AI Templates"

# Add your GitHub repo (REPLACE 'Titanztv' with your actual GitHub username)
git remote add origin https://github.com/Titanztv/amp-ai-templates.git

# Create main branch
git branch -M main

# Push to GitHub
git push -u origin main
```

---

## Step 4: Done!

Your repository will be live at:
**https://github.com/Titanztv/amp-ai-templates**

---

## Optional: GitHub Desktop (Easier Method)

1. Download: https://desktop.github.com/
2. Install and sign in
3. File → Add Local Repository
4. Select: `C:\Users\info\OneDrive\Videos\SteelSeries Moments\titanztv-amp-ai-templates`
5. Click "Publish repository"
6. Name it `amp-ai-templates`
7. Done!

---

## After Publishing

- Share the link: https://github.com/Titanztv/amp-ai-templates
- Add topics: "amp", "ai", "cubecoders", "stable-diffusion", "llm"
- Star your own repo (why not? 😄)
