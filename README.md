<p align="center">
  <img src=".github/readme/banner.svg" alt="NeuroTrack — Habit Tracker" width="100%"/>
</p>

<h1 align="center">NeuroTrack — Habit Tracker</h1>

<p align="center"><b>Track habits with streaks, heatmaps and stat cards</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Core** | React, Vite, JavaScript, CSS3 |

## ❗ Problem Statement

> Most habit apps are cluttered or paid. People quit because they cannot see progress clearly.

## 💡 Solution

NeuroTrack is a React habit tracker with a sidebar layout, stat cards and a GitHub-style heatmap, powered by a custom data hook.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Add a habit
2. Mark daily check-in
3. useNeuroData stores progress
4. Compute streaks and stats
5. Render heatmap and cards

</details>

## 🧩 Code Snippet

From [`neurotrack-app/src/hooks/useNeuroData.js`](neurotrack-app/src/hooks/useNeuroData.js):

```javascript
function calculateScore(habits) {
    const total = Object.keys(habits).length;
    if (total === 0) return 0;
    const completed = Object.values(habits).filter(Boolean).length;
    return Math.round((completed / total) * 100);
}
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/Habit-Tracker-AI.git
cd Habit-Tracker-AI
cd neurotrack-app
npm install
npm run dev
```

## 📸 Screenshots

<p align="center">
  <img src="neurotrack-app/src/assets/hero.png" alt="hero.png" width="85%"/>
</p>

## 📁 Project Structure

```text
Habit-Tracker-AI/
├── assets/  (5 files)
├── docs/  (2 files)
├── neurotrack-app/  (23 files)
├── architecture.html
└── README.md
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
