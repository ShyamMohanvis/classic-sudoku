# Sudoku Daily Puzzle — Classic Brain Game

A browser Sudoku game with daily puzzles and a calendar view. Play on Easy,
Medium or Hard difficulty, track your streak, and challenge your brain every
day.

## Tech stack

- Vanilla JavaScript (ES modules) under `src/` — game logic in `src/game/`
  and `src/sudoku/`, screens in `src/screens/`, services in `src/services/`
- Vite 6 for development and builds

## Getting started

```bash
npm install
npm run dev
```

## Scripts

| Command           | Description                  |
| ----------------- | ---------------------------- |
| `npm run dev`     | Start the dev server (host)  |
| `npm run build`   | Build for production         |
| `npm run preview` | Preview the production build |

## Generating levels

`scripts/generate_levels.js` pre-generates 60 levels (20 easy, 20 medium,
20 hard) using the puzzle generator in `src/sudoku/generator.js` and writes
them to `src/game/levels.js`:

```bash
node scripts/generate_levels.js
```
