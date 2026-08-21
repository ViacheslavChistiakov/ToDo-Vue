# Vue Task App

A small task/to-do list app built with Vue 3, TypeScript, and Vite. Add tasks, mark them done, filter by status, and remove them — with a responsive layout that works on phones, tablets, and desktops.

## Features

- **Add tasks** via a simple form, with inline validation (rejects empty/whitespace-only input).
- **Toggle completion** with a checkbox per task.
- **Remove tasks** individually.
- **Filter** the list by All / Todo / Done.
- **Progress counter** showing how many tasks are completed out of the total.
- **Animated list transitions** when tasks are added or removed (Vue `<TransitionGroup>`).
- **Responsive layout**: content reflows for narrow screens (filter buttons distribute evenly, long task titles wrap, and the remove button drops below the label instead of overflowing) and stays comfortably centered on wide screens.

## Tech stack

- [Vue 3](https://vuejs.org/) using `<script setup lang="ts">` single-file components
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/) as the dev server and build tool
- [Pico CSS](https://picocss.com/) (v2, loaded via CDN in `index.html`) for base styling, with small custom/scoped styles layered on top for layout and responsiveness

## Project structure

```
src/
├── App.vue                  # Root component: state, filtering logic, layout
├── main.ts                  # App entry point
├── style.css                # Minimal global reset (box-sizing, overflow guard)
├── types.ts                 # Task and TaskFilter types
└── components/
    ├── TaskForm.vue          # Input + validation for adding a new task
    ├── TaskList.vue          # Renders the (filtered) list of tasks
    └── FilterButton.vue      # A single filter toggle button (All/Todo/Done)
```

## Getting started

Install dependencies:

```bash
npm install
```

Run the dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Notes

- Tasks are kept in memory only (component state) — refreshing the page clears the list. There is no backend or persistence layer.
- Task IDs are generated with `crypto.randomUUID()`.
