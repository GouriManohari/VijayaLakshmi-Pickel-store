# 🚀 RAILWAY DEPLOYMENT - SUPER SIMPLE

Railway is easier than Render. This guide takes **7 minutes**.

---

## PART 1: Create MongoDB Database (2 minutes)

**Go to:** https://www.mongodb.com/cloud/atlas

1. Sign up / Log in
2. Create Project → Create Database
3. Choose FREE M0
4. Create Cluster (wait 1-2 min)
5. Network Access → Allow from anywhere
6. Database Access → Create user:
   - Username: `gouri`
   - Password: `Pickle@2026`

7. Click Databases → Your Cluster → Connect → Copy connection string

**Your string will look like:**
```
mongodb+srv://gouri:Pickle@2026@cluster.mongodb.net/vijayalakshmi?retryWrites=true&w=majority
```

✅ **SAVE THIS** - You need it in 3 minutes

---

## PART 2: Deploy Backend to Railway (5 minutes)

**Go to:** https://railway.app

### Step 1: Create Account
- Sign up with GitHub (click "GitHub" button)
- Authorize access

### Step 2: Create New Project
- Click "New Project"
- Click "Deploy from GitHub repo"

### Step 3: Select Repository
- Find your repository in the list
- It should show: `VijayaLakshmi-Pickel-store`
- Click it to select

### Step 4: Configure Deployment
Railway will auto-detect Node.js and deploy

You'll see it deploying... this takes 1-2 minutes

### Step 5: Add Environment Variables
- In Railway, click your project
- Click "Variables" tab
- Add these:

```
MONGODB_URI = mongodb+srv://gouri:Pickle@2026@cluster.mongodb.net/vijayalakshmi?retryWrites=true&w=majority

JWT_SECRET = vijaya-lakshmi-pickle-store-secret-key-2026

NODE_ENV = production

PORT = 5000
```

### Step 6: Get Your Backend URL
- In Railway, look for the "Service URL" or "Public URL"
- Copy it (looks like: `https://your-service.railway.app`)
- ✅ **SAVE THIS** - You need it in 2 minutes

---

## PART 3: Configure Vercel (2 minutes)

**Go to:** https://vercel.com/dashboard

1. Find project `vijayalakshmi-ten`
2. Click "Settings" → "Environment Variables"
3. Add new variable:
   - **Key:** `VITE_API_URL`
   - **Value:** `https://your-railway-url.railway.app` (use YOUR actual URL from Step 2)
   - Click "Add"

4. Go to "Deployments" tab
5. Find latest deployment → Click "..." → "Redeploy"
6. Wait 2 minutes

---

## ✅ DONE!

Visit: https://vijayalakshmi-ten.vercel.app

You should see:
- ✓ Products loaded
- ✓ No blank page
- ✓ Full working site

---

## 🆘 If It Doesn't Work

**Check this:**
1. Backend URL is correct in Vercel env vars
2. Railway shows "Running" status (green checkmark)
3. MongoDB connection string is correct
4. Wait 5 minutes - Railway free tier can be slow

**Test backend directly:**
- Visit: `https://your-railway-url.railway.app/api/products`
- Should show JSON data
- If blank, backend not running

---

## 📋 CHECKLIST

- [ ] MongoDB Atlas account created
- [ ] Database cluster initialized  
- [ ] Database user created
- [ ] MongoDB connection string copied
- [ ] Railway account created
- [ ] Repository deployed to Railway
- [ ] Environment variables added to Railway
- [ ] Railway showing "Running" (green)
- [ ] Backend URL copied
- [ ] VITE_API_URL added to Vercel
- [ ] Vercel redeployed
- [ ] Frontend shows products

**Check all? Then you're DONE!** 🎉

