# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview
This is a vanilla JavaScript Battleship game (single-player vs computer AI). It is a purely client-side app with no backend or database — just HTML, CSS, and ES modules served as static files.

### Running the Application
The app uses ES module imports with absolute paths (e.g., `src="/main.js"`), so it **must** be served via HTTP (not `file://`). Use any static file server:

```bash
npx http-server . -p 8080 -c-1
```

Then open `http://localhost:8080/setup.html` (ship placement) or `http://localhost:8080/play.html` (gameplay).

### Testing
- `npm test` runs Jest, but there are currently **no test files** in the repo. Jest exits with code 1 (no tests found).
- Use `npx jest --passWithNoTests` if you need a zero-exit-code test run.

### Linting
No ESLint or other linter is configured in this project.

### Key Architecture Notes
- Entry point: `main.js` imports from `modules/` directory.
- `modules/cfig.js` — core game config, grid setup, click handling, turn logic.
- `modules/p2.js` — computer AI (random ship placement, shot generation).
- `modules/ships.js` — ship state management, hit/sunk detection.
- `modules/state.js` — turn state management.
- The project uses `"type": "module"` in `package.json` (ES modules throughout).
