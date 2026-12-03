# Podcaster — Static Podcast Aggregator Mockup

A responsive, multi-view static web prototype for a podcast aggregator built exclusively with semantic **HTML5** and pure **CSS3**, with zero JavaScript, frameworks, or preprocessors.

## 📋 Project Overview

This project implements a three-view navigation flow simulating a podcast directory and player:

1. **Podcast Directory (`index.html`)**: Displays a responsive grid of podcast cards with circular cover artwork, titles, authors, and a visual search/filter bar layout.
2. **Podcast Detail (`podcast.html`)**: Features a two-column layout with a persistent podcast info sidebar and a striped, interactive table listing episodes, release dates, and durations.
3. **Episode Player (`episode.html`)**: Presents the episode synopsis alongside a native HTML5 `<audio>` player, maintaining quick navigation back to the parent podcast or main directory.

## 🛠️ Technical Constraints & Architecture

* **Zero JavaScript**: All navigation, layout adaptation, and micro-interactions rely strictly on native HTML5 elements and CSS3 features.
* **Decoupled Stylesheets**: Each view is styled by its own standalone, self-contained CSS file (`styles.css`, `podcast.css`, and `episode.css`) to avoid cross-view dependencies.
* **Modern CSS Layout**: Built using **CSS Grid** and **Flexbox** with relative units (`rem`, `%`) and custom properties (`:root`).
* **Pure CSS Loading Indicator**: Implements a header loading spinner simulated via `@keyframes fadeOut` with `animation-fill-mode: forwards`.
* **Responsive Design**: Adapts smoothly across desktop, tablet, and mobile viewports using CSS media queries (`max-width: 48rem`).
* **Accessibility & Standards**: Semantic HTML5 landmarks (`<header>`, `<main>`, `<aside>`, `<section>`), accessible `:focus-visible` states, and W3C-compliant markup.

## 📁 Directory Structure

```text
├── index.html          # Main podcast grid view
├── podcast.html        # Podcast detail & episode list view
├── episode.html        # Single episode detail & audio player view
├── css/
│   ├── styles.css      # Standalone styles for index.html
│   ├── podcast.css     # Standalone styles for podcast.html
│   └── episode.css     # Standalone styles for episode.html
└── README.md           # Project documentation