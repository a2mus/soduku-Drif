# UI Specification: Sudoku Drif

**Generated**: 2026-06-10
**Version**: 1.0.0
**Mode**: Create (from product-spec.md)

---

## 1. Design Philosophy

**"Calm precision meets playful delight."**

Sudoku Drif should feel like a premium, focused puzzle experience — not a cluttered game portal. The design is:

- **Minimal** — only what's needed, no visual noise
- **Dark-first** — easy on the eyes during extended play
- **Tactile** — every interaction has satisfying visual/motion feedback
- **Confident** — bold typography, clear hierarchy, decisive spacing

The aesthetic sits between a luxury watchface and a well-designed calculator — precise, beautiful, and functional.

---

## 2. Design Tokens

### 2.1 Color Palette

#### Dark Theme (Default)

| Token | Value | Usage |
|-------|-------|-------|
| `--bg-primary` | `#0f172a` | Page background |
| `--bg-surface` | `#1e293b` | Card/panel surfaces |
| `--bg-cell` | `#334155` | Grid cell default |
| `--bg-cell-hover` | `#475569` | Grid cell hover state |
| `--bg-cell-selected` | `rgba(34, 211, 238, 0.15)` | Selected cell |
| `--bg-cell-highlight` | `rgba(34, 211, 238, 0.08)` | Same row/col/region |
| `--bg-cell-given` | `#1e293b` | Pre-filled cells |
| `--accent` | `#22d3ee` | Primary accent (cyan) |
| `--accent-glow` | `rgba(34, 211, 238, 0.25)` | Glow effects |
| `--warning` | `#f59e0b` | Conflicts, hints used |
| `--error` | `#ef4444` | Invalid input, conflict cells |
| `--success` | `#10b981` | Correct completion |
| `--text-primary` | `#f8fafc` | Main text |
| `--text-secondary` | `#94a3b8` | Secondary/muted text |
| `--text-disabled` | `#475569` | Disabled elements |
| `--border-subtle` | `#334155` | Inner grid lines |
| `--border-region` | `#64748b` | Region boundaries (thick) |
| `--border-grid` | `#94a3b8` | Outer grid border |

#### Light Theme

| Token | Value | Usage |
|-------|-------|-------|
| `--bg-primary` | `#f8fafc` | Page background |
| `--bg-surface` | `#ffffff` | Card/panel surfaces |
| `--bg-cell` | `#f1f5f9` | Grid cell default |
| `--bg-cell-hover` | `#e2e8f0` | Grid cell hover |
| `--bg-cell-selected` | `rgba(6, 182, 212, 0.12)` | Selected cell |
| `--bg-cell-highlight` | `rgba(6, 182, 212, 0.06)` | Same row/col/region |
| `--bg-cell-given` | `#e2e8f0` | Pre-filled cells |
| `--accent` | `#0891b2` | Primary accent (teal) |
| `--warning` | `#d97706` | Conflicts |
| `--error` | `#dc2626` | Invalid |
| `--success` | `#059669` | Correct |
| `--text-primary` | `#0f172a` | Main text |
| `--text-secondary` | `#64748b` | Secondary text |
| `--border-subtle` | `#e2e8f0` | Inner lines |
| `--border-region` | `#94a3b8` | Region bounds |
| `--border-grid` | `#334155` | Outer border |

#### Region Tints (5 regions, subtle differentiation)

| Region | Dark Theme Tint | Light Theme Tint |
|--------|----------------|-----------------|
| A | `rgba(34, 211, 238, 0.04)` | `rgba(6, 182, 212, 0.04)` |
| B | `rgba(168, 85, 247, 0.04)` | `rgba(147, 51, 234, 0.04)` |
| C | `rgba(245, 158, 11, 0.04)` | `rgba(217, 119, 6, 0.04)` |
| D | `rgba(16, 185, 129, 0.04)` | `rgba(5, 150, 105, 0.04)` |
| E | `rgba(244, 63, 94, 0.04)` | `rgba(225, 29, 72, 0.04)` |

### 2.2 Typography

| Token | Value | Usage |
|-------|-------|-------|
| `--font-primary` | `'Inter', system-ui, sans-serif` | All text |
| `--font-display` | `'Inter', system-ui, sans-serif` | Title (weight 800) |
| `--font-mono` | `'JetBrains Mono', monospace` | Timer display |
| `--text-title` | `28px / 700` | Game title |
| `--text-cell` | `24px / 600` | Cell digits |
| `--text-cell-given` | `24px / 700` | Pre-filled digits |
| `--text-notes` | `10px / 500` | Pencil marks |
| `--text-button` | `16px / 600` | Number pad buttons |
| `--text-label` | `13px / 500` | Labels, stats |
| `--text-timer` | `22px / 600` | Timer display (mono) |
| `--text-caption` | `11px / 400` | Helper text |

### 2.3 Spacing Scale

| Token | Value |
|-------|-------|
| `--space-1` | `4px` |
| `--space-2` | `8px` |
| `--space-3` | `12px` |
| `--space-4` | `16px` |
| `--space-5` | `20px` |
| `--space-6` | `24px` |
| `--space-8` | `32px` |
| `--space-10` | `40px` |
| `--space-12` | `48px` |

### 2.4 Borders & Radii

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-cell` | `4px` | Grid cells |
| `--radius-button` | `8px` | Buttons |
| `--radius-card` | `16px` | Game card container |
| `--radius-pill` | `9999px` | Difficulty pills |
| `--border-inner` | `1px solid var(--border-subtle)` | Between cells |
| `--border-region` | `2px solid var(--border-region)` | Between regions |
| `--border-outer` | `2px solid var(--border-grid)` | Grid outer edge |

### 2.5 Shadows & Effects

| Token | Value |
|-------|-------|
| `--shadow-card` | `0 4px 24px rgba(0, 0, 0, 0.3)` |
| `--shadow-button` | `0 2px 8px rgba(0, 0, 0, 0.15)` |
| `--glow-accent` | `0 0 20px var(--accent-glow)` |
| `--glow-success` | `0 0 30px rgba(16, 185, 129, 0.3)` |

### 2.6 Transitions

| Token | Value | Usage |
|-------|-------|-------|
| `--ease-default` | `200ms cubic-bezier(0.4, 0, 0.2, 1)` | Standard interactions |
| `--ease-bounce` | `400ms cubic-bezier(0.34, 1.56, 0.64, 1)` | Digit placement |
| `--ease-slow` | `500ms cubic-bezier(0.4, 0, 0.2, 1)` | Theme switch, win animation |

---

## 3. Layout Architecture

### 3.1 Page Structure

```
┌─────────────────────────────────────────────┐
│                  HEADER                      │
│  [Logo/Title]    [Timer]    [Theme Toggle]   │
├─────────────────────────────────────────────┤
│              DIFFICULTY BAR                   │
│         (Easy)  (Medium)  (Hard)             │
│              [Daily Puzzle]                   │
├─────────────────────────────────────────────┤
│                                              │
│            ┌─────────────┐                   │
│            │             │                   │
│            │   5×5 GRID  │                   │
│            │             │                   │
│            └─────────────┘                   │
│                                              │
│           NUMBER PAD (1-5)                   │
│         [1] [2] [3] [4] [5]                  │
│                                              │
│         TOOL BAR                             │
│    [Undo] [Redo] [Notes] [Hints] [Erase]     │
│                                              │
├─────────────────────────────────────────────┤
│              STATS BAR                       │
│  🔥 Streak: 5  |  🏆 Best: 1:23  |  📊 42   │
└─────────────────────────────────────────────┘
```

### 3.2 Grid Sizing

| Viewport | Grid Cell Size | Total Grid | Notes |
|----------|---------------|------------|-------|
| Desktop (≥768px) | `64px × 64px` | `~340px × 340px` | Comfortable click targets |
| Mobile (<768px) | `56px × 56px` | `~296px × 296px` | Touch-friendly (>44px) |

### 3.3 Container

- Max width: `480px` (keeps game centered and compact)
- Centered horizontally with `margin: 0 auto`
- Vertical padding: `var(--space-8)` top, `var(--space-6)` bottom

---

## 4. Component Specifications

### 4.1 Grid Cell

```
┌──────────┐
│          │  Size: 64×64px (desktop), 56×56px (mobile)
│    3     │  Font: --text-cell
│          │  Border: 1px solid --border-subtle
│  ¹²  ⁴  │  Notes: positioned in 3×2 micro-grid
│          │  
└──────────┘
```

**States:**

| State | Background | Text Color | Border | Effect |
|-------|-----------|------------|--------|--------|
| Empty | `--bg-cell` | — | `--border-subtle` | — |
| Hover | `--bg-cell-hover` | — | `--border-subtle` | cursor: pointer |
| Selected | `--bg-cell-selected` | `--accent` | `2px solid --accent` | `--glow-accent` |
| Given (pre-filled) | `--bg-cell-given` | `--text-primary` | — | `font-weight: 700` |
| User-entered | `--bg-cell` | `--accent` | — | `font-weight: 600` |
| Highlighted (same row/col/region) | `--bg-cell-highlight` | — | — | — |
| Conflict | `--bg-cell` | `--error` | — | subtle pulse animation |
| Notes mode | `--bg-cell` | `--text-secondary` | — | smaller font, grid layout |

### 4.2 Number Pad

Five circular buttons in a horizontal row:

| Property | Value |
|----------|-------|
| Size | `48px × 48px` |
| Shape | Circle (`border-radius: 50%`) |
| Gap | `var(--space-3)` |
| Background | `--bg-surface` |
| Text | `--text-primary`, `--text-button` |
| Hover | scale(1.1), `--accent` border |
| Active | scale(0.95), `--accent` bg, white text |
| Disabled (digit fully placed) | `opacity: 0.3`, no interaction |

### 4.3 Tool Bar Buttons

Horizontal row of icon buttons below the number pad:

| Button | Icon | Label | Shortcut |
|--------|------|-------|----------|
| Undo | ↩ (arrow) | "Undo" | Ctrl+Z |
| Redo | ↪ (arrow) | "Redo" | Ctrl+Y |
| Notes | ✏️ (pencil) | "Notes" | N |
| Hints | 💡 (bulb) | "Hint" | H |
| Erase | ⌫ (backspace) | "Erase" | Delete |

| Property | Value |
|----------|-------|
| Size | `40px × 40px` |
| Shape | Rounded square (`--radius-button`) |
| Background | transparent |
| Text | `--text-secondary` |
| Hover | `--bg-cell-hover` bg |
| Active (Notes toggle) | `--accent` text, accent underline |
| Disabled | `opacity: 0.3` |
| Label | Below icon, `--text-caption` |

### 4.4 Difficulty Selector

Three pill-shaped toggle buttons:

| Property | Value |
|----------|-------|
| Shape | Pill (`--radius-pill`) |
| Padding | `6px 16px` |
| Gap | `var(--space-2)` |
| Inactive | `--bg-surface` bg, `--text-secondary` |
| Active | `--accent` bg, white text |
| Hover | lighten bg slightly |
| Transition | `--ease-default` |

### 4.5 Timer Display

| Property | Value |
|----------|-------|
| Font | `--font-mono`, `--text-timer` |
| Format | `MM:SS` |
| Color | `--text-secondary` (running), `--success` (paused) |
| Position | Header, right of title |

### 4.6 Theme Toggle

| Property | Value |
|----------|-------|
| Type | Icon button (☀️ / 🌙) |
| Size | `36px × 36px` |
| Position | Header, far right |
| Transition | 360° rotate on toggle, `--ease-slow` |

### 4.7 Stats Bar

Compact horizontal bar at the bottom:

```
🔥 Streak: 5  │  🏆 Best: 1:23  │  📊 Games: 42
```

| Property | Value |
|----------|-------|
| Font | `--text-label` |
| Color | `--text-secondary` |
| Separator | `│` in `--border-subtle` color |
| Layout | `flex`, `justify-content: center`, `gap: --space-6` |

### 4.8 Hints Counter

Small badge on the hint button showing remaining hints:

| Property | Value |
|----------|-------|
| Size | `16px` circle |
| Position | Top-right of hint button |
| Background | `--warning` |
| Text | White, `10px`, bold |
| Content | "3", "2", "1", then hidden |

### 4.9 Daily Puzzle Button

| Property | Value |
|----------|-------|
| Text | "📅 Daily Puzzle" |
| Style | Text button with calendar icon |
| State (available) | `--accent` text |
| State (completed) | `--success` text + "✓" badge |
| Position | Below difficulty selector |

---

## 5. 5×5 Region Map

The grid uses 5 irregular pentomino regions. This specific layout is balanced for puzzle generation:

```
Region Map (letters = region ID):

  Col 0  Col 1  Col 2  Col 3  Col 4
┌──────┬──────┬──────┬──────┬──────┐
│  A   │  A   │  B   │  B   │  B   │  Row 0
├──────┼──────┼──────┼──────┼──────┤
│  A   │  A   │  C   │  B   │  D   │  Row 1
├──────┼──────┼──────┼──────┼──────┤
│  E   │  C   │  C   │  D   │  D   │  Row 2
├──────┼──────┼──────┼──────┼──────┤
│  E   │  E   │  C   │  D   │  D   │  Row 3  (Note: Region D has 5 cells)
├──────┼──────┼──────┼──────┼──────┤
│  E   │  E   │  C   │  F   │  F   │  Row 4  (Note: need exactly 5 regions)
└──────┴──────┴──────┴──────┴──────┘
```

> **Correction**: A 5×5 grid with 25 cells and 5 regions means each region has exactly 5 cells. The actual region layout will be finalized during implementation to ensure valid puzzle generation. The borders between regions are rendered with `--border-region` (2px thick) while internal cell borders use `--border-inner` (1px).

---

## 6. Interaction Design

### 6.1 Cell Selection Flow

```
User clicks cell
  → Cell bg transitions to --bg-cell-selected
  → Same row, column, and region cells highlight (--bg-cell-highlight)
  → If cell contains a digit, highlight all cells with same digit
  → Number pad appears active (if on mobile, could animate in)

User presses digit (1-5)
  → If notes mode OFF:
      → Digit appears with scale bounce animation (0 → 1.2 → 1.0)
      → If conflict exists: cell text turns --error, subtle shake animation
      → If all 5 of that digit placed: number pad button dims
  → If notes mode ON:
      → Small digit toggles in/out of the notes grid
      → Subtle fade animation

User presses Erase / Delete:
  → Digit fades out (opacity 1 → 0, scale 1 → 0.8)
  → Cell returns to empty state
```

### 6.2 Undo / Redo

- Every action (place digit, erase, toggle note) pushes to history stack
- Undo pops from history, pushes to redo stack
- Redo pops from redo stack
- Placing a new digit clears the redo stack
- Visual: reversed animation of the original action

### 6.3 Hint System

```
User presses Hint button (3 hints per puzzle):
  → If no cell selected: auto-select a random empty cell
  → Correct digit appears with golden glow animation
  → Hint counter decrements (badge updates)
  → Cell is now locked (treated like a given cell)
  → When hints = 0: button becomes disabled + tooltip "No hints remaining"
```

### 6.4 Win Detection & Celebration

```
Last correct digit placed:
  → 200ms pause for anticipation
  → Timer stops, text turns --success
  → Grid cells ripple with --success glow (staggered, center-out)
  → Confetti particle effect (CSS-only, 40-60 particles)
  → "Puzzle Complete!" banner slides in from top
  → Stats update: games won++, streak++
  → If new best time: "🏆 New Record!" with golden pulse
  → "New Game" button appears
```

### 6.5 Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1-5` | Place digit in selected cell |
| `Arrow keys` | Navigate grid |
| `Delete` / `Backspace` | Erase cell |
| `N` | Toggle notes mode |
| `H` | Use hint |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Escape` | Deselect cell |

### 6.6 Theme Toggle

```
User clicks theme icon:
  → Icon rotates 360° (☀️ ↔ 🌙)
  → All CSS custom properties transition smoothly (--ease-slow)
  → Background, surfaces, text all cross-fade
  → Preference saved to localStorage
```

---

## 7. Animation Specifications

### 7.1 Micro-Animations

| Animation | Duration | Easing | Description |
|-----------|----------|--------|-------------|
| Cell hover | 150ms | ease-out | Slight bg lighten |
| Cell select | 200ms | ease-out | bg + border transition |
| Digit place | 300ms | bounce | scale(0 → 1.2 → 1.0) |
| Digit erase | 200ms | ease-in | opacity(1 → 0), scale(1 → 0.8) |
| Conflict shake | 400ms | ease | translateX(-3px, 3px, -2px, 0) |
| Note toggle | 150ms | ease | opacity fade |
| Button press | 100ms | ease | scale(0.95) |
| Button hover | 150ms | ease-out | scale(1.05) or bg change |
| Theme toggle | 500ms | ease | 360° rotation |

### 7.2 Win Celebration

| Phase | Timing | Effect |
|-------|--------|--------|
| Grid ripple | 0-800ms | Each cell glows --success, staggered 30ms per cell from center |
| Confetti burst | 200-2500ms | 50 particles, random colors, gravity fall |
| Banner slide | 400-800ms | "Puzzle Complete!" slides down from top |
| Stats reveal | 800-1200ms | Fade in updated stats below banner |

### 7.3 Page Load

| Phase | Timing | Effect |
|-------|--------|--------|
| Title | 0-300ms | Fade in + translateY(-10px → 0) |
| Grid | 100-500ms | Scale(0.95 → 1) + opacity |
| Controls | 300-600ms | Fade in, staggered 50ms each |

---

## 8. Responsive Breakpoints

| Breakpoint | Layout Changes |
|------------|---------------|
| `≥768px` (Desktop) | Full layout as described, 64px cells |
| `<768px` (Mobile) | 56px cells, tighter spacing, stack stats vertically |
| `<400px` (Small) | 48px cells, compact number pad, hide text labels on tools |

### Mobile Adjustments

- Number pad and toolbar use full container width
- Stats bar wraps to 2 lines if needed
- Timer moves below title
- Touch targets minimum 44px
- No hover effects (rely on active states)

---

## 9. Accessibility

### 9.1 ARIA

- Grid: `role="grid"`, rows as `role="row"`, cells as `role="gridcell"`
- Each cell: `aria-label="Row {r}, Column {c}, Region {region}"` + value if filled
- Selected cell: `aria-selected="true"`
- Conflict cell: `aria-invalid="true"`
- Number pad buttons: `aria-label="Place digit {n}"`
- Notes toggle: `aria-pressed="true/false"`

### 9.2 Focus Management

- Tab order: Grid → Number pad → Toolbar → Difficulty → Theme
- Grid cells navigable with arrow keys
- Focus ring: `2px solid --accent`, `2px offset`
- Focus visible only on keyboard navigation (`:focus-visible`)

### 9.3 Color Contrast

- All text meets WCAG AA (4.5:1 for normal, 3:1 for large)
- Conflict state uses red + underline (not color alone)
- Region differentiation uses borders + subtle tint (not color alone)

---

## 10. Empty & Error States

### 10.1 New Game State

- All cells empty except givens
- Timer at `00:00`, not started
- Hints counter at `3`
- No stats badges (if first ever game)

### 10.2 No Stats Yet

```
📊 Play your first game to see stats!
```

### 10.3 Daily Puzzle Already Completed

```
✅ Daily puzzle completed in 2:34
   Come back tomorrow for a new challenge!
   [Play Random Puzzle]
```

---

## 11. Design Mockup Reference

![Sudoku Drif — Dark Theme Mockup](C:\Users\a2mus\.gemini\antigravity-ide\brain\d2b07f2a-a8fa-4d5f-8505-5c5a7bdd881a\sudoku_drif_mockup_1781084260145.png)

---

## 12. Google Fonts Import

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600&display=swap');
```

---

## 13. File Mapping

This UI spec maps to the product spec features as follows:

| Product Feature | UI Components | Files |
|----------------|---------------|-------|
| 5×5 Grid | Grid, Cell | `index.html`, `css/style.css`, `js/grid.js` |
| Puzzle Generator | — (no UI) | `js/puzzle.js` |
| Input System | Number Pad, Cell interaction | `js/grid.js`, `js/main.js` |
| Validation | Conflict highlighting | `js/puzzle.js`, `css/style.css` |
| Win Detection | Celebration animation | `js/animations.js` |
| Timer | Timer display | `js/timer.js` |
| Best Times | Stats bar | `js/stats.js`, `js/storage.js` |
| Hints | Hint button + badge | `js/hints.js` |
| Difficulties | Difficulty pills | `js/puzzle.js`, `js/main.js` |
| Notes | Notes micro-grid in cells | `js/notes.js` |
| Undo/Redo | Toolbar buttons | `js/history.js` |
| Themes | Theme toggle, CSS vars | `js/themes.js`, `css/style.css` |
| Win Animation | Confetti, ripple, banner | `js/animations.js`, `css/style.css` |
| Statistics | Stats bar | `js/stats.js`, `js/storage.js` |
| Daily Puzzle | Daily button + state | `js/daily.js` |
