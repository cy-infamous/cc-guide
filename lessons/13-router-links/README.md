# Lesson 13: Router Links and Navigation

## Learning Objectives

By the end of this lesson, you will be able to:
- Master different types of navigation in React Router
- Use Link, NavLink, and programmatic navigation effectively
- Pass state between routes during navigation
- Implement navigation guards and redirects
- Handle navigation with query parameters
- Create custom navigation components
- Understand navigation history and control browser behavior
- Implement advanced navigation patterns

## Navigation Types in React Router

```mermaid
graph TD
    A[Navigation Methods] --> B[Link Component]
    A --> C[NavLink Component]
    A --> D[useNavigate Hook]
    A --> E[Navigate Component]

    B --> B1[Basic navigation]
    C --> C1[Active styling]
    D --> D1[Programmatic control]
    E --> E1[Declarative redirects]

    style A fill:#FF6B6B,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#4ECDC4,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#95E1D3,stroke:#333,stroke-width:2px,color:#000
    style D fill:#F38181,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#AAA,stroke:#333,stroke-width:2px,color:#fff
```

## Theory Explanation

### Link vs NavLink vs useNavigate

| Feature | Link | NavLink | useNavigate |
|---------|------|---------|-------------|
| Purpose | Basic navigation | Navigation with active state | Programmatic navigation |
| Active styling | No | Yes | N/A |
| User trigger | Click | Click | Code execution |
| State passing | Yes | Yes | Yes |
| Use case | Simple links | Nav menus | After form submit, auth |

### Navigation Flow

```mermaid
sequenceDiagram
    participant User
    participant Link/Button
    participant Router
    participant History
    participant Component

    User->>Link/Button: Interaction
    Link/Button->>Router: Navigate request
    Router->>History: Update URL
    History->>Router: Confirm
    Router->>Component: Render new route
    Component->>User: Display view
```

## Code Examples

### Example 1: Link Component Basics

```jsx
// src/components/BlogList.jsx
import { Link } from 'react-router-dom';

function BlogList() {
  const posts = [
    { id: 1, title: 'Getting Started with React', slug: 'react-intro' },
    { id: 2, title: 'Understanding Props', slug: 'props-guide' },
    { id: 3, title: 'State Management', slug: 'state-guide' }
  ];

  return (
    <div className="blog-list">
      <h1>Blog Posts</h1>

      {posts.map(post => (
        <article key={post.id} className="post-preview">
          <h2>{post.title}</h2>

          {/* Basic Link - relative path */}
          <Link to={`/blog/${post.slug}`}>
            Read More
          </Link>

          {/* Link with absolute path */}
          <Link to={`/blog/${post.slug}`} className="btn-primary">
            Read Article →
          </Link>

          {/* Link that opens in new tab */}
          <Link
            to={`/blog/${post.slug}`}
            target="_blank"
            rel="noopener noreferrer"
          >
            Open in New Tab
          </Link>
        </article>
      ))}
    </div>
  );
}

export default BlogList;
```

### Example 2: NavLink with Active Styling

```jsx
// src/components/Navbar.jsx
import { NavLink } from 'react-router-dom';
import './Navbar.css';

function Navbar() {
  return (
    <nav className="navbar">
      <div className="nav-brand">
        <NavLink to="/">MyApp</NavLink>
      </div>

      <ul className="nav-links">
        {/* Method 1: Using className function */}
        <li>
          <NavLink
            to="/"
            className={({ isActive }) =>
              isActive ? 'nav-link active' : 'nav-link'
            }
          >
            Home
          </NavLink>
        </li>

        {/* Method 2: Using style function */}
        <li>
          <NavLink
            to="/about"
            style={({ isActive }) => ({
              color: isActive ? '#007bff' : '#333',
              fontWeight: isActive ? 'bold' : 'normal'
            })}
          >
            About
          </NavLink>
        </li>

        {/* Method 3: Adding extra logic */}
        <li>
          <NavLink
            to="/blog"
            className={({ isActive, isPending }) =>
              isPending ? 'nav-link pending' :
              isActive ? 'nav-link active' :
              'nav-link'
            }
          >
            Blog
          </NavLink>
        </li>

        {/* End prop for exact matching */}
        <li>
          <NavLink
            to="/contact"
            end
            className={({ isActive }) =>
              isActive ? 'nav-link active' : 'nav-link'
            }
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

```css
/* src/components/Navbar.css */
.navbar {
  background: #333;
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
}

.nav-link {
  color: #ccc;
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: all 0.3s;
}

.nav-link:hover {
  color: white;
  background: rgba(255, 255, 255, 0.1);
}

.nav-link.active {
  color: white;
  background: #007bff;
  box-shadow: 0 2px 8px rgba(0, 123, 255, 0.3);
}

.nav-link.pending {
  color: #ffc107;
}
```

### Example 3: Programmatic Navigation with useNavigate

```jsx
// src/pages/CreatePost.jsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';

function CreatePost() {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');
  const [isSubmitting, setIsSubmitting] = useState(false);

  // Get navigate function
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);

    try {
      // Simulate API call
      await new Promise(resolve => setTimeout(resolve, 1000));

      const newPost = { title, content };
      console.log('Post created:', newPost);

      // Navigate to the new post (example)
      navigate('/blog/new-post-slug');

      // Or navigate to blog list
      // navigate('/blog');

      // Or navigate back
      // navigate(-1);

      // Or replace current history entry
      // navigate('/blog', { replace: true });
    } catch (error) {
      console.error('Failed to create post:', error);
    } finally {
      setIsSubmitting(false);
    }
  };

  const handleCancel = () => {
    // Navigate back to previous page
    navigate(-1);
  };

  return (
    <div className="create-post">
      <h1>Create New Post</h1>

      <form onSubmit={handleSubmit}>
        <div className="form-group">
          <label>Title</label>
          <input
            type="text"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            required
          />
        </div>

        <div className="form-group">
          <label>Content</label>
          <textarea
            value={content}
            onChange={(e) => setContent(e.target.value)}
            rows="10"
            required
          />
        </div>

        <div className="form-actions">
          <button type="submit" disabled={isSubmitting}>
            {isSubmitting ? 'Creating...' : 'Create Post'}
          </button>

          <button type="button" onClick={handleCancel}>
            Cancel
          </button>
        </div>
      </form>
    </div>
  );
}

export default CreatePost;
```

### Example 4: Passing State Through Navigation

```jsx
// src/pages/ProductList.jsx
import { Link } from 'react-router-dom';

function ProductList() {
  const products = [
    { id: 1, name: 'Laptop', price: 999, category: 'Electronics' },
    { id: 2, name: 'Phone', price: 699, category: 'Electronics' },
    { id: 3, name: 'Headphones', price: 199, category: 'Audio' }
  ];

  return (
    <div className="product-list">
      <h1>Products</h1>

      <div className="products-grid">
        {products.map(product => (
          <div key={product.id} className="product-card">
            <h3>{product.name}</h3>
            <p className="price">${product.price}</p>

            {/* Pass state with navigation */}
            <Link
              to={`/products/${product.id}`}
              state={{
                product,
                from: 'product-list',
                timestamp: Date.now()
              }}
            >
              View Details
            </Link>
          </div>
        ))}
      </div>
    </div>
  );
}

export default ProductList;
```

```jsx
// src/pages/ProductDetail.jsx
import { useLocation, useNavigate } from 'react-router-dom';

function ProductDetail() {
  const location = useLocation();
  const navigate = useNavigate();

  // Access state passed from navigation
  const { product, from, timestamp } = location.state || {};

  // Handle case where no state was passed
  if (!product) {
    return (
      <div className="error">
        <h2>Product not found</h2>
        <button onClick={() => navigate('/products')}>
          Back to Products
        </button>
      </div>
    );
  }

  const handleBack = () => {
    // Check where user came from
    if (from === 'product-list') {
      navigate(-1); // Go back
    } else {
      navigate('/products'); // Go to products page
    }
  };

  return (
    <div className="product-detail">
      <button onClick={handleBack} className="back-btn">
        ← Back
      </button>

      <h1>{product.name}</h1>
      <p className="category">Category: {product.category}</p>
      <p className="price">${product.price}</p>

      <div className="details">
        <p>Detailed product information goes here...</p>
      </div>

      <button className="add-to-cart">Add to Cart</button>

      {/* Debug info */}
      <small>Navigated from: {from} at {new Date(timestamp).toLocaleTimeString()}</small>
    </div>
  );
}

export default ProductDetail;
```

### Example 5: Navigate Component (Declarative Redirect)

```jsx
// src/pages/Dashboard.jsx
import { Navigate } from 'react-router-dom';

function Dashboard() {
  // Check authentication
  const isAuthenticated = localStorage.getItem('token') !== null;
  const userRole = localStorage.getItem('role');

  // Redirect if not authenticated
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  // Redirect based on role
  if (userRole === 'admin') {
    return <Navigate to="/admin" replace />;
  }

  return (
    <div className="dashboard">
      <h1>User Dashboard</h1>
      <p>Welcome back!</p>
    </div>
  );
}

export default Dashboard;
```

```jsx
// src/pages/Login.jsx
import { useState } from 'react';
import { useNavigate, Navigate, useLocation } from 'react-router-dom';

function Login() {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');

  const navigate = useNavigate();
  const location = useLocation();

  // Check if already logged in
  const isAuthenticated = localStorage.getItem('token') !== null;

  // Redirect to intended page after login
  const from = location.state?.from?.pathname || '/dashboard';

  // Already logged in - redirect
  if (isAuthenticated) {
    return <Navigate to={from} replace />;
  }

  const handleLogin = (e) => {
    e.preventDefault();

    // Simulate authentication
    localStorage.setItem('token', 'fake-token');
    localStorage.setItem('role', 'user');

    // Navigate to intended destination
    navigate(from, { replace: true });
  };

  return (
    <div className="login-page">
      <h1>Login</h1>
      <form onSubmit={handleLogin}>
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

### Example 6: Custom Navigation Button Component

```jsx
// src/components/BackButton.jsx
import { useNavigate } from 'react-router-dom';

function BackButton({ fallbackPath = '/', children = 'Go Back' }) {
  const navigate = useNavigate();

  const handleBack = () => {
    // Check if there's history to go back to
    if (window.history.length > 1) {
      navigate(-1);
    } else {
      // No history - go to fallback
      navigate(fallbackPath);
    }
  };

  return (
    <button onClick={handleBack} className="back-button">
      ← {children}
    </button>
  );
}

export default BackButton;
```

```jsx
// src/components/NavigationButton.jsx
import { useNavigate } from 'react-router-dom';

function NavigationButton({
  to,
  replace = false,
  state = null,
  children,
  className = '',
  ...props
}) {
  const navigate = useNavigate();

  const handleClick = () => {
    navigate(to, { replace, state });
  };

  return (
    <button
      onClick={handleClick}
      className={`nav-button ${className}`}
      {...props}
    >
      {children}
    </button>
  );
}

export default NavigationButton;
```

**Using custom navigation components:**

```jsx
// src/pages/Article.jsx
import BackButton from '../components/BackButton';
import NavigationButton from '../components/NavigationButton';

function Article() {
  return (
    <div className="article">
      <BackButton fallbackPath="/blog" />

      <h1>Article Title</h1>
      <p>Article content...</p>

      <div className="article-navigation">
        <NavigationButton to="/blog/previous-article">
          ← Previous Article
        </NavigationButton>

        <NavigationButton to="/blog/next-article">
          Next Article →
        </NavigationButton>
      </div>

      <NavigationButton
        to="/blog"
        state={{ from: 'article' }}
        className="btn-primary"
      >
        Back to Blog
      </NavigationButton>
    </div>
  );
}

export default Article;
```

### Example 7: Breadcrumb Navigation

```jsx
// src/components/Breadcrumbs.jsx
import { Link, useLocation } from 'react-router-dom';

function Breadcrumbs() {
  const location = useLocation();

  // Split path into segments
  const pathnames = location.pathname.split('/').filter(x => x);

  // Generate breadcrumb labels
  const getBreadcrumbName = (segment) => {
    // Capitalize and replace hyphens with spaces
    return segment
      .split('-')
      .map(word => word.charAt(0).toUpperCase() + word.slice(1))
      .join(' ');
  };

  return (
    <nav className="breadcrumbs">
      <Link to="/">Home</Link>

      {pathnames.map((segment, index) => {
        // Build path up to current segment
        const to = `/${pathnames.slice(0, index + 1).join('/')}`;

        // Check if this is the last segment
        const isLast = index === pathnames.length - 1;

        return (
          <span key={to} className="breadcrumb-item">
            <span className="separator">/</span>
            {isLast ? (
              <span className="current">{getBreadcrumbName(segment)}</span>
            ) : (
              <Link to={to}>{getBreadcrumbName(segment)}</Link>
            )}
          </span>
        );
      })}
    </nav>
  );
}

export default Breadcrumbs;
```

```css
/* src/components/Breadcrumbs.css */
.breadcrumbs {
  padding: 1rem 0;
  font-size: 0.9rem;
  color: #666;
}

.breadcrumbs a {
  color: #007bff;
  text-decoration: none;
}

.breadcrumbs a:hover {
  text-decoration: underline;
}

.breadcrumb-item {
  display: inline;
}

.separator {
  margin: 0 0.5rem;
  color: #999;
}

.current {
  color: #333;
  font-weight: 500;
}
```

### Example 8: Navigation with Confirmation

```jsx
// src/components/NavigateWithConfirm.jsx
import { useNavigate } from 'react-router-dom';

function NavigateWithConfirm({ to, message, children, ...props }) {
  const navigate = useNavigate();

  const handleClick = (e) => {
    e.preventDefault();

    // Show confirmation dialog
    const confirmed = window.confirm(
      message || 'Are you sure you want to leave this page?'
    );

    if (confirmed) {
      navigate(to);
    }
  };

  return (
    <a href={to} onClick={handleClick} {...props}>
      {children}
    </a>
  );
}

export default NavigateWithConfirm;
```

**Using navigation with confirmation:**

```jsx
// src/pages/EditPost.jsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import NavigateWithConfirm from '../components/NavigateWithConfirm';

function EditPost() {
  const [hasUnsavedChanges, setHasUnsavedChanges] = useState(false);
  const [title, setTitle] = useState('');
  const navigate = useNavigate();

  const handleChange = (e) => {
    setTitle(e.target.value);
    setHasUnsavedChanges(true);
  };

  const handleSave = () => {
    // Save logic
    setHasUnsavedChanges(false);
    navigate('/blog');
  };

  const handleCancel = () => {
    if (hasUnsavedChanges) {
      const confirmed = window.confirm(
        'You have unsaved changes. Are you sure you want to leave?'
      );
      if (confirmed) {
        navigate('/blog');
      }
    } else {
      navigate('/blog');
    }
  };

  return (
    <div className="edit-post">
      <h1>Edit Post</h1>

      <input
        type="text"
        value={title}
        onChange={handleChange}
        placeholder="Post title"
      />

      <div className="actions">
        <button onClick={handleSave}>Save</button>
        <button onClick={handleCancel}>Cancel</button>
      </div>

      {/* Link with confirmation if unsaved changes */}
      {hasUnsavedChanges && (
        <NavigateWithConfirm
          to="/blog"
          message="You have unsaved changes. Leave anyway?"
        >
          Leave without saving
        </NavigateWithConfirm>
      )}
    </div>
  );
}

export default EditPost;
```

## Practical Exercises

### Exercise 1: Multi-Level Navigation Menu

Create a navigation menu with dropdowns and active states.

**Requirements:**
- Main navigation with dropdown submenus
- Active highlighting for current page and section
- Smooth transitions and hover effects
- Mobile-responsive hamburger menu
- Close dropdown when clicking outside

### Exercise 2: Pagination Component

Build a reusable pagination component with navigation.

**Requirements:**
- Previous/Next buttons
- Page number buttons
- Navigate to specific pages
- Disable buttons at boundaries
- Show current page indicator
- Update URL with page number

### Exercise 3: Wizard/Multi-Step Form

Create a multi-step form with navigation between steps.

**Requirements:**
- Multiple form steps (3-4 steps)
- Next/Previous navigation
- Progress indicator
- Prevent going forward with invalid data
- Review step before submission
- Navigate with browser back/forward

### Exercise 4: Tab Navigation

Implement tabbed content with routing.

**Requirements:**
- Tab navigation for different content sections
- Active tab highlighting
- URL updates when switching tabs
- Direct URL access to specific tabs
- Smooth content transitions
- Keyboard navigation support

### Exercise 5: Search with Navigation

Build a search feature that updates the URL.

**Requirements:**
- Search input that updates URL
- Preserve search query in URL
- Navigate to results page
- Back button returns to search
- Clear search functionality
- History of recent searches

## Common Patterns and Best Practices

### Pattern 1: Conditional Navigation

```jsx
function ConditionalNavigate() {
  const hasPermission = checkUserPermission();

  return hasPermission ? (
    <Link to="/admin">Admin Panel</Link>
  ) : (
    <Link to="/request-access">Request Access</Link>
  );
}
```

### Pattern 2: Navigation with Loading State

```jsx
function NavigateWithLoading() {
  const [isLoading, setIsLoading] = useState(false);
  const navigate = useNavigate();

  const handleNavigate = async () => {
    setIsLoading(true);
    await saveData(); // Save before navigating
    navigate('/success');
  };

  return (
    <button onClick={handleNavigate} disabled={isLoading}>
      {isLoading ? 'Saving...' : 'Save and Continue'}
    </button>
  );
}
```

### Pattern 3: Navigation History Management

```jsx
function NavigationHistory() {
  const navigate = useNavigate();

  return (
    <div>
      {/* Go back one page */}
      <button onClick={() => navigate(-1)}>Back</button>

      {/* Go forward one page */}
      <button onClick={() => navigate(1)}>Forward</button>

      {/* Go back two pages */}
      <button onClick={() => navigate(-2)}>Back 2 Pages</button>

      {/* Replace current entry */}
      <button onClick={() => navigate('/home', { replace: true })}>
        Home (Replace)
      </button>
    </div>
  );
}
```

## Navigation Options Reference

```jsx
// navigate() options
navigate(to, {
  replace: false,    // Replace current history entry
  state: {},         // Pass state to destination
  preventScrollReset: false  // Don't scroll to top
});

// Link props
<Link
  to="/path"
  replace={false}    // Replace current history entry
  state={{}}         // Pass state to destination
  reloadDocument={false}  // Force full page reload
/>

// NavLink additional props
<NavLink
  to="/path"
  end={false}        // Exact path matching
  caseSensitive={false}  // Case-sensitive matching
  className={({ isActive }) => '...'}
  style={({ isActive }) => ({})}
/>
```

## Key Takeaways

1. **Use Link for simple navigation** - Standard clickable navigation
2. **Use NavLink for menu items** - Automatic active styling
3. **Use useNavigate for programmatic navigation** - After forms, auth, etc.
4. **Pass state through navigation** - Share data between routes
5. **Navigate component for redirects** - Declarative conditional routing
6. **Replace flag prevents history pollution** - Use for redirects
7. **Handle navigation confirmation** - Prevent accidental data loss
8. **Custom navigation components** - Reusable navigation patterns

## Common Mistakes to Avoid

```jsx
// ❌ DON'T: Use <a> tags for internal links
<a href="/about">About</a>

// ✅ DO: Use Link component
<Link to="/about">About</Link>

// ❌ DON'T: Use navigate in render (causes infinite loop)
function Bad() {
  const navigate = useNavigate();
  navigate('/home'); // Runs every render!
  return <div>Content</div>;
}

// ✅ DO: Use Navigate component or useEffect
function Good() {
  return <Navigate to="/home" replace />;
}

// ❌ DON'T: Forget to handle missing state
function Bad() {
  const location = useLocation();
  const data = location.state.data; // Crashes if no state!
}

// ✅ DO: Provide fallback
function Good() {
  const location = useLocation();
  const data = location.state?.data || defaultData;
}
```

## Additional Resources

- [React Router Navigation Guide](https://reactrouter.com/en/main/start/overview#navigation)
- [useNavigate Hook API](https://reactrouter.com/en/main/hooks/use-navigate)
- [NavLink Component API](https://reactrouter.com/en/main/components/nav-link)
- [Navigation Best Practices](https://reactrouter.com/en/main/start/concepts#navigation)

## Next Lesson

Continue to [Lesson 14: Route Parameters](../14-route-params/README.md) to learn how to work with dynamic routes and URL parameters.

---

**Navigation:**
- [← Previous: React Router Setup](../12-router-setup/README.md)
- [→ Next: Route Parameters](../14-route-params/README.md)
- [↑ Back to Course Overview](../../README.md)
