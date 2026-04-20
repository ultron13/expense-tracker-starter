# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # install dependencies
npm run dev       # start dev server at http://localhost:5173
npm run build     # production build
npm run lint      # run ESLint
npm run preview   # preview production build
```

## Architecture

Single-page React app (Vite + React 19). All application logic lives in `src/App.jsx` — there are no sub-components or routing. State is managed entirely with `useState`; there is no global state library.

**Known bug:** `amount` is stored as a string (from the input), so `totalIncome` and `totalExpenses` use string concatenation instead of numeric addition. The fix is to parse `amount` to a number before storing or reducing.

**Key data shape:** each transaction is `{ id, description, amount, type ("income"|"expense"), category, date }`.

Styles are in `src/App.css` (flat, no CSS modules or utility framework). The `.delete-btn` class exists in CSS but the delete button is not yet rendered in the JSX — a placeholder for a future feature.

This project is intentionally incomplete (a course starter): it has the bug above, minimal UI polish, and no delete functionality. These are meant to be fixed as course exercises.
