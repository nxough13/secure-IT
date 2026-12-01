
<div align="center">

<pre>
███████╗███████╗ ██████╗██╗   ██╗██████╗ ███████╗    ██╗████████╗
██╔════╝██╔════╝██╔════╝██║   ██║██╔══██╗██╔════╝    ██║╚══██╔══╝
███████╗█████╗  ██║     ██║   ██║██████╔╝█████╗      ██║   ██║   
╚════██║██╔══╝  ██║     ██║   ██║██╔══██╗██╔══╝      ██║   ██║   
███████║███████╗╚██████╗╚██████╔╝██║  ██║███████╗    ██║   ██║   
╚══════╝╚══════╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝    ╚═╝   ╚═╝  
</pre>

**A gamified cybersecurity awareness platform for students.**  
Learn to spot real threats through guided simulations, hands-on challenges, and instant feedback.

![Python](https://img.shields.io/badge/Python-3.11-3d7a3d?style=for-the-badge&logo=python&logoColor=white&labelColor=0d0d0d)
![Flask](https://img.shields.io/badge/Flask-3.1-3d7a3d?style=for-the-badge&logo=flask&logoColor=white&labelColor=0d0d0d)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-3d7a3d?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=0d0d0d)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-3d7a3d?style=for-the-badge&logo=tailwindcss&logoColor=white&labelColor=0d0d0d)
[![Render](https://img.shields.io/badge/Deployed_on-Render-3d7a3d?style=for-the-badge&logo=render&logoColor=white&labelColor=0d0d0d)](https://secure-it.onrender.com)

</div>

---

## `>` What It Is

**Secure-IT** is a web-based cybersecurity awareness platform built for students. It covers **10 attack modules** across four threat categories — each with an informational page, a guided easy simulation, a realistic hard simulation, and a knowledge quiz.

Users earn **points, badges, and certificates** as they progress. A **leaderboard** ranks all users by total score. Admins have a separate dashboard for managing content, users, quiz questions, and viewing platform analytics.

---

## `>` Attack Modules

| # | Module | Category |
|---|--------|----------|
| 01 | Phishing — Fake Email | Social-Based |
| 02 | Phishing — Fake Website | Social-Based |
| 03 | Social Engineering | Social-Based |
| 04 | Keylogger | Malware-Based |
| 05 | Ransomware | Malware-Based |
| 06 | Spyware | Malware-Based |
| 07 | Adware / Malvertising | Malware-Based |
| 08 | Man-in-the-Middle (MITM) | Network-Based |
| 09 | Evil Twin / Rogue WiFi | Network-Based |
| 10 | SQL Injection | Injection-Based |

Each module follows a locked sequential flow:

```
Informational Page  →  Easy Simulation  →  Hard Simulation  →  Quiz  →  Next Module Unlocked
```

---

## `>` Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, Gunicorn |
| Database | MongoDB Atlas, PyMongo |
| Auth | Firebase Authentication |
| Storage | Cloudinary (profile photos) |
| Email | Mailtrap SMTP |
| Frontend | Jinja2 Templates, Tailwind CSS |
| Deployment | Render |

---

## `>` Features

- 🎮 **Gamification** — points, levels (Rookie → Cyber Shield), badges, namecards, and certificates
- 🖥️ **Hard Simulations** — fullscreen, realistic attack scenarios with no hints or indicators
- 🏆 **Leaderboard** — global ranking by total points, updated in real time
- 👤 **User Profiles** — editable display name, profile photo, namecard gallery
- 📊 **Admin Dashboard** — manage users, quiz questions, simulations, community posts, and analytics
- 📧 **Email Verification** — Gmail-required registration with Mailtrap verification flow
- 💬 **Community Forum** — users can post, like, and comment; admins can moderate

---

## `>` Local Setup

**1. Clone and create your environment file**
```bash
git clone https://github.com/YOUR_USERNAME/secure-IT.git
cd secure-IT
cp .env.example .env
```

**2. Create and activate a virtual environment**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**3. Install dependencies**
```powershell
pip install -r backend/requirements.txt
```

**4. Seed the database** *(optional — creates demo users and collections)*
```powershell
cd backend
python seed_mongo.py
```

**5. Run the app**
```powershell
python app.py
```

App runs at `http://127.0.0.1:5000`

---

## `>` Environment Variables

Create a `.env` file at the project root. See `.env.example` for the full template.

| Variable | Description |
|---|---|
| `DB_URI` | MongoDB Atlas connection string |
| `DB_NAME` | Database name (default: `secure_it`) |
| `SECRET_KEY` | Flask session secret key |
| `NODE_ENV` | Set to `development` to enable debug mode |
| `MAILTRAP_HOST/PORT/USER/PASS` | Mailtrap SMTP credentials |
| `EMAIL_FROM` | Sender name/address for verification emails |
| `REQUIRE_EMAIL_VERIFICATION` | `true` / `false` |
| `CLOUDINARY_CLOUD_NAME/API_KEY/API_SECRET` | Cloudinary credentials |
| `FIREBASE_*` | Firebase project credentials |

---

<div align="center">

*Built as a 3rd year academic project · Deployed on Render*

🔗 https://secure-it.onrender.com

</div>
