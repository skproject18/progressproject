# Railway Deployment - Step-by-Step Guide (2025)
## Deploy Your App in 10 Minutes

---

## 🎯 What You'll Get

✅ **Live URL**: Your app accessible worldwide at `https://your-app.up.railway.app`  
✅ **PostgreSQL Database**: Fully managed and connected automatically  
✅ **Always-On**: No sleeping, instant response times  
✅ **Auto-Deploy**: Push to GitHub → Automatic deployment  
✅ **Free Trial**: $5 credit (good for 15-30 days)

---

## 📋 Prerequisites

Before starting, make sure you have:
- [x] GitHub account with your code pushed
- [x] Code is working locally (`npm run dev` works)
- [x] All changes committed and pushed to GitHub

---

## 🚀 Step-by-Step Deployment

### **Step 1: Create Railway Account** (1 minute)

1. Go to **https://railway.app**
2. Click **"Start a New Project"**
3. Click **"Sign in with GitHub"**
4. Authorize Railway to access your repositories
5. ✅ You now have **$5 free credit** (no credit card needed)

---

### **Step 2: Deploy from GitHub** (2 minutes)

1. In Railway dashboard, click **"New Project"**
2. Select **"Deploy from GitHub repo"**
3. Find and select your repository from the list
4. Railway automatically detects Node.js and starts building

**What Railway does automatically:**
```
✓ Detects package.json
✓ Runs: npm install && npm run build
✓ Starts: npm start
✓ Assigns a port automatically
```

**Wait for deployment** (2-3 minutes):
- You'll see build logs in real-time
- Status will change from "Building..." → "Deploying..." → "Active"

---

### **Step 3: Add PostgreSQL Database** (1 minute)

1. In your Railway project dashboard, click **"+ New"**
2. Select **"Database"**
3. Choose **"Add PostgreSQL"**
4. Database is created and connected automatically

**Important**: Railway automatically sets the `DATABASE_URL` environment variable for your app. You don't need to copy or paste anything.

---

### **Step 4: Configure Environment Variables** (2 minutes)

1. Click on your **web service** (not the database)
2. Go to the **"Variables"** tab
3. Click **"+ New Variable"**
4. Add these variables:

```bash
NODE_ENV=production
SESSION_SECRET=<generate-a-random-secret>
```

**How to generate SESSION_SECRET:**

**Option A - Using your terminal:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Option B - Using online generator:**
- Visit: https://generate-secret.vercel.app/32
- Copy the generated string

**Note**: `DATABASE_URL` is already set automatically by Railway when you added PostgreSQL.

---

### **Step 5: Push Database Schema** (3 minutes)

You need to create the database tables using Drizzle.

**Install Railway CLI** (one-time setup):
```bash
npm install -g @railway/cli
```

**Login to Railway:**
```bash
railway login
```
This will open your browser for authentication. Click "Authorize" and return to terminal.

**Link to your project:**
```bash
railway link
```
Select your project from the list using arrow keys and press Enter.

**Push your database schema:**
```bash
railway run npm run db:push
```

**Expected output:**
```
✓ Pulling schema from database...
✓ Pushing schema to database...
✓ Changes applied successfully
```

---

### **Step 6: Generate Public URL** (1 minute)

1. In Railway dashboard, click on your **web service**
2. Go to **"Settings"** tab
3. Scroll down to **"Networking"** section
4. Click **"Generate Domain"**
5. Copy your URL: `https://your-app-xxxxx.up.railway.app`

**Your app is now live!** 🎉

---

### **Step 7: Test Your Application** (2 minutes)

1. **Open your Railway URL** in a browser
2. **Sign up** with a test account:
   - Email: `demo@example.com`
   - Password: `demo1234`
3. **Test all features**:
   - Select goals
   - Mark goals as complete
   - View dashboard and analytics
   - Test social features

✅ **Everything should work perfectly!**

---

## 📊 Monitor Your Usage

### Check Remaining Credit

1. Go to Railway dashboard
2. Click **"Account Settings"** (your profile icon)
3. Click **"Usage"** tab
4. View remaining trial credit

**Typical costs for your app:**
- Daily: ~$0.15 - $0.30
- $5 credit lasts: 15-30 days
- Perfect for presentations/demos

### Set Up Usage Alerts (Recommended)

1. In Account Settings → **"Notifications"**
2. Enable **"Usage alerts"**
3. You'll get notified at 75% usage

---

## 🔧 Troubleshooting

### ❌ **Build Fails**

**Error**: `npm install failed` or `Module not found`

**Solution:**
```bash
# Test locally first
npm install
npm run build
npm start

# If it works, push to GitHub
git add .
git commit -m "Fix build issues"
git push
```
Railway will automatically redeploy.

---

### ❌ **App Shows 502 Bad Gateway**

**Cause**: App not binding to correct port or host

**Solution**: Verify `server/index.ts` has:
```typescript
const port = process.env.PORT || 5000;
app.listen(port, '0.0.0.0', () => {
  console.log(`Server running on port ${port}`);
});
```

**Important**: 
- Use `process.env.PORT` (Railway sets this automatically)
- Use `0.0.0.0` as host (not `localhost`)

---

### ❌ **Database Connection Error**

**Error**: `ECONNREFUSED` or `Connection timeout`

**Check these:**

1. **Verify DATABASE_URL exists:**
   - Railway Dashboard → Web Service → Variables
   - Make sure `DATABASE_URL` is listed

2. **Check database status:**
   - Railway Dashboard → PostgreSQL service
   - Status should show "Active"

3. **Push schema again:**
   ```bash
   railway run npm run db:push
   ```

---

### ❌ **Environment Variables Not Working**

**Issue**: `SESSION_SECRET` or other variables are undefined

**Solution:**
1. Go to Railway Dashboard → Web Service → Variables
2. Verify all variables are set correctly
3. After adding/changing variables, Railway auto-redeploys
4. Wait 2-3 minutes for redeployment to complete

---

## 🎓 For Your Presentation

### Demo Day Checklist

**The Day Before:**
- [ ] Test your Railway URL works
- [ ] Create a demo account: `demo@example.com` / `demo1234`
- [ ] Take screenshots as backup (in case of internet issues)
- [ ] Verify all features work end-to-end

**1 Hour Before:**
- [ ] Open your URL and verify it loads
- [ ] Test login with demo account
- [ ] Check Railway status (visit status.railway.app)

**During Presentation:**
- [ ] Share URL: `https://your-app.up.railway.app`
- [ ] Login with demo account
- [ ] Demonstrate key features
- [ ] Highlight your tech stack

### Professional Talking Points

**Technical Stack:**
- "Full-stack TypeScript application deployed on Railway cloud platform"
- "PostgreSQL database with production-grade reliability"
- "Express.js backend with RESTful API architecture"
- "React frontend with modern UI/UX"
- "Automatic CI/CD pipeline via GitHub integration"

**Key Features:**
- "Secure authentication with bcrypt password hashing"
- "Type-safe database queries with Drizzle ORM"
- "Real-time progress tracking across 6 life categories"
- "Social features for friend connections and accountability"
- "Analytics dashboard with progress visualization"

---

## ⚠️ After Your Presentation

### Option 1: Delete Project (Recommended)

**When**: After final grading/presentation is done

**How**:
1. Railway Dashboard → Your Project
2. Go to **"Settings"** tab
3. Scroll to bottom → Click **"Delete Project"**
4. Type project name to confirm
5. Click **"Delete"**

**This stops all usage immediately** - no future charges.

---

### Option 2: Keep for Portfolio

If you want to keep your app running:

1. **Monitor usage regularly** (check weekly)
2. **Before $5 credit runs out:**
   - Add a payment method (becomes ~$5-10/month)
   - Or migrate to Render.com for free (see `RENDER_DEPLOYMENT.md`)
   - Or delete the project

---

### Option 3: Export Your Data First

**Before deleting**, save your work:

1. **Export database** (optional):
   ```bash
   railway connect Postgres
   ```
   Then:
   ```sql
   \copy users TO 'users.csv' CSV HEADER;
   \copy goals TO 'goals.csv' CSV HEADER;
   ```

2. **Take screenshots** of your app for portfolio

3. **Code is already on GitHub** ✓

---

## 🔄 Automatic Deployments

After initial setup, every time you push to GitHub:

```bash
git add .
git commit -m "Add new feature"
git push
```

**Railway automatically:**
1. Detects the push
2. Builds your app
3. Deploys the new version
4. Updates your live URL (no downtime)

**Deployment time**: 2-3 minutes

---

## 📱 Useful Railway CLI Commands

```bash
# View real-time logs
railway logs

# Connect to your production database
railway connect Postgres

# Check environment variables
railway variables

# Open project in browser
railway open

# Manual deploy (if needed)
railway up

# Link a different project
railway link
```

---

## 💰 Cost Comparison

| Platform | Free Tier | PostgreSQL | Always-On | WebSockets |
|----------|-----------|------------|-----------|------------|
| **Railway** | $5 credit | ✅ Included | ✅ Yes | ✅ Yes |
| Render | Free forever | ✅ Free | ❌ Sleeps | ✅ Yes |
| Vercel | Free | ❌ No | ⚠️ Serverless | ❌ Limited |
| Heroku | $7/month | $9/month extra | ✅ Yes | ✅ Yes |

**Why Railway for Demos:**
- ✅ No sleeping (instant response for demo)
- ✅ Best performance
- ✅ Professional platform
- ✅ Easy setup
- ✅ Great for presentations

---

## 🎯 Quick Summary

### What You Did:
1. ✅ Created Railway account ($5 free credit)
2. ✅ Deployed from GitHub (auto-detected Node.js)
3. ✅ Added PostgreSQL database (auto-connected)
4. ✅ Set environment variables (NODE_ENV, SESSION_SECRET)
5. ✅ Pushed database schema (railway run npm run db:push)
6. ✅ Generated public URL (https://your-app.up.railway.app)
7. ✅ Tested application (all features working)

### What You Have:
- **Live App**: Accessible worldwide 24/7
- **Production Database**: PostgreSQL with automatic backups
- **Auto-Deploy**: Push to GitHub = automatic deployment
- **Professional Platform**: Production-grade infrastructure

### Remember:
- **Monitor usage**: Check remaining credit weekly
- **Delete after presentation**: Avoid charges (or migrate to free platform)
- **Keep code on GitHub**: Your work is safe

---

## 🆘 Need Help?

### Resources:
- **Railway Docs**: https://docs.railway.com
- **Railway Discord**: https://discord.gg/railway
- **Your Deployment Guide**: `RAILWAY_DEPLOYMENT.md` (detailed version)

### Common Questions:

**Q: Will I be charged?**  
A: Not unless you exceed the $5 credit. Delete project before that happens.

**Q: How long will $5 last?**  
A: 15-30 days with your app. Perfect for presentations.

**Q: Can I use this for my portfolio?**  
A: Yes! Keep it on Railway ($5-10/month) or migrate to Render (free).

**Q: Is this production-ready?**  
A: Absolutely! Railway is used by real companies worldwide.

**Q: What if I run out of credit during my demo?**  
A: Very unlikely. $5 lasts weeks. But have screenshots as backup.

---

## ✅ Final Checklist

Before your presentation:
- [ ] Railway URL works and loads quickly
- [ ] Demo account created and tested
- [ ] All features working (auth, goals, analytics, social)
- [ ] Screenshots taken as backup
- [ ] Talking points prepared

After your presentation:
- [ ] Project deleted (or usage monitored)
- [ ] Data exported if needed
- [ ] Code safely on GitHub

---

**🎉 Congratulations! Your app is deployed and ready for demo!**

Railway provides professional, always-on hosting perfect for presentations and demos. No sleeping, fast performance, and automatic deployments make it ideal for showcasing your work.

**Good luck with your presentation! 🚀**
