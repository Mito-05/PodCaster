# Podcaster — Static Podcast Aggregator Mockup

A responsive, multi-view static web prototype for a podcast aggregator built exclusively with semantic **HTML5** and pure **CSS3**, with zero JavaScript, frameworks, or preprocessors.

---

## 🖥️ Views & Navigation Flow

The application consists of three static HTML views linked together to simulate a complete user journey from browsing a catalog to listening to an episode:

### 1. Main Catalog (`index.html`)
* **Purpose**: Entry point of the application displaying the podcast directory.
* **Layout & Components**:
  * **Common Header**: Contains the `Podcaster` brand link (returns to `index.html`) and a pure CSS loading spinner (`@keyframes fadeOut`) in the top-right corner.
  * **Filter Bar**: Includes a badge showing the total count of podcasts (`100`) and a visual search input field (`Filter podcasts...`).
  * **Podcast Grid**: A responsive CSS Grid displaying 12 podcast cards. Each card features an overlapping circular cover image, the podcast title, and the author's name.
* **Navigation**: Clicking any podcast card navigates to `podcast.html`.

![Main Catalog View](https://res.cloudinary.com/divgcktiw/image/upload/v1796329017/img1_exu2jp.png)

### 2. Podcast Detail (`podcast.html`)
* **Purpose**: Displays information about a selected podcast and its episode catalog.
* **Layout & Components**:
  * **Persistent Sidebar (`<aside>`)**: Displays the square podcast cover, title, author, and a full description of the show.
  * **Episode Counter Card**: A top banner displaying the total number of episodes (`Episodes: 10`).
  * **Episodes Table**: A responsive, zebra-striped table listing 10 episodes with three columns: **Title**, **Date**, and **Duration**.
* **Navigation**: Clicking any episode title in the table navigates to `episode.html`. Clicking `Podcaster` in the header returns to `index.html`.

![Podcast Detail View](https://res.cloudinary.com/divgcktiw/image/upload/v1796329017/img2_c7hwkq.png)

### 3. Episode Player (`episode.html`)
* **Purpose**: Shows the details of a specific episode along with an embedded audio player.
* **Layout & Components**:
  * **Persistent Sidebar (`<aside>`)**: Keeps the podcast cover, title, author, and description visible on the left.
  * **Episode Card**: Displays the episode title, a detailed synopsis (including external resource links), and a native HTML5 `<audio>` player with playback controls.
* **Navigation**: Clicking the podcast cover, title, or author in the sidebar navigates back to `podcast.html`. Clicking `Podcaster` in the header returns to `index.html`.

![Episode Player View](https://res.cloudinary.com/divgcktiw/image/upload/v1796329017/img3_t71zjo.png)

---

## 🧭 How to Use the Project

### Option A: Open Directly in a Browser
1. Download or clone the repository to your computer.
2. Locate the `index.html` file in the root folder.
3. Double-click `index.html` (or right-click $\rightarrow$ *Open with* $\rightarrow$ Chrome/Firefox/Edge/Safari).
4. Click through the cards, episode titles, and sidebar links to test the full navigation flow and play the sample audio.

### Option B: Run with a Local Development Server
If you use VS Code or Python, you can serve the project locally:

```bash
# 1. Clone the repository
git clone <repository-url>
cd <repository-folder>

# 2. Start a local static server (Python 3)
python3 -m http.server 8080

# 3. Open http://localhost:8080 in your browser
```

*(In VS Code, you can also right-click `index.html` and select **Open with Live Server**.)*

### Option C: Live Demo (GitHub Pages)
Once deployed on GitHub Pages, the site can be accessed directly from the public repository URL without any installation.

---

## 🛠️ Technical Constraints & Architecture

* **Zero JavaScript**: All navigation, layout adaptation, and micro-interactions rely strictly on native HTML5 elements and CSS3 features.
* **Decoupled Stylesheets**: Each view is styled by its own standalone, self-contained CSS file (`styles.css`, `podcast.css`, and `episode.css`) to avoid cross-view dependencies.
* **Modern CSS Layout**: Built using **CSS Grid** and **Flexbox** with relative units (`rem`, `%`) and custom properties (`:root`).
* **Pure CSS Loading Indicator**: Implements a header loading spinner simulated via `@keyframes fadeOut` with `animation-fill-mode: forwards`.
* **Responsive Design**: Adapts smoothly across desktop, tablet, and mobile viewports using CSS media queries (`max-width: 48rem`).
* **Accessibility & Standards**: Semantic HTML5 landmarks (`<header>`, `<main>`, `<aside>`, `<section>`), accessible `:focus-visible` states, and W3C-compliant markup.

---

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
```

## ☁️ External Assets

All media assets (podcast cover artwork and sample MP3 audio files) are hosted externally on **Cloudinary** to keep the repository lightweight and ensure fast asset delivery.

---

*Built with HTML5 & CSS3.*