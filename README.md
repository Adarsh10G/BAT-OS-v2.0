# 🦇 BAT-OS v2.0 — Gamified Task Manager

<div align="center">

![BAT-OS Banner](https://wallpaperaccess.com/full/1512415.jpg)

**A Batman-themed productivity app with real authentication, cloud sync, XP leveling, and achievements.**

[![Live Demo](https://img.shields.io/badge/🔗_Live_Demo-tasktrakcerbat.netlify.app-facc15?style=for-the-badge&labelColor=0a0a0a)](https://tasktrakcerbat.netlify.app)
[![GitHub](https://img.shields.io/badge/GitHub-BAT--OS--v2.0-white?style=for-the-badge&logo=github&labelColor=0a0a0a)](https://github.com/Adarsh10G/BAT-OS-v2.0)
[![Firebase](https://img.shields.io/badge/Firebase-Powered-orange?style=for-the-badge&logo=firebase&labelColor=0a0a0a)](https://firebase.google.com)
[![Netlify](https://img.shields.io/badge/Deployed-Netlify-00C7B7?style=for-the-badge&logo=netlify&labelColor=0a0a0a)](https://tasktrakcerbat.netlify.app)

</div>

---

## 🎯 About The Project

BAT-OS is a **gamified task management application** built with a Batman theme. It turns boring to-do lists into an engaging mission-based system where completing tasks earns XP, unlocks achievements, and levels you up through Gotham's ranks — from *Street Vigilante* all the way to *Gotham's Legend*.

The app features **real Firebase authentication**, **Firestore cloud sync**, and works across all your devices in real time.

---

## 🔴 Live Demo

👉 **[https://tasktrakcerbat.netlify.app](https://tasktrakcerbat.netlify.app)**

> Try it out — sign up with Google or Email, add some missions, and watch yourself level up!

---

## ✨ Features

### 🔐 Authentication
- Email & Password sign up / login
- Google OAuth one-click sign in
- Persistent sessions (stay logged in across page refreshes)
- Guest mode with localStorage fallback (no login required to try)

### ☁️ Real-time Cloud Sync
- Tasks saved to **Firestore** — accessible from any device
- Real-time `onSnapshot` listener — changes sync instantly
- Each user has isolated data (subcollection per UID)

### 🎮 Gamification System
- **+35 XP** per completed task
- **Level up** system with animated overlay
- **5 Rank tiers** — Street Vigilante → Gotham's Legend
- **Circular XP ring** with smooth animation

### 🏆 Achievements (8 Badges)
| Badge | Condition |
|-------|-----------|
| 🦇 First Mission | Complete your first task |
| ⚡ Rapid Response | Complete 5 tasks |
| 🏆 Dark Knight | Complete 10 tasks |
| 🌙 Gotham Guardian | Reach Level 3 |
| 💎 Justice Leader | Reach Level 5 |
| 🔥 On Fire | Maintain a 3-day streak |
| ⚔️ Risk Taker | Complete 5 high-priority tasks |
| 💰 XP Grinder | Earn 500 total XP |

### 📊 Analytics Dashboard
- **Activity Heatmap** — 42-day GitHub-style contribution grid
- **Day Streak** counter
- **Mission Efficiency** percentage with progress bar
- **Today's Targets** panel

### 🎯 Task Management
- Priority levels — 🔴 High / 🟡 Medium / 🟢 Low
- Categories — General, Combat, Intel, Tech, Health
- Live search across all tasks
- Filter by All / Active / Cleared / High Priority
- Task creation date tracking

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| **Vanilla JavaScript (ES6+)** | Core app logic, DOM manipulation |
| **Firebase Authentication** | Email/Password + Google OAuth |
| **Cloud Firestore** | Real-time NoSQL database |
| **Tailwind CSS (CDN)** | Utility-first styling |
| **HTML5 / CSS3** | Structure, animations, glassmorphism UI |
| **Netlify** | Deployment & hosting |

---

## 🚀 Getting Started

### Prerequisites
- A modern browser (Chrome, Firefox, Edge)
- No installation required — it's a single HTML file!

### Run Locally

```bash
# Clone the repo
git clone https://github.com/Adarsh10G/BAT-OS-v2.0.git

# Open with VS Code Live Server
# Right click index.html → Open with Live Server
```

> ⚠️ Open via **Live Server** or a local server — not by double-clicking the file. Google OAuth requires an HTTP origin, not `file://`.

---

## 🔥 Firebase Setup (if forking)

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Authentication** → Email/Password + Google
3. Create a **Firestore Database** (start in test mode)
4. Replace the `firebaseConfig` object in `index.html` with your own config
5. Add your domain to **Authorized Domains** in Firebase Auth settings

### Firestore Security Rules (recommended for production)
```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      match /tasks/{taskId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

---

## 📁 Project Structure

```
BAT-OS-v2.0/
│
├── index.html          # Entire app (HTML + CSS + JS)
└── README.md           # You are here
```

---

## 🗺️ Roadmap

- [ ] Drag & drop task reordering
- [ ] Due dates & reminders
- [ ] Dark / Light mode toggle
- [ ] Export tasks as PDF
- [ ] AI-powered task suggestions
- [ ] Mobile app (React Native)

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👨‍💻 Author

**Adarsh** — [@Adarsh10G](https://github.com/Adarsh10G)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">

**"It's not who I am underneath, but what I do that defines me."**

⭐ Star this repo if you found it useful!

</div>
