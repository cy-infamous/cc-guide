# Lesson 19: Project Organization and Best Practices

## Learning Objectives

By the end of this lesson, you will be able to:
- Organize React projects using industry-standard folder structures
- Separate concerns effectively (components, pages, utilities)
- Implement scalable file naming conventions
- Structure components for reusability
- Manage shared logic with custom hooks
- Organize styles and assets efficiently
- Configure path aliases for cleaner imports
- Apply separation of concerns principles

## Introduction

As your React application grows, proper project organization becomes crucial. A well-structured project makes code easier to find, maintain, and scale. This lesson covers proven patterns for organizing React applications used by professional developers.

## Project Structure Philosophy

```mermaid
graph TD
    A[Good Project Structure] --> B[Easy to Navigate]
    A --> C[Scalable]
    A --> D[Consistent]
    A --> E[Self-Documenting]

    B --> B1[Clear folder names]
    C --> C1[Easy to add features]
    D --> D1[Predictable patterns]
    E --> E1[Obvious file purposes]

    style A fill:#61dafb
```

## Recommended Folder Structure

Here's a professional React project structure:

```
my-app/
├── public/
│   ├── favicon.ico
│   ├── index.html
│   └── robots.txt
│
├── src/
│   ├── assets/              # Static files
│   │   ├── images/
│   │   │   ├── logo.svg
│   │   │   └── hero.jpg
│   │   ├── fonts/
│   │   └── icons/
│   │
│   ├── components/          # Reusable components
│   │   ├── common/          # Generic components
│   │   │   ├── Button/
│   │   │   │   ├── Button.jsx
│   │   │   │   ├── Button.css
│   │   │   │   └── Button.test.jsx
│   │   │   ├── Input/
│   │   │   ├── Card/
│   │   │   └── Modal/
│   │   │
│   │   ├── layout/          # Layout components
│   │   │   ├── Header/
│   │   │   ├── Footer/
│   │   │   ├── Sidebar/
│   │   │   └── Navbar/
│   │   │
│   │   └── features/        # Feature-specific components
│   │       ├── auth/
│   │       │   ├── LoginForm/
│   │       │   └── RegisterForm/
│   │       ├── blog/
│   │       │   ├── PostCard/
│   │       │   └── CommentList/
│   │       └── user/
│   │           ├── UserProfile/
│   │           └── UserAvatar/
│   │
│   ├── pages/               # Page components (routes)
│   │   ├── Home/
│   │   │   ├── Home.jsx
│   │   │   └── Home.css
│   │   ├── About/
│   │   ├── Blog/
│   │   │   ├── BlogList.jsx
│   │   │   └── BlogDetail.jsx
│   │   ├── Dashboard/
│   │   └── NotFound/
│   │
│   ├── hooks/               # Custom hooks
│   │   ├── useAuth.js
│   │   ├── useFetch.js
│   │   ├── useLocalStorage.js
│   │   └── useDebounce.js
│   │
│   ├── context/             # React Context
│   │   ├── AuthContext.jsx
│   │   ├── ThemeContext.jsx
│   │   └── UserContext.jsx
│   │
│   ├── services/            # API calls and external services
│   │   ├── api.js           # API configuration
│   │   ├── authService.js
│   │   ├── blogService.js
│   │   └── userService.js
│   │
│   ├── utils/               # Helper functions
│   │   ├── formatters.js
│   │   ├── validators.js
│   │   ├── constants.js
│   │   └── helpers.js
│   │
│   ├── styles/              # Global styles
│   │   ├── index.css        # Global styles
│   │   ├── variables.css    # CSS variables
│   │   └── reset.css        # CSS reset
│   │
│   ├── routes/              # Route configuration
│   │   └── AppRoutes.jsx
│   │
│   ├── App.jsx              # Root component
│   ├── App.css
│   └── main.jsx             # Entry point
│
├── .env                     # Environment variables
├── .env.example             # Example env file
├── .gitignore
├── package.json
├── README.md
└── vite.config.js
```

## Component Organization

### 1. Component Folder Structure

Each component gets its own folder:

```
Button/
├── Button.jsx           # Component logic
├── Button.css          # Component styles
├── Button.test.jsx     # Component tests
└── index.js            # Re-export for cleaner imports
```

**Button/Button.jsx:**
```jsx
import './Button.css';

function Button({ children, variant = 'primary', onClick, disabled }) {
  return (
    <button
      className={`btn btn-${variant}`}
      onClick={onClick}
      disabled={disabled}
    >
      {children}
    </button>
  );
}

export default Button;
```

**Button/index.js:**
```js
export { default } from './Button';
```

**Usage:**
```jsx
// Clean import
import Button from './components/common/Button';

// Instead of
import Button from './components/common/Button/Button';
```

### 2. Separating Container and Presentational Components

**Presentational Component (UI only):**
```jsx
// components/features/blog/PostCard/PostCard.jsx
function PostCard({ post, onLike, onDelete }) {
  return (
    <div className="post-card">
      <h3>{post.title}</h3>
      <p>{post.excerpt}</p>
      <div className="post-actions">
        <button onClick={() => onLike(post.id)}>
          Like ({post.likes})
        </button>
        <button onClick={() => onDelete(post.id)}>
          Delete
        </button>
      </div>
    </div>
  );
}

export default PostCard;
```

**Container Component (Logic):**
```jsx
// pages/Blog/BlogList.jsx
import { useState, useEffect } from 'react';
import PostCard from '../../components/features/blog/PostCard';
import { blogService } from '../../services/blogService';

function BlogList() {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    loadPosts();
  }, []);

  const loadPosts = async () => {
    const data = await blogService.getAll();
    setPosts(data);
  };

  const handleLike = async (postId) => {
    await blogService.like(postId);
    loadPosts();
  };

  const handleDelete = async (postId) => {
    await blogService.delete(postId);
    loadPosts();
  };

  return (
    <div className="blog-list">
      <h1>Blog Posts</h1>
      {posts.map(post => (
        <PostCard
          key={post.id}
          post={post}
          onLike={handleLike}
          onDelete={handleDelete}
        />
      ))}
    </div>
  );
}

export default BlogList;
```

## Service Layer Pattern

Centralize API calls in service modules:

**services/api.js:**
```js
// Base API configuration
const API_BASE_URL = import.meta.env.VITE_API_URL || 'https://api.example.com';

class ApiService {
  constructor() {
    this.baseURL = API_BASE_URL;
  }

  async request(endpoint, options = {}) {
    const url = `${this.baseURL}${endpoint}`;

    const config = {
      headers: {
        'Content-Type': 'application/json',
        ...options.headers,
      },
      ...options,
    };

    // Add auth token if available
    const token = localStorage.getItem('authToken');
    if (token) {
      config.headers['Authorization'] = `Bearer ${token}`;
    }

    try {
      const response = await fetch(url, config);

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      return await response.json();
    } catch (error) {
      console.error('API request failed:', error);
      throw error;
    }
  }

  get(endpoint) {
    return this.request(endpoint, { method: 'GET' });
  }

  post(endpoint, data) {
    return this.request(endpoint, {
      method: 'POST',
      body: JSON.stringify(data),
    });
  }

  put(endpoint, data) {
    return this.request(endpoint, {
      method: 'PUT',
      body: JSON.stringify(data),
    });
  }

  delete(endpoint) {
    return this.request(endpoint, { method: 'DELETE' });
  }
}

export const api = new ApiService();
```

**services/blogService.js:**
```js
import { api } from './api';

export const blogService = {
  getAll: () => api.get('/posts'),

  getById: (id) => api.get(`/posts/${id}`),

  create: (postData) => api.post('/posts', postData),

  update: (id, postData) => api.put(`/posts/${id}`, postData),

  delete: (id) => api.delete(`/posts/${id}`),

  like: (id) => api.post(`/posts/${id}/like`),

  getComments: (postId) => api.get(`/posts/${postId}/comments`),

  addComment: (postId, comment) => api.post(`/posts/${postId}/comments`, comment),
};
```

**Usage:**
```jsx
import { blogService } from '../../services/blogService';

function BlogDetail() {
  const [post, setPost] = useState(null);

  useEffect(() => {
    const loadPost = async () => {
      const data = await blogService.getById(id);
      setPost(data);
    };
    loadPost();
  }, [id]);

  // Component logic...
}
```

## Custom Hooks Organization

**hooks/useFetch.js:**
```js
import { useState, useEffect } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch(url);
        if (!response.ok) throw new Error('Failed to fetch');
        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

export default useFetch;
```

**hooks/useLocalStorage.js:**
```js
import { useState, useEffect } from 'react';

function useLocalStorage(key, initialValue) {
  // Get from localStorage or use initial value
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(error);
      return initialValue;
    }
  });

  // Update localStorage when value changes
  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(storedValue));
    } catch (error) {
      console.error(error);
    }
  }, [key, storedValue]);

  return [storedValue, setStoredValue];
}

export default useLocalStorage;
```

**hooks/useDebounce.js:**
```js
import { useState, useEffect } from 'react';

function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

export default useDebounce;
```

## Utility Functions

**utils/formatters.js:**
```js
// Date formatting
export const formatDate = (date) => {
  return new Date(date).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  });
};

// Number formatting
export const formatNumber = (num) => {
  return new Intl.NumberFormat('en-US').format(num);
};

// Currency formatting
export const formatCurrency = (amount, currency = 'USD') => {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: currency
  }).format(amount);
};

// Truncate text
export const truncate = (text, maxLength) => {
  if (text.length <= maxLength) return text;
  return text.slice(0, maxLength) + '...';
};
```

**utils/validators.js:**
```js
// Email validation
export const isValidEmail = (email) => {
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
};

// Password validation
export const isValidPassword = (password) => {
  // At least 8 chars, 1 uppercase, 1 lowercase, 1 number
  const regex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[a-zA-Z\d]{8,}$/;
  return regex.test(password);
};

// URL validation
export const isValidURL = (url) => {
  try {
    new URL(url);
    return true;
  } catch {
    return false;
  }
};

// Phone number validation
export const isValidPhone = (phone) => {
  const regex = /^\+?[\d\s\-()]+$/;
  return regex.test(phone) && phone.replace(/\D/g, '').length >= 10;
};
```

**utils/constants.js:**
```js
// API endpoints
export const API_ENDPOINTS = {
  POSTS: '/posts',
  USERS: '/users',
  COMMENTS: '/comments',
  AUTH: '/auth',
};

// Route paths
export const ROUTES = {
  HOME: '/',
  ABOUT: '/about',
  BLOG: '/blog',
  BLOG_DETAIL: '/blog/:id',
  LOGIN: '/login',
  DASHBOARD: '/dashboard',
  NOT_FOUND: '/404',
};

// Storage keys
export const STORAGE_KEYS = {
  AUTH_TOKEN: 'authToken',
  USER_DATA: 'userData',
  THEME: 'theme',
};

// App configuration
export const APP_CONFIG = {
  APP_NAME: 'My React App',
  VERSION: '1.0.0',
  MAX_FILE_SIZE: 5 * 1024 * 1024, // 5MB
  DEBOUNCE_DELAY: 500,
};
```

## Context Organization

**context/AuthContext.jsx:**
```jsx
import { createContext, useContext, useState, useEffect } from 'react';
import { authService } from '../services/authService';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Check if user is already logged in
    const token = localStorage.getItem('authToken');
    if (token) {
      loadUser();
    } else {
      setLoading(false);
    }
  }, []);

  const loadUser = async () => {
    try {
      const userData = await authService.getCurrentUser();
      setUser(userData);
    } catch (error) {
      console.error('Failed to load user:', error);
      logout();
    } finally {
      setLoading(false);
    }
  };

  const login = async (credentials) => {
    const { user, token } = await authService.login(credentials);
    localStorage.setItem('authToken', token);
    setUser(user);
  };

  const logout = () => {
    localStorage.removeItem('authToken');
    setUser(null);
  };

  const value = {
    user,
    loading,
    login,
    logout,
    isAuthenticated: !!user,
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}

// Custom hook to use auth context
export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}
```

## Route Configuration

**routes/AppRoutes.jsx:**
```jsx
import { Routes, Route } from 'react-router-dom';
import { lazy, Suspense } from 'react';
import LoadingSpinner from '../components/common/LoadingSpinner';
import RequireAuth from '../components/auth/RequireAuth';

// Lazy load pages
const Home = lazy(() => import('../pages/Home/Home'));
const About = lazy(() => import('../pages/About/About'));
const Blog = lazy(() => import('../pages/Blog/BlogList'));
const BlogDetail = lazy(() => import('../pages/Blog/BlogDetail'));
const Dashboard = lazy(() => import('../pages/Dashboard/Dashboard'));
const Login = lazy(() => import('../pages/Auth/Login'));
const NotFound = lazy(() => import('../pages/NotFound/NotFound'));

function AppRoutes() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        {/* Public routes */}
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/blog" element={<Blog />} />
        <Route path="/blog/:id" element={<BlogDetail />} />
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

        {/* 404 */}
        <Route path="*" element={<NotFound />} />
      </Routes>
    </Suspense>
  );
}

export default AppRoutes;
```

## Environment Variables

**.env:**
```env
# API Configuration
VITE_API_URL=https://api.example.com
VITE_API_KEY=your_api_key_here

# Feature Flags
VITE_ENABLE_ANALYTICS=true
VITE_ENABLE_DEBUG=false

# App Configuration
VITE_APP_NAME=My React App
VITE_MAX_UPLOAD_SIZE=5242880
```

**.env.example:**
```env
# Copy this file to .env and fill in your values

VITE_API_URL=
VITE_API_KEY=

VITE_ENABLE_ANALYTICS=
VITE_ENABLE_DEBUG=

VITE_APP_NAME=
VITE_MAX_UPLOAD_SIZE=
```

**Usage:**
```js
const apiUrl = import.meta.env.VITE_API_URL;
const enableAnalytics = import.meta.env.VITE_ENABLE_ANALYTICS === 'true';
```

## Path Aliases (Optional)

Configure path aliases for cleaner imports:

**vite.config.js:**
```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@pages': path.resolve(__dirname, './src/pages'),
      '@hooks': path.resolve(__dirname, './src/hooks'),
      '@utils': path.resolve(__dirname, './src/utils'),
      '@services': path.resolve(__dirname, './src/services'),
      '@assets': path.resolve(__dirname, './src/assets'),
    },
  },
});
```

**Usage:**
```jsx
// Instead of
import Button from '../../components/common/Button';
import useFetch from '../../../hooks/useFetch';

// Use
import Button from '@components/common/Button';
import useFetch from '@hooks/useFetch';
```

## Naming Conventions

### Files and Folders
- **Components**: PascalCase (`UserProfile.jsx`, `Button.jsx`)
- **Utilities**: camelCase (`formatters.js`, `validators.js`)
- **Constants**: camelCase (`constants.js`, `config.js`)
- **Hooks**: camelCase with "use" prefix (`useFetch.js`, `useAuth.js`)

### Code
- **Components**: PascalCase (`function UserProfile()`)
- **Functions**: camelCase (`handleSubmit`, `formatDate`)
- **Constants**: UPPER_SNAKE_CASE (`API_BASE_URL`, `MAX_FILE_SIZE`)
- **Props**: camelCase (`onClick`, `userName`)

## Feature-Based Organization (Alternative)

For larger apps, organize by feature:

```
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── utils/
│   │   └── pages/
│   │
│   ├── blog/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── pages/
│   │
│   └── user/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       └── pages/
│
└── shared/
    ├── components/
    ├── hooks/
    ├── utils/
    └── services/
```

## Project Structure Decision Tree

```mermaid
graph TD
    A[Choose Structure] --> B{Project Size?}
    B -->|Small < 20 components| C[Simple Structure]
    B -->|Medium 20-100 components| D[Standard Structure]
    B -->|Large > 100 components| E[Feature-Based Structure]

    C --> C1[Flat components folder]
    D --> D1[Organized by type]
    E --> E1[Organized by feature]

    style D fill:#61dafb
    style D1 fill:#61dafb
```

## Practical Exercises

### Exercise 1: Restructure Project
Take an existing messy React project and:
- Organize components into logical folders
- Extract API calls into service modules
- Create reusable utility functions
- Set up proper folder structure

### Exercise 2: Build Reusable Component Library
Create a component library with:
- 5+ common components (Button, Input, Card, etc.)
- Each in its own folder with styles
- Index files for clean imports
- Storybook documentation (bonus)

### Exercise 3: Service Layer Implementation
Build a complete service layer:
- Base API service with error handling
- Specific services (auth, blog, user)
- Request/response interceptors
- Token management

### Exercise 4: Custom Hooks Collection
Create a hooks library with:
- useFetch (data fetching)
- useLocalStorage (persistent state)
- useDebounce (debounced values)
- useAuth (authentication)
- useForm (form management)

## Key Takeaways

1. **Consistent Structure**: Follow patterns consistently throughout the project
2. **Separation of Concerns**: Keep components, logic, and data separate
3. **Reusability**: Extract common logic into hooks and utilities
4. **Service Layer**: Centralize API calls in service modules
5. **Component Folders**: Group related files (component, styles, tests)
6. **Clear Naming**: Use descriptive, consistent naming conventions
7. **Index Files**: Use for cleaner imports
8. **Environment Variables**: Store configuration separately
9. **Feature-Based**: Consider feature-based organization for large apps
10. **Path Aliases**: Simplify imports with path aliases

## Common Pitfalls

1. **Inconsistent Organization**: Mixing different organizational patterns
2. **Overly Deep Nesting**: Too many folder levels make navigation difficult
3. **Monolithic Components**: Not breaking down large components
4. **Scattered Logic**: Business logic spread throughout components
5. **No Shared Utilities**: Duplicating helper functions
6. **Poor Naming**: Vague or inconsistent file names
7. **Everything in Root**: Cluttering the src folder

## Checklist for Well-Organized Projects

- [ ] Clear folder structure
- [ ] Components organized by purpose
- [ ] Service layer for API calls
- [ ] Custom hooks extracted
- [ ] Utility functions centralized
- [ ] Constants and config separated
- [ ] Context providers organized
- [ ] Route configuration centralized
- [ ] Consistent naming conventions
- [ ] Index files for clean imports
- [ ] Environment variables configured
- [ ] README with project structure explained

## Additional Resources

- [React Folder Structure Best Practices](https://react.dev/learn/thinking-in-react)
- [Bulletproof React Project Structure](https://github.com/alan2207/bulletproof-react)
- [Clean Code JavaScript](https://github.com/ryanmcdermott/clean-code-javascript)

## Next Steps

Now that you understand project organization, the final lesson covers React best practices and next steps for your learning journey.

**Continue to:** [Lesson 20 - React Best Practices and Next Steps](../20-best-practices/README.md)
