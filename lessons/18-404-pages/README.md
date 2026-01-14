# Lesson 18: Creating 404 Pages

## Learning Objectives

By the end of this lesson, you will be able to:
- Create custom 404 error pages
- Handle invalid routes in React Router
- Implement nested route error handling
- Build user-friendly error experiences
- Add helpful navigation from error pages
- Handle different types of errors (404, 403, 500)
- Implement error boundaries for component errors

## Introduction

A 404 page (Not Found) is displayed when users try to access a route that doesn't exist in your application. Instead of showing a blank page or browser error, a well-designed 404 page provides a better user experience and helps users navigate back to valid pages.

## Why 404 Pages Matter

```mermaid
graph LR
    A[User enters invalid URL] --> B{Has 404 Page?}
    B -->|Yes| C[Show friendly error]
    B -->|No| D[Show blank/broken page]
    C --> E[User navigates back]
    D --> F[User leaves site]

    style C fill:#90EE90
    style D fill:#FFB6C6
```

## Basic 404 Page Setup

### Step 1: Create the NotFound Component

```jsx
// components/NotFound.jsx
import { Link } from 'react-router-dom';

function NotFound() {
  return (
    <div className="not-found">
      <h1>404</h1>
      <h2>Page Not Found</h2>
      <p>The page you're looking for doesn't exist.</p>
      <Link to="/">Go Home</Link>
    </div>
  );
}

export default NotFound;
```

### Step 2: Add the Catch-All Route

```jsx
// App.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import About from './pages/About';
import NotFound from './components/NotFound';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />

        {/* Catch all unmatched routes - MUST be last */}
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**Important**: The `path="*"` route must come last because React Router matches routes in order.

## Enhanced 404 Page

Create a more helpful and engaging 404 page:

```jsx
import { Link, useNavigate } from 'react-router-dom';
import { useEffect, useState } from 'react';
import './NotFound.css';

function NotFound() {
  const navigate = useNavigate();
  const [countdown, setCountdown] = useState(5);

  useEffect(() => {
    // Optional: Auto-redirect after 5 seconds
    const timer = setInterval(() => {
      setCountdown((prev) => {
        if (prev <= 1) {
          navigate('/');
          return 0;
        }
        return prev - 1;
      });
    }, 1000);

    return () => clearInterval(timer);
  }, [navigate]);

  return (
    <div className="not-found-container">
      <div className="not-found-content">
        {/* Large 404 */}
        <div className="error-code">404</div>

        {/* Error Message */}
        <h1 className="error-title">Oops! Page Not Found</h1>
        <p className="error-description">
          The page you're looking for seems to have wandered off into the digital wilderness.
          It might have been moved, deleted, or never existed in the first place.
        </p>

        {/* Helpful suggestions */}
        <div className="suggestions">
          <h3>Here's what you can try:</h3>
          <ul>
            <li>Check the URL for typos</li>
            <li>Use the navigation menu to find what you need</li>
            <li>Visit our homepage to start fresh</li>
            <li>Use the search feature (if available)</li>
          </ul>
        </div>

        {/* Navigation Options */}
        <div className="action-buttons">
          <Link to="/" className="btn btn-primary">
            Go to Homepage
          </Link>
          <button onClick={() => navigate(-1)} className="btn btn-secondary">
            Go Back
          </button>
        </div>

        {/* Optional: Auto-redirect countdown */}
        <p className="redirect-message">
          Redirecting to homepage in {countdown} seconds...
        </p>

        {/* Quick Links */}
        <div className="quick-links">
          <h4>Quick Links:</h4>
          <Link to="/">Home</Link>
          <Link to="/about">About</Link>
          <Link to="/contact">Contact</Link>
          <Link to="/blog">Blog</Link>
        </div>
      </div>
    </div>
  );
}

export default NotFound;
```

### CSS for Enhanced 404 Page

```css
/* NotFound.css */
.not-found-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.not-found-content {
  background: white;
  border-radius: 20px;
  padding: 60px 40px;
  max-width: 600px;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.error-code {
  font-size: 150px;
  font-weight: 900;
  color: #667eea;
  line-height: 1;
  margin-bottom: 20px;
  text-shadow: 4px 4px 0px rgba(0, 0, 0, 0.1);
}

.error-title {
  font-size: 36px;
  color: #333;
  margin-bottom: 20px;
}

.error-description {
  font-size: 18px;
  color: #666;
  line-height: 1.6;
  margin-bottom: 30px;
}

.suggestions {
  text-align: left;
  background: #f8f9fa;
  padding: 25px;
  border-radius: 10px;
  margin-bottom: 30px;
}

.suggestions h3 {
  margin-bottom: 15px;
  color: #333;
}

.suggestions ul {
  list-style-position: inside;
  color: #666;
}

.suggestions li {
  margin-bottom: 8px;
}

.action-buttons {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin-bottom: 25px;
}

.btn {
  padding: 12px 30px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  text-decoration: none;
  border: none;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.btn-primary {
  background: #667eea;
  color: white;
}

.btn-secondary {
  background: #e9ecef;
  color: #333;
}

.redirect-message {
  color: #999;
  font-size: 14px;
  margin-bottom: 25px;
}

.quick-links {
  border-top: 1px solid #e9ecef;
  padding-top: 25px;
}

.quick-links h4 {
  margin-bottom: 15px;
  color: #333;
}

.quick-links a {
  display: inline-block;
  margin: 0 10px;
  color: #667eea;
  text-decoration: none;
  font-weight: 500;
}

.quick-links a:hover {
  text-decoration: underline;
}
```

## Nested Route 404 Handling

Handle 404s within specific sections of your app:

```jsx
// App.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />

        {/* Blog section with nested routes */}
        <Route path="/blog" element={<BlogLayout />}>
          <Route index element={<BlogList />} />
          <Route path=":id" element={<BlogPost />} />
          {/* Blog-specific 404 */}
          <Route path="*" element={<BlogNotFound />} />
        </Route>

        {/* Admin section with nested routes */}
        <Route path="/admin" element={<AdminLayout />}>
          <Route index element={<AdminDashboard />} />
          <Route path="users" element={<UsersList />} />
          {/* Admin-specific 404 */}
          <Route path="*" element={<AdminNotFound />} />
        </Route>

        {/* Global 404 for all other routes */}
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

## Resource Not Found (Dynamic Routes)

Handle cases where the route exists but the resource doesn't:

```jsx
import { useParams, Navigate } from 'react-router-dom';
import { useState, useEffect } from 'react';

function BlogPost() {
  const { id } = useParams();
  const [post, setPost] = useState(null);
  const [loading, setLoading] = useState(true);
  const [notFound, setNotFound] = useState(false);

  useEffect(() => {
    const fetchPost = async () => {
      try {
        const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);

        // Check if post exists
        if (!response.ok) {
          setNotFound(true);
          return;
        }

        const data = await response.json();

        // JSONPlaceholder returns {} for non-existent posts
        if (!data.id) {
          setNotFound(true);
          return;
        }

        setPost(data);
      } catch (error) {
        setNotFound(true);
      } finally {
        setLoading(false);
      }
    };

    fetchPost();
  }, [id]);

  // Show loading state
  if (loading) {
    return <div className="loading">Loading...</div>;
  }

  // Redirect to 404 if post not found
  if (notFound) {
    return <Navigate to="/404" replace />;
  }

  // Render post
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}

export default BlogPost;
```

## Different Error Pages

Create specialized error pages for different situations:

### 403 Forbidden Page

```jsx
// components/Forbidden.jsx
import { Link } from 'react-router-dom';

function Forbidden() {
  return (
    <div className="error-page forbidden">
      <div className="error-code">403</div>
      <h1>Access Denied</h1>
      <p>You don't have permission to access this resource.</p>

      <div className="suggestions">
        <h3>Possible reasons:</h3>
        <ul>
          <li>You're not logged in</li>
          <li>Your account doesn't have the required permissions</li>
          <li>This page is restricted to certain users</li>
        </ul>
      </div>

      <div className="action-buttons">
        <Link to="/login" className="btn btn-primary">
          Log In
        </Link>
        <Link to="/" className="btn btn-secondary">
          Go Home
        </Link>
      </div>
    </div>
  );
}

export default Forbidden;
```

### 500 Server Error Page

```jsx
// components/ServerError.jsx
import { Link } from 'react-router-dom';

function ServerError() {
  const handleRetry = () => {
    window.location.reload();
  };

  return (
    <div className="error-page server-error">
      <div className="error-code">500</div>
      <h1>Internal Server Error</h1>
      <p>Something went wrong on our end. We're working to fix it!</p>

      <div className="action-buttons">
        <button onClick={handleRetry} className="btn btn-primary">
          Try Again
        </button>
        <Link to="/" className="btn btn-secondary">
          Go Home
        </Link>
      </div>

      <p className="support-text">
        If the problem persists, please{' '}
        <Link to="/contact">contact support</Link>
      </p>
    </div>
  );
}

export default ServerError;
```

## Error Boundary for Component Errors

Handle JavaScript errors in components:

```jsx
// components/ErrorBoundary.jsx
import { Component } from 'react';
import { Link } from 'react-router-dom';

class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = {
      hasError: false,
      error: null,
      errorInfo: null
    };
  }

  static getDerivedStateFromError(error) {
    // Update state so next render shows fallback UI
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    // Log error to console or error reporting service
    console.error('Error caught by boundary:', error, errorInfo);

    this.setState({
      error: error,
      errorInfo: errorInfo
    });

    // You can also log to an error reporting service here
    // logErrorToService(error, errorInfo);
  }

  handleReset = () => {
    this.setState({
      hasError: false,
      error: null,
      errorInfo: null
    });
  };

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <h1>Oops! Something went wrong</h1>
          <p>We're sorry for the inconvenience. The application encountered an error.</p>

          {/* Show error details in development */}
          {process.env.NODE_ENV === 'development' && (
            <details className="error-details">
              <summary>Error Details</summary>
              <pre>{this.state.error && this.state.error.toString()}</pre>
              <pre>{this.state.errorInfo && this.state.errorInfo.componentStack}</pre>
            </details>
          )}

          <div className="action-buttons">
            <button onClick={this.handleReset} className="btn btn-primary">
              Try Again
            </button>
            <Link to="/" className="btn btn-secondary">
              Go Home
            </Link>
          </div>
        </div>
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;

// Usage in App.jsx
import ErrorBoundary from './components/ErrorBoundary';

function App() {
  return (
    <ErrorBoundary>
      <BrowserRouter>
        <Routes>
          {/* Your routes */}
        </Routes>
      </BrowserRouter>
    </ErrorBoundary>
  );
}
```

## Animated 404 Page

Add some fun to your error page:

```jsx
import { Link } from 'react-router-dom';
import './AnimatedNotFound.css';

function AnimatedNotFound() {
  return (
    <div className="animated-404">
      <div className="astronaut">
        <div className="head"></div>
        <div className="body"></div>
        <div className="arm left"></div>
        <div className="arm right"></div>
      </div>

      <div className="content">
        <h1 className="glitch" data-text="404">404</h1>
        <h2>Houston, we have a problem!</h2>
        <p>The page you're looking for has drifted into space.</p>

        <Link to="/" className="home-button">
          Return to Earth 🚀
        </Link>
      </div>

      <div className="stars">
        {[...Array(50)].map((_, i) => (
          <div key={i} className="star" style={{
            top: `${Math.random() * 100}%`,
            left: `${Math.random() * 100}%`,
            animationDelay: `${Math.random() * 3}s`
          }} />
        ))}
      </div>
    </div>
  );
}

export default AnimatedNotFound;
```

## Comprehensive Error Router Setup

```jsx
// App.jsx - Complete error handling setup
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import ErrorBoundary from './components/ErrorBoundary';
import NotFound from './components/NotFound';
import Forbidden from './components/Forbidden';
import ServerError from './components/ServerError';
import RequireAuth from './components/RequireAuth';

function App() {
  return (
    <ErrorBoundary>
      <BrowserRouter>
        <Routes>
          {/* Public Routes */}
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/login" element={<Login />} />

          {/* Protected Routes */}
          <Route
            path="/dashboard"
            element={
              <RequireAuth>
                <Dashboard />
              </RequireAuth>
            }
          />

          {/* Error Pages */}
          <Route path="/404" element={<NotFound />} />
          <Route path="/403" element={<Forbidden />} />
          <Route path="/500" element={<ServerError />} />

          {/* Catch all unmatched routes */}
          <Route path="*" element={<NotFound />} />
        </Routes>
      </BrowserRouter>
    </ErrorBoundary>
  );
}

export default App;
```

## Error Handling Flow

```mermaid
graph TD
    A[User Request] --> B{Route Exists?}
    B -->|No| C[404 Not Found]
    B -->|Yes| D{Authorized?}
    D -->|No| E[403 Forbidden]
    D -->|Yes| F{Resource Exists?}
    F -->|No| G[404 Resource Not Found]
    F -->|Yes| H{Load Successful?}
    H -->|No| I[500 Server Error]
    H -->|Yes| J[Show Content]

    style C fill:#FFB6C6
    style E fill:#FFB6C6
    style G fill:#FFB6C6
    style I fill:#FFB6C6
    style J fill:#90EE90
```

## Practical Exercises

### Exercise 1: Custom 404 with Search
Create a 404 page that:
- Has a creative design and copy
- Includes a search bar to help find content
- Shows list of popular pages
- Tracks 404 errors (console.log the attempted URL)

### Exercise 2: Error Page Collection
Build a complete error page set:
- 404 (Not Found)
- 403 (Forbidden)
- 500 (Server Error)
- Maintenance page
- Each with appropriate styling and helpful actions

### Exercise 3: Blog with Error Handling
Create a blog with:
- List of posts
- Post detail page
- Handle non-existent post IDs (show 404)
- Handle API errors (show 500)
- Catch component errors with Error Boundary

### Exercise 4: Animated Error Page
Build an engaging error page with:
- CSS animations or SVG animations
- Humorous or creative copy
- Easter egg (try Konami code)
- Smooth transitions

## Key Takeaways

1. **Catch-All Route**: Use `path="*"` to catch unmatched routes
2. **Route Order**: Place catch-all route last in Routes
3. **User Experience**: Make 404 pages helpful, not frustrating
4. **Navigation**: Always provide ways to get back to valid pages
5. **Different Errors**: Create specific pages for 403, 404, 500
6. **Nested 404s**: Handle errors within specific route sections
7. **Resource Not Found**: Check if data exists in dynamic routes
8. **Error Boundary**: Catch JavaScript errors in components
9. **Helpful Content**: Suggest next steps and show popular links
10. **Branding**: Keep error pages consistent with site design

## Common Pitfalls

1. **Wrong Route Order**: Placing `*` route before specific routes
2. **Bare Error Pages**: Not providing navigation options
3. **Ignoring Component Errors**: Not using Error Boundaries
4. **Generic Messages**: Not explaining what went wrong
5. **Missing Redirects**: Old URLs should redirect, not 404
6. **No Loading States**: Show loading before determining 404
7. **Poor Mobile Experience**: Error pages should be responsive

## Best Practices

1. **Be Helpful**: Explain what happened and suggest solutions
2. **Keep Branding**: Use your site's design and tone
3. **Provide Navigation**: Multiple ways to get back on track
4. **Track Errors**: Log 404s to identify broken links
5. **SEO Friendly**: Return proper HTTP status codes
6. **Mobile Responsive**: Test on all device sizes
7. **Accessible**: Ensure screen readers can navigate
8. **Test Thoroughly**: Check all error scenarios

## Additional Resources

- [React Router Error Handling](https://reactrouter.com/en/main/start/tutorial#handling-not-found-errors)
- [Error Boundary Documentation](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [Great 404 Page Examples](https://www.awwwards.com/inspiration/404-pages)

## Next Steps

Now that you understand error handling, the next lesson covers organizing your React project for maintainability and scalability.

**Continue to:** [Lesson 19 - Project Organization and Best Practices](../19-project-structure/README.md)
