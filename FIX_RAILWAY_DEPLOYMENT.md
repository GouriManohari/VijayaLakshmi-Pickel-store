# 🔧 FIX: Railway Deployment Issues

## ✅ What Just Happened

✅ **Merged** the `postinstall` script fix
- Now `server/package.json` dependencies will auto-install
- `express` and other server packages will be found
- Server crashes from missing modules should be fixed

---

## 🎯 WHAT TO DO NOW

### **Step 1: Set Environment Variables on Railway** (2 min)

Your backend is crashing because `MONGODB_URI` and `JWT_SECRET` are missing.

**Go to Railway:**
1. Visit: https://railway.app/dashboard
2. Click your project: `VijayaLakshmi-Pickel-store`
3. Click the backend service: `vijaya-lakshmi-backend`
4. Click **Variables** tab (left sidebar)

**Add these environment variables:**

```
MONGODB_URI = mongodb+srv://gouri:Pickle@2026@vijaya-lakshmi.o53km.mongodb.net/vijaya-lakshmi?retryWrites=true&w=majority

JWT_SECRET = vijaya-lakshmi-pickle-store-secret-key-2026

NODE_ENV = production

PORT = 3000
```

**How to add them:**
1. Click **+ Add Variable**
2. Enter name (e.g., `MONGODB_URI`)
3. Enter value (paste from above)
4. Click **Add**
5. Repeat for each variable

---

### **Step 2: Redeploy Backend on Railway** (2 min)

1. Click **Deployments** tab
2. Click the **three dots (...)** on latest deployment
3. Click **Redeploy**
4. Wait 2-3 minutes for build to complete
5. Status should show: ✅ **Success** (green)

---

### **Step 3: Test Backend is Working** (1 min)

After redeploy completes:

**Visit:** https://vijaya-lakshmi-backend-production-e1bcac7a.up.railway.app/api/products

**You should see:**
```json
[
  {
    "_id": "...",
    "name": "...",
    "description": "...",
    "price": 299
  },
  ...
]
```

**If you see products = ✅ Backend is working!**

---

### **Step 4: Connect to Vercel Frontend** (2 min)

Once backend is working:

1. Go to: https://vercel.com/dashboard
2. Click project: `vijayalakshmi-ten`
3. Click **Settings** tab
4. Click **Environment Variables**
5. Add this variable:
   - **Name:** `VITE_API_URL`
   - **Value:** `https://vijaya-lakshmi-backend-production-e1bcac7a.up.railway.app`
   - **Environment:** Select all (Production, Preview, Development)
   - Click **Save**

---

### **Step 5: Redeploy Vercel Frontend** (1 min)

1. Click **Deployments** tab
2. Click **three dots (...)** on latest deployment
3. Click **Redeploy**
4. Wait 1-2 minutes for build to complete
5. Status should show: ✅ **Ready** (green)

---

### **Step 6: Test Everything Works** (1 min)

**Visit:** https://vijayalakshmi-ten.vercel.app

**You should see:**
- ✅ Homepage loads
- ✅ Click "Products" → products load from backend
- ✅ No error messages
- ✅ App is fully functional!

---

## 📋 Environment Variables Reference

| Variable | Value |
|----------|-------|
| `MONGODB_URI` | `mongodb+srv://gouri:Pickle@2026@vijaya-lakshmi.o53km.mongodb.net/vijaya-lakshmi?retryWrites=true&w=majority` |
| `JWT_SECRET` | `vijaya-lakshmi-pickle-store-secret-key-2026` |
| `NODE_ENV` | `production` |
| `PORT` | `3000` |

---

## 🔗 Important URLs

| Component | URL |
|-----------|-----|
| **Frontend** | https://vijayalakshmi-ten.vercel.app |
| **Backend** | https://vijaya-lakshmi-backend-production-e1bcac7a.up.railway.app |
| **API Test** | https://vijaya-lakshmi-backend-production-e1bcac7a.up.railway.app/api/products |
| **GitHub** | https://github.com/GouriManohari/VijayaLakshmi-Pickel-store |

---

## ✅ 6-Step Summary

1. ✅ Set env vars on Railway (2 min)
2. ✅ Redeploy Railway backend (2 min)
3. ✅ Test backend URL works (1 min)
4. ✅ Add env var to Vercel (2 min)
5. ✅ Redeploy Vercel frontend (1 min)
6. ✅ Test full app (1 min)

**Total: ~10 minutes**

---

## 🚨 Troubleshooting

**If backend still returns 502:**
- Check all 4 env variables are set correctly
- Redeploy Railway again
- Wait 30 more seconds for it to fully start
- Check server logs on Railway dashboard

**If products don't show on frontend:**
- Hard refresh browser: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- Check browser console for errors (F12)
- Make sure Vercel env var is set to correct backend URL
- Redeploy Vercel frontend

**If you see "Cannot connect to API":**
- Backend URL might be wrong
- Check it's: `https://vijaya-lakshmi-backend-production-e1bcac7a.up.railway.app`
- Not `http://` (must be `https://`)
- Redeploy Vercel after fixing

---

## 🎉 You're Almost Done!

All code is fixed and merged. Just complete these 6 steps and your app goes LIVE! 🚀

**Start with Step 1: Set environment variables on Railway**
