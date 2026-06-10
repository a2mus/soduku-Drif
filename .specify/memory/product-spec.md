# Product Specification: Sudoku Drif

**Generated**: 2026-06-10
**Version**: 1.0.0

## 1. Executive Summary

Sudoku Drif is a browser-based puzzle game featuring a compact **5×5 Sudoku grid** — a fresh twist on the classic 9×9 format. Players fill a 5×5 grid with digits 1–5 so that each row, column, and region contains every digit exactly once.

The game targets casual puzzle enthusiasts looking for a quick brain teaser that can be completed in minutes rather than the 15–30 minutes typical of standard Sudoku. By reducing the grid size, Sudoku Drif lowers the barrier to entry while retaining the core logical deduction that makes Sudoku satisfying.

Built as a zero-dependency static website using pure HTML, CSS, and JavaScript, the game requires no installation, no account creation, and no internet connection after the initial page load.

## 2. Problem Statement

Traditional 9×9 Sudoku can feel intimidating for beginners and too time-consuming for players seeking a quick mental challenge during short breaks. There is a gap in the market for a polished, modern 5×5 Sudoku experience that combines the logical depth of Sudoku with the speed and accessibility of casual mobile games — all without requiring app downloads or sign-ups.

## 3. Target Audience

- **Primary**: Casual puzzle gamers seeking quick brain teasers (2–5 minute sessions)
- **Secondary**: Sudoku beginners who find 9×9 grids intimidating
- **Tertiary**: Commuters, students, or office workers on short breaks

### User Persona

**Name**: Alex, 28, software developer
**Context**: Has 5-minute breaks between meetings, enjoys puzzles but doesn't want to commit to a 20-minute Sudoku. Wants something that loads instantly in the browser, tracks progress, and feels satisfying to complete.

## 4. Product Type & Platform

- **Type**: Static website (single page)
- **Target Platforms**: Any modern browser (Chrome, Firefox, Safari, Edge)
- **Architecture**: Client-side only, no backend
- **Deployment**: Local development server (localhost)
- **Responsive**: Desktop-first with mobile-friendly layout

## 5. Functional Requirements

### 5.1 Core Features

1. **5×5 Sudoku Grid** — Interactive grid with 5 rows, 5 columns, and 5 irregular regions. Digits 1–5 only.
2. **Puzzle Generator** — Algorithmic generation of valid 5×5 Sudoku puzzles with unique solutions.
3. **Input System** — Click/tap a cell, then select a digit (1–5) via on-screen number pad or keyboard.
4. **Validation** — Real-time conflict highlighting (same digit in row/column/region).
5. **Win Detection** — Automatically detect when the puzzle is correctly completed.

### 5.2 All Planned Features

6. **⏱️ Timer** — Running clock displayed during gameplay, pauses when game is not in focus.
7. **🏆 Best Times** — Personal records saved per difficulty level in localStorage.
8. **💡 Hints System** — Reveal the correct value for a selected cell; limited hints per game (e.g., 3 hints per puzzle).
9. **🔢 Multiple Difficulties** — Easy (more given digits), Medium, Hard (fewer given digits). Controls how many cells are pre-filled.
10. **✏️ Notes / Pencil Marks** — Toggle a notes mode to annotate cells with possible candidate digits.
11. **↩️ Undo / Redo** — Full move history stack allowing unlimited undo/redo.
12. **🎨 Themes** — Dark mode and light mode toggle. Theme preference persisted in localStorage.
13. **🎉 Win Animation** — Celebratory visual effect (confetti, glow, or particle animation) when puzzle is solved.
14. **📊 Statistics** — Track total games played, games won, win rate, current streak, best streak. Persisted in localStorage.
15. **🔄 Daily Puzzle** — Deterministic puzzle generation using the current date as seed. Same puzzle for all players on the same day.

### 5.3 Feature Prioritization (MoSCoW)

| Feature | Priority | Rationale |
|---------|----------|-----------|
| 5×5 Grid + Input | Must Have | Core gameplay loop |
| Puzzle Generator | Must Have | Without this, there is no game |
| Validation | Must Have | Essential feedback for the player |
| Win Detection | Must Have | Completes the gameplay loop |
| Timer | Must Have | Expected in any modern puzzle game |
| Multiple Difficulties | Must Have | Replayability and accessibility |
| Undo / Redo | Must Have | Standard quality-of-life feature |
| Hints System | Should Have | Helps stuck players, reduces frustration |
| Notes / Pencil Marks | Should Have | Core Sudoku mechanic for harder puzzles |
| Best Times | Should Have | Motivation to replay |
| Themes (Dark/Light) | Should Have | Modern UX expectation |
| Statistics | Could Have | Engagement and retention |
| Win Animation | Could Have | Delight and polish |
| Daily Puzzle | Could Have | Retention hook, social sharing potential |

## 6. Technical Decisions

### 6.1 Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Structure | HTML5 | Semantic markup, zero overhead |
| Styling | Vanilla CSS + CSS Custom Properties | Theme switching via variables, `@keyframes` for animations |
| Logic | Vanilla JavaScript (ES Modules) | Puzzle generation, game state, DOM manipulation |
| Storage | localStorage | Best times, stats, streaks, theme, daily puzzle state |
| Typography | Google Fonts (Inter) | Clean, modern, excellent readability |
| Dev Server | Live Server or `python -m http.server` | Zero-config local hosting |

### 6.2 Data Architecture

- **Storage**: Local only (browser localStorage)
- **Database**: N/A — all state is client-side
- **Sync Strategy**: N/A — no server

#### localStorage Schema

```
sudoku-drif:theme        → "dark" | "light"
sudoku-drif:stats        → { gamesPlayed, gamesWon, currentStreak, bestStreak }
sudoku-drif:bestTimes    → { easy: number|null, medium: number|null, hard: number|null }
sudoku-drif:currentGame  → { grid, solution, difficulty, timer, moves[], notes[][] }
sudoku-drif:daily        → { date: "YYYY-MM-DD", completed: boolean, time: number|null }
```

### 6.3 Authentication & Authorization

- **None required** — fully anonymous, local-only game

### 6.4 Deployment & Infrastructure

- **Hosting**: localhost (local development server)
- **CI/CD**: None needed
- **Scale Target**: Single user, local machine

### 6.5 File Structure (Planned)

```
soduku-Drif/
├── index.html           # Single page entry point
├── css/
│   └── style.css        # All styles, themes, animations
├── js/
│   ├── main.js          # App initialization, event wiring
│   ├── grid.js          # Grid rendering and interaction
│   ├── puzzle.js        # Puzzle generation and validation
│   ├── timer.js         # Timer logic
│   ├── storage.js       # localStorage abstraction
│   ├── stats.js         # Statistics tracking
│   ├── themes.js        # Theme switching
│   ├── hints.js         # Hint system
│   ├── notes.js         # Pencil marks
│   ├── history.js       # Undo/redo stack
│   ├── daily.js         # Daily puzzle (seeded generation)
│   └── animations.js    # Win celebration effects
├── assets/
│   └── favicon.svg      # Game icon
└── README.md
```

## 7. Non-Functional Requirements

- **Performance**: Page load < 1 second, zero external API calls during gameplay
- **Security**: No user data leaves the browser; no cookies; no tracking
- **Reliability**: Game state auto-saved to localStorage after every move (crash recovery)
- **Maintainability**: Modular ES modules, < 400 lines per file, well-documented
- **Accessibility**: Keyboard navigation, ARIA labels on grid cells, sufficient color contrast in both themes
- **Browser Support**: Chrome 90+, Firefox 90+, Safari 15+, Edge 90+

## 8. Constraints & Assumptions

- **Constraint**: No external dependencies (no npm, no CDN libraries except Google Fonts)
- **Constraint**: Must work offline after initial page load
- **Assumption**: 5×5 Sudoku uses 5 irregular pentomino-shaped regions (not a simple 5×1 or rectangular subdivision)
- **Assumption**: Single player only — no multiplayer or collaborative features
- **Timeline**: Side project, no hard deadline
- **Team**: Solo developer

## 9. Success Metrics

| Metric | Target |
|--------|--------|
| Page load time | < 1 second |
| Puzzle generation time | < 100ms |
| Code quality | All files < 400 lines, modular ES modules |
| Feature completeness | All 15 features implemented and functional |
| Browser compatibility | Works on Chrome, Firefox, Safari, Edge |
| Accessibility | Keyboard-navigable, passes basic WCAG checks |

## 10. Out of Scope

- ❌ UI/UX design details (deferred to `ui-spec.md` via `/speckit-uidesign`)
- ❌ Multiplayer or real-time collaboration
- ❌ User accounts or authentication
- ❌ Server-side logic or API
- ❌ 9×9 or other grid sizes (future consideration)
- ❌ Mobile app (native iOS/Android)
- ❌ Monetization or ads
- ❌ Social features (sharing, leaderboards)

## 11. 5×5 Sudoku Rules Reference

A 5×5 Sudoku follows the same principles as classic Sudoku but adapted for a smaller grid:

1. The grid is 5×5 (25 cells total)
2. Digits used: **1, 2, 3, 4, 5**
3. Each **row** must contain digits 1–5 exactly once
4. Each **column** must contain digits 1–5 exactly once
5. Each **region** (5 irregular groups of 5 cells) must contain digits 1–5 exactly once
6. The regions are **pentomino-shaped** (irregular shapes), not rectangular blocks

### Region Layout (one common pattern)

```
A A B B B
A A C B D
E C C D D
E E C D F    ← Note: This is a conceptual example
E F F F F       The actual layout will be defined in implementation
```

> **Note**: Since 5 is prime, the regions cannot be rectangular (unlike 4×4 = 2×2 blocks or 9×9 = 3×3 blocks). The regions must be irregular pentomino shapes, which is part of what makes 5×5 Sudoku visually distinctive.
