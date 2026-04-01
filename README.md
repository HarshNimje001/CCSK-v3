# CCSK v3 — CaseComSolverKing
### Decision Intelligence Platform for MBA Case Competitions

![CCSK Banner](https://img.shields.io/badge/CCSK-v3.0-c8432a?style=for-the-badge&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-Single%20File-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![No Backend](https://img.shields.io/badge/Backend-None%20Required-blue?style=for-the-badge)

---

## 🚀 Live Demo

> Simply open `index.html` in any modern browser. No server, no installation, no dependencies to install.

Or deploy instantly on:
- **GitHub Pages** — push to repo, enable Pages → done
- **Netlify** — drag & drop the `index.html` file
- **Vercel** — connect repo, auto-deploys

---

## ✨ Features

### 🧠 Decision Intelligence Engine
- **7-phase consulting logic** — Intake → Diagnose → Framework → Analysis → Hypothesis Testing → Decision Tree → Recommendation
- **20+ consulting frameworks** — Porter's Five Forces, BCG, Ansoff, McKinsey 7-S, MECE, Value Chain, PESTLE, SWOT+TOWS, Profit Tree, JTBD, DuPont, Market Entry, Kotter 8-Step, and more
- **Interactive Decision Trees** — SVG-rendered nodes with hover effects, probability branches, Expected Monetary Value (EMV)
- **Hypothesis Tracker** — Confirmed / Rejected / Testing with sensitivity bars
- **Assumption Table** — Impact + sensitivity scoring
- **Structured JSON output** — downloadable machine-readable analysis

### 🤖 Bring Your Own AI (BYOK)
- Connect **Claude** (Opus 4.5 / Sonnet 4.5 / Haiku 4.5)
- Connect **OpenAI GPT** (GPT-4o / GPT-4 Turbo / o1-preview)
- Keys stored **only in browser memory** — never transmitted to any server
- Switch between providers mid-session

### 📄 File Intelligence
- **PDF upload & auto-extraction** — multi-page PDF text extraction via PDF.js
- **Drag & drop** interface
- TXT file support
- Character count live preview

### 🎨 Design & UX
- **Apple.com-inspired** typography (Playfair Display + Inter + JetBrains Mono)
- **3D tilt effects** on hero card and framework cards (real-time mouse tracking)
- **Dark / Light theme toggle** with smooth full-site transition
- **Custom animated cursor** with ring expansion on hover
- **First-time user onboarding tour** — auto-launches, spotlight-guided
- Scroll-reveal animations
- Vertical page dot navigation
- Fully responsive (mobile, tablet, desktop)

### 💳 Pricing & Payments
- **3 plans**: Personal (Free), Education (₹199/mo), Organization (₹399/mo)
- **Full payment checkout**: UPI, Credit/Debit Cards, Net Banking, Wallets, EMI, QR Code
- GST calculation, order summary, success screen
- Token quota visualization

### 🏢 For Organizations
- White-label branding info
- LMS integration (Moodle, Canvas, Blackboard)
- SSO / SAML support
- Team dashboard overview
- Custom framework library

---

## 📁 File Structure

```
ccsk-v3/
├── index.html          ← Complete single-file app (all CSS + JS inline)
├── README.md           ← This file
├── LICENSE             ← MIT License
├── .gitignore          ← Standard web gitignore
└── docs/
    ├── SETUP.md        ← Deployment guide
    └── API_GUIDE.md    ← How to get API keys
```

---

## 🔧 Setup & Deployment

### Option 1 — Open Locally (Instant)
```bash
# Just double-click index.html
# OR serve locally:
npx serve .
# OR:
python3 -m http.server 8080
```

### Option 2 — GitHub Pages
```bash
git clone https://github.com/YOUR_USERNAME/ccsk-v3.git
cd ccsk-v3
git add .
git commit -m "Initial deployment"
git push origin main
# Then: GitHub repo → Settings → Pages → Source: main branch → /root
```

### Option 3 — Netlify (Drag & Drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag the entire `ccsk-v3` folder onto the deploy area
3. Done — live URL in seconds

### Option 4 — Vercel
```bash
npm i -g vercel
cd ccsk-v3
vercel
```

---

## 🔑 Getting Your API Key

### Claude (Anthropic)
1. Visit [console.anthropic.com](https://console.anthropic.com)
2. Sign up / Log in
3. Go to **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-api03-…`)
5. Paste into CCSK → Connect Claude

### OpenAI
1. Visit [platform.openai.com](https://platform.openai.com)
2. Sign up / Log in
3. Go to **API Keys** → **Create new secret key**
4. Copy the key (starts with `sk-…`)
5. Paste into CCSK → Connect GPT

> ⚠️ Your API key is **never stored** anywhere. It lives only in your browser's memory for the current session.

---

## 💰 Pricing Plans

| Plan | Price | Tokens | Best For |
|------|-------|--------|----------|
| **Personal** | Free | BYOK (unlimited) | Individual students |
| **Education** | ₹199/month | 299 managed tokens | Students & educators |
| **Organization** | ₹399/seat/month | 499 managed tokens | Institutions & teams |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Pure HTML5 + CSS3 + Vanilla JS |
| PDF Parsing | PDF.js (Cloudflare CDN) |
| AI Integration | Anthropic API + OpenAI API (direct browser fetch) |
| Fonts | Google Fonts (Playfair Display, Inter, JetBrains Mono) |
| Charts/Trees | Custom SVG rendering |
| Deployment | Any static host |
| Backend | **None required** |

---

## 🤝 Contributing

Pull requests welcome! Areas for contribution:
- Additional consulting frameworks
- New output visualizations
- Mobile UX improvements
- Accessibility (a11y) enhancements
- Localization (Hindi, regional languages)

---

## 📜 License

MIT License — free to use, modify, and distribute.

---

## 👨‍🎓 About

Built for the **PGDM 2025–27 IGNITE! Cohort**.  
Designed to be the last case analysis tool you'll ever need.

> *"The best case analysis isn't the most comprehensive — it's the one that makes the panel rethink what they thought they already knew."*
> — CCSK Design Philosophy

---

**⭐ Star this repo if CCSK helped you win a case competition!**
