# CopaJS Playground

A front-end educational project that explores how JavaScript can model, visualize, and interact with football squad data in a playful and highly visual way.

Built as a Web Development class assignment, this repository combines **static data modeling** and **live API integration** in two complementary experiences:

- **Team Positioning Lab**: visualize selected national teams on a tactical field using classic formations.
- **API Squad Builder**: fetch real player data from an external service and assemble your own line-up dynamically.

---

## Why this project is interesting

Even as a demonstration project, it showcases a solid set of practical front-end concepts:

- **DOM-driven UI composition** with vanilla JavaScript and jQuery.
- **Interactive tactical board** with CSS absolute positioning and reusable formation configs.
- **Data organization by domain** (team files, formation config, assets).
- **Event-oriented interactions** (`change`, `click`, `mouseover`) for responsive UX.
- **External API consumption** using AJAX requests.
- **Bootstrap-based layout system** for quick, clean page structure.
- **Progressive enhancement mindset**: one module works with local curated data, another with remote real-world data.

---

## Project structure

```text
.
├── index.html                     # Entry page with navigation and project overview
├── posicionamentoTimes/           # Static tactical positioning module
│   ├── index.html
│   ├── main.js
│   ├── style.css
│   ├── data/
│   │   ├── posicoes/
│   │   │   └── posicoesConfig.js  # Formation coordinates (4-3-3, 3-4-3, 4-4-2)
│   │   └── times/                 # Team/player datasets by country
│   └── assets/                    # Flags, player photos, crests, default images
└── montarTimesAPI/                # API-powered squad assembly module
    ├── index.html
    ├── main.js
    └── style.css
```

---

## Modules in detail

### 1) Team Positioning (`/posicionamentoTimes`)

This module loads predefined national teams and lets the user:

- choose a team,
- choose a tactical formation,
- see all players placed on a virtual field,
- inspect players by hovering,
- click players (or table rows) to highlight and explore details.

It demonstrates how to separate **configuration** (formation coordinates) from **content** (player/team data), making behavior easier to maintain and extend.

### 2) API Squad Builder (`/montarTimesAPI`)

This module connects to a football API to:

- list countries/teams,
- load players from the selected country,
- show metadata (position, weight, height, birthdate, image),
- place selected players into tactical slots on the field.

It demonstrates asynchronous flow, dataset sorting, dynamic table rendering, and visual synchronization between list and field state.

---

## Tech stack

- **HTML5**
- **CSS3**
- **JavaScript (ES5/ES6 style mix)**
- **Bootstrap 5**
- **jQuery (AJAX + utility loops)**

---

## How to run locally

Because this is a static front-end project, setup is simple:

1. Clone the repository.
2. Open `index.html` in your browser.

For a smoother development experience (and to avoid browser restrictions with some local assets), you can also serve the project with a simple local HTTP server, e.g.:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

---

## Learning outcomes highlighted

This repository is a great study reference for:

- front-end state handling without frameworks,
- mapping domain data to visual interfaces,
- reusable configuration objects for UI positioning,
- building interaction-heavy pages with modest complexity,
- combining static and remote data strategies in a single project.

---

## Suggested repository names

If you want a more marketable/professional repository name, here are good options:

1. **CopaJS-Playground** (recommended)
2. **FootballLineupLab**
3. **TacticalBoardJS**
4. **SquadBuilderJS**
5. **WorldCupFrontendLab**

---

## Academic context

Originally developed as a coursework project for the Web Development discipline at **IFSP – Catanduva**, this codebase is a valuable demonstration of practical front-end fundamentals applied to a football-themed domain.
