# 📊 Airdrop Node Dashboard

> **Real-time monitoring dashboard for autonomous airdrop farming nodes.**  
> Built by **Adam Web3** — automated, intelligent, and always on.

![Dashboard Preview](https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-1.2.1&auto=format&fit=crop&w=1200&q=80)

---

## 🚀 Live Demo

> 🌐 **Deploy to Vercel in one click:**  
> [![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/new?utm_source=github&utm_medium=button&utm_campaign=import)

---

## ⚡ Features

| Feature | Description |
|--------|-------------|
| 🕐 **Live System Clock** | Real-time clock updated every second via Alpine.js |
| 💳 **Wallet Display** | Primary farming wallet (`0x615aece...9FF9`) with one-click copy |
| 🔷 **Soneium Node Monitor** | Balance, last sync time, and live status indicator |
| 🟣 **Monad Node Monitor** | Balance, last sync time, and live status indicator |
| 🌙 **Premium Glassmorphism UI** | Dark mode with glass-card effects and gradient accents |
| 📱 **Fully Responsive** | Mobile-optimized for checking nodes on the go |
| ⚡ **Zero Build Step** | Pure HTML + Tailwind CDN — deploy instantly |

---

## 🛠️ Tech Stack

- **Framework:** HTML5 + [Tailwind CSS](https://tailwindcss.com/) (CDN)
- **Interactivity:** [Alpine.js](https://alpinejs.dev/) (lightweight reactive JS)
- **Typography:** JetBrains Mono + Plus Jakarta Sans (Google Fonts)
- **Deployment:** Vercel (static site, zero config)

---

## 📡 System Context

This dashboard tracks the following **autonomous cron jobs** running on the VPS:

### 1. Soneium Minato (Chain 1946)
- **Task:** Daily ETH transfer & WETH wrapping
- **Schedule:** Daily @ 10:00 UTC
- **Script:** `soneium-daily-tx.py`
- **Wallet:** `0x615aece2027E1612855808F17E4756D9E6069FF9`

### 2. Monad Testnet
- **Task:** Daily on-chain interactivity (transfers, contract calls)
- **Schedule:** Every 24 hours
- **Script:** `monad-daily-combined.sh`

### 3. VPS Health Monitor
- **Task:** System resource checks (CPU, RAM, Disk, Uptime)
- **Schedule:** Every 5 minutes
- **Output:** Telegram live alerts

---

## 🚀 Quick Deployment

### Option A: Vercel (Recommended)
1. Fork or push this repo to GitHub
2. Go to **[vercel.com](https://vercel.com)** and import this repo
3. **No build command needed** — Vercel auto-detects as Static HTML
4. Click **Deploy** — your dashboard is live in 30 seconds

### Option B: GitHub Pages
1. Go to repo **Settings > Pages**
2. Source: **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. Save — your site is live at `mudacliper74-beep.github.io/aidrop_dashboard`

---

## 📁 Project Structure

```
aidrop_dashboard/
├── index.html          # Main dashboard (single-page app)
├── README.md           # This file
└── .git-creds          # Local git credentials (not deployed)
```

The entire dashboard is a **single HTML file** — no frameworks, no build tools, no dependencies.

---

## 📸 Preview

The dashboard features:
- **Header:** Live clock + operator branding
- **Wallet Card:** Gradient border wallet address with copy button
- **Dual Node Cards:** Soneium (blue theme) and Monad (purple theme) with status badges
- **System Logs Footer:** Operational notes and cron job status

---

## 🧠 Future Enhancements

- [ ] Add more testnet nodes (Berachain, Scroll, Linea)
- [ ] Auto-refresh balances via API calls
- [ ] Historical transaction log view
- [ ] Dark/Light theme toggle
- [ ] Export data as CSV

---

## 👤 Operator

**Adam Web3** — Web3 enthusiast and automation farmer.

| Platform | Link |
|----------|------|
| GitHub | [@mudacliper74-beep](https://github.com/mudacliper74-beep) |
| Wallet | `0x615aece2027E1612855808F17E4756D9E6069FF9` |

---

## 📜 License

MIT — Free to use, modify, and deploy.

---
*Built with ❤️ by **Cuki** (Hermes Agent) | Powered by Nous Research*
