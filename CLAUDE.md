# CLAUDE.md

## Project Overview

**Mala nasobika** (Small Multiplication Table) is a children's educational math game — an interactive web application for practicing multiplication tables (1-10). It is designed for Czech-speaking children with a playful, gamified interface.

## Architecture

This is a **zero-dependency, single-file web application**. The entire app lives in `index.html`, which contains inline CSS and JavaScript. No build step, bundler, or package manager is used.

```
Math/
├── index.html    # Complete application (HTML + CSS + JS)
└── CLAUDE.md     # This file
```

## Technology Stack

- **HTML5** — Semantic markup, `lang="cs"` (Czech)
- **CSS3** — Flexbox layout, keyframe animations, gradients, responsive design
- **Vanilla JavaScript (ES6+)** — No frameworks or libraries

## How to Run

Open `index.html` directly in any modern browser. No server, build step, or installation required. Works offline.

## Development Guidelines

### Code Structure (within index.html)

The file is organized in three sections:
1. **`<style>`** — All CSS (lines 7-283)
2. **`<body>`** — HTML markup with three screens: start, game, result (lines 285-329)
3. **`<script>`** — All JavaScript game logic (lines 331-538)

### Key JavaScript Functions

| Function | Purpose |
|---|---|
| `initBackground()` | Creates floating emoji background |
| `generateQuestions()` | Generates 10 unique random multiplication problems |
| `startGame()` | Resets state and begins a new game |
| `showQuestion()` | Renders the current question and resets input |
| `checkAnswer()` | Validates user input, shows feedback, auto-advances |
| `showResults()` | Displays score summary with per-question breakdown |
| `spawnBurst(emoji)` | Creates celebration animation on correct answer |
| `focusInput()` | Keeps cursor in the answer input field |
| `showScreen(id)` | Toggles visibility between the three screens |

### Game Constants

- `TOTAL_QUESTIONS` = 10 questions per game
- `AUTO_NEXT_DELAY` = 1000ms (correct) / 1500ms (wrong) before auto-advancing
- Multiplication range: 1-10 x 1-10
- No duplicate questions within a single game

### CSS Conventions

- Mobile-first, responsive design (max-width: 400px container)
- Child-friendly color palette: warm oranges (#ff9800, #ff5722), browns (#5d4037, #4e342e), greens (#a8e6cf, #66bb6a)
- CSS classes for answer state: `.correct` (green), `.wrong` (red)
- Animations: `floatAnimal` for background, `burstUp` for celebration effects

### JavaScript Conventions

- Functional style with standalone functions (no classes or modules)
- Direct DOM manipulation via `document.getElementById()`
- Game state stored in module-level variables (`questions`, `currentIndex`, `answered`)
- Event handling: `onclick` attributes for buttons, `addEventListener` for keyboard/touch
- Input: `type="number"` with `inputmode="numeric"` for mobile keyboard

## Testing

No automated tests exist. Testing is manual — open the game in a browser and verify:
- Questions generate correctly (unique, within 1-10 range)
- Correct/wrong answers show appropriate feedback
- Score screen tallies correctly
- Works on mobile and desktop browsers

## Build & CI

No build system, linting, or CI/CD pipeline is configured.

## Language

All user-facing text is in **Czech**. Keep new UI strings in Czech to maintain consistency.
