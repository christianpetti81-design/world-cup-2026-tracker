# 🏆 World Cup 2026 Tracker

**Interactive FIFA World Cup 2026 tracker with live scores, standings, predictions & analytics**

![License](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/status-Live-brightgreen) ![Version](https://img.shields.io/badge/version-1.0-blue)

## 🚀 Quick Start

### Download & Run Locally
1. **Clone or download** this repository
2. Open `index.html` in your browser
3. Start entering match results — everything updates live!

**No installation, no build tools, no backend required.** It's a pure HTML + CSS + JavaScript single-page app.

### Live Demo
🌐 **[Visit the live site](https://christianpetti81-design.github.io/world-cup-2026-tracker/)**

---

## ✨ Features

### 📊 Core Tracking
- **Live Scores & Groups** – Enter match results for all 72 group games; standings update instantly
- **Knockout Bracket** – Automatic progression from R32 through to the Final
- **Best Third-Place Race** – Track all 12 third-place finishers competing for 8 R32 slots
- **Path Tracer** – Pick any team and see their projected route through the knockout rounds

### 🎮 Interactive Tools
- **Prediction Mode** – Test different tournament scenarios in a separate mode; seed from actual results
- **Head-to-Head** – Historical matchups, star players, FIFA rankings, and matchup ratings
- **Team Profiles** – Full WC history, star players, current FIFA ranking, and qualification status
- **Advanced Stats** – Upsets tracker, goal-fests, clean sheets, dramatic finishes, Cinderella watches

### 🌍 Host Cities & Venues
- **16 Stadiums** across USA, Canada, and Mexico
- **City Details** – Venue capacity, roof type, surface, weather, nearby attractions, dining tips
- **Interactive Map** – Click pins to see match schedule, fun facts, and travel tips
- **Grid View** – Browse all venues with one-click selection

### 🎭 Special Features
- **Messi Tribute** – Commemorates his 16th World Cup goal (tied with Klose for all-time)
- **Tournament Stats** – Goals per game, upsets, biggest wins, clean sheets, sharpest attacks
- **Share Cards** – Generate PNG stats cards for social media
- **Dark/Light Theme** – Persistent preference
- **Responsive Design** – Mobile-friendly with collapsible sidebar

---

## 📱 How to Use

### Entering Results
1. Go to the **Groups** tab
2. Enter home & away scores in the match card
3. Click **Save** — standings update instantly

### Predictions
1. Click the **Prediction Mode** toggle (top banner)
2. Enter what-if scores — they're stored separately from actual results
3. Use **Seed from Actual** to copy real results into predictions
4. Clear predictions anytime with the **Clear Predictions** button

### Exploring the Bracket
- **Round of 32** fills in as group games complete
- **Third-place allocation** uses FIFA Annex C rules (automatically calculated)
- Enter knockout scores to see semi-finals and final populate
- **Path tab** shows any team's route through their bracket

### Sharing Results
- **Export** → Downloads your results as JSON (share with others)
- **Import** → Load someone else's JSON file
- **Generate Share Card** → Creates a PNG with your tournament stats

---

## 💾 Data Persistence

Your results are saved automatically in **browser localStorage**:
- `wc26` – Actual match results
- `wc26-pred` – Prediction mode scores
- `wc-theme` – Your theme preference (dark/light)

**No account needed. Data stays on your device.**

To back up or share:
1. Click **Export** → saves a `.json` file
2. Share the file with friends
3. They click **Import** → loads your tournament into their browser

---

## 📂 File Structure

```
world-cup-2026-tracker/
├── index.html          # Main application (HTML + CSS + embedded JavaScript)
├── README.md           # This file
├── LICENSE             # MIT License
└── .github/workflows/
    └── deploy.yml      # GitHub Actions deploy config
```

**The app is single-file by design.** All JavaScript is embedded in `index.html` for easy downloading and sharing.

---

## 🎨 Customization

### Change Theme Colors
Edit the CSS variables at the top of the `<style>` block:
```css
:root {
  --navy: #0A0A1A;
  --gold: #5B8DEF;
  --pink: #FF4D8F;
  /* ... etc ... */
}
```

### Add More Host City Facts
Edit the `CITY_FACTS` object directly in `index.html`:
```javascript
const CITY_FACTS = {
  'Mexico City': {
    food: '🌮 Tacos al pastor...',
    rail: '🚇 Metro line...',
    vibe: 'Highest altitude...',
    history: 'Only city to host...'
  }
  // ... add more cities
};
```

---

## 🚀 Deployment

### Option 1: GitHub Pages (Free & Easy) ✅ Already Live
The site is already deployed and live at:
🌐 **https://christianpetti81-design.github.io/world-cup-2026-tracker/**

**To deploy your own fork:**
1. Go to repo **Settings** → **Pages**
2. Select **Source: Deploy from a branch** → **Main branch** → **/ (root)**
3. Save — your site appears at `https://YOUR-USERNAME.github.io/world-cup-2026-tracker/`

### Option 2: Netlify (Drag & Drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag & drop the `index.html` file → it deploys automatically
3. Get a live URL in ~10 seconds
4. Optional: link your GitHub repo for auto-deployments on push

### Option 3: Download & Share Locally
1. Click **Code** → **Download ZIP**
2. Extract the folder
3. Open `index.html` in any browser
4. Share the folder with friends — works offline!

---

## 🔧 Development

### Prerequisites
- A text editor (VS Code, Sublime, etc.)
- A modern browser (Chrome, Firefox, Safari, Edge)
- Git (optional, for cloning)

### Local Development
1. Clone the repo: `git clone https://github.com/christianpetti81-design/world-cup-2026-tracker.git`
2. Open `index.html` in your browser
3. Edit `index.html` directly (it's all in one file!)
4. Refresh the browser to see changes

### Key Functions & Hooks
```javascript
// Enter results
S.g[matchId] = {h: homeScore, a: awayScore};
save();  // Persist to localStorage

// Read standings
const standings = allStandings();
const group_a = standings['A'];

// Knockout progression
const winner = resolveSlot('W:m89');  // Winner of match M89

// Predictions
setPredictionMode(true);   // Toggle prediction mode
copyActualToPredictions(); // Seed predictions from real results
```

### Browser DevTools
- Use **Application** tab to inspect localStorage
- Modify `S` object in console to test state changes
- Check **Network** tab (should be empty — no API calls)

---

## 📈 Planned Enhancements (v1.1)

- [ ] **Fantasy Mode** – Compete in prediction leagues with scoring
- [ ] **Player Stats** – Minute-by-minute events, goal scorers, assists
- [ ] **Real-time Updates** – Optional backend + WebSocket for live scores
- [ ] **Multi-language** – i18n support (Spanish, French, Portuguese)
- [ ] **Accessibility** – Full ARIA labels, keyboard navigation, screen reader support
- [ ] **User Profiles** – OAuth sign-in, cloud sync across devices
- [ ] **Leaderboards** – Global challenges and seasonal contests
- [ ] **API Integration** – Optional paid data feeds for real match data

---

## 🤝 Contributing

Issues & pull requests welcome!

### To Report a Bug
1. Go to **Issues** tab
2. Click **New Issue**
3. Describe the problem with steps to reproduce

### To Suggest a Feature
1. Open an issue with **[FEATURE]** in the title
2. Describe what you'd like and why
3. Comment on existing feature issues to vote

### To Contribute Code
1. Fork the repo
2. Create a branch: `git checkout -b feature/my-feature`
3. Make changes to `index.html` (or add files to `data/`)
4. Commit: `git commit -m "Add my feature"`
5. Push & open a pull request

---

## 📄 License

MIT License – See `LICENSE` file for details.

You're free to:
- ✅ Download and run locally
- ✅ Fork and modify
- ✅ Deploy anywhere
- ✅ Share with others

---

## 📞 Support & Feedback

- 📧 Questions? Open an issue on GitHub
- 🐛 Found a bug? Report it with a screenshot or reproduction steps
- 💡 Have an idea? Comment on the feature roadmap issue

---

## 🙌 Credits

- **Data**: FIFA, official 2026 World Cup schedule
- **Design**: Custom CSS (no framework)
- **Tech**: Vanilla JavaScript, LocalStorage, HTML5
- **Inspiration**: Love for football and real-time analytics

---

**Last Updated**: June 17, 2026  
**Version**: 1.0 (Live)  
**Status**: Ready for download & deployment ✅

---

### 🎯 Quick Links
- [Live Demo](https://christianpetti81-design.github.io/world-cup-2026-tracker/)
- [GitHub Repo](https://github.com/christianpetti81-design/world-cup-2026-tracker)
- [Report Bug](https://github.com/christianpetti81-design/world-cup-2026-tracker/issues)
- [Request Feature](https://github.com/christianpetti81-design/world-cup-2026-tracker/issues)
