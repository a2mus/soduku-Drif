# Project Constitution: Sudoku Drif

**Ratification Date**: 2026-06-10
**Last Amended**: 2026-06-10
**Version**: 1.0.0
**Derived From**: product-spec.md, ui-spec.md

---

## Preamble

This constitution establishes the governing principles, standards, and practices
for the development of **Sudoku Drif** — a browser-based 5×5 Sudoku puzzle game.
All development work MUST comply with this document. Amendments require explicit
review and version increment.

---

## Article 1: Architecture

### 1.1 System Architecture
- **Pattern**: Static single-page client-side application
- **Rationale**: A puzzle game with no backend needs has zero reason for server complexity. Pure static files are instantly deployable, infinitely cacheable, and require no infrastructure.

### 1.2 Architecture Principles

1. **Zero Dependencies** (MUST): No npm packages, no CDN-loaded libraries (except Google Fonts for typography). The entire game runs on native browser APIs.
2. **ES Modules** (MUST): All JavaScript files use native ES module syntax (`import`/`export`). No bundler, no transpiler, no build step.
3. **Single Entry Point** (MUST): One `index.html` file serves the entire application. No routing, no multiple pages.
4. **Modular Files** (MUST): Each JS module has a single responsibility and stays under 400 lines. Extract utilities when approaching the limit.
5. **No Build Step** (MUST): The project runs by opening `index.html` in a browser or serving via any static file server. Zero configuration required.

### 1.3 Technology Stack

| Layer | Technology | Version | Justification |
|-------|-----------|---------|---------------|
| Structure | HTML5 | Living Standard | Semantic markup, native browser support |
| Styling | Vanilla CSS + Custom Properties | CSS3 | Theme system via variables, no preprocessor needed |
| Logic | Vanilla JavaScript | ES2022+ | ES modules, optional chaining, nullish coalescing |
| Storage | localStorage API | Web Storage API | Persistent game state without a server |
| Typography | Google Fonts (Inter, JetBrains Mono) | Latest | Clean game UI + monospace timer |
| Dev Server | Live Server / python http.server | Any | Zero-config local serving |

### 1.4 Dependency Policy

- **External JS libraries**: MUST NOT be added. All logic is hand-written.
- **CSS frameworks**: MUST NOT be used. All styles use vanilla CSS with custom properties.
- **Google Fonts**: The ONLY external resource allowed (loaded via `@import` in CSS).
- **Polyfills**: MUST NOT be added. Target modern browsers only (Chrome 90+, Firefox 90+, Safari 15+, Edge 90+).

---

## Article 2: Code Quality

### 2.1 Testing Standards

- **Manual Testing**: Primary testing method for a small static game.
- **Browser Console**: MUST verify no errors in console during gameplay.
- **Cross-Browser**: SHOULD test in at least 2 browsers before marking features complete.
- **Edge Cases**: MUST test puzzle completion, hint exhaustion, undo/redo boundaries, and localStorage corruption recovery.

> Note: Automated testing frameworks (Jest, Vitest) MAY be added later but are not required for v1.0 due to the zero-dependency constraint.

### 2.2 Code Style & Linting

- **Naming**:
  - Variables and functions: `camelCase`
  - Constants: `UPPER_SNAKE_CASE`
  - Classes: `PascalCase`
  - CSS custom properties: `--kebab-case`
  - HTML IDs: `kebab-case`
  - HTML classes: `kebab-case`
  - File names: `kebab-case.js`, `kebab-case.css`
- **Formatting**: 2-space indentation, single quotes for JS strings, semicolons required.
- **Linter**: None enforced (zero-dependency rule), but code MUST follow consistent style.

### 2.3 Type Safety

- **JSDoc annotations**: SHOULD document function parameters and return types using JSDoc comments.
- **No TypeScript**: MUST NOT add TypeScript (requires build step, violates Article 1.2).

```javascript
/**
 * Generate a valid 5x5 Sudoku puzzle.
 * @param {string} difficulty - 'easy' | 'medium' | 'hard'
 * @returns {{ grid: number[][], solution: number[][], regions: number[][] }}
 */
function generatePuzzle(difficulty) { ... }
```

### 2.4 Code Review

- **Solo developer**: Self-review before committing.
- **Pre-commit checklist**:
  - [ ] No `console.log` left in production code
  - [ ] Functions under 50 lines
  - [ ] Files under 400 lines
  - [ ] No hardcoded colors/sizes (use CSS tokens)
  - [ ] No mutation of shared state
  - [ ] Keyboard navigation works
  - [ ] Both themes render correctly

### 2.5 Documentation

- **README.md**: MUST document how to run the game, game rules, and project structure.
- **Code comments**: SHOULD explain non-obvious algorithms (especially puzzle generation and validation).
- **JSDoc**: SHOULD annotate all exported functions.

---

## Article 3: Design & UI

### 3.1 Design System

All visual styling MUST use the design tokens defined in `ui-spec.md §2`. The token system includes:

- **Colors**: Dark theme (default) and light theme palettes with named tokens
- **Typography**: Inter (UI text) + JetBrains Mono (timer) at defined scale
- **Spacing**: 4px base unit scale (4, 8, 12, 16, 20, 24, 32, 40, 48px)
- **Borders & Radii**: Consistent radius scale (4px cells, 8px buttons, 16px cards)
- **Shadows & Glow**: Card shadows, button shadows, accent glow effects
- **Transitions**: Three easing curves (default 200ms, bounce 400ms, slow 500ms)

**MUST NOT** introduce:
- Hex colors outside the token palette
- Font sizes outside the typography scale
- Spacing values outside the spacing scale
- Custom transition durations not in the token set

### 3.2 Component Standards

- **No component library**: All components are vanilla HTML + CSS + JS.
- **Custom Components**: Follow this naming pattern:
  - HTML: Semantic elements with descriptive IDs/classes
  - CSS: Class-based styling with BEM-inspired naming where helpful
  - JS: Module per component responsibility (grid.js, timer.js, etc.)
- **Naming Convention**: Component CSS classes use `kebab-case` (e.g., `.game-grid`, `.number-pad`, `.stats-bar`).

### 3.3 Accessibility

- **Compliance Level**: WCAG 2.1 AA
- **Requirements**:
  - MUST: ARIA roles on grid (`role="grid"`, `role="row"`, `role="gridcell"`)
  - MUST: `aria-label` on all interactive elements
  - MUST: `aria-selected` on selected cells, `aria-invalid` on conflict cells
  - MUST: Keyboard navigation (arrow keys in grid, Tab between sections)
  - MUST: Focus ring visible only on keyboard navigation (`:focus-visible`)
  - MUST: 4.5:1 contrast ratio for normal text, 3:1 for large text
  - MUST: Respect `prefers-reduced-motion` — disable animations when set
  - SHOULD: Touch targets minimum 44px on mobile

### 3.4 Responsive Design

- **Approach**: Desktop-first with mobile adaptation
- **Breakpoints**:
  - `≥768px`: Full layout, 64px grid cells
  - `<768px`: Compact layout, 56px grid cells
  - `<400px`: Minimal layout, 48px grid cells
- **Rules**:
  - MUST: All interactive elements remain usable at every breakpoint
  - MUST: Grid never overflows viewport
  - SHOULD: Hide non-essential text labels at smallest breakpoint

---

## Article 4: Security

### 4.1 Authentication & Authorization

- **None required**: The game is fully anonymous with no user accounts.
- MUST NOT add any authentication mechanism in v1.0.

### 4.2 Data Protection

- **localStorage only**: All game data stays in the user's browser.
- MUST NOT transmit any data to any server.
- MUST NOT use cookies or tracking pixels.
- MUST NOT include analytics scripts.

### 4.3 Input Validation

- MUST validate that user-entered values are integers 1–5.
- MUST validate cell selection is within grid bounds (0–4, 0–4).
- MUST prevent modification of given (pre-filled) cells.
- MUST handle corrupted localStorage gracefully (reset to defaults).

### 4.4 Secrets Management

- Not applicable — there are no secrets, keys, or tokens.

### 4.5 Dependency Auditing

- Not applicable — there are no dependencies to audit.
- The Google Fonts import is the only external resource and is loaded via CSS `@import`.

---

## Article 5: DevOps & Deployment

### 5.1 Serving

- **Local development**: Any static file server.
  - Recommended: VS Code Live Server extension or `python -m http.server 8080`
- **Production**: MAY deploy to GitHub Pages, Netlify, or Vercel in the future.
- MUST work by opening `index.html` directly in a browser (with ES module caveat for `file://` protocol).

### 5.2 Environment Strategy

- **Single environment**: Local development only for v1.0.
- No staging or production environments required.

### 5.3 Release Process

- Tag releases in git with `v{MAJOR}.{MINOR}.{PATCH}`.
- First release: `v1.0.0`.
- Update constitution version on breaking changes.

### 5.4 Monitoring & Observability

- **Browser console**: Primary debugging tool.
- MUST NOT leave `console.log` statements in committed code (use `console.error` for genuine errors only).
- No server-side logging (no server).

### 5.5 Versioning

- **Scheme**: Semantic Versioning (SemVer) — `MAJOR.MINOR.PATCH`
- **MAJOR**: Breaking changes to save format or game rules
- **MINOR**: New features (e.g., new difficulty level)
- **PATCH**: Bug fixes and polish

---

## Article 6: Git Workflow

### 6.1 Branching Strategy

- **Trunk-based development** with short-lived feature branches.
- Main branch: `main` (always deployable).
- Feature branches: `feat/feature-name` (merged via PR or direct merge for solo dev).
- Bugfix branches: `fix/bug-description`.

### 6.2 Commit Convention

Conventional Commits format:

```
<type>: <description>

<optional body>
```

Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `style`

Examples:
- `feat: add 5x5 puzzle generator with pentomino regions`
- `fix: prevent hint on already-filled cells`
- `style: adjust cell hover transition timing`
- `docs: add game rules to README`

### 6.3 PR Process

- Solo developer: Direct commits to feature branches, merge to `main`.
- Self-review using the pre-commit checklist (Article 2.4).
- Squash merge preferred for clean history.

---

## Article 7: Project Organization

### 7.1 Directory Structure

```
soduku-Drif/
├── index.html              # Single page entry point
├── css/
│   └── style.css           # All styles, themes, animations, tokens
├── js/
│   ├── main.js             # App initialization, event wiring
│   ├── grid.js             # Grid rendering and cell interaction
│   ├── puzzle.js           # Puzzle generation, validation, win detection
│   ├── timer.js            # Timer logic (start, stop, pause, display)
│   ├── storage.js          # localStorage abstraction layer
│   ├── stats.js            # Statistics tracking (games, streaks, times)
│   ├── themes.js           # Theme switching (dark/light)
│   ├── hints.js            # Hint system logic
│   ├── notes.js            # Pencil marks / notes mode
│   ├── history.js          # Undo/redo move stack
│   ├── daily.js            # Daily puzzle (date-seeded generation)
│   └── animations.js       # Win celebration, micro-interactions
├── assets/
│   └── favicon.svg         # Game icon
├── .specify/               # Spec-kit project files
│   └── memory/
│       ├── product-spec.md
│       ├── ui-spec.md
│       └── constitution.md # This file
└── README.md               # Project documentation
```

### 7.2 Naming Conventions

| Entity | Convention | Example |
|--------|-----------|---------|
| JS files | `kebab-case.js` | `puzzle.js`, `daily.js` |
| JS functions | `camelCase` | `generatePuzzle()`, `validateMove()` |
| JS constants | `UPPER_SNAKE_CASE` | `GRID_SIZE`, `MAX_HINTS` |
| JS classes | `PascalCase` | `MoveHistory`, `PuzzleGenerator` |
| CSS classes | `kebab-case` | `.game-grid`, `.number-pad` |
| CSS tokens | `--kebab-case` | `--bg-primary`, `--accent` |
| HTML IDs | `kebab-case` | `#game-grid`, `#timer-display` |
| Git branches | `type/description` | `feat/puzzle-generator` |

### 7.3 Module Boundaries

Each JS module is responsible for one domain:

| Module | Responsibility | Exports |
|--------|---------------|---------|
| `main.js` | App bootstrap, event wiring | N/A (entry point) |
| `grid.js` | Grid DOM, cell selection, digit placement | `renderGrid()`, `selectCell()` |
| `puzzle.js` | Generation, validation, solution checking | `generatePuzzle()`, `checkWin()` |
| `timer.js` | Timer state and display | `startTimer()`, `stopTimer()` |
| `storage.js` | localStorage read/write abstraction | `saveGame()`, `loadGame()` |
| `stats.js` | Game statistics computation | `updateStats()`, `getStats()` |
| `themes.js` | Theme toggle and persistence | `toggleTheme()`, `loadTheme()` |
| `hints.js` | Hint logic and counter | `useHint()`, `getHintsRemaining()` |
| `notes.js` | Pencil mark toggle | `toggleNote()`, `clearNotes()` |
| `history.js` | Undo/redo stack | `pushMove()`, `undo()`, `redo()` |
| `daily.js` | Date-seeded puzzle | `getDailyPuzzle()` |
| `animations.js` | Visual effects | `celebrateWin()`, `shakeCell()` |

Modules MUST NOT reach into each other's DOM. Communication happens through function calls and shared data structures passed as arguments.

---

## Article 8: Governance

### 8.1 Amendment Process

- Changes to this constitution require:
  1. Update the relevant article
  2. Increment the version (MINOR for additions, MAJOR for principle changes)
  3. Update the "Last Amended" date
  4. Commit with message: `docs: amend constitution vX.Y.Z — [summary]`

### 8.2 Compliance

- All code MUST comply with this constitution.
- Non-compliance found during self-review must be fixed before committing.
- Exceptions require a documented rationale as a code comment.

### 8.3 Review Schedule

- Review after completing v1.0 to assess whether principles served well.
- Review before any major feature addition (e.g., adding multiplayer, 9×9 grid).

---

## Appendix A: Reference Documents

- [product-spec.md](./product-spec.md) — Product requirements and feature list
- [ui-spec.md](./ui-spec.md) — UI specification, design tokens, interaction design

## Appendix B: localStorage Schema

```
sudoku-drif:theme        → "dark" | "light"
sudoku-drif:stats        → { gamesPlayed, gamesWon, currentStreak, bestStreak }
sudoku-drif:bestTimes    → { easy: number|null, medium: number|null, hard: number|null }
sudoku-drif:currentGame  → { grid, solution, difficulty, timer, moves[], notes[][] }
sudoku-drif:daily        → { date: "YYYY-MM-DD", completed: boolean, time: number|null }
```

## Appendix C: 5×5 Sudoku Region Map

```
  Col 0  Col 1  Col 2  Col 3  Col 4
    A      A      B      B      B      Row 0
    A      A      C      B      D      Row 1
    E      C      C      D      D      Row 2
    E      E      C      D      D      Row 3
    E      E      C      F      F      Row 4
```

> Final region layout will be validated during puzzle generator implementation to ensure unique solutions are achievable.
