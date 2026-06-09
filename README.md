# 🪨📄✂️ Rock · Paper · Scissors

A sleek, futuristic, and responsive web-based Rock Paper Scissors game. Built with a cyberpunk aesthetic, this application features a real-time visual SVG countdown timer, dynamic scoring, and glowing neon visual states based on round outcomes.

## 🚀 Features

* **Futuristic Visuals:** High-contrast sci-fi dark theme featuring neon styling and fonts (`Orbitron`, `Inter`).
* **Animated SVG Countdown:** A smooth, radial countdown timer built with SVG paths that matches the round's pacing.
* **Real-time Score Tracking:** Keeps persistent scores for wins, losses, and draws for the entire session.
* **State-driven UI:** Dynamically alters borders, text colors, and shadows depending on whether the player wins, loses, or ties.
* **Safe Interactivity:** Automated state management prevents users from spamming choices during active countdowns or before starting a new round.
* **Accessibility Minded:** Includes basic support for users who prefer reduced motion (`prefers-reduced-motion`).

---

## 🛠️ Tech Stack

* **HTML5:** Semantic markup structure.
* **CSS3:** Flexbox layout, CSS variables, native animations, and dynamic media queries.
* **JavaScript (ES6+):** Pure vanilla JavaScript handles the game loop logic, intervals, state resets, and math calculations for SVG paths.

---

## 📁 File Structure

Because the game is fully lightweight, the entire application is contained cleanly inside a single file:
```text
├── index.html     # Contains markup, styling (<style>), and game logic (<script>)
└── README.md      # Project documentation
