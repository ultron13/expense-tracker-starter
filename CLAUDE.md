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

Single-page React app (Vite + React 19). State is managed entirely with `useState`; there is no global state library or routing.

**Component structure:**

- `App` — holds the `transactions` array in state and passes it down. The only write operation is `handleAdd`, passed to `TransactionForm` as `onAdd`.
- `Summary` — receives `transactions`, computes `totalIncome`, `totalExpenses`, and `balance` internally.
- `TransactionForm` — owns its own form field state; calls `onAdd(transaction)` on submit.
- `TransactionList` — owns filter state (`filterType`, `filterCategory`); receives `transactions` as a prop.

**Key data shape:** each transaction is `{ id, description, amount (number), type ("income"|"expense"), category, date }`.

The `categories` constant is duplicated in `TransactionForm` and `TransactionList` — a candidate for extraction to a shared file.

Styles are in `src/App.css` (flat, no CSS modules or utility framework). The `.delete-btn` class exists in CSS but delete functionality is not yet implemented — a placeholder for a future course exercise.
