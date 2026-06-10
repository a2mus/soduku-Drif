# Feature Specification: 5×5 Sudoku Browser Game

**Feature Branch**: `001-sudoku-game`

**Created**: 2026-06-10

**Status**: Draft

**Input**: User description: "Create a browser-based 5×5 Sudoku game with timer, best times, hints, multiple difficulties, notes/pencil marks, undo/redo, dark/light themes, win animation, statistics tracking, and daily puzzle."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Play a Complete Puzzle (Priority: P1)

A player opens the game, sees a 5×5 Sudoku grid with some cells pre-filled, and fills in the remaining cells with digits 1–5. Each row, column, and region must contain every digit exactly once. When the puzzle is complete, the game celebrates the win.

**Why this priority**: This is the core gameplay loop — without it, there is no game. Every other feature builds on top of this.

**Independent Test**: Can be tested by loading the page, clicking empty cells, entering digits 1–5 via number pad or keyboard, and verifying the win condition triggers when all cells are correctly filled.

**Acceptance Scenarios**:

1. **Given** the game has loaded, **When** the player views the grid, **Then** a 5×5 grid is displayed with pre-filled (given) cells and empty cells, and the given cells cannot be modified.
2. **Given** the player clicks an empty cell, **When** they press a digit (1–5) on the number pad or keyboard, **Then** the digit appears in the cell.
3. **Given** the player enters a digit that conflicts with the same row, column, or region, **When** the digit is placed, **Then** the conflicting cells are visually highlighted in red.
4. **Given** all cells are filled correctly, **When** the last digit is placed, **Then** the game detects the win and displays a celebration animation.
5. **Given** the player has won, **When** the celebration ends, **Then** a "New Game" option is presented.

---

### User Story 2 - Choose Difficulty and Start New Game (Priority: P1)

A player selects a difficulty level (Easy, Medium, or Hard) and starts a new puzzle. The difficulty determines how many cells are pre-filled — Easy has more given digits, Hard has fewer.

**Why this priority**: Without difficulty selection, the game has no replayability or progression. This is essential for the core experience.

**Independent Test**: Can be tested by clicking each difficulty pill and verifying the grid resets with the correct number of pre-filled cells.

**Acceptance Scenarios**:

1. **Given** the game is loaded, **When** the player clicks "Easy", **Then** a new puzzle is generated with approximately 15–17 given digits (out of 25).
2. **Given** the game is loaded, **When** the player clicks "Medium", **Then** a new puzzle is generated with approximately 11–14 given digits.
3. **Given** the game is loaded, **When** the player clicks "Hard", **Then** a new puzzle is generated with approximately 7–10 given digits.
4. **Given** a game is in progress, **When** the player switches difficulty, **Then** a new puzzle replaces the current one and the timer resets.

---

### User Story 3 - Track Time and Beat Records (Priority: P2)

A timer starts when the player begins a puzzle and stops when the puzzle is completed. The player's best time per difficulty is saved and displayed.

**Why this priority**: Timekeeping adds challenge and motivation. Best times encourage replay. Together they transform a one-off puzzle into a competitive experience.

**Independent Test**: Can be tested by starting a puzzle, observing the timer increment, completing the puzzle, and verifying the time is saved as best time for that difficulty.

**Acceptance Scenarios**:

1. **Given** the player places the first digit, **When** the timer starts, **Then** it displays elapsed time in `MM:SS` format.
2. **Given** the puzzle is completed, **When** the win is detected, **Then** the timer stops and the final time is displayed.
3. **Given** the completion time is faster than the saved best time for that difficulty, **When** the win is detected, **Then** a "New Record!" indicator is shown and the best time is updated.
4. **Given** the player closes the browser and returns, **When** the stats bar is displayed, **Then** the best times are still visible (persisted in localStorage).

---

### User Story 4 - Use Notes and Pencil Marks (Priority: P2)

A player toggles "Notes mode" to annotate empty cells with candidate digits (possible values). Notes help the player reason through the puzzle without committing to a final answer.

**Why this priority**: Notes are a core Sudoku mechanic that experienced players expect. Without them, harder puzzles become frustrating.

**Independent Test**: Can be tested by toggling Notes mode on, clicking a cell, pressing multiple digits, and verifying small candidate numbers appear in the cell without replacing each other.

**Acceptance Scenarios**:

1. **Given** Notes mode is off, **When** the player clicks the Notes button (or presses N), **Then** Notes mode toggles on with a visual indicator.
2. **Given** Notes mode is on, **When** the player presses a digit in a selected empty cell, **Then** the digit appears as a small pencil mark alongside other existing pencil marks.
3. **Given** a cell has pencil marks, **When** the player presses a digit that is already noted, **Then** that pencil mark is removed (toggle behavior).
4. **Given** a cell has pencil marks, **When** the player turns Notes mode off and enters a final digit, **Then** the pencil marks are replaced by the final digit.

---

### User Story 5 - Undo and Redo Moves (Priority: P2)

A player can undo their last move(s) and redo them if needed. This removes the fear of making mistakes and encourages experimentation.

**Why this priority**: Undo/redo is a quality-of-life feature that significantly reduces frustration, especially on harder puzzles.

**Independent Test**: Can be tested by placing a digit, pressing undo, verifying the digit is removed, pressing redo, and verifying it reappears.

**Acceptance Scenarios**:

1. **Given** the player has placed a digit, **When** they press Undo (or Ctrl+Z), **Then** the last move is reversed and the cell returns to its previous state.
2. **Given** the player has undone a move, **When** they press Redo (or Ctrl+Y), **Then** the undone move is reapplied.
3. **Given** the player has undone a move, **When** they place a new digit, **Then** the redo history is cleared.
4. **Given** no moves have been made, **When** the player presses Undo, **Then** nothing happens and the button appears disabled.

---

### User Story 6 - Get Hints When Stuck (Priority: P2)

A player who is stuck can request a hint. The game reveals the correct digit for a selected cell (or a random empty cell if none is selected). Each puzzle allows a limited number of hints (3).

**Why this priority**: Hints prevent players from abandoning puzzles out of frustration. They keep engagement high while maintaining challenge.

**Independent Test**: Can be tested by selecting an empty cell, pressing the hint button, and verifying the correct digit is placed and the hint counter decrements.

**Acceptance Scenarios**:

1. **Given** the player selects an empty cell, **When** they press Hint (or H), **Then** the correct digit appears in the cell with a golden glow effect.
2. **Given** no cell is selected, **When** the player presses Hint, **Then** a random empty cell is selected and filled with the correct digit.
3. **Given** the player has used all 3 hints, **When** they press Hint, **Then** nothing happens and a tooltip shows "No hints remaining".
4. **Given** a hint-filled cell, **When** the player tries to modify it, **Then** the cell is locked (treated as a given cell).

---

### User Story 7 - Switch Between Dark and Light Themes (Priority: P3)

A player can toggle between dark and light visual themes. The preference is remembered across sessions.

**Why this priority**: Theme support is a modern UX expectation but not essential for gameplay. It enhances comfort for different lighting conditions.

**Independent Test**: Can be tested by clicking the theme toggle, verifying all colors change, closing and reopening the page, and confirming the chosen theme persists.

**Acceptance Scenarios**:

1. **Given** the game loads for the first time, **When** no theme preference exists, **Then** the dark theme is applied by default.
2. **Given** the dark theme is active, **When** the player clicks the theme toggle (🌙/☀️), **Then** all colors smoothly transition to the light theme.
3. **Given** the player has chosen a theme, **When** they close and reopen the game, **Then** their theme preference is preserved.

---

### User Story 8 - View Game Statistics (Priority: P3)

A player can see their game statistics including total games played, games won, win rate, current streak, and best streak. Stats persist across browser sessions.

**Why this priority**: Statistics add long-term engagement and a sense of progression, but the game is fully playable without them.

**Independent Test**: Can be tested by playing and completing multiple games and verifying the stats bar updates correctly.

**Acceptance Scenarios**:

1. **Given** the player completes a puzzle, **When** the win is detected, **Then** games played and games won counters increment.
2. **Given** the player has completed consecutive puzzles, **When** the stats bar updates, **Then** the current streak counter reflects the consecutive wins.
3. **Given** the player has never played, **When** the stats bar is displayed, **Then** a friendly empty state message is shown instead of zeros.

---

### User Story 9 - Play the Daily Puzzle (Priority: P3)

A player can play a "Daily Puzzle" — a puzzle that is the same for all players on a given day (generated from the date as seed). Once completed, it shows the completion time and a "come back tomorrow" message.

**Why this priority**: The daily puzzle adds a retention hook and a sense of shared experience, but is not essential for core gameplay.

**Independent Test**: Can be tested by clicking "Daily Puzzle", completing it, verifying the completion state persists, and checking that the same puzzle appears when reloading on the same day.

**Acceptance Scenarios**:

1. **Given** the player clicks "Daily Puzzle", **When** the puzzle loads, **Then** a puzzle is generated deterministically from the current date (same puzzle every reload on the same day).
2. **Given** the player completes the daily puzzle, **When** the win is detected, **Then** the daily puzzle is marked as complete with the time shown.
3. **Given** the daily puzzle is already completed, **When** the player clicks "Daily Puzzle" again, **Then** a message shows "Already completed today" with the completion time and a "Play Random Puzzle" option.
4. **Given** a new day arrives, **When** the player opens the game, **Then** a new daily puzzle is available.

---

### User Story 10 - Win Celebration (Priority: P3)

When the player completes a puzzle, a satisfying visual celebration occurs — confetti particles, grid glow effects, and a "Puzzle Complete!" banner.

**Why this priority**: Celebration provides emotional reward and delight. The game works without it, but it transforms the experience from functional to memorable.

**Independent Test**: Can be tested by completing a puzzle and observing the celebration animation plays.

**Acceptance Scenarios**:

1. **Given** the player places the final correct digit, **When** the win is detected, **Then** a brief pause (200ms) is followed by a confetti particle effect.
2. **Given** the celebration is playing, **When** the grid glows, **Then** cells illuminate with a staggered ripple from the center outward.
3. **Given** the celebration is complete, **When** the banner appears, **Then** a "Puzzle Complete!" message slides in with the completion time and a "New Game" button.

---

### Edge Cases

- What happens when the player clears localStorage? → Game resets to default state (dark theme, no stats, no saved game). No error is shown.
- What happens if the player starts a puzzle and navigates away? → Current game state is auto-saved to localStorage and restored on return.
- What happens if the puzzle generator takes too long? → A fallback set of pre-computed puzzles is used (should not happen for 5×5 grids).
- What happens when all 5 instances of a digit are placed? → The corresponding number pad button becomes visually disabled.
- What happens if the player resizes the browser mid-game? → Grid and controls adapt responsively without losing game state.
- What happens if two conflicting digits are in the same cell's row AND column AND region? → All three sets of conflicting cells are highlighted simultaneously.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST display a 5×5 interactive grid with 5 irregular pentomino-shaped regions.
- **FR-002**: System MUST generate valid 5×5 Sudoku puzzles with exactly one unique solution.
- **FR-003**: System MUST allow players to input digits 1–5 into empty cells via on-screen number pad or keyboard (1–5 keys).
- **FR-004**: System MUST prevent modification of pre-filled (given) cells.
- **FR-005**: System MUST highlight conflicting digits in real-time when a placed digit violates row, column, or region constraints.
- **FR-006**: System MUST detect when the puzzle is correctly completed and trigger the win state.
- **FR-007**: System MUST support three difficulty levels (Easy, Medium, Hard) that control the number of pre-filled cells.
- **FR-008**: System MUST display a running timer that starts on first interaction and stops on win.
- **FR-009**: System MUST save and display the best completion time per difficulty level.
- **FR-010**: System MUST provide a Notes/Pencil Marks mode allowing players to annotate cells with candidate digits.
- **FR-011**: System MUST support unlimited undo and redo of all moves (digit placement, erasure, note toggle).
- **FR-012**: System MUST provide up to 3 hints per puzzle that reveal the correct digit for a cell.
- **FR-013**: System MUST support dark and light themes with smooth transition and persistent preference.
- **FR-014**: System MUST display a win celebration animation (confetti, grid glow, banner) upon puzzle completion.
- **FR-015**: System MUST track and display game statistics (games played, won, win rate, current streak, best streak).
- **FR-016**: System MUST provide a daily puzzle generated deterministically from the current date.
- **FR-017**: System MUST auto-save game state to localStorage after every move for crash recovery.
- **FR-018**: System MUST support keyboard navigation (arrow keys for grid, shortcuts for tools).
- **FR-019**: System MUST support responsive layout across desktop (≥768px), tablet (<768px), and mobile (<400px).
- **FR-020**: System MUST provide an erase function to clear a user-entered cell.
- **FR-021**: System MUST respect `prefers-reduced-motion` by disabling animations when the user has this OS setting enabled.

### Key Entities

- **Puzzle**: A complete game instance consisting of a 5×5 grid, its unique solution, the region map, and the difficulty level.
- **Cell**: A single position in the grid, identified by row (0–4) and column (0–4). Can be: empty, given (pre-filled), user-entered, or hint-revealed.
- **Region**: One of 5 groups of 5 cells forming irregular pentomino shapes. Each region must contain digits 1–5 exactly once.
- **Move**: A player action (place digit, erase digit, toggle note) recorded in the history stack for undo/redo.
- **Game Statistics**: Aggregate player performance data: games played, games won, current streak, best streak, best times per difficulty.
- **Daily Puzzle**: A puzzle instance seeded by the calendar date, ensuring the same puzzle is generated for any player on the same day.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Players can complete an Easy puzzle in under 5 minutes on average.
- **SC-002**: The game loads and displays a playable grid in under 1 second.
- **SC-003**: Puzzle generation produces a valid, unique-solution puzzle in under 100 milliseconds.
- **SC-004**: All game features (timer, hints, notes, undo/redo, themes, stats, daily) are functional and accessible.
- **SC-005**: The game is fully playable using keyboard only (no mouse required).
- **SC-006**: The game works correctly in Chrome, Firefox, Safari, and Edge.
- **SC-007**: Game state survives browser close and reopen without data loss.
- **SC-008**: The daily puzzle produces the same grid for any player on the same calendar day.
- **SC-009**: All text meets WCAG AA contrast requirements (4.5:1 for normal text).
- **SC-010**: The game is playable on screens as small as 320px wide without horizontal scrolling.

## Assumptions

- The game uses a fixed, predefined pentomino region layout (not randomly generated regions per puzzle).
- The 5×5 Sudoku variant is less well-known than 9×9, so the rules will be briefly explained on the page or via a tooltip.
- "Easy" means 15–17 given digits, "Medium" means 11–14, "Hard" means 7–10 — exact counts may be tuned during implementation to ensure enjoyable difficulty.
- The daily puzzle seed uses the UTC date (`YYYY-MM-DD`) to ensure consistency across time zones.
- The win animation is CSS-only (no external animation libraries) and completes within 2.5 seconds.
- Players use modern browsers (Chrome 90+, Firefox 90+, Safari 15+, Edge 90+) — no IE11 or legacy support.
- The game is single-player only — no multiplayer, no leaderboards, no server interaction.
- localStorage is available and not disabled (if disabled, the game still works but stats/preferences are not saved).
