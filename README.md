# 🏥 EliteMedBilling — Complete Website

AI-Powered Medical Billing Platform | Next.js + Express + MongoDB

---

## 📁 Project Structure

```
elitemedbilling/
├── frontend/          ← Next.js app (Deploy to Netlify)
│   ├── pages/         ← All website pages
│   ├── components/    ← Reusable UI components
│   ├── styles/        ← Global CSS & Tailwind
│   └── netlify.toml   ← Netlify config
│
├── backend/           ← Express API (Deploy to Render)
│   ├── routes/        ← API endpoints
│   ├── models/        ← MongoDB schemas
│   ├── middleware/    ← JWT auth
│   └── server.js      ← Main server
│
└── README.md
```

---

## 🌐 PAGES INCLUDED

| Page | URL |
|------|-----|
| Home | / |
| Services | /services |
| AI Automation | /ai-automation |
| Specialties | /specialties |
| Pricing | /pricing |
| About | /about |
| Blog | /blog |
| Testimonials | /testimonials |
| Case Studies | /case-studies |
| Careers | /careers |
| Contact | /contact |
| Admin Login | /admin/login |
| Admin Dashboard | /admin/dashboard |

---

## 🚀 STEP-BY-STEP DEPLOYMENT

### STEP 1 — Set Up MongoDB (FREE)

1. Go to **https://cloud.mongodb.com**
2. Click "Try Free" → Create account
3. Create a FREE M0 cluster
4. Click "Connect" → "Connect your application"
5. Copy the connection string (looks like):
   `mongodb+srv://user:pass@cluster0.xxxxx.mongodb.net/elitemedbilling`
6. **Save this string** — you'll need it next

---

### STEP 2 — Deploy Backend to Render (FREE)

1. Go to **https://render.com** → Sign up free
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub account
4. Upload the `/backend` folder to a new GitHub repo, OR use "Manual Deploy"
5. Settings:
   - **Name:** elitemedbilling-api
   - **Root Directory:** backend (if using mono-repo)
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
   - **Plan:** Free

6. Add Environment Variables (click "Environment"):

```
MONGODB_URI        = (paste your MongoDB connection string)
JWT_SECRET         = mySecretKey123456789ChangeThis!
ADMIN_EMAIL        = admin@elitemedbilling.com
ADMIN_PASSWORD     = Admin@123!
FRONTEND_URL       = https://your-site.netlify.app
PORT               = 5000
JWT_EXPIRES_IN     = 7d
```

7. Click **"Create Web Service"**
8. Wait 2-3 minutes for deployment
9. **Copy your API URL** (e.g., `https://elitemedbilling-api.onrender.com`)

---

### STEP 3 — Deploy Frontend to Netlify (FREE)

**Option A: Drag & Drop (Easiest — No Coding)**

1. Open the `frontend` folder on your computer
2. Edit `.env.local` file with Notepad/TextEdit:
   ```
   NEXT_PUBLIC_API_URL=https://elitemedbilling-api.onrender.com
   NEXT_PUBLIC_SITE_URL=https://your-site.netlify.app
   ```
3. Open Terminal / Command Prompt in the `frontend` folder:
   ```bash
   npm install
   npm run build
   ```
4. Go to **https://netlify.com** → Sign up free
5. Drag the `.next` folder (inside frontend) onto Netlify's deploy area
6. Done! 🎉

**Option B: GitHub Integration (Auto-deploys)**

1. Push the `frontend` folder to GitHub
2. Go to **https://netlify.com** → "Add new site" → "Import from Git"
3. Select your repo
4. Build settings:
   - **Base directory:** frontend
   - **Build command:** `npm run build`
   - **Publish directory:** frontend/.next
5. Add environment variables:
   - `NEXT_PUBLIC_API_URL` = your Render API URL
   - `NEXT_PUBLIC_SITE_URL` = your Netlify site URL
6. Click **"Deploy site"**

---

## 🔐 ADMIN ACCESS

After deployment, access the admin panel at:
`https://your-site.netlify.app/admin/login`

**Default credentials:**
- Email: `admin@elitemedbilling.com`
- Password: `Admin@123!`

⚠️ **IMPORTANT:** Change these immediately after first login!

---

## 🎛️ ADMIN PANEL FEATURES

| Feature | Description |
|---------|-------------|
| Dashboard Overview | Stats: blogs, contacts, services count |
| Blog Manager | Create, publish, delete blog posts |
| Contact Submissions | View all form submissions with details |
| Site Settings | Edit site name, phone, email |
| Testimonial Manager | Add/remove client testimonials |
| Page Content | Edit website text content |

---

## 🔧 LOCAL DEVELOPMENT

```bash
# Backend
cd backend
cp .env.example .env
# Edit .env with your MongoDB URI
npm install
npm run dev
# Runs on http://localhost:5000

# Frontend (new terminal)
cd frontend
cp .env.example .env.local
# Edit .env.local
npm install
npm run dev
# Runs on http://localhost:3000
```

---

## 📊 TECH STACK

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14, React 18, Tailwind CSS |
| Animations | Framer Motion |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Auth | JWT Tokens |
| Hosting (Frontend) | Netlify |
| Hosting (Backend) | Render |
| Images | Cloudinary (optional) |

---

## 🆘 TROUBLESHOOTING

**Site shows blank page?**
- Check that `NEXT_PUBLIC_API_URL` points to your Render URL
- Make sure Render service is running (not sleeping)

**Login not working?**
- Verify `ADMIN_EMAIL` and `ADMIN_PASSWORD` env vars on Render
- Check MongoDB connection string is correct

**Contact form not sending?**
- Verify backend is running at the API URL
- Check CORS — add your Netlify URL to `FRONTEND_URL` on Render

---

## 📞 SUPPORT

For customization help, contact: billing@elitemedbilling.com

---

*Built with ❤️ for EliteMedBilling*
