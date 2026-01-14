# Lesson 11: Creating Custom Hooks

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what custom hooks are and why they're useful
- Create your own custom hooks to extract and reuse logic
- Follow React's rules of hooks
- Build custom hooks for common patterns (data fetching, forms, local storage)
- Share stateful logic between components without prop drilling
- Compose multiple hooks together
- Test and debug custom hooks effectively

## What Are Custom Hooks?

Custom hooks are JavaScript functions that let you extract component logic into reusable functions. They allow you to share stateful logic between components without changing the component hierarchy.

### Key Characteristics:
- **Must start with "use"**: This is a convention that React relies on
- **Can use other hooks**: useState, useEffect, or other custom hooks
- **Reusable**: Same logic can be used in multiple components
- **Stateful**: Each component using the hook has its own state
- **Composable**: Can combine multiple hooks together

## Why Custom Hooks?

```mermaid
graph TD
    A[Problems Without Custom Hooks] --> B[Code Duplication]
    A --> C[Complex Components]
    A --> D[Hard to Test Logic]
    A --> E[Tight Coupling]

    F[Benefits of Custom Hooks] --> G[Reusability]
    F --> H[Separation of Concerns]
    F --> I[Easier Testing]
    F --> J[Clean Components]

    style A fill:#F44336,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
```

## Theory Explanation

### Rules of Hooks (Important!)

1. **Only call hooks at the top level**: Don't call hooks inside loops, conditions, or nested functions
2. **Only call hooks from React functions**: Call from components or custom hooks
3. **Custom hooks must start with "use"**: This lets React verify you're following the rules

### Custom Hook Pattern

```jsx
// Basic pattern for a custom hook
function useCustomHook(initialValue) {
  // 1. Use React hooks
  const [state, setState] = useState(initialValue);

  // 2. Define helper functions
  const updateState = (newValue) => {
    setState(newValue);
  };

  // 3. Use effects if needed
  useEffect(() => {
    // Side effects here
  }, [state]);

  // 4. Return what components need
  return [state, updateState];
}
```

## Code Examples

### Example 1: useFetch - Basic Data Fetching Hook

```jsx
// hooks/useFetch.js
import { useState, useEffect } from 'react';

/**
 * Custom hook for fetching data from an API
 * @param {string} url - The API endpoint to fetch from
 * @returns {Object} - Object containing data, loading, and error states
 */
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Don't fetch if no URL provided
    if (!url) return;

    // Reset states when URL changes
    setLoading(true);
    setError(null);

    const fetchData = async () => {
      try {
        const response = await fetch(url);

        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }

        const result = await response.json();
        setData(result);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]); // Re-fetch when URL changes

  return { data, loading, error };
}

export default useFetch;
```

**Using the useFetch hook:**

```jsx
// components/UserProfile.jsx
import useFetch from '../hooks/useFetch';

function UserProfile({ userId }) {
  // Use our custom hook - so much cleaner!
  const { data: user, loading, error } = useFetch(
    `https://jsonplaceholder.typicode.com/users/${userId}`
  );

  if (loading) return <div>Loading user...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!user) return <div>No user found</div>;

  return (
    <div className="user-profile">
      <h2>{user.name}</h2>
      <p>Email: {user.email}</p>
      <p>Phone: {user.phone}</p>
      <p>Website: {user.website}</p>
    </div>
  );
}

export default UserProfile;
```

### Example 2: useLocalStorage - Persist State

```jsx
// hooks/useLocalStorage.js
import { useState, useEffect } from 'react';

/**
 * Custom hook to sync state with localStorage
 * @param {string} key - The localStorage key
 * @param {*} initialValue - The initial value if key doesn't exist
 * @returns {Array} - [storedValue, setValue] similar to useState
 */
function useLocalStorage(key, initialValue) {
  // Get initial value from localStorage or use initialValue
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(`Error reading localStorage key "${key}":`, error);
      return initialValue;
    }
  });

  // Update localStorage when state changes
  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(storedValue));
    } catch (error) {
      console.error(`Error setting localStorage key "${key}":`, error);
    }
  }, [key, storedValue]);

  return [storedValue, setStoredValue];
}

export default useLocalStorage;
```

**Using useLocalStorage:**

```jsx
// components/ThemeToggle.jsx
import useLocalStorage from '../hooks/useLocalStorage';

function ThemeToggle() {
  // Works just like useState, but persists to localStorage!
  const [theme, setTheme] = useLocalStorage('theme', 'light');

  const toggleTheme = () => {
    setTheme(theme === 'light' ? 'dark' : 'light');
  };

  useEffect(() => {
    document.body.className = theme;
  }, [theme]);

  return (
    <button onClick={toggleTheme}>
      Current theme: {theme}
      Switch to {theme === 'light' ? 'dark' : 'light'} mode
    </button>
  );
}

export default ThemeToggle;
```

### Example 3: useToggle - Boolean State Management

```jsx
// hooks/useToggle.js
import { useState } from 'react';

/**
 * Custom hook for toggling boolean values
 * @param {boolean} initialValue - Initial boolean value
 * @returns {Array} - [value, toggle, setValue]
 */
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = () => {
    setValue(prev => !prev);
  };

  return [value, toggle, setValue];
}

export default useToggle;
```

**Using useToggle:**

```jsx
// components/Modal.jsx
import useToggle from '../hooks/useToggle';

function ModalExample() {
  const [isOpen, toggleModal, setIsOpen] = useToggle(false);

  return (
    <div>
      <button onClick={toggleModal}>Open Modal</button>

      {isOpen && (
        <div className="modal">
          <div className="modal-content">
            <h2>Modal Title</h2>
            <p>Modal content goes here...</p>
            <button onClick={toggleModal}>Close</button>
            {/* or explicitly set: */}
            <button onClick={() => setIsOpen(false)}>Close Explicitly</button>
          </div>
        </div>
      )}
    </div>
  );
}

export default ModalExample;
```

### Example 4: useForm - Form State Management

```jsx
// hooks/useForm.js
import { useState } from 'react';

/**
 * Custom hook for managing form state
 * @param {Object} initialValues - Initial form values
 * @returns {Object} - Form state, handleChange, handleSubmit, and reset
 */
function useForm(initialValues, onSubmit) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  // Handle input changes
  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues({
      ...values,
      [name]: value
    });
  };

  // Handle form submission
  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);
    setErrors({});

    try {
      await onSubmit(values);
    } catch (error) {
      setErrors({ submit: error.message });
    } finally {
      setIsSubmitting(false);
    }
  };

  // Reset form to initial values
  const reset = () => {
    setValues(initialValues);
    setErrors({});
    setIsSubmitting(false);
  };

  // Set specific field value
  const setValue = (name, value) => {
    setValues({
      ...values,
      [name]: value
    });
  };

  return {
    values,
    errors,
    isSubmitting,
    handleChange,
    handleSubmit,
    reset,
    setValue
  };
}

export default useForm;
```

**Using useForm:**

```jsx
// components/ContactForm.jsx
import useForm from '../hooks/useForm';

function ContactForm() {
  const initialValues = {
    name: '',
    email: '',
    message: ''
  };

  const handleFormSubmit = async (values) => {
    // Simulate API call
    console.log('Form submitted:', values);
    await new Promise(resolve => setTimeout(resolve, 1000));
    alert('Form submitted successfully!');
  };

  const { values, handleChange, handleSubmit, reset, isSubmitting } = useForm(
    initialValues,
    handleFormSubmit
  );

  return (
    <form onSubmit={handleSubmit} className="contact-form">
      <h2>Contact Us</h2>

      <input
        type="text"
        name="name"
        value={values.name}
        onChange={handleChange}
        placeholder="Your Name"
        required
      />

      <input
        type="email"
        name="email"
        value={values.email}
        onChange={handleChange}
        placeholder="Your Email"
        required
      />

      <textarea
        name="message"
        value={values.message}
        onChange={handleChange}
        placeholder="Your Message"
        rows="5"
        required
      />

      <div className="form-actions">
        <button type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Sending...' : 'Send Message'}
        </button>
        <button type="button" onClick={reset}>
          Reset
        </button>
      </div>
    </form>
  );
}

export default ContactForm;
```

### Example 5: useDebounce - Delay State Updates

```jsx
// hooks/useDebounce.js
import { useState, useEffect } from 'react';

/**
 * Custom hook to debounce a value
 * @param {*} value - The value to debounce
 * @param {number} delay - Delay in milliseconds
 * @returns {*} - The debounced value
 */
function useDebounce(value, delay = 500) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    // Set timeout to update debounced value after delay
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    // Cleanup: clear timeout if value changes before delay expires
    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

export default useDebounce;
```

**Using useDebounce:**

```jsx
// components/SearchWithDebounce.jsx
import { useState, useEffect } from 'react';
import useDebounce from '../hooks/useDebounce';

function SearchWithDebounce() {
  const [searchTerm, setSearchTerm] = useState('');
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  // Debounce search term by 500ms
  const debouncedSearchTerm = useDebounce(searchTerm, 500);

  // Search when debounced term changes
  useEffect(() => {
    if (!debouncedSearchTerm) {
      setResults([]);
      return;
    }

    const searchAPI = async () => {
      setLoading(true);
      try {
        const response = await fetch(
          `https://jsonplaceholder.typicode.com/posts?q=${debouncedSearchTerm}`
        );
        const data = await response.json();
        setResults(data);
      } catch (error) {
        console.error('Search failed:', error);
      } finally {
        setLoading(false);
      }
    };

    searchAPI();
  }, [debouncedSearchTerm]); // Only search when debounced value changes

  return (
    <div className="search-container">
      <input
        type="text"
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search posts..."
      />

      {loading && <div>Searching...</div>}

      <div className="results">
        {results.map(post => (
          <div key={post.id} className="result-item">
            <h4>{post.title}</h4>
            <p>{post.body}</p>
          </div>
        ))}
      </div>
    </div>
  );
}

export default SearchWithDebounce;
```

### Example 6: useWindowSize - Track Window Dimensions

```jsx
// hooks/useWindowSize.js
import { useState, useEffect } from 'react';

/**
 * Custom hook to track window dimensions
 * @returns {Object} - Object containing width and height
 */
function useWindowSize() {
  const [windowSize, setWindowSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });

  useEffect(() => {
    const handleResize = () => {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight
      });
    };

    // Add event listener
    window.addEventListener('resize', handleResize);

    // Cleanup
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return windowSize;
}

export default useWindowSize;
```

**Using useWindowSize:**

```jsx
// components/ResponsiveComponent.jsx
import useWindowSize from '../hooks/useWindowSize';

function ResponsiveComponent() {
  const { width, height } = useWindowSize();

  const getDeviceType = () => {
    if (width < 768) return 'Mobile';
    if (width < 1024) return 'Tablet';
    return 'Desktop';
  };

  return (
    <div className="responsive-info">
      <h2>Window Size Information</h2>
      <p>Width: {width}px</p>
      <p>Height: {height}px</p>
      <p>Device Type: {getDeviceType()}</p>

      {width < 768 && (
        <div className="mobile-notice">
          You're viewing this on a mobile device
        </div>
      )}
    </div>
  );
}

export default ResponsiveComponent;
```

### Example 7: useAsync - Generic Async Operations

```jsx
// hooks/useAsync.js
import { useState, useEffect, useCallback } from 'react';

/**
 * Custom hook for handling async operations
 * @param {Function} asyncFunction - The async function to execute
 * @param {boolean} immediate - Execute immediately on mount
 * @returns {Object} - Status, value, error, and execute function
 */
function useAsync(asyncFunction, immediate = true) {
  const [status, setStatus] = useState('idle');
  const [value, setValue] = useState(null);
  const [error, setError] = useState(null);

  // The execute function wraps asyncFunction
  const execute = useCallback(async (...params) => {
    setStatus('pending');
    setValue(null);
    setError(null);

    try {
      const response = await asyncFunction(...params);
      setValue(response);
      setStatus('success');
      return response;
    } catch (error) {
      setError(error);
      setStatus('error');
    }
  }, [asyncFunction]);

  // Execute immediately if specified
  useEffect(() => {
    if (immediate) {
      execute();
    }
  }, [execute, immediate]);

  return {
    execute,
    status,
    value,
    error,
    isPending: status === 'pending',
    isSuccess: status === 'success',
    isError: status === 'error'
  };
}

export default useAsync;
```

**Using useAsync:**

```jsx
// components/UserLoader.jsx
import useAsync from '../hooks/useAsync';

function UserLoader({ userId }) {
  const fetchUser = async () => {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/users/${userId}`
    );
    if (!response.ok) throw new Error('Failed to fetch user');
    return response.json();
  };

  const { value: user, status, error, execute } = useAsync(fetchUser, true);

  if (status === 'pending') return <div>Loading...</div>;
  if (status === 'error') return (
    <div>
      <p>Error: {error.message}</p>
      <button onClick={execute}>Retry</button>
    </div>
  );
  if (status === 'success' && user) return (
    <div className="user-card">
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      <button onClick={execute}>Refresh</button>
    </div>
  );

  return null;
}

export default UserLoader;
```

### Example 8: usePrevious - Remember Previous Value

```jsx
// hooks/usePrevious.js
import { useRef, useEffect } from 'react';

/**
 * Custom hook to get the previous value of a variable
 * @param {*} value - The current value
 * @returns {*} - The previous value
 */
function usePrevious(value) {
  const ref = useRef();

  useEffect(() => {
    ref.current = value;
  }, [value]);

  return ref.current;
}

export default usePrevious;
```

**Using usePrevious:**

```jsx
// components/Counter.jsx
import { useState } from 'react';
import usePrevious from '../hooks/usePrevious';

function Counter() {
  const [count, setCount] = useState(0);
  const previousCount = usePrevious(count);

  return (
    <div className="counter">
      <h2>Count: {count}</h2>
      <p>Previous count: {previousCount}</p>

      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>

      {count > previousCount && <p className="trend">↑ Increasing</p>}
      {count < previousCount && <p className="trend">↓ Decreasing</p>}
    </div>
  );
}

export default Counter;
```

## Practical Exercises

### Exercise 1: useOnlineStatus Hook

Create a custom hook that tracks the user's online/offline status.

**Requirements:**
- Return a boolean indicating online status
- Listen to online/offline events
- Clean up event listeners
- Usage: `const isOnline = useOnlineStatus();`

### Exercise 2: useInterval Hook

Create a custom hook for setInterval that handles cleanup automatically.

**Requirements:**
- Accept callback and delay as parameters
- Start/stop interval based on delay (null = stopped)
- Clean up on unmount
- Usage: `useInterval(callback, 1000);`

### Exercise 3: useArray Hook

Create a hook for managing array state with common operations.

**Requirements:**
- Return array and helper functions
- Implement: push, remove, filter, update, clear
- Usage: `const { array, push, remove, clear } = useArray([1, 2, 3]);`

### Exercise 4: useAuth Hook

Create an authentication hook (mock implementation).

**Requirements:**
- Manage user state, login, logout, register
- Store auth token in localStorage
- Return: `{ user, login, logout, register, isAuthenticated }`
- Bonus: Add role-based permissions

### Exercise 5: useClickOutside Hook

Create a hook to detect clicks outside an element.

**Requirements:**
- Accept a ref and callback
- Listen for clicks outside the referenced element
- Clean up event listeners
- Usage: `useClickOutside(ref, () => setIsOpen(false));`

## Custom Hooks Best Practices

### Good Practices:

```jsx
// ✅ DO: Start with "use"
function useCustomHook() { }

// ✅ DO: Return values that make sense
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  const increment = () => setCount(c => c + 1);
  const decrement = () => setCount(c => c - 1);

  // Return object for named returns
  return { count, increment, decrement };
}

// ✅ DO: Handle cleanup
function useEventListener(event, handler) {
  useEffect(() => {
    window.addEventListener(event, handler);
    return () => window.removeEventListener(event, handler);
  }, [event, handler]);
}

// ✅ DO: Document your hooks
/**
 * Custom hook to fetch data
 * @param {string} url - API endpoint
 * @returns {Object} { data, loading, error }
 */
function useFetch(url) {
  // Implementation
}
```

### Mistakes to Avoid:

```jsx
// ❌ DON'T: Call hooks conditionally
function BadHook(shouldFetch) {
  if (shouldFetch) {
    const [data, setData] = useState(null); // Wrong!
  }
}

// ✅ DO: Call hooks unconditionally
function GoodHook(shouldFetch) {
  const [data, setData] = useState(null);

  useEffect(() => {
    if (shouldFetch) {
      // Fetch data
    }
  }, [shouldFetch]);
}

// ❌ DON'T: Return inconsistent values
function BadHook() {
  if (someCondition) {
    return [value1];
  }
  return [value1, value2]; // Inconsistent!
}

// ✅ DO: Always return the same structure
function GoodHook() {
  return [value1, value2]; // Always return same shape
}
```

## Hook Composition Pattern

```mermaid
graph TD
    A[Component] --> B[useAuth]
    A --> C[useFetch]
    A --> D[useLocalStorage]

    B --> E[useState]
    B --> F[useEffect]

    C --> G[useState]
    C --> H[useEffect]

    D --> I[useState]
    D --> J[useEffect]

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
```

## Key Takeaways

1. **Custom hooks extract reusable logic** - Share stateful logic across components
2. **Must start with "use"** - This is a required convention
3. **Each usage is independent** - State is not shared between components
4. **Compose hooks together** - Build complex hooks from simpler ones
5. **Follow rules of hooks** - Only call at top level, only in React functions
6. **Return consistent values** - Always return the same structure
7. **Handle cleanup** - Clean up effects in custom hooks
8. **Document your hooks** - Add JSDoc comments for clarity

## When to Create a Custom Hook

```mermaid
flowchart TD
    A[Considering Custom Hook?] --> B{Logic used in multiple places?}
    B -->|Yes| C{Contains stateful logic?}
    B -->|No| D[Keep it in component]

    C -->|Yes| E[Create custom hook]
    C -->|No| F{Pure logic/utility?}

    F -->|Yes| G[Create regular function]
    F -->|No| E

    E --> H[Extract to hooks/folder]

    style A fill:#FFC107,stroke:#333,stroke-width:2px,color:#000
    style E fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#F44336,stroke:#333,stroke-width:2px,color:#fff
    style G fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
```

## Additional Resources

- [React Docs: Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React Docs: Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [useHooks.com - Collection of custom hooks](https://usehooks.com/)
- [React Hooks Cheatsheet](https://react-hooks-cheatsheet.com/)

## Next Lesson

Continue to [Lesson 12: React Router Setup](../12-router-setup/README.md) to learn how to add routing to your React applications.

---

**Navigation:**
- [← Previous: Fetching Data from APIs](../10-fetching-data/README.md)
- [→ Next: React Router Setup](../12-router-setup/README.md)
- [↑ Back to Course Overview](../../README.md)
