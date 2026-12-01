# 🔧 FIX: MongoDB Connection Error on Railway

## ❌ Current Error

```
MongoDB connection error: querySrv ENOTFOUND _mongodb._tcp.cluster.mongodb.net
```

**Problem:** `MONGODB_URI` is set to a placeholder, not your real connection string.

---

## ✅ SOLUTION: 3 Steps (10 minutes)

### **STEP 1️⃣: Get Your Real MongoDB Connection String** (5 min)

**Go to MongoDB Atlas:**
1. Visit: https://cloud.mongodb.com
2. Login with your account
3. Click your project (or create one if needed)
4. Click **Databases** (left sidebar)
5. Find your cluster (e.g., "Cluster0" or "VijayaLakshmi")
6. Click the **Connect** button (green button)
7. Select **Connect your application**
8. Choose **Driver: Node.js** (should be default)
9. Choose **Version: 5.0 or later**
10. **Copy the connection string**

**It looks like:**
```
mongodb+srv://gouri:Pickle@2026@cluster0.a1b2c3d.mongodb.net/vijaya-lakshmi?retryWrites=true&w=majority
```

**Important Notes:**
- ✅ Make sure username is correct (should be `gouri`)
- ✅ Make sure password is correct (should be `Pickle@2026`)
- ✅ The placeholder says `<password>` and `<username>` - replace these with actual values
- ✅ Replace `myFirstDatabase` with actual database name (probably `vijaya-lakshmi`)

---

### **STEP 2️⃣: Allow Network Access in MongoDB Atlas** (2 min)

**Still in MongoDB Atlas:**
1. Click **Network Access** (left sidebar)
2. Click **+ Add IP Address** button (top right)
3. A popup will appear
4. In the **IP Address** field, enter: `0.0.0.0/0`
   - (This means "allow from anywhere" - needed for Railway)
5. Click the **Comment** field and type: `Railway deployment`
6. Click **Confirm** (green button)

**Wait 1-2 minutes** for MongoDB to update network rules.

---

### **STEP 3️⃣: Set MONGODB_URI on Railway** (3 min)

**Go to Railway:**
1. Visit: https://railway.app/dashboard
2. Click your project: `VijayaLakshmi-Pickel-store`
3. Click the backend service: `vijaya-lakshmi-backend`
4. Click **Variables** tab (left sidebar)
5. Find the `MONGODB_URI` variable
6. Click the **edit icon** (pencil/pen icon) next to it
7. **Clear the entire field** (delete the placeholder text)
8. **Paste your real connection string** (from Step 1)
9. Click **Save** or **Update**

**Example of correct format:**
```
mongodb+srv://gouri:Pickle@2026@cluster0.a1b2c3d.mongodb.net/vijaya-lakshmi?retryWrites=true&w=majority
```

**Double-check:**
- ✅ Starts with `mongodb+srv://`
- ✅ Has your username
- ✅ Has your password
- ✅ Has your cluster name (the xxxxx part)
- ✅ Has your database name at the end
- ✅ NOT a placeholder URL

---

## 🔄 What Happens Next

**Railway will automatically redeploy** when you save the variable.

**Wait 2-3 minutes**, then:

**Test the backend:**
```
Visit: https://vijaya-lakshmi-backend-production-8f18cb8b.up.railway.app/api/products
```

**You should see:**
```json
[
  { "_id": "...", "name": "Product name", "price": 299 },
  { "_id": "...", "name": "Another product", "price": 399 },
  ...
]
```

**If you see products = ✅ Backend is working!**

---

## 🆘 Troubleshooting

### **If you still see "502 error":**
- Wait another 30 seconds (Railway takes time to restart)
- Refresh the page
- Check the Railway logs (Deployments tab → click "View Logs")

### **If you see "Connection refused":**
- Check MongoDB network access is set to `0.0.0.0/0`
- Check the connection string has your actual cluster name
- Make sure password doesn't have special characters that need escaping

### **If you see "Authentication failed":**
- Check username is correct (usually `gouri`)
- Check password is correct (should be `Pickle@2026`)
- If you recently changed password in Atlas, update it here too

### **If connection string looks wrong:**
- Go back to MongoDB Atlas
- Get a fresh copy (don't manually edit it)
- Make sure you're copying from "Connect your application", not other sections

---

## 📋 Checklist

- [ ] Logged into MongoDB Atlas (https://cloud.mongodb.com)
- [ ] Found your cluster
- [ ] Clicked "Connect" → "Connect your application"
- [ ] Copied the full connection string
- [ ] Set Network Access to `0.0.0.0/0`
- [ ] Went to Railway Variables tab
- [ ] Updated `MONGODB_URI` with real connection string
- [ ] Clicked Save/Update
- [ ] Waited 2-3 minutes for Railway to redeploy
- [ ] Tested /api/products URL
- [ ] Saw products JSON (success!)

---

## ✅ Once Backend Works

**Next steps to get full app live:**
1. ✅ Backend working at Railway URL
2. → Set `VITE_API_URL` on Vercel to your Railway URL
3. → Redeploy Vercel frontend
4. → Test full app at https://vijayalakshmi-ten.vercel.app

---

## 🎯 Ready? Start Now!

1. **Go to:** https://cloud.mongodb.com
2. **Copy your connection string**
3. **Allow 0.0.0.0/0 network access**
4. **Update Railway variable**
5. **Wait 2-3 minutes**
6. **Test the URL**

**Reply here when:**
- ✅ You've set the connection string on Railway
- ✅ You can see products at the /api/products URL

Then I'll help you connect it to Vercel! 🚀
