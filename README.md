# 🚀 Vercel Deployment Guide for University Projects

> **Complete guide to hosting your university projects on Vercel's free tier**

![Vercel Banner](https://vercel.com/button)

---

## 📋 Table of Contents

- [Why Vercel for University Projects](#why-vercel-for-university-projects)
- [Key Use Cases](#key-use-cases)
- [Free Hosting Benefits](#free-hosting-benefits)
- [Deployment Steps via GitHub](#deployment-steps-via-github)
- [Project Structure Requirements](#project-structure-requirements)
- [Environment Variables Setup](#environment-variables-setup)
- [Limitations to Note](#limitations-to-note)
- [Troubleshooting](#troubleshooting)
- [Resources](#resources)

---

## 🎯 Why Vercel for University Projects

Vercel excels as a hosting platform for small university projects due to its **free Hobby plan**, seamless GitHub integration, and automatic scaling tailored for static sites, SPAs, and frameworks like Next.js or React. Its edge network delivers fast global performance with minimal setup, ideal for student demos or prototypes without server management.

### Key Advantages

| Feature | Benefit | Student Use Case |
|---------|---------|------------------|
| 🆓 **Free Tier** | No credit card required | Perfect for course assignments |
| ⚡ **Instant Deploys** | Push to deploy in seconds | Demo-ready for presentations |
| 🌍 **Global CDN** | Fast worldwide access | Accessible from any campus |
| 🔄 **Auto-Scaling** | Handles traffic spikes | Survives class showcase events |
| 🔗 **Git Integration** | Deploy from GitHub/GitLab | Version control built-in |

---

## 💡 Key Use Cases

Vercel suits **frontend-heavy apps**, JAMstack sites, and serverless functions for university assignments. Common scenarios include:

### Ideal Projects

```mermaid
graph LR
    A[University Projects] --> B[React/Vue Apps]
    A --> C[Next.js Sites]
    A --> D[Static Portfolios]
    A --> E[API-backed Apps]
    B --> F[Vercel Hosting]
    C --> F
    D --> F
    E --> F
```

- ✅ **React/Node.js Projects** - Full-stack web applications
- ✅ **Static Portfolios** - Personal or project showcase sites
- ✅ **API-backed Web Apps** - Frontend + serverless functions
- ✅ **Class Presentations** - Live demos with auto-scaling
- ✅ **Group Projects** - Collaborative development with preview URLs

### Technology Stack Support

| Framework | Auto-Detected | Build Command | Output Directory |
|-----------|---------------|---------------|------------------|
| Next.js | ✅ Yes | `next build` | `.next` |
| React (CRA) | ✅ Yes | `npm run build` | `build` |
| Vite | ✅ Yes | `vite build` | `dist` |
| Vue | ✅ Yes | `npm run build` | `dist` |
| Angular | ✅ Yes | `ng build` | `dist` |

---

## 🎁 Free Hosting Benefits

The **Hobby plan** offers generous limits for personal, non-commercial use:

### Resource Allocations

```
📊 Monthly Quota Breakdown
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Function Invocations:  1,000,000 calls
████████████████████  100%

Bandwidth:             100 GB
████████████████████  100%

Daily Deployments:     100 per day
████████████████████  100%

Build Minutes:         6,000 min/month
████████████████████  100%
```

### What's Included

| Resource | Hobby Plan Limit | Resets |
|----------|-----------------|--------|
| **Function Invocations** | 1,000,000/month | Monthly |
| **Bandwidth** | 100 GB/month | Monthly |
| **Deployments** | 100/day | Daily |
| **Build Execution** | 6,000 minutes/month | Monthly |
| **Serverless Function Size** | 50 MB | N/A |
| **Serverless Function Duration** | 10 seconds | N/A |
| **Preview Deployments** | Unlimited | N/A |
| **HTTPS** | ✅ Automatic | N/A |
| **Custom Domains** | Unlimited | N/A |

> ⚠️ **Storage Note**: The 1 GB storage cap applies to build outputs. Large assets (audio/video) may require external hosting like AWS S3 or Cloudinary.

---

## 🛠️ Deployment Steps via GitHub

Connect your GitHub repo to Vercel for **one-click deploys** on every push.

### Step-by-Step Guide

#### 1️⃣ Sign Up & Connect GitHub

```bash
# Visit vercel.com and click:
"Sign up with GitHub"
```

- Navigate to [vercel.com](https://vercel.com)
- Click **"Sign up with GitHub"**
- Authorize Vercel to access your repositories

**⏱️ Time: ~1 minute**

---

#### 2️⃣ Import Your Repository

```bash
# In Vercel Dashboard:
New Project → Import Git Repository
```

1. Click **"New Project"** in your Vercel dashboard
2. Select your GitHub account
3. Choose the repository to deploy
4. Vercel **auto-detects** your framework (React, Next.js, etc.)

**⏱️ Time: ~2 minutes**

---

#### 3️⃣ Configure Build Settings

```javascript
// Example vercel.json configuration
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "devCommand": "npm run dev",
  "installCommand": "npm install"
}
```

**Configure these settings:**

| Setting | Description | Example |
|---------|-------------|---------|
| **Root Directory** | Project folder location | `./` or `./frontend` |
| **Build Command** | Command to build your app | `npm run build` |
| **Output Directory** | Where build files are created | `dist`, `build`, `.next` |
| **Install Command** | Package installation command | `npm install` |

**⏱️ Time: ~2 minutes**

---

#### 4️⃣ Set Environment Variables (Optional)

```bash
# Add environment variables in Vercel Dashboard:
Settings → Environment Variables

# Example variables:
REACT_APP_API_URL=https://api.example.com
DATABASE_URL=postgresql://...
API_KEY=your_secret_key_here
```

- Go to **Settings → Environment Variables**
- Add variables for different environments:
  - 🟢 **Production** (main branch)
  - 🟡 **Preview** (other branches)
  - 🔵 **Development** (local)

**⏱️ Time: ~3 minutes**

---

#### 5️⃣ Deploy!

```bash
# Just push to GitHub:
git add .
git commit -m "Deploy to Vercel"
git push origin main

# Vercel automatically:
# ✅ Detects the push
# ✅ Runs the build
# ✅ Deploys to production
# ✅ Provides a URL
```

**Deployment Flow:**

```
Push to GitHub → Vercel Detects → Build → Deploy → Live URL
     ⬇️              ⬇️            ⬇️      ⬇️        ⬇️
   main branch   Auto-trigger   10-60s   CDN    project.vercel.app
```

**⏱️ Time: ~1-5 minutes (depending on build size)**

---

#### 6️⃣ Access Your Deployed Site

Your project will be available at:

```
🌐 Production URL:
https://your-project.vercel.app

🌐 Custom Domain (optional):
https://your-domain.com

📋 Preview URLs (for branches):
https://your-project-git-feature-username.vercel.app
```

---

### Branch-Based Deployments

```
main branch        →  Production Deploy    →  project.vercel.app
  │
  ├── feature-A    →  Preview Deploy      →  project-git-feature-a.vercel.app
  │
  ├── dev          →  Preview Deploy      →  project-git-dev.vercel.app
  │
  └── fix-bug      →  Preview Deploy      →  project-git-fix-bug.vercel.app
```

**Every branch gets its own preview URL** for safe testing before merging!

---

## 📁 Project Structure Requirements

Ensure your project follows these structure guidelines:

### React (Create React App)

```
my-react-app/
├── public/
├── src/
├── package.json
├── package-lock.json
└── README.md
```

**Build command:** `npm run build`  
**Output directory:** `build`

---

### Next.js

```
my-nextjs-app/
├── pages/
├── public/
├── styles/
├── package.json
└── next.config.js
```

**Build command:** `next build`  
**Output directory:** `.next` (auto-detected)

---

### Vite + React

```
my-vite-app/
├── src/
├── public/
├── index.html
├── package.json
└── vite.config.js
```

**Build command:** `vite build`  
**Output directory:** `dist`

---

## 🔐 Environment Variables Setup

### Adding Environment Variables

1. **Via Vercel Dashboard:**
   - Project Settings → Environment Variables
   - Add key-value pairs
   - Select environment (Production/Preview/Development)

2. **Via `.env` file (for local development):**

```bash
# .env.local (not committed to Git)
REACT_APP_API_URL=http://localhost:3001
NEXT_PUBLIC_API_KEY=your_local_key

# Vercel automatically loads these prefixes:
# - REACT_APP_* (Create React App)
# - NEXT_PUBLIC_* (Next.js)
# - VITE_* (Vite)
```

### Best Practices

- ✅ Use `NEXT_PUBLIC_*` prefix for client-side variables in Next.js
- ✅ Use `REACT_APP_*` prefix for Create React App
- ✅ Use `VITE_*` prefix for Vite projects
- ✅ Never commit `.env` files with secrets to Git
- ✅ Add `.env*.local` to `.gitignore`

---

## ⚠️ Limitations to Note

### Hobby Plan Restrictions

| Limitation | Impact | Solution |
|------------|--------|----------|
| **Commercial Use** | ❌ Not allowed for business | Upgrade to Pro ($20/month) |
| **Team Collaboration** | ❌ Private org repos need Pro | Use personal repos or upgrade |
| **Function Duration** | ⏱️ 10s timeout (default) | Optimize code or upgrade to Pro (60s) |
| **Build Time** | ⏱️ 45 minutes max | Split large builds |
| **Concurrent Builds** | 1 at a time | Wait for builds to finish |
| **Storage** | 💾 1 GB limit | Use external storage (S3, Cloudinary) |

### When You'll Hit Limits

```
🚦 Traffic Light System

🟢 SAFE: Normal university projects
   - Personal portfolios
   - Course assignments
   - Small group projects
   - Class demos

🟡 CAUTION: May approach limits
   - Popular shared projects
   - Media-heavy sites
   - High-traffic presentations
   - Multiple large builds/day

🔴 UPGRADE NEEDED:
   - Commercial projects
   - Team/organization repos
   - Long-running serverless functions
   - High-traffic production apps
```

### Workarounds for Common Issues

**Problem:** Build times out  
**Solution:** Reduce dependencies, optimize webpack config, or split into microservices

**Problem:** Function duration exceeded  
**Solution:** Break into smaller functions, use background jobs, or cache results

**Problem:** Storage limit reached  
**Solution:** Host media on Cloudinary/AWS S3, link externally

---

## 🔧 Troubleshooting

### Common Deployment Errors

#### 1. Build Failed

```bash
Error: Command "npm run build" exited with 1

# Solutions:
✅ Check package.json scripts
✅ Verify all dependencies are listed
✅ Test build locally first
✅ Check Node.js version compatibility
```

**Fix:**
```json
// package.json - specify Node version
{
  "engines": {
    "node": "18.x"
  }
}
```

---

#### 2. Environment Variables Not Working

```bash
Error: process.env.REACT_APP_API_URL is undefined

# Solutions:
✅ Use correct prefix (REACT_APP_, NEXT_PUBLIC_, VITE_)
✅ Add variables in Vercel dashboard
✅ Rebuild after adding variables
✅ Check variable names match exactly
```

---

#### 3. 404 on Routes (SPA)

```bash
# For React Router or client-side routing
# Add vercel.json:
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/" }
  ]
}
```

---

#### 4. API Routes Not Working

```bash
# For Next.js API routes, ensure:
✅ Files are in pages/api/ directory
✅ Export default function handler
✅ Functions are under 50MB
✅ Execution time < 10s (Hobby) or 60s (Pro)
```

---

### Getting Help

- 📖 [Vercel Documentation](https://vercel.com/docs)
- 💬 [Vercel Community Discord](https://vercel.com/discord)
- 🐛 [GitHub Issues](https://github.com/vercel/vercel/issues)
- 📧 [Support Email](mailto:support@vercel.com) (Pro plans)

---

## 📚 Resources

### Official Documentation

- [Vercel Docs](https://vercel.com/docs) - Complete platform documentation
- [Hobby Plan Details](https://vercel.com/docs/plans/hobby) - Free tier specifics
- [Git Integration](https://vercel.com/docs/git) - GitHub/GitLab/Bitbucket setup
- [Deployment Limits](https://vercel.com/docs/limits) - Resource quotas
- [Serverless Functions](https://vercel.com/docs/functions) - Backend API setup

### Tutorials

- [Deploy React App](https://vercel.com/guides/deploying-react-with-vercel) - Step-by-step React guide
- [Deploy Next.js App](https://vercel.com/guides/deploying-nextjs-with-vercel) - Next.js deployment
- [Custom Domains](https://vercel.com/docs/custom-domains) - Connect your domain
- [Environment Variables](https://vercel.com/docs/environment-variables) - Secrets management

### Community Resources

- [Vercel Examples](https://github.com/vercel/vercel/tree/main/examples) - Starter templates
- [Next.js Subreddit](https://www.reddit.com/r/nextjs/) - Community discussions
- [Dev.to Vercel Tag](https://dev.to/t/vercel) - Community tutorials

---

## 🎓 University Project Checklist

Before submitting your project, ensure:

- [ ] Code is pushed to GitHub/GitLab
- [ ] Repository is connected to Vercel
- [ ] Build succeeds without errors
- [ ] Environment variables are configured
- [ ] Production URL is accessible
- [ ] README includes deployment URL
- [ ] `.env` files are in `.gitignore`
- [ ] Custom domain configured (if required)
- [ ] HTTPS is working (automatic)
- [ ] Project documentation is updated

---

## 🚀 Quick Start Commands

```bash
# 1. Create a new React project
npx create-react-app my-university-project
cd my-university-project

# 2. Initialize Git repository
git init
git add .
git commit -m "Initial commit"

# 3. Create GitHub repository and push
git remote add origin https://github.com/yourusername/my-university-project.git
git branch -M main
git push -u origin main

# 4. Deploy to Vercel
# Visit vercel.com → Import Project → Select your repo → Deploy

# 5. Make changes and redeploy
git add .
git commit -m "Update project"
git push origin main
# Vercel automatically deploys!
```

---

## 📊 Performance Optimization Tips

### 1. Optimize Build Size

```bash
# Analyze bundle size
npm run build
npx source-map-explorer 'build/static/js/*.js'

# Reduce size:
✅ Use code splitting
✅ Lazy load components
✅ Remove unused dependencies
✅ Compress images
```

### 2. Speed Up Builds

```json
// package.json - cache dependencies
{
  "scripts": {
    "build": "react-scripts build",
    "vercel-build": "npm run build"
  }
}
```

### 3. Optimize Images

```javascript
// Use Vercel Image Optimization
import Image from 'next/image' // Next.js

<Image 
  src="/photo.jpg" 
  width={500} 
  height={300}
  alt="Optimized"
/>
```

---

## 🎉 Success Criteria

Your project is ready when:

✅ Build completes in < 5 minutes  
✅ Site loads in < 2 seconds  
✅ All routes work correctly  
✅ Environment variables load properly  
✅ No console errors  
✅ HTTPS certificate is active  
✅ Preview deployments work for branches  

---

## 📝 License & Attribution

This guide is created for educational purposes for university students deploying projects on Vercel.

**References:**
1. [Fabrikod - Vercel Benefits](https://www.fabrikod.com/vercel-what-are-the-benefits-of-hosting-with-this-technology)
2. [File2File - Vercel Overview](https://file2file.com/posts/what-is-vercel-an-overview-of-the-platform)
3. [FocusReactive - When to Use Vercel](https://focusreactive.com/when-to-host-on-vercel-and-when-not/)
4. [Vercel Official Documentation](https://vercel.com/docs)

---

**Made with ❤️ for university students | Last updated: January 2026**

```
⭐ Star this guide if it helped you deploy your project!
```
