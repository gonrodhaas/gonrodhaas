# GitHub Pages Deployment Guide

Follow these steps to deploy your website on GitHub Pages.

## Prerequisites

### Step 1: Install Git (if not installed)

1. Download Git for Windows: https://git-scm.com/download/win
2. Run the installer
3. Use default settings (recommended)
4. Restart your terminal/PowerShell after installation

**Verify installation:**
```bash
git --version
```

### Step 2: Create a GitHub Account (if needed)

1. Go to: https://github.com
2. Click "Sign up"
3. Complete the registration
4. Verify your email address

---

## Deployment Steps

### Step 3: Create a New Repository on GitHub

1. Log in to GitHub
2. Click the **"+"** icon in the top right corner
3. Select **"New repository"**

4. **Repository Settings:**
   - **Repository name**: `YOUR_USERNAME.github.io`
     - Replace `YOUR_USERNAME` with your actual GitHub username
     - Example: If your username is `gonzalo`, name it `gonzalo.github.io`
     - **Important**: This specific naming format enables GitHub Pages automatically
   
   - **Description**: "Personal website" (optional)
   
   - **Visibility**: Select **Public** (required for free GitHub Pages)
   
   - **DO NOT check any boxes** (no README, .gitignore, or license)
     - We already have these files
   
5. Click **"Create repository"**

---

### Step 4: Initialize Git in Your Project Folder

Open **PowerShell** or **Command Prompt** and navigate to your project:

```bash
cd "C:\Users\Gonzalo\Desktop\Cursor"
```

**Initialize Git:**
```bash
git init
```

**Add all files:**
```bash
git add .
```

**Create your first commit:**
```bash
git commit -m "Initial commit: Personal website"
```

**Set the main branch:**
```bash
git branch -M main
```

---

### Step 5: Connect to GitHub and Push

**Add your GitHub repository as remote:**
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
```
*(Replace YOUR_USERNAME with your actual GitHub username)*

**Push your code to GitHub:**
```bash
git push -u origin main
```

**Authentication:**
- When prompted for **username**: Enter your GitHub username
- When prompted for **password**: Use a Personal Access Token (see Step 6)

---

### Step 6: Create a Personal Access Token

GitHub no longer accepts passwords. You need a Personal Access Token:

1. Go to GitHub → Click your profile picture (top right) → **Settings**
2. Scroll down → Click **Developer settings** (left sidebar)
3. Click **Personal access tokens** → **Tokens (classic)**
4. Click **Generate new token** → **Generate new token (classic)**
5. **Token settings:**
   - **Note**: "Website Publishing"
   - **Expiration**: Choose your preference (90 days, 1 year, or no expiration)
   - **Select scopes**: Check **`repo`** (Full control of private repositories)
6. Click **Generate token**
7. **IMPORTANT**: Copy the token immediately (you won't see it again!)
8. Use this token as your password when pushing

---

### Step 7: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click the **Settings** tab (top menu)
3. Scroll down to **Pages** (left sidebar)
4. Under **Source**:
   - Select **"Deploy from a branch"**
   - **Branch**: Select `main`
   - **Folder**: Select `/ (root)`
5. Click **Save**

---

### Step 8: Access Your Website

Your website will be live at:
```
https://YOUR_USERNAME.github.io
```

**Note**: It may take 1-5 minutes for the site to deploy. You'll see a green checkmark when it's ready.

---

## Updating Your Website

Whenever you make changes to your website:

```bash
# Navigate to your project folder
cd "C:\Users\Gonzalo\Desktop\Cursor"

# Add all changed files
git add .

# Commit changes with a message
git commit -m "Description of your changes"

# Push to GitHub
git push
```

Your website will automatically update within a few minutes.

---

## Troubleshooting

### "Git is not recognized"
- Git is not installed or not in PATH
- Solution: Install Git and restart your terminal

### "Authentication failed"
- You're using a password instead of a Personal Access Token
- Solution: Create a Personal Access Token (Step 6) and use it as your password

### "404 Error" after deployment
- Wait 5-10 minutes for GitHub Pages to build
- Check that your repository is named `YOUR_USERNAME.github.io`
- Verify GitHub Pages is enabled in Settings

### "Files not showing"
- Make sure `index.html` is in the root directory
- Check that all file paths are relative (not absolute)
- Verify all files were committed and pushed

### "Styling broken"
- Check that `styles.css` is in the same directory as `index.html`
- Verify all image paths are correct
- Check browser console for errors (F12)

---

## Quick Reference Commands

```bash
# Navigate to project
cd "C:\Users\Gonzalo\Desktop\Cursor"

# Initialize (first time only)
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
git push -u origin main

# Update (every time you make changes)
git add .
git commit -m "Your change description"
git push
```

---

## Need Help?

- GitHub Docs: https://docs.github.com/en/pages
- Git Documentation: https://git-scm.com/doc
- GitHub Support: https://support.github.com

