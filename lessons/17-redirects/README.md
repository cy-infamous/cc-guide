# Lesson 17: Programmatic Redirects

## Learning Objectives

By the end of this lesson, you will be able to:
- Navigate programmatically using React Router hooks
- Redirect users after form submissions
- Implement authentication-based redirects
- Handle conditional navigation
- Use redirect parameters and state
- Navigate backwards and forwards in browser history
- Understand the difference between navigation methods

## Introduction

While `<Link>` components work great for user-initiated navigation, sometimes you need to redirect users programmatically. For example, after submitting a form, logging in, or when unauthorized access is attempted. React Router provides powerful hooks and components for these scenarios.

## Navigation Hooks Overview

```mermaid
graph TD
    A[Navigation Methods] --> B[useNavigate Hook]
    A --> C[Navigate Component]
    A --> D[useLocation Hook]
    A --> E[Link Component]

    B --> B1[Programmatic navigation]
    C --> C1[Declarative redirects]
    D --> D1[Access current location]
    E --> E1[User-triggered navigation]

    style B fill:#61dafb
    style B1 fill:#61dafb
```

## The useNavigate Hook

The `useNavigate` hook returns a function that lets you navigate programmatically:

```jsx
import { useNavigate } from 'react-router-dom';

function MyComponent() {
  const navigate = useNavigate();

  const handleClick = () => {
    // Navigate to a specific path
    navigate('/home');
  };

  return <button onClick={handleClick}>Go Home</button>;
}
```

## Redirect After Form Submission

Here's a complete example of redirecting after creating a blog post:

```jsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';

function CreatePost() {
  const navigate = useNavigate();

  const [formData, setFormData] = useState({
    title: '',
    body: '',
    author: ''
  });

  const [isLoading, setIsLoading] = useState(false);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsLoading(true);

    try {
      const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(formData)
      });

      if (!response.ok) {
        throw new Error('Failed to create post');
      }

      const newPost = await response.json();
      console.log('Post created:', newPost);

      // Redirect to the home page after successful creation
      navigate('/');

      // OR redirect to the new post's detail page
      // navigate(`/posts/${newPost.id}`);

    } catch (error) {
      console.error('Error:', error);
      alert('Failed to create post');
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="create-post">
      <h2>Create New Post</h2>
      <form onSubmit={handleSubmit}>
        <div className="form-group">
          <label htmlFor="title">Title:</label>
          <input
            type="text"
            id="title"
            name="title"
            value={formData.title}
            onChange={handleChange}
            required
          />
        </div>

        <div className="form-group">
          <label htmlFor="body">Body:</label>
          <textarea
            id="body"
            name="body"
            value={formData.body}
            onChange={handleChange}
            required
            rows="6"
          />
        </div>

        <div className="form-group">
          <label htmlFor="author">Author:</label>
          <input
            type="text"
            id="author"
            name="author"
            value={formData.author}
            onChange={handleChange}
            required
          />
        </div>

        <button type="submit" disabled={isLoading}>
          {isLoading ? 'Creating...' : 'Create Post'}
        </button>
      </form>
    </div>
  );
}

export default CreatePost;
```

## Navigate with State

You can pass state data along with navigation:

```jsx
import { useNavigate, useLocation } from 'react-router-dom';

// Sending component
function CreatePost() {
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();

    // Create post...
    const newPost = { id: 123, title: 'My Post' };

    // Navigate with state
    navigate('/', {
      state: {
        message: 'Post created successfully!',
        postId: newPost.id
      }
    });
  };

  return <form onSubmit={handleSubmit}>{/* form fields */}</form>;
}

// Receiving component
function Home() {
  const location = useLocation();
  const message = location.state?.message; // Access passed state

  return (
    <div>
      {message && (
        <div className="success-message">
          {message}
        </div>
      )}
      <h1>Home Page</h1>
      {/* Rest of component */}
    </div>
  );
}
```

## Navigation Options

### 1. Simple Navigation
```jsx
navigate('/about'); // Navigate to /about
```

### 2. Relative Navigation
```jsx
navigate('details'); // Relative to current path
navigate('../'); // Go up one level
```

### 3. Navigate with Replace
```jsx
// Replace current entry in history (can't go back)
navigate('/login', { replace: true });
```

### 4. Navigate with State
```jsx
navigate('/profile', {
  state: { from: 'settings', userId: 123 }
});
```

### 5. Navigate Back/Forward
```jsx
navigate(-1); // Go back one page (like browser back button)
navigate(-2); // Go back two pages
navigate(1);  // Go forward one page
```

## Redirect Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Form
    participant API
    participant Navigate
    participant Router

    User->>Form: Submit form
    Form->>API: POST request
    API->>Form: Success response
    Form->>Navigate: navigate('/success')
    Navigate->>Router: Update URL
    Router->>User: Render new page
```

## The Navigate Component

For declarative redirects, use the `<Navigate>` component:

```jsx
import { Navigate } from 'react-router-dom';

function ProtectedPage() {
  const isAuthenticated = false; // Check authentication

  // Redirect if not authenticated
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return (
    <div>
      <h1>Protected Content</h1>
      <p>This is only visible to authenticated users.</p>
    </div>
  );
}
```

## Authentication Flow Example

Complete authentication with redirects:

```jsx
import { useState } from 'react';
import { useNavigate, useLocation } from 'react-router-dom';

// Login Component
function Login() {
  const navigate = useNavigate();
  const location = useLocation();

  const [credentials, setCredentials] = useState({
    username: '',
    password: ''
  });

  // Get the page user tried to visit (or default to home)
  const from = location.state?.from?.pathname || '/';

  const handleSubmit = async (e) => {
    e.preventDefault();

    try {
      // Simulate API call
      const response = await fetch('https://api.example.com/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials)
      });

      if (!response.ok) throw new Error('Login failed');

      const data = await response.json();

      // Store authentication token
      localStorage.setItem('authToken', data.token);

      // Redirect to the page they tried to visit, or home
      navigate(from, { replace: true });

    } catch (error) {
      alert('Invalid credentials');
    }
  };

  return (
    <div className="login-page">
      <h2>Login</h2>
      <form onSubmit={handleSubmit}>
        <input
          type="text"
          placeholder="Username"
          value={credentials.username}
          onChange={(e) => setCredentials({
            ...credentials,
            username: e.target.value
          })}
          required
        />
        <input
          type="password"
          placeholder="Password"
          value={credentials.password}
          onChange={(e) => setCredentials({
            ...credentials,
            password: e.target.value
          })}
          required
        />
        <button type="submit">Login</button>
      </form>
    </div>
  );
}

// Protected Route Component
import { Navigate, useLocation } from 'react-router-dom';

function RequireAuth({ children }) {
  const location = useLocation();
  const isAuthenticated = localStorage.getItem('authToken');

  if (!isAuthenticated) {
    // Redirect to login, but save the location they tried to visit
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

// Usage in App.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<Login />} />

        {/* Protected routes */}
        <Route
          path="/dashboard"
          element={
            <RequireAuth>
              <Dashboard />
            </RequireAuth>
          }
        />
        <Route
          path="/profile"
          element={
            <RequireAuth>
              <Profile />
            </RequireAuth>
          }
        />
      </Routes>
    </BrowserRouter>
  );
}
```

## Conditional Redirects

Redirect based on different conditions:

```jsx
import { useEffect } from 'react';
import { useNavigate } from 'react-router-dom';

function ConditionalRedirect() {
  const navigate = useNavigate();
  const userRole = 'admin'; // From authentication context
  const isFirstVisit = true; // From user preferences

  useEffect(() => {
    // Redirect based on user role
    if (userRole === 'admin') {
      navigate('/admin/dashboard');
    } else if (userRole === 'user') {
      navigate('/user/dashboard');
    }

    // Redirect first-time visitors to onboarding
    if (isFirstVisit) {
      navigate('/onboarding');
    }
  }, [userRole, isFirstVisit, navigate]);

  return <div>Redirecting...</div>;
}
```

## Redirect After Timeout

Useful for success messages:

```jsx
import { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';

function SuccessPage() {
  const navigate = useNavigate();
  const [countdown, setCountdown] = useState(5);

  useEffect(() => {
    // Countdown timer
    if (countdown > 0) {
      const timer = setTimeout(() => {
        setCountdown(countdown - 1);
      }, 1000);
      return () => clearTimeout(timer);
    } else {
      // Redirect when countdown reaches 0
      navigate('/');
    }
  }, [countdown, navigate]);

  return (
    <div className="success-page">
      <h2>✓ Success!</h2>
      <p>Your post has been created successfully.</p>
      <p>Redirecting to home page in {countdown} seconds...</p>
      <button onClick={() => navigate('/')}>
        Go Now
      </button>
    </div>
  );
}
```

## Cancel Navigation

Prevent navigation under certain conditions:

```jsx
import { useEffect } from 'react';
import { useNavigate, useBlocker } from 'react-router-dom';

function UnsavedChangesForm() {
  const [hasUnsavedChanges, setHasUnsavedChanges] = useState(false);

  // Warn before leaving page with unsaved changes
  useEffect(() => {
    const handleBeforeUnload = (e) => {
      if (hasUnsavedChanges) {
        e.preventDefault();
        e.returnValue = ''; // Show browser warning
      }
    };

    window.addEventListener('beforeunload', handleBeforeUnload);
    return () => window.removeEventListener('beforeunload', handleBeforeUnload);
  }, [hasUnsavedChanges]);

  const handleSubmit = async (e) => {
    e.preventDefault();
    // Save data...
    setHasUnsavedChanges(false);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        onChange={() => setHasUnsavedChanges(true)}
        placeholder="Type something..."
      />
      <button type="submit">Save</button>
      {hasUnsavedChanges && (
        <p className="warning">You have unsaved changes!</p>
      )}
    </form>
  );
}
```

## Navigation with Query Parameters

```jsx
import { useNavigate, useSearchParams } from 'react-router-dom';

function SearchResults() {
  const navigate = useNavigate();
  const [searchParams] = useSearchParams();

  const handleSearch = (searchTerm) => {
    // Navigate with query parameters
    navigate(`/search?q=${encodeURIComponent(searchTerm)}&page=1`);
  };

  const currentQuery = searchParams.get('q');
  const currentPage = searchParams.get('page') || 1;

  return (
    <div>
      <h2>Search Results for: {currentQuery}</h2>
      <p>Page: {currentPage}</p>
      {/* Results */}
    </div>
  );
}
```

## Complete Example: Multi-Step Form with Navigation

```jsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';

function MultiStepForm() {
  const navigate = useNavigate();
  const [step, setStep] = useState(1);
  const [formData, setFormData] = useState({
    // Step 1
    name: '',
    email: '',
    // Step 2
    address: '',
    city: '',
    // Step 3
    preferences: []
  });

  const handleNext = () => {
    if (step < 3) {
      setStep(step + 1);
    }
  };

  const handlePrevious = () => {
    if (step > 1) {
      setStep(step - 1);
    }
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();

    try {
      const response = await fetch('https://api.example.com/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData)
      });

      if (!response.ok) throw new Error('Registration failed');

      // Navigate to success page with user data
      navigate('/success', {
        state: { username: formData.name }
      });

    } catch (error) {
      alert('Registration failed. Please try again.');
    }
  };

  return (
    <div className="multi-step-form">
      <div className="progress-bar">
        <div className={`step ${step >= 1 ? 'active' : ''}`}>1</div>
        <div className={`step ${step >= 2 ? 'active' : ''}`}>2</div>
        <div className={`step ${step >= 3 ? 'active' : ''}`}>3</div>
      </div>

      <form onSubmit={handleSubmit}>
        {step === 1 && (
          <div className="form-step">
            <h2>Step 1: Personal Information</h2>
            <input
              type="text"
              name="name"
              placeholder="Name"
              value={formData.name}
              onChange={handleChange}
              required
            />
            <input
              type="email"
              name="email"
              placeholder="Email"
              value={formData.email}
              onChange={handleChange}
              required
            />
          </div>
        )}

        {step === 2 && (
          <div className="form-step">
            <h2>Step 2: Address</h2>
            <input
              type="text"
              name="address"
              placeholder="Street Address"
              value={formData.address}
              onChange={handleChange}
              required
            />
            <input
              type="text"
              name="city"
              placeholder="City"
              value={formData.city}
              onChange={handleChange}
              required
            />
          </div>
        )}

        {step === 3 && (
          <div className="form-step">
            <h2>Step 3: Review & Submit</h2>
            <div className="review">
              <p><strong>Name:</strong> {formData.name}</p>
              <p><strong>Email:</strong> {formData.email}</p>
              <p><strong>Address:</strong> {formData.address}</p>
              <p><strong>City:</strong> {formData.city}</p>
            </div>
          </div>
        )}

        <div className="form-actions">
          {step > 1 && (
            <button type="button" onClick={handlePrevious}>
              Previous
            </button>
          )}

          {step < 3 ? (
            <button type="button" onClick={handleNext}>
              Next
            </button>
          ) : (
            <button type="submit">Submit</button>
          )}
        </div>
      </form>
    </div>
  );
}
```

## Practical Exercises

### Exercise 1: Login with Redirect
Create a login system that:
- Has a login form
- Stores auth token in localStorage
- Redirects to the previous page after login
- Shows "Access Denied" for protected routes
- Has a logout button that redirects to home

### Exercise 2: CRUD with Navigation
Build a blog app that:
- Lists all posts on home page
- Create post redirects to post detail page
- Edit post redirects back to post detail
- Delete post redirects to home
- Uses success messages with state

### Exercise 3: Shopping Cart Checkout
Create a checkout flow:
- Cart page → Shipping page → Payment page → Success
- Each step validates before allowing next
- Can go back to previous steps
- Final success page redirects to home after 5 seconds
- Show progress indicator

### Exercise 4: User Onboarding
Build an onboarding wizard:
- 3-4 steps of user setup
- Save progress in localStorage
- Skip button that redirects to dashboard
- Complete button on last step
- First-time users automatically redirected to onboarding

## Key Takeaways

1. **useNavigate Hook**: Primary method for programmatic navigation
2. **Navigate Component**: Declarative way to redirect
3. **Pass State**: Send data between routes using state option
4. **Replace Option**: Use `replace: true` to replace history entry
5. **Relative Navigation**: Navigate relative to current route
6. **History Navigation**: Use `navigate(-1)` to go back
7. **Protected Routes**: Combine authentication checks with redirects
8. **Location State**: Access previous location for smart redirects
9. **Conditional Redirects**: Navigate based on user state/role
10. **Query Parameters**: Include search params in navigation

## Common Pitfalls

1. **Using navigate in render**: Call navigate in event handlers or useEffect, not during render
2. **Forgetting replace option**: Login redirects should use replace to prevent back button issues
3. **Not handling errors**: Always wrap API calls in try-catch before redirect
4. **Overusing redirects**: Sometimes updating state is better than navigation
5. **Missing dependencies**: Include navigate in useEffect dependency array
6. **Redirecting too early**: Wait for async operations to complete

## Navigation Decision Tree

```mermaid
graph TD
    A[Need to Navigate?] --> B{User-Initiated?}
    B -->|Yes| C[Use Link Component]
    B -->|No| D{Conditional?}
    D -->|Yes| E[Use Navigate Component]
    D -->|No| F{After Action?}
    F -->|Yes| G[Use useNavigate Hook]
    F -->|No| H[Consider if navigation needed]

    style G fill:#61dafb
```

## Additional Resources

- [React Router Navigation](https://reactrouter.com/en/main/hooks/use-navigate)
- [useNavigate Hook Docs](https://reactrouter.com/en/main/hooks/use-navigate)
- [Navigate Component](https://reactrouter.com/en/main/components/navigate)
- [Location State](https://reactrouter.com/en/main/hooks/use-location)

## Next Steps

In the next lesson, we'll create custom 404 error pages to handle invalid routes gracefully.

**Continue to:** [Lesson 18 - Creating 404 Pages](../18-404-pages/README.md)
