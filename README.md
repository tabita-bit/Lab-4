# Todo CRUD App

A React application implementing full CRUD (Create, Read, Update, Delete) operations for a todo list, with local component state and no backend dependency.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Author](#author)

## Overview
This project implements a todo list manager in React, covering all four CRUD operations: adding a todo, listing todos, editing a todo in place, and deleting a todo. State is managed in the root `App` component and passed down to child components via props. It was built as part of coursework to practice component composition, state lifting, and controlled inputs.

## Features
- Add new todos via a text input
- List all todos, with an empty-state message when none exist
- Edit a todo in place (toggle between view and edit mode per item)
- Delete a todo
- Dark-themed UI

## Tech Stack
| Category   | Technology       |
|------------|-------------------|
| Framework  | React 19          |
| Build Tool | Vite              |
| Linting    | ESLint            |
| Language   | JavaScript (JSX)  |

## Project Structure
```
todo-crud-app/
├── public/                      # Static public assets
├── src/
│   ├── components/
│   │   ├── TodoInput.jsx     # Input field + Add button
│   │   ├── TodoList.jsx      # Renders the list, or an empty-state message
│   │   └── TodoItem.jsx      # Single todo — view/edit/delete
│   ├── assets/                # Static assets
│   ├── App.jsx                 # Root component — holds todos state, CRUD handlers
│   ├── App.css                 # App styling
│   ├── main.jsx                 # Entry point
│   └── index.css                # Base/global styles
├── .gitignore                   # Files/folders excluded from git
├── eslint.config.js             # ESLint rules
├── index.html                   # HTML entry point
├── package-lock.json            # Locked dependency versions
├── package.json                 # Project metadata & dependencies
└── vite.config.js               # Vite build configuration
```

## Getting Started

### Prerequisites
- Node.js (v18 or higher recommended)
- npm

### Installation
```bash
git clone https://github.com/tabita-bit/todo-crud-app.git
cd todo-crud-app
npm install
```

### Run the development server
```bash
npm run dev
```
Then open the local URL shown in the terminal (usually `http://localhost:5174`).

## Available Scripts
| Command           | Description                        |
|--------------------|-------------------------------------|
| `npm run dev`      | Start the development server        |
| `npm run build`    | Build the app for production        |
| `npm run preview`  | Preview the production build        |
| `npm run lint`     | Run ESLint checks                   |

## Author
Tabita Mali — [github.com/tabita-bit](https://github.com/tabita-bit)
