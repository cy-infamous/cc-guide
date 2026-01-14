# Lesson 12: React Router Setup

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what routing is and why it's essential for SPAs
- Install and configure React Router in your application
- Create basic routes and navigate between pages
- Understand the core React Router components
- Set up a multi-page React application structure
- Use different router types (BrowserRouter, HashRouter)
- Implement a basic navigation structure
- Understand the difference between traditional and SPA routing

## What is Routing?

Routing is the mechanism that allows users to navigate between different pages or views in a web application. In traditional websites, each page is a separate HTML file. In React (a Single Page Application), routing enables multiple "pages" within a single HTML file by dynamically rendering different components.

### Traditional vs SPA Routing

```mermaid
graph TD
    subgraph Traditional Multi-Page
        A1[User clicks link] --> B1[Browser requests new page]
        B1 --> C1[Server sends HTML]
        C1 --> D1[Full page reload]
        D1 --> E1[New page displays]
    end

    subgraph React SPA
        A2[User clicks link] --> B2[Router intercepts]
        B2 --> C2[URL updates]
        C2 --> D2[Component switches]
        D2 --> E2[No page reload!]
    end

    style A1 fill:#F44336,stroke:#333,stroke-width:2px,color:#fff
    style E1 fill:#F44336,stroke:#333,stroke-width:2px,color:#fff
    style A2 fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style E2 fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
```

## Why React Router?

- **Single Page Experience**: No full page reloads
- **Fast Navigation**: Instant page transitions
- **Browser History**: Back/forward buttons work correctly
- **Bookmarkable URLs**: Each view has its own URL
- **SEO Friendly**: Search engines can index different routes
- **Clean Code**: Separates views into logical components

## Theory Explanation

### React Router Core Concepts

```mermaid
graph LR
    A[React Router] --> B[BrowserRouter]
    A --> C[Routes]
    A --> D[Route]
    A --> E[Link]
    A --> F[Navigate]

    B --> B1[Wraps entire app]
    C --> C1[Container for routes]
    D --> D1[Defines path-component mapping]
    E --> E1[Navigation links]
    F --> F1[Programmatic navigation]

    style A fill:#FF6B6B,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#4ECDC4,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#95E1D3,stroke:#333,stroke-width:2px,color:#000
    style D fill:#F38181,stroke:#333,stroke-width:2px,color:#fff
```

### Key Components

1. **BrowserRouter**: Provides routing context to your app
2. **Routes**: Container for all Route components
3. **Route**: Defines a route (path + component)
4. **Link**: Creates navigation links (instead of `<a>` tags)
5. **Navigate**: Programmatically redirect users

## Installation

First, install React Router:

```bash
npm install react-router-dom
```

## Code Examples

### Example 1: Basic Router Setup

```jsx
// src/App.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import About from './pages/About';
import Contact from './pages/Contact';

function App() {
  return (
    // BrowserRouter wraps the entire application
    <BrowserRouter>
      {/* Routes container holds all Route definitions */}
      <Routes>
        {/* Each Route maps a path to a component */}
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

```jsx
// src/pages/Home.jsx
function Home() {
  return (
    <div className="page">
      <h1>Home Page</h1>
      <p>Welcome to our React application!</p>
    </div>
  );
}

export default Home;
```

```jsx
// src/pages/About.jsx
function About() {
  return (
    <div className="page">
      <h1>About Us</h1>
      <p>Learn more about our company and mission.</p>
    </div>
  );
}

export default About;
```

```jsx
// src/pages/Contact.jsx
function Contact() {
  return (
    <div className="page">
      <h1>Contact Us</h1>
      <p>Get in touch with our team.</p>
    </div>
  );
}

export default Contact;
```

### Example 2: Adding Navigation

```jsx
// src/components/Navbar.jsx
import { Link } from 'react-router-dom';

function Navbar() {
  return (
    <nav className="navbar">
      <div className="nav-brand">
        <Link to="/">MyApp</Link>
      </div>

      <ul className="nav-links">
        {/* Link components for client-side navigation */}
        <li>
          <Link to="/">Home</Link>
        </li>
        <li>
          <Link to="/about">About</Link>
        </li>
        <li>
          <Link to="/contact">Contact</Link>
        </li>
      </ul>
    </nav>
  );
}

export default Navbar;
```

```jsx
// src/App.jsx - Updated with Navbar
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Navbar from './components/Navbar';
import Home from './pages/Home';
import About from './pages/About';
import Contact from './pages/Contact';

function App() {
  return (
    <BrowserRouter>
      {/* Navbar appears on all pages */}
      <Navbar />

      <div className="container">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/contact" element={<Contact />} />
        </Routes>
      </div>
    </BrowserRouter>
  );
}

export default App;
```

### Example 3: Layout Component

```jsx
// src/components/Layout.jsx
import { Outlet } from 'react-router-dom';
import Navbar from './Navbar';
import Footer from './Footer';

function Layout() {
  return (
    <div className="app-layout">
      {/* Navigation bar at the top */}
      <Navbar />

      {/* Main content area */}
      <main className="main-content">
        {/* Outlet renders the matched child route */}
        <Outlet />
      </main>

      {/* Footer at the bottom */}
      <Footer />
    </div>
  );
}

export default Layout;
```

```jsx
// src/App.jsx - Using Layout
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Layout from './components/Layout';
import Home from './pages/Home';
import About from './pages/About';
import Contact from './pages/Contact';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        {/* Layout route wraps all pages */}
        <Route path="/" element={<Layout />}>
          {/* Nested routes render inside Layout's Outlet */}
          <Route index element={<Home />} />
          <Route path="about" element={<About />} />
          <Route path="contact" element={<Contact />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### Example 4: 404 Not Found Page

```jsx
// src/pages/NotFound.jsx
import { Link } from 'react-router-dom';

function NotFound() {
  return (
    <div className="not-found">
      <h1>404</h1>
      <h2>Page Not Found</h2>
      <p>The page you're looking for doesn't exist.</p>
      <Link to="/" className="btn">
        Go Home
      </Link>
    </div>
  );
}

export default NotFound;
```

```jsx
// src/App.jsx - Adding 404 route
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Layout from './components/Layout';
import Home from './pages/Home';
import About from './pages/About';
import Contact from './pages/Contact';
import NotFound from './pages/NotFound';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="about" element={<About />} />
          <Route path="contact" element={<Contact />} />

          {/* Catch-all route for 404 */}
          <Route path="*" element={<NotFound />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### Example 5: Active Navigation Links

```jsx
// src/components/Navbar.jsx - With active styling
import { NavLink } from 'react-router-dom';

function Navbar() {
  return (
    <nav className="navbar">
      <div className="nav-brand">
        <NavLink to="/">MyApp</NavLink>
      </div>

      <ul className="nav-links">
        {/* NavLink automatically adds "active" class to active link */}
        <li>
          <NavLink
            to="/"
            className={({ isActive }) => isActive ? 'active' : ''}
          >
            Home
          </NavLink>
        </li>

        <li>
          <NavLink
            to="/about"
            className={({ isActive }) => isActive ? 'active' : ''}
          >
            About
          </NavLink>
        </li>

        <li>
          <NavLink
            to="/contact"
            className={({ isActive }) => isActive ? 'active' : ''}
          >
            Contact
          </NavLink>
        </li>
      </ul>
    </nav>
  );
}

export default Navbar;
```

**CSS for active links:**

```css
/* src/styles/Navbar.css */
.navbar {
  background-color: #333;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-brand a {
  color: white;
  font-size: 1.5rem;
  font-weight: bold;
  text-decoration: none;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 2rem;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: #ccc;
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: all 0.3s;
}

.nav-links a:hover {
  color: white;
  background-color: #444;
}

/* Active link styling */
.nav-links a.active {
  color: white;
  background-color: #007bff;
}
```

### Example 6: Programmatic Navigation

```jsx
// src/pages/Login.jsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';

function Login() {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');

  // Hook to navigate programmatically
  const navigate = useNavigate();

  const handleSubmit = (e) => {
    e.preventDefault();

    // Simulate authentication
    if (username && password) {
      console.log('Login successful!');

      // Navigate to dashboard after successful login
      navigate('/dashboard');

      // Alternative: Replace history instead of pushing
      // navigate('/dashboard', { replace: true });
    } else {
      alert('Please enter credentials');
    }
  };

  return (
    <div className="login-page">
      <h2>Login</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          placeholder="Username"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
        />

        <input
          type="password"
          placeholder="Password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />

        <button type="submit">Login</button>
      </form>
    </div>
  );
}

export default Login;
```

### Example 7: Protected Routes

```jsx
// src/components/ProtectedRoute.jsx
import { Navigate } from 'react-router-dom';

function ProtectedRoute({ children }) {
  // Check if user is authenticated
  // In real app, this would check actual auth state
  const isAuthenticated = localStorage.getItem('token') !== null;

  // If not authenticated, redirect to login
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  // If authenticated, render the child component
  return children;
}

export default ProtectedRoute;
```

```jsx
// src/App.jsx - Using ProtectedRoute
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Layout from './components/Layout';
import ProtectedRoute from './components/ProtectedRoute';
import Home from './pages/Home';
import Login from './pages/Login';
import Dashboard from './pages/Dashboard';
import Profile from './pages/Profile';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="login" element={<Login />} />

          {/* Protected routes - require authentication */}
          <Route
            path="dashboard"
            element={
              <ProtectedRoute>
                <Dashboard />
              </ProtectedRoute>
            }
          />

          <Route
            path="profile"
            element={
              <ProtectedRoute>
                <Profile />
              </ProtectedRoute>
            }
          />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### Example 8: Complete Application Structure

```
src/
├── App.jsx
├── main.jsx
├── components/
│   ├── Layout.jsx
│   ├── Navbar.jsx
│   ├── Footer.jsx
│   └── ProtectedRoute.jsx
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Contact.jsx
│   ├── Login.jsx
│   ├── Dashboard.jsx
│   ├── Profile.jsx
│   └── NotFound.jsx
└── styles/
    ├── App.css
    └── Navbar.css
```

```jsx
// src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './styles/App.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## Routing Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Link
    participant Router
    participant Routes
    participant Component

    User->>Link: Clicks navigation link
    Link->>Router: Update URL
    Router->>Routes: Match URL to route
    Routes->>Component: Render matched component
    Component->>User: Display new view

    Note over Router: No page reload!
```

## Practical Exercises

### Exercise 1: Basic Blog Application

Create a simple blog application with routing.

**Requirements:**
- Home page with blog post list
- Individual blog post pages
- About page
- Contact page
- Navigation bar with active link styling
- 404 page for invalid routes

### Exercise 2: E-commerce Product Pages

Build product browsing pages with routing.

**Requirements:**
- Products listing page
- Individual product detail pages
- Categories page
- Shopping cart page (can be empty for now)
- Navigation between all pages
- Layout component with header and footer

### Exercise 3: Authentication Flow

Implement a basic authentication flow.

**Requirements:**
- Login page
- Register page
- Dashboard (protected route)
- Profile page (protected route)
- Redirect to login if not authenticated
- Navigate to dashboard after successful login

### Exercise 4: Documentation Site

Create a documentation website structure.

**Requirements:**
- Home/landing page
- Getting Started page
- API Reference page
- Examples page
- Sidebar navigation
- Active link highlighting
- Smooth transitions between pages

### Exercise 5: Portfolio Website

Build a personal portfolio with multiple sections.

**Requirements:**
- Home/Hero section
- Projects page
- Skills page
- Experience/Resume page
- Contact page
- Smooth navigation
- Layout with consistent header/footer

## Router Types Comparison

### BrowserRouter vs HashRouter

```jsx
// BrowserRouter (Recommended)
// URLs: http://example.com/about
// Requires server configuration for deployment
import { BrowserRouter } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      {/* Routes */}
    </BrowserRouter>
  );
}

// HashRouter (Fallback)
// URLs: http://example.com/#/about
// Works without server configuration
import { HashRouter } from 'react-router-dom';

function App() {
  return (
    <HashRouter>
      {/* Routes */}
    </HashRouter>
  );
}
```

**When to use each:**
- **BrowserRouter**: Production apps with proper server setup (preferred)
- **HashRouter**: GitHub Pages, static hosting without server config

## Common Mistakes and Best Practices

### Mistakes to Avoid:

```jsx
// ❌ DON'T: Use <a> tags for internal navigation
<a href="/about">About</a> // Causes full page reload

// ✅ DO: Use Link component
<Link to="/about">About</Link>

// ❌ DON'T: Forget the leading slash
<Route path="about" element={<About />} /> // Nested route

// ✅ DO: Use leading slash for root-level routes
<Route path="/about" element={<About />} />

// ❌ DON'T: Put Routes outside BrowserRouter
<Routes>
  <Route path="/" element={<Home />} />
</Routes>

// ✅ DO: Wrap with BrowserRouter
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Home />} />
  </Routes>
</BrowserRouter>
```

### Best Practices:

1. **Use BrowserRouter for modern apps**: Better URLs, SEO-friendly
2. **Organize routes logically**: Group related routes together
3. **Use Layout components**: Share common UI across pages
4. **Implement 404 pages**: Always have a catch-all route
5. **Use NavLink for navigation**: Automatic active styling
6. **Keep route definitions in one place**: Usually in App.jsx
7. **Use lazy loading**: For better performance (advanced topic)

## Key Takeaways

1. **React Router enables SPAs** - Multiple pages without page reloads
2. **BrowserRouter wraps the app** - Provides routing context
3. **Routes define path-component mappings** - What shows where
4. **Link components for navigation** - Never use `<a>` tags
5. **Layout components for shared UI** - Headers, footers, sidebars
6. **404 routes catch unmatched paths** - Use `path="*"`
7. **NavLink for active styling** - Automatically highlights current page
8. **useNavigate for programmatic navigation** - Redirect after actions

## Routing Decision Tree

```mermaid
flowchart TD
    A[Need Routing?] --> B{Single Page App?}
    B -->|Yes| C[Install React Router]
    B -->|No| D[Use traditional links]

    C --> E{Which Router?}
    E -->|Normal deployment| F[BrowserRouter]
    E -->|Static hosting| G[HashRouter]

    F --> H[Define Routes]
    G --> H

    H --> I[Create Page Components]
    I --> J[Add Navigation]
    J --> K[Test Navigation]

    style C fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style K fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
```

## Additional Resources

- [React Router Official Docs](https://reactrouter.com/)
- [React Router Tutorial](https://reactrouter.com/en/main/start/tutorial)
- [Understanding Client-Side Routing](https://www.freecodecamp.org/news/react-router-tutorial/)
- [React Router v6 Guide](https://blog.webdevsimplified.com/2022-07/react-router/)

## Next Lesson

Continue to [Lesson 13: Router Links and Navigation](../13-router-links/README.md) to learn advanced navigation techniques and link management.

---

**Navigation:**
- [← Previous: Creating Custom Hooks](../11-custom-hooks/README.md)
- [→ Next: Router Links and Navigation](../13-router-links/README.md)
- [↑ Back to Course Overview](../../README.md)
