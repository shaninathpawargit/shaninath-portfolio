# Shaninath Pawar — Portfolio

A modern, production-grade portfolio built with **Vue 3**, **Vite**, **Pinia**, and **Vue Router**.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start development server (localhost:5173)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🗂 Project Structure

```
src/
├── assets/
│   └── main.css          # Global design tokens, base styles, utilities
├── components/
│   ├── AppNav.vue         # Fixed navigation with mobile menu
│   ├── AppFooter.vue      # Footer
│   ├── HeroSection.vue    # Landing hero with profile card
│   ├── SkillsSection.vue  # Skill categories grid
│   ├── TimelineSection.vue# Tabbed experience + education timeline
│   ├── ProjectsSection.vue# Featured + other projects
│   ├── AwardsSection.vue  # Awards & recognitions
│   └── ContactSection.vue # Contact links, languages, interests
├── stores/
│   └── portfolio.js       # Pinia store — all resume data lives here
├── views/
│   └── HomeView.vue       # Main page composing all sections
├── router/
│   └── index.js           # Vue Router
├── App.vue                # Root + custom cursor
└── main.js                # App entry point
```

## ✏️ Customization

All content is centralized in **`src/stores/portfolio.js`** — just edit the `state()` object:

- `personal` — name, title, links, contact info
- `stats` — hero stat numbers
- `skills` — skill categories and items
- `experience` — work history with highlights and tech stack
- `education` — education entries
- `projects` — project cards (set `featured: true` for top row)
- `awards` — awards list
- `languages` / `interests` — contact section extras

## 🎨 Design Tokens

All colors and typography are CSS variables in `src/assets/main.css`:

```css
--accent:  #5b8aff   /* Blue — primary accent */
--teal:    #2de2c5   /* Teal — secondary accent */
--bg:      #07090f   /* Page background */
--surface: #111522   /* Card background */
```

## 📦 Tech Stack

| Tool        | Version |
|-------------|---------|
| Vue         | 3.4+    |
| Vite        | 5.0+    |
| Pinia       | 2.1+    |
| Vue Router  | 4.2+    |

## 🌐 Deploy

```bash
npm run build
# Deploy the /dist folder to Netlify, Vercel, GitHub Pages, etc.
```
