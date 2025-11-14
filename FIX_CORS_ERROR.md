# Fix CORS Error

## ❌ Error

```
Access to fetch at 'https://owllike-thatcher-unevanescently.ngrok-free.dev/generate-content' 
from origin 'http://localhost:5173' has been blocked by CORS policy: 
No 'Access-Control-Allow-Origin' header is present
```

## ✅ Solution

The backend CORS configuration needs to include `http://localhost:5173` (your Vite dev server).

### Step 1: Update .env File

I've already updated your `.env` file to include:
```
CORS_ORIGINS=http://localhost:5173,https://fb3e42e1-0500-492b-866c-85dfdb0eac5d-00-1sxxx6ka2rho2.spock.replit.dev,https://owllike-thatcher-unevanescently.ngrok-free.dev
```

### Step 2: Restart Backend

**IMPORTANT:** You must restart the backend for CORS changes to take effect!

1. Find the terminal where backend is running
2. Press `Ctrl+C` to stop it
3. Restart it:
   ```bash
   cd /Users/sanmeshbajpeyee/Downloads/kali-linux-2025/pool/main/c/capstone
   python -m uvicorn main:app --host 0.0.0.0 --port 8000
   ```

### Step 3: Verify

After restarting, test in browser console:
```javascript
fetch('https://owllike-thatcher-unevanescently.ngrok-free.dev/health')
  .then(r => r.json())
  .then(data => console.log('✅ CORS fixed!', data))
  .catch(err => console.error('❌ Still broken:', err));
```

---

## 🔍 Quick Check

To verify CORS is updated:
```bash
grep CORS_ORIGINS .env
```

Should show:
```
CORS_ORIGINS=http://localhost:5173,https://fb3e42e1-0500-492b-866c-85dfdb0eac5d-00-1sxxx6ka2rho2.spock.replit.dev,https://owllike-thatcher-unevanescently.ngrok-free.dev
```

---

## ⚠️ Important

**CORS changes only take effect after restarting the backend!**

The `.env` file has been updated, but you must restart the backend server.

---

**Restart your backend now and the CORS error will be fixed!** 🚀








