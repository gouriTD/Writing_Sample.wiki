
> Build your first React application in under 30 minutes.

| | |
|---|---|
| **Version** | React 18.x |
| **Audience** | Beginner to intermediate developers |
| **Last Updated** | March 2026 |

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step 1: Create a New React Project](#step-1-create-a-new-react-project)
4. [Step 2: Explore the Project Structure](#step-2-explore-the-project-structure)
5. [Step 3: Start the Development Server](#step-3-start-the-development-server)
6. [Step 4: Write Your First Component](#step-4-write-your-first-component)
7. [Step 5: Build for Production](#step-5-build-for-production)
8. [Troubleshooting](#troubleshooting)
9. [Next Steps](#next-steps)

---

## Overview

React is a JavaScript library for building user interfaces. Developed and maintained by Meta, React uses a component-based architecture that lets you build reusable UI pieces and compose them into complex applications.

By the end of this guide, you will be able to:

- Set up a React development environment on your local machine
- Create a new React project using Vite
- Understand and write JSX syntax
- Build and render your first React component
- Run the development server and preview your app in a browser

---

## Prerequisites

Before you begin, ensure your system meets the following requirements:

| Requirement | Minimum Version | How to Check |
|---|---|---|
| Node.js | v20.19+, v22.12+| `node --version` |
| npm | v9.0.0 or later | `npm --version` |
| Code editor | VS Code (recommended) | — |
| Web browser | Chrome or Firefox | — |

> **💡 Note:** If Node.js is not installed, download the LTS version from [[nodejs.org](https://nodejs.org/)](https://nodejs.org). npm is included automatically.

---

## Step 1: Create a New React Project

Vite is a modern build tool that offers significantly faster startup times and hot module replacement compared to older toolchains. This guide uses Vite to scaffold your React project.

### 1.1 Open your terminal

Open a terminal window (Command Prompt on Windows, Terminal on macOS/Linux) and navigate to the directory where you want to create your project.

### 1.2 Run the Vite scaffold command

Run the following command, replacing `my-react-app` with your preferred project name:

```bash
npm create vite@latest my-react-app -- --template react
```

When prompted, confirm the project name and select React as the framework. Vite scaffolds the project in seconds — much faster than older toolchains.

### 1.3 Navigate into the project folder and install dependencies

```bash
cd my-react-app
npm install
```

> **💡 Note:** The project name must be lowercase and cannot contain spaces. Use hyphens or underscores instead (e.g., `my-react-app` or `my_react_app`).

---

## Step 2: Explore the Project Structure

Once the setup completes, your project directory will contain the following files and folders:

```
my-react-app/
├── node_modules/       # Installed dependencies (do not edit)
├── public/
│   └── vite.svg        # Static assets served as-is
├── src/
│   ├── App.jsx         # Main application component
│   ├── App.css         # Styles for App component
│   ├── main.jsx        # Entry point — renders App into the DOM
│   ├── index.css       # Global styles
│   └── assets/         # Images and other static assets
├── index.html          # HTML entry point (at root, unlike CRA)
├── vite.config.js      # Vite configuration file
├── package.json        # Project metadata and scripts
└── README.md
```

- The `src/` folder is where all the source code resides. **Note:** that Vite places `index.html` at the project root rather than inside a `public/` folder — this is intentional and allows Vite to process it directly.

---

## Step 3: Start the Development Server

Run the following command from your project root to start the Vite development server:

```bash
npm run dev
```

Vite starts the server and displays a local URL in the terminal, typically `http://localhost:5173`. Open that URL in your browser to see the default React welcome screen.

> **💡 Note:** Unlike Create React App, Vite does not automatically open your browser. Copy the above URL from the terminal and paste it manually, or press `O` in the terminal to open it.

---

## Step 4: Write Your First Component

React applications are built from components — self-contained pieces of UI. Components are written as JavaScript functions that return JSX (a syntax extension that looks like HTML).

### 4.1 Open App.jsx

Open `src/App.jsx` in your code editor. You will see the default component that renders the welcome screen. Replace its contents with the following code:

```jsx
import React from 'react';
import './App.css';

function Greeting(props) {
  return (
    <div className="greeting">
      <h1>Hello, {props.name}!</h1>
      <p>Welcome to your first React app.</p>
    </div>
  );
}

function App() {
  return (
    <div className="App">
      <Greeting name="Developer" />
    </div>
  );
}

export default App;
```

### 4.2 Save the file

Press `Ctrl+S` (Windows/Linux) or `Cmd+S` (macOS) to save. Your browser should instantly update and display the greeting messages.

**Key concepts demonstrated above:**

- **Component** — A JavaScript function that returns JSX and represents a piece of UI.
- **JSX** — HTML-like syntax written inside JavaScript. React compiles it to standard JavaScript before it runs.
- **Props** — Short for properties — a way to pass data from a parent component to a child component.

### 4.3 The browser output
![sample-output](https://github.com/gouriTD/Writing_Sample/blob/main/smaple-output1.png)

---

## Step 5: Build for Production

When your application is ready to deploy, run the following command to create an optimized production build:

```bash
npm run build
```

Vite outputs optimized files to a `dist/` folder (not `build/` as in CRA). These files are minified and ready for hosting on any static file server or CDN.

---

## Troubleshooting

If you run into issues, refer to the table below for common problems and solutions:

| Problem | Solution |
|---|---|
| `npx: command not found` | Ensure Node.js v20.19+, v22.12+ is installed and your PATH is configured correctly. Restart your terminal and try again. |
| Port 5173 already in use | Vite will automatically try the next available port. Check the terminal output for the actual URL. |
| Blank screen in browser | Open the browser console (F12). Look for JavaScript errors and check that `main.jsx` correctly imports `App`. |
| Changes not reflected | Ensure you saved the file. If hot module replacement is not working, restart the dev server with `npm run dev`. |

---

## Next Steps

Now that you have your React app running, here are some recommended topics to explore:

1. **State management with `useState`** — Learn how to make components dynamic and interactive.
2. **Side effects with `useEffect`** — Fetch data from APIs and respond to lifecycle events.
3. **React Router** — Add navigation and multiple pages to your application.
4. **Component styling** — Explore CSS Modules, styled-components, or Tailwind CSS.

---

*For comprehensive documentation, visit the official React documentation at [[react.dev](https://react.dev/)](https://react.dev).*