# Getting Started with React Basics

This document outlines the steps taken to create this React project using Vite.

## Project Creation

### Step 1: Create Vite Project

Run the following command to create a new Vite project:

```bash
npm create vite@latest react-basics
```

### Step 2: Configuration Options

During the setup, the following options were selected:

- **Framework**: React
- **Variant**: JavaScript + SWC
- **Use rolldown-vite (Experimental)?**: No
- **Install with npm and start now?**: No

## Installation and Running

### Step 3: Navigate to Project Directory

```bash
cd react-basics
```

### Step 4: Install Dependencies

```bash
npm install
```

### Step 5: Open Project in IDE

Open the project in your IDE (Visual Studio Code):

```bash
code .
```

### Step 6: Start Development Server

```bash
npm run dev
```

## What You Get

This setup creates a React application with:

- **Vite** - Fast build tool and development server
- **React** - JavaScript library for building user interfaces
- **SWC** - Super-fast JavaScript/TypeScript compiler (alternative to Babel)

## Key Files and Their Purpose

Understanding the core files in your React project is essential for development.

### 1. `package.json` - Project Configuration

**Purpose**: Defines your project metadata, dependencies, and scripts.

**Key Functions**:
- **Scripts**: Commands you can run with `npm run`:
  - `dev` - Starts the development server
  - `build` - Creates a production-ready build
  - `lint` - Checks code quality
  - `preview` - Preview the production build locally
  
- **Dependencies**: 
  - `react` and `react-dom` - The core React libraries needed to build your app

- **DevDependencies**: Tools needed during development (Vite, ESLint, SWC plugin)

### 2. `index.html` - Entry Point HTML

**Purpose**: The root HTML file that loads your React application.

**Key Functions**:
- Contains a `<div id="root"></div>` element where your entire React app will be mounted
- Loads `src/main.jsx` as a module script, which is the JavaScript entry point
- Sets up basic HTML metadata (charset, viewport, title)

**Important**: Unlike traditional multi-page websites, this is a Single Page Application (SPA) - everything happens within this one HTML file.

### 3. `src/main.jsx` - JavaScript Entry Point

**Purpose**: Initializes and renders your React application.

**Key Functions**:
```javascript
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

- `createRoot()` - Modern React 18+ way to create a root for rendering
- Finds the `root` div from `index.html` and mounts the React app there
- `<StrictMode>` - A development tool that helps identify potential problems in your app
- Renders the main `<App />` component

**This is where React takes control** - everything from here is managed by React.

### 4. `src/App.jsx` - Main Application Component

**Purpose**: Your main React component - the starting point of your UI.

**Key Functions**:
```javascript
import { useState } from 'react'

function App() {
  const [count, setCount] = useState(0)

  return (
    <>
      <button onClick={() => setCount((count) => count + 1)}>
        count is {count}
      </button>
    </>
  )
}

export default App
```

**Key Concepts Demonstrated**:

- **Component Structure**: A function that returns JSX (HTML-like syntax in JavaScript)
- **useState Hook**: React's way to add state (data that can change) to components
  - `const [count, setCount] = useState(0)` creates a state variable `count` with initial value 0
  - `setCount()` is the function to update the count
  
- **Event Handling**: `onClick={() => setCount((count) => count + 1)}` runs when button is clicked
  
- **Re-rendering**: When state changes (via `setCount`), React automatically re-renders the component to show the updated count

- **Fragment**: `<>...</>` allows returning multiple elements without adding extra DOM nodes

- **Export**: `export default App` makes this component available to import elsewhere

## Data Flow Summary

Here's how everything connects:

1. Browser loads `index.html`
2. `index.html` loads `src/main.jsx` 
3. `main.jsx` creates a React root and renders `<App />`
4. `App.jsx` displays your UI with interactive state
5. When users interact (e.g., click button), React updates state and re-renders automatically

This is the foundation of every React application!

## Next Steps

After running `npm run dev`, your development server will start and you can access your React application in the browser (typically at `http://localhost:5173`).

Happy coding!
