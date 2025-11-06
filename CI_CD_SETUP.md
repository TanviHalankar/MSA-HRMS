# 🚀 CI/CD Pipeline Setup Guide

## What is CI/CD?

**CI/CD** = **Continuous Integration / Continuous Deployment**

- **CI**: Automatically builds and tests your code when you push changes
- **CD**: Automatically deploys your application when tests pass

## ✅ What's Already Set Up?

I've created **3 GitHub Actions workflows** for you:

### 1. **Simple CI** (Recommended for Beginners)
**File:** `.github/workflows/simple-ci.yml`

**What it does:**
- ✅ Builds all your services
- ✅ Runs tests
- ✅ Creates Docker images
- ✅ Runs on every push

**No setup required!** Just push to GitHub and it works!

### 2. **Docker Build & Push**
**File:** `.github/workflows/docker-build.yml`

**What it does:**
- ✅ Builds Docker images
- ✅ Pushes to Docker Hub
- ✅ Runs on push to main/master

**Setup required:** Docker Hub credentials (see below)

### 3. **Full CI/CD**
**File:** `.github/workflows/ci-cd.yml`

**What it does:**
- ✅ Builds, tests, and deploys
- ✅ Ready for Kubernetes deployment

---

## 🎯 Quick Start (2 Steps)

### Step 1: Push to GitHub

```bash
# Add the workflow files
git add .github/
git commit -m "Add CI/CD pipeline"
git push origin main
```

### Step 2: Check Actions Tab

1. Go to your GitHub repository
2. Click **"Actions"** tab
3. You'll see workflows running! 🎉

**That's it!** Your CI/CD is now working!

---

## 🔧 Optional: Setup Docker Hub Push

If you want to automatically push Docker images to Docker Hub:

### Step 1: Create Docker Hub Account

1. Go to [hub.docker.com](https://hub.docker.com)
2. Sign up (it's free!)

### Step 2: Add GitHub Secrets

1. Go to your GitHub repository
2. Click **Settings** → **Secrets** → **Actions**
3. Click **"New repository secret"**
4. Add these secrets:

   **Secret 1:**
   - Name: `DOCKER_USERNAME`
   - Value: Your Docker Hub username

   **Secret 2:**
   - Name: `DOCKER_PASSWORD`
   - Value: Your Docker Hub password (or access token)

### Step 3: Push to Main

```bash
git push origin main
```

Now your Docker images will be automatically pushed to Docker Hub!

---

## 📊 How to View Build Status

### Option 1: GitHub Actions Tab

1. Go to your repository
2. Click **"Actions"** tab
3. See all your builds and their status

### Option 2: Add Status Badge

Add this to your README.md:

```markdown
![CI/CD](https://github.com/YOUR_USERNAME/HR-Management-System/workflows/Simple%20CI%20-%20Build%20%26%20Test/badge.svg)
```

Replace `YOUR_USERNAME` with your GitHub username.

---

## 🎨 What Happens When You Push?

### On Every Push:

1. ✅ **Code Checkout** - Gets your latest code
2. ✅ **Java Setup** - Installs JDK 17
3. ✅ **Build** - Compiles all services
4. ✅ **Test** - Runs all tests
5. ✅ **Docker Build** - Creates Docker images
6. ✅ **Status** - Shows success/failure

### On Push to Main (with Docker Hub setup):

1. ✅ Everything above, plus:
2. ✅ **Docker Login** - Logs into Docker Hub
3. ✅ **Push Images** - Uploads images to Docker Hub
4. ✅ **Ready for Deployment** - Images available for deployment

---

## 🐛 Troubleshooting

### Build Fails?

1. **Check Actions Tab**
   - Click on the failed workflow
   - See the error message
   - Fix the issue
   - Push again

### Docker Push Fails?

1. **Check Secrets**
   - Go to Settings → Secrets → Actions
   - Verify `DOCKER_USERNAME` and `DOCKER_PASSWORD` are set
   - Make sure password is correct

### Tests Fail?

1. **Run tests locally first:**
   ```bash
   mvn test
   ```
2. **Fix failing tests**
3. **Push again**

---

## 🎓 Next Steps

1. ✅ **Basic CI/CD** - Already working! (Simple CI workflow)
2. 🔄 **Docker Hub** - Setup Docker Hub push (optional)
3. 🚀 **Auto Deploy** - Add Kubernetes deployment (advanced)

---

## 📝 Summary

**What you have:**
- ✅ Automatic builds on every push
- ✅ Automatic testing
- ✅ Docker image creation
- ✅ Build status tracking

**What you can add:**
- 🔄 Docker Hub push (5 minutes setup)
- 🚀 Auto deployment (advanced)

**No complex setup needed!** Just push to GitHub and it works! 🎉

