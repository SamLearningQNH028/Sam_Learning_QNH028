# 🔥 SAM Learning

**Sankalpa · Abhyasa · Medha**

> AI-first EdTech platform for Indian college students.  
> One dashboard. Every course. Your personal AI mentor.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏠 **Bento Dashboard** | Live charts, streak tracker, today's plan, Medha AI insights |
| 📚 **Course Tracker** | Track Coursera, Udemy, NPTEL, YouTube, College LMS |
| 🤖 **SAM Mentor Chat** | AI chat with daily plan, crash plans, weak-topic advice |
| 📝 **Notes + AI** | Upload notes → instant summaries, quizzes, flashcards |
| 🃏 **Flashcard System** | 3D flip cards with spaced repetition (Hard/Okay/Easy) |
| 🎯 **Quiz Runner** | MCQ quiz with countdown timer, explanations, scoring |
| 📅 **Weekly Planner** | AI-generated timetable with focus session timer |
| 📊 **Analytics** | Heatmap, trend charts, time distribution, course rings |
| 🏆 **Leaderboard** | Peer rankings, badges, weekly challenges |
| ⚡ **Automations** | Webhook triggers for Make, Zapier, n8n |
| 👨‍👩‍👧 **Parent Portal** | Safe, limited view for guardians |

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/sam-learning.git
cd sam-learning

# 2. Install dependencies
npm install

# 3. Run locally
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 🛠️ Tech Stack

- **Frontend**: Next.js 14 (App Router) + TypeScript + Tailwind CSS
- **Charts**: Recharts
- **Fonts**: Clash Display + Plus Jakarta Sans
- **AI Layer**: Abstracted `callAI()` — swap Claude / GPT-4o / Gemini freely
- **Automations**: Outgoing webhooks → Make / Zapier / n8n
- **Deployment**: Vercel (recommended)

---

## 📁 Project Structure

```
sam-learning/
├── app/
│   ├── layout.tsx        # Root layout + metadata
│   ├── page.tsx          # Entry point
│   └── globals.css       # Global styles
├── components/
│   └── SAMApp.jsx        # Full application (all pages)
├── public/               # Static assets
├── tailwind.config.ts
├── next.config.js
└── README.md
```

---

## 🌐 Deploy on Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. Push to GitHub
2. Go to [vercel.com](https://vercel.com) → Import repository
3. Click **Deploy** — done in 60 seconds!

---

## 🎨 Design System

| Token | Value |
|---|---|
| Primary (SAM Orange) | `#E8580A` |
| Navy | `#1A2E50` |
| Background | `#F4F2EF` |
| Display Font | Clash Display |
| Body Font | Plus Jakarta Sans |

---

## 📖 The SAM Philosophy

- **Sankalpa (S)** — Set clear goals that anchor your entire plan
- **Abhyasa (A)** — Build consistent daily practice habits  
- **Medha (M)** — Let AI analyze your data and adapt your path

---

Built with ❤️ for Indian engineering students
