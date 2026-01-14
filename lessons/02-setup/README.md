# Module 02: Setting up React Environment

## Learning Objectives

By the end of this lesson, you will be able to:
- Install Node.js and npm on your system
- Understand what Node.js and npm are and why they're needed
- Create a new React application using Vite and Create React App
- Understand the React project structure
- Run a React development server
- Make basic modifications to a React app
- Use browser developer tools with React

## Prerequisites

Before we begin, you should have:
- Basic knowledge of HTML, CSS, and JavaScript
- A code editor (VS Code is recommended)
- A modern web browser (Chrome, Firefox, or Edge)
- An internet connection for initial setup

## What You'll Need

### 1. Node.js and npm

**Node.js** is a JavaScript runtime that allows you to run JavaScript outside the browser. We need it for:
- Running build tools
- Managing packages (libraries)
- Running a development server

**npm (Node Package Manager)** comes with Node.js and is used to:
- Install React and other libraries
- Manage project dependencies
- Run scripts

```mermaid
graph LR
    A[Node.js] --> B[Run JavaScript on Computer]
    A --> C[Includes npm]
    C --> D[Install Packages]
    C --> E[Manage Dependencies]
    C --> F[Run Scripts]
```

## Installation Guide

### Step 1: Install Node.js and npm

#### Windows:
1. Visit [nodejs.org](https://nodejs.org)
2. Download the LTS (Long Term Support) version
3. Run the installer
4. Follow the installation wizard (keep default settings)
5. Restart your computer

#### macOS:
```bash
# Using Homebrew (recommended)
brew install node

# Or download from nodejs.org
```

#### Linux (Ubuntu/Debian):
```bash
# Update package list
sudo apt update

# Install Node.js
sudo apt install nodejs npm

# Verify installation
node --version
npm --version
```

### Step 2: Verify Installation

Open your terminal/command prompt and run:

```bash
# Check Node.js version (should be 18.x or higher)
node --version
# Output: v20.10.0

# Check npm version (should be 9.x or higher)
npm --version
# Output: 10.2.3
```

### Step 3: Install a Code Editor

**VS Code (Recommended):**
1. Download from [code.visualstudio.com](https://code.visualstudio.com)
2. Install the following extensions:
   - **ES7+ React/Redux/React-Native snippets**: Provides code snippets
   - **Prettier - Code formatter**: Auto-formats your code
   - **ESLint**: Highlights code issues
   - **Auto Rename Tag**: Auto-renames paired HTML/JSX tags
   - **Bracket Pair Colorizer**: Makes brackets easier to identify

## Creating Your First React Application

### Method 1: Using Vite (Recommended - Faster)

Vite is a modern build tool that's significantly faster than older tools.

```bash
# Create a new React project with Vite
npm create vite@latest my-react-app -- --template react

# Navigate into the project directory
cd my-react-app

# Install dependencies
npm install

# Start the development server
npm run dev
```

**What happens:**
1. `npm create vite@latest` - Uses Vite's project creation tool
2. `my-react-app` - Name of your project (can be anything)
3. `--template react` - Use React template
4. `npm install` - Installs all required packages
5. `npm run dev` - Starts development server

### Method 2: Using Create React App (Traditional)

Create React App is the official React tool, but it's slower than Vite.

```bash
# Create a new React application
npx create-react-app my-react-app

# Navigate into the project directory
cd my-react-app

# Start the development server
npm start
```

**Note:** `npx` comes with npm and runs packages without installing them globally.

## Understanding the Project Structure

### Vite Project Structure

```
my-react-app/
├── node_modules/          # Installed packages (don't edit)
├── public/                # Static assets
│   └── vite.svg          # Vite logo
├── src/                   # Source code (where you work)
│   ├── assets/           # Images, fonts, etc.
│   ├── App.css           # App component styles
│   ├── App.jsx           # Main App component
│   ├── index.css         # Global styles
│   └── main.jsx          # Entry point
├── .gitignore            # Files to ignore in Git
├── index.html            # HTML template
├── package.json          # Project dependencies and scripts
├── package-lock.json     # Locked versions of dependencies
├── README.md             # Project documentation
└── vite.config.js        # Vite configuration
```

### File Explanations

#### package.json
This file contains metadata about your project and lists all dependencies.

```json
{
  "name": "my-react-app",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",              // Start development server
    "build": "vite build",      // Build for production
    "preview": "vite preview"   // Preview production build
  },
  "dependencies": {
    "react": "^18.3.1",         // React library
    "react-dom": "^18.3.1"      // React DOM renderer
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^6.0.5"
  }
}
```

#### main.jsx (Entry Point)
This is where your React app starts.

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

// Find the root element in index.html
// Render the App component into it
createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

#### App.jsx (Main Component)
Your main application component.

```jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [count, setCount] = useState(0)

  return (
    <div className="App">
      <h1>Hello React!</h1>
      <button onClick={() => setCount(count + 1)}>
        Count is {count}
      </button>
    </div>
  )
}

export default App
```

#### index.html
The HTML file that loads your React app.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vite + React</title>
  </head>
  <body>
    <!-- React app will be inserted here -->
    <div id="root"></div>
    <!-- This script loads your React application -->
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

## How React Apps Work

```mermaid
graph TD
    A[index.html] --> B[Loads main.jsx]
    B --> C[Imports App.jsx]
    C --> D[Renders App Component]
    D --> E[React Creates Virtual DOM]
    E --> F[Updates Real DOM]
    F --> G[Browser Displays UI]
```

## Development Server

### Starting the Server

```bash
# For Vite
npm run dev

# For Create React App
npm start
```

The server will start and you'll see output like:

```
VITE v6.0.5  ready in 487 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
➜  press h + enter to show help
```

Open `http://localhost:5173` in your browser.

### Features of Development Server

1. **Hot Module Replacement (HMR)**: Changes appear instantly without full page reload
2. **Error Overlay**: Errors display directly in the browser
3. **Fast Refresh**: React components reload while preserving state
4. **Port Flexibility**: Automatically uses a different port if 5173 is busy

## Making Your First Changes

Let's modify the App component to create a simple welcome page.

### Step 1: Open App.jsx

```jsx
import { useState } from 'react'
import './App.css'

function App() {
  // State to store user's name
  const [name, setName] = useState('')

  return (
    <div className="App">
      {/* Main heading */}
      <h1>Welcome to React!</h1>

      {/* Description */}
      <p>This is your first React application.</p>

      {/* Input field */}
      <input
        type="text"
        placeholder="Enter your name"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />

      {/* Conditional greeting */}
      {name && <h2>Hello, {name}! 👋</h2>}
    </div>
  )
}

export default App
```

### Step 2: Update App.css

```css
.App {
  text-align: center;
  max-width: 600px;
  margin: 50px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #61dafb;
  font-size: 2.5em;
  margin-bottom: 10px;
}

p {
  color: #666;
  font-size: 1.2em;
  margin-bottom: 30px;
}

input {
  padding: 12px 20px;
  font-size: 16px;
  border: 2px solid #61dafb;
  border-radius: 5px;
  width: 300px;
  outline: none;
  transition: border-color 0.3s;
}

input:focus {
  border-color: #21a1f1;
}

h2 {
  color: #333;
  margin-top: 20px;
  animation: fadeIn 0.5s;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

### Step 3: Save and View

Save the files and watch the browser automatically update!

## Browser Developer Tools

### React Developer Tools

Install the React Developer Tools extension:
- [Chrome Extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox Extension](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

**Features:**
1. **Components Tab**: Inspect React component tree
2. **Profiler Tab**: Measure component performance
3. **Props and State**: View and edit component data
4. **Hooks**: See all hooks in a component

```mermaid
graph LR
    A[React DevTools] --> B[Components Tab]
    A --> C[Profiler Tab]
    B --> D[View Props]
    B --> E[View State]
    B --> F[View Hooks]
    C --> G[Performance Analysis]
```

### Using the Console

```jsx
function App() {
  const [count, setCount] = useState(0)

  // Log to console for debugging
  console.log('Current count:', count)

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>
    </div>
  )
}
```

## Common npm Commands

```bash
# Install a package
npm install package-name

# Install a development dependency
npm install --save-dev package-name

# Uninstall a package
npm uninstall package-name

# Update packages
npm update

# Check for outdated packages
npm outdated

# Run a script defined in package.json
npm run script-name

# Start development server
npm run dev      # Vite
npm start        # Create React App

# Build for production
npm run build

# Preview production build
npm run preview  # Vite only
```

## Project Management

### Creating Multiple Projects

```bash
# Create different projects in different folders
npm create vite@latest project-1 -- --template react
npm create vite@latest project-2 -- --template react
npm create vite@latest project-3 -- --template react
```

### Switching Between Projects

```bash
# Stop current server (Ctrl + C)
# Navigate to different project
cd ../other-project
# Start that project's server
npm run dev
```

## Build for Production

When your app is ready to deploy:

```bash
# Build optimized production files
npm run build
```

This creates a `dist` folder with optimized files:
- Minified JavaScript
- Optimized CSS
- Compressed assets
- Ready to deploy to any web server

## Troubleshooting Common Issues

### Issue 1: "npm not found"

**Solution:** Node.js not installed or not in PATH.
```bash
# Reinstall Node.js and check PATH environment variable
```

### Issue 2: Port Already in Use

**Solution:** Another app is using the port.
```bash
# Kill the process or use a different port
npm run dev -- --port 3000
```

### Issue 3: Module Not Found

**Solution:** Dependencies not installed.
```bash
# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Issue 4: Permission Errors (Linux/Mac)

**Solution:** Don't use sudo with npm.
```bash
# Fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
# Add to PATH in ~/.bashrc or ~/.zshrc
export PATH=~/.npm-global/bin:$PATH
```

### Issue 5: Slow Installation

**Solution:** Try using a faster package manager.
```bash
# Install pnpm (faster alternative to npm)
npm install -g pnpm

# Use pnpm instead
pnpm create vite my-app -- --template react
```

## Practical Exercises

### Exercise 1: Setup Checklist

Complete the following:
- [ ] Install Node.js and npm
- [ ] Verify installation with `node --version` and `npm --version`
- [ ] Install VS Code and recommended extensions
- [ ] Create a new React app with Vite
- [ ] Start the development server
- [ ] Install React Developer Tools in your browser

### Exercise 2: Explore the Project

1. Open your React project in VS Code
2. Identify and open each file in the project structure
3. Read the default code in `main.jsx` and `App.jsx`
4. Try to understand what each file does

### Exercise 3: Make Modifications

Create a simple counter app:

```jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [count, setCount] = useState(0)

  const increment = () => setCount(count + 1)
  const decrement = () => setCount(count - 1)
  const reset = () => setCount(0)

  return (
    <div className="App">
      <h1>Counter App</h1>
      <div className="counter-display">
        <h2>{count}</h2>
      </div>
      <div className="button-group">
        <button onClick={decrement}>-</button>
        <button onClick={reset}>Reset</button>
        <button onClick={increment}>+</button>
      </div>
    </div>
  )
}

export default App
```

Style it with this CSS:

```css
.App {
  text-align: center;
  padding: 50px;
}

.counter-display {
  margin: 30px 0;
}

.counter-display h2 {
  font-size: 4em;
  color: #61dafb;
  margin: 0;
}

.button-group {
  display: flex;
  gap: 10px;
  justify-content: center;
}

button {
  padding: 15px 30px;
  font-size: 1.5em;
  border: none;
  border-radius: 5px;
  background-color: #61dafb;
  color: white;
  cursor: pointer;
  transition: background-color 0.3s;
}

button:hover {
  background-color: #21a1f1;
}

button:active {
  transform: scale(0.95);
}
```

### Exercise 4: Experiment with React DevTools

1. Open your counter app in the browser
2. Open React DevTools (Components tab)
3. Find the App component
4. View its state (should show count)
5. Try clicking buttons and watch state change
6. Try manually editing the state value in DevTools

### Exercise 5: Create a New Component

Create a separate file `src/Welcome.jsx`:

```jsx
function Welcome({ name }) {
  return (
    <div className="welcome">
      <h2>Welcome, {name}!</h2>
      <p>Thanks for learning React!</p>
    </div>
  )
}

export default Welcome
```

Import and use it in `App.jsx`:

```jsx
import Welcome from './Welcome'

function App() {
  return (
    <div className="App">
      <h1>My React App</h1>
      <Welcome name="Alice" />
      <Welcome name="Bob" />
    </div>
  )
}

export default App
```

## Key Takeaways

1. **Node.js and npm** are required for React development
2. **Vite** is the recommended tool for creating new React apps (faster than CRA)
3. **Project structure** includes `src/` for code, `public/` for static assets
4. **main.jsx** is the entry point that renders your App component
5. **Development server** provides HMR and automatic browser refresh
6. **React DevTools** helps you inspect components, props, and state
7. **npm commands** manage dependencies and run development tasks
8. **Component-based structure** starts with App.jsx and grows from there

## Best Practices

1. **Keep Dependencies Updated**: Regularly run `npm update`
2. **Use .gitignore**: Never commit `node_modules/` to version control
3. **One Project Per Folder**: Don't nest React projects
4. **Use Descriptive Names**: Name your project clearly (e.g., `todo-app`, not `project1`)
5. **Install DevTools**: React Developer Tools are essential for debugging
6. **Learn npm Scripts**: Understand what each script in package.json does
7. **Use Version Control**: Initialize git right after creating the project

## Common File Extensions

- `.jsx` - JavaScript files with JSX syntax
- `.js` - Plain JavaScript files
- `.css` - Stylesheet files
- `.json` - Configuration files

**Note:** In modern React, you can use either `.js` or `.jsx` for components. We use `.jsx` for clarity.

## What's Next?

Now that you have your development environment set up, we're ready to dive into React components!

**Next Lesson:** [Module 03: React Components Basics](../03-components/README.md)

---

## Quick Reference

### Create New Project
```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

### Essential npm Commands
```bash
npm install           # Install dependencies
npm run dev          # Start dev server
npm run build        # Build for production
npm install package  # Add a package
```

### VS Code Shortcuts
- `Ctrl + P` - Quick file open
- `Ctrl + Shift + P` - Command palette
- `Ctrl + /` - Toggle comment
- `Alt + Up/Down` - Move line up/down
- `Ctrl + D` - Select next occurrence

---

**Happy Coding! 💻**
