# Start Frontend - Quick Guide

## 📍 Current Location

You're in: `/Users/sanmeshbajpeyee/Downloads/kali-linux-2025/pool/main/c/capstone`

## 🚀 Start Frontend

### Step 1: Navigate to Client Directory

```bash
cd /Users/sanmeshbajpeyee/Downloads/kali-linux-2025/pool/main/c/capstone/client
```

**Or from current directory:**
```bash
cd client
```

### Step 2: Install Dependencies

```bash
npm install
```

This will install all required packages (React, TypeScript, Tailwind, etc.)

### Step 3: Start Development Server

```bash
npm run dev
```

The app will start on `http://localhost:5173` (or another port if 5173 is busy)

---

## ✅ Quick Commands (All in One)

```bash
cd /Users/sanmeshbajpeyee/Downloads/kali-linux-2025/pool/main/c/capstone/client && npm install && npm run dev
```

---

## 🐛 Troubleshooting

### Issue: "cd: no such file or directory: client"

**Fix:** Use the full path:
```bash
cd /Users/sanmeshbajpeyee/Downloads/kali-linux-2025/pool/main/c/capstone/client
```

### Issue: "npm: command not found"

**Fix:** Install Node.js first:
- macOS: `brew install node`
- Or download from: https://nodejs.org/

### Issue: "npm install" fails

**Fix:** 
1. Check you're in the `client` directory
2. Check you have Node.js installed: `node --version`
3. Try: `npm install --legacy-peer-deps`

---

## 📋 Verify Setup

After `npm install`, you should see:
- `node_modules/` directory created
- No errors in terminal

After `npm run dev`, you should see:
- Vite dev server starting
- Local URL displayed (e.g., `http://localhost:5173`)
- No errors

---

**Use the full path to navigate to client directory!** 🚀








