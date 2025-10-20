# Tic-Tac-Toe • Ocean Professional (Astro)

An accessible, modern Tic-Tac-Toe web app built with Astro. Styled with the Ocean Professional theme (blue primary with amber accents), featuring a centered 3x3 grid, live status, and reset button.

Features
- Centered 3×3 clickable board using accessible buttons
- Alternate turns between X and O
- Status shows whose turn, winner, or draw (aria-live="polite")
- Reset button clears the board
- Ocean Professional theme: subtle shadows, rounded cards, gradient accents
- Works entirely client-side (no external services or environment variables)

Quick Start
1. Install dependencies:
   npm install
2. Start dev server:
   npm run dev
   The app runs on http://localhost:3000 (configured in astro.config.mjs)
3. Build & preview:
   npm run build
   npm run preview

File Structure
- src/pages/index.astro — Entry page using the TicTacToe component
- src/components/TicTacToe.astro — Interactive island with board logic
- src/styles/theme.css — Ocean Professional theme styles used by the components
- src/layouts/Layout.astro — App shell, metadata, and theme toggle

Accessibility
- Each cell is a button with an aria-label indicating position and content
- Status region has role="status" and aria-live="polite"
- Keyboard support: Enter/Space activate focused cells

Notes on Compliance Template
- This is a client-only game with no persistence or critical records.
- GxP-related comments and structure are included as placeholders for potential future regulated expansions (no audit trail or signatures implemented since not applicable here).

Testing (Placeholder)
- This starter does not include a test runner.
- If you add one, consider tests for:
  - Initial status and board rendering
  - Turn alternation and move validation
  - Winner detection and draw handling
  - Reset functionality

License
MIT
