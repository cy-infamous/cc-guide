# Lesson 09: useEffect Hook

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what side effects are in React
- Use the useEffect hook to handle component lifecycle events
- Manage subscriptions, timers, and external data
- Control when effects run using dependency arrays
- Clean up effects properly to prevent memory leaks
- Understand the relationship between useEffect and component rendering
- Implement common patterns like data fetching, event listeners, and timers

## What Are Side Effects?

In React, a **side effect** is any operation that affects something outside the scope of the component being rendered. Side effects are operations that interact with the "outside world."

### Common Side Effects:
- Fetching data from an API
- Setting up subscriptions or event listeners
- Manually changing the DOM
- Setting up timers or intervals
- Logging to the console
- Reading or writing to localStorage
- Connecting to WebSockets

## The useEffect Hook

The `useEffect` hook lets you perform side effects in function components. It serves the same purpose as `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` combined in class components.

### Basic Syntax

```jsx
useEffect(() => {
  // Side effect code here

  return () => {
    // Cleanup code here (optional)
  };
}, [dependencies]); // Dependency array (optional)
```

## Component Lifecycle with useEffect

```mermaid
graph TD
    A[Component Mounts] --> B[Run Effect]
    B --> C[Component Renders]
    C --> D{Dependencies Changed?}
    D -->|Yes| E[Cleanup Previous Effect]
    E --> F[Run Effect Again]
    D -->|No| C
    F --> C
    C --> G[Component Unmounts]
    G --> H[Cleanup Effect]

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#FFC107,stroke:#333,stroke-width:2px,color:#000
    style H fill:#F44336,stroke:#333,stroke-width:2px,color:#fff
```

## Theory Explanation

### When Does useEffect Run?

The behavior of `useEffect` depends on its dependency array:

1. **No dependency array**: Runs after every render
2. **Empty dependency array `[]`**: Runs once after initial render (componentDidMount)
3. **With dependencies `[dep1, dep2]`**: Runs after initial render and when dependencies change

### Effect Execution Timeline

```mermaid
sequenceDiagram
    participant Component
    participant Effect
    participant Cleanup

    Component->>Component: Initial Render
    Component->>Effect: Run Effect
    Note over Effect: Side effect executes

    Component->>Component: Re-render (deps changed)
    Effect->>Cleanup: Run Cleanup
    Note over Cleanup: Clean up previous effect
    Component->>Effect: Run Effect Again
    Note over Effect: Side effect executes

    Component->>Component: Unmount
    Effect->>Cleanup: Run Cleanup
    Note over Cleanup: Final cleanup
```

## Code Examples

### Example 1: Basic useEffect (Runs After Every Render)

```jsx
import { useState, useEffect } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  // This effect runs after every render
  useEffect(() => {
    console.log('Component rendered or updated');
    console.log('Current count:', count);
  }); // No dependency array

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

export default Counter;
```

### Example 2: useEffect with Empty Dependency Array (Mount Only)

```jsx
import { useState, useEffect } from 'react';

function WelcomeMessage() {
  const [message, setMessage] = useState('Loading...');

  // This effect runs only once when component mounts
  useEffect(() => {
    console.log('Component mounted!');
    setMessage('Welcome to our app!');

    // This cleanup function runs when component unmounts
    return () => {
      console.log('Component will unmount!');
    };
  }, []); // Empty dependency array = run once

  return <h1>{message}</h1>;
}

export default WelcomeMessage;
```

### Example 3: useEffect with Dependencies

```jsx
import { useState, useEffect } from 'react';

function SearchResults() {
  const [searchTerm, setSearchTerm] = useState('');
  const [results, setResults] = useState([]);

  // This effect runs when searchTerm changes
  useEffect(() => {
    console.log(`Searching for: ${searchTerm}`);

    // Simulate API call
    if (searchTerm) {
      const fakeResults = [
        `Result 1 for "${searchTerm}"`,
        `Result 2 for "${searchTerm}"`,
        `Result 3 for "${searchTerm}"`
      ];
      setResults(fakeResults);
    } else {
      setResults([]);
    }
  }, [searchTerm]); // Runs when searchTerm changes

  return (
    <div>
      <input
        type="text"
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search..."
      />

      <ul>
        {results.map((result, index) => (
          <li key={index}>{result}</li>
        ))}
      </ul>
    </div>
  );
}

export default SearchResults;
```

### Example 4: Document Title Update

```jsx
import { useState, useEffect } from 'react';

function PageTitle() {
  const [count, setCount] = useState(0);

  // Update document title whenever count changes
  useEffect(() => {
    document.title = `You clicked ${count} times`;

    // No cleanup needed for this effect
  }, [count]);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}

export default PageTitle;
```

### Example 5: Timer with Cleanup

```jsx
import { useState, useEffect } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);
  const [isActive, setIsActive] = useState(false);

  useEffect(() => {
    let interval = null;

    if (isActive) {
      // Set up interval when timer is active
      interval = setInterval(() => {
        setSeconds(prevSeconds => prevSeconds + 1);
      }, 1000);
    }

    // Cleanup function: clear interval when component unmounts
    // or when isActive becomes false
    return () => {
      if (interval) {
        clearInterval(interval);
        console.log('Timer cleaned up');
      }
    };
  }, [isActive]); // Re-run effect when isActive changes

  const toggleTimer = () => {
    setIsActive(!isActive);
  };

  const resetTimer = () => {
    setSeconds(0);
    setIsActive(false);
  };

  return (
    <div className="timer">
      <h2>Timer: {seconds} seconds</h2>
      <button onClick={toggleTimer}>
        {isActive ? 'Pause' : 'Start'}
      </button>
      <button onClick={resetTimer}>Reset</button>
    </div>
  );
}

export default Timer;
```

### Example 6: Event Listener with Cleanup

```jsx
import { useState, useEffect } from 'react';

function MouseTracker() {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    // Event handler function
    const handleMouseMove = (event) => {
      setPosition({
        x: event.clientX,
        y: event.clientY
      });
    };

    // Add event listener when component mounts
    window.addEventListener('mousemove', handleMouseMove);
    console.log('Event listener added');

    // Cleanup: remove event listener when component unmounts
    return () => {
      window.removeEventListener('mousemove', handleMouseMove);
      console.log('Event listener removed');
    };
  }, []); // Empty array = run once on mount

  return (
    <div className="mouse-tracker">
      <h2>Mouse Position</h2>
      <p>X: {position.x}, Y: {position.y}</p>
    </div>
  );
}

export default MouseTracker;
```

### Example 7: LocalStorage Sync

```jsx
import { useState, useEffect } from 'react';

function NoteKeeper() {
  // Initialize state from localStorage
  const [note, setNote] = useState(() => {
    const savedNote = localStorage.getItem('note');
    return savedNote || '';
  });

  // Save to localStorage whenever note changes
  useEffect(() => {
    localStorage.setItem('note', note);
    console.log('Note saved to localStorage');
  }, [note]);

  return (
    <div className="note-keeper">
      <h2>Personal Note</h2>
      <textarea
        value={note}
        onChange={(e) => setNote(e.target.value)}
        placeholder="Write your note here..."
        rows="10"
        cols="50"
      />
      <p className="info">Your note is automatically saved!</p>
    </div>
  );
}

export default NoteKeeper;
```

### Example 8: Multiple Effects

```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [posts, setPosts] = useState([]);
  const [online, setOnline] = useState(false);

  // Effect 1: Fetch user data
  useEffect(() => {
    console.log('Fetching user data...');

    // Simulate API call
    const fetchUser = async () => {
      const userData = {
        id: userId,
        name: 'John Doe',
        email: 'john@example.com'
      };
      setUser(userData);
    };

    fetchUser();
  }, [userId]); // Run when userId changes

  // Effect 2: Fetch user posts
  useEffect(() => {
    console.log('Fetching posts...');

    // Simulate API call
    const fetchPosts = async () => {
      const postsData = [
        { id: 1, title: 'First Post' },
        { id: 2, title: 'Second Post' }
      ];
      setPosts(postsData);
    };

    fetchPosts();
  }, [userId]); // Run when userId changes

  // Effect 3: Subscribe to online status
  useEffect(() => {
    console.log('Subscribing to online status...');

    // Simulate subscription
    const checkOnlineStatus = () => {
      setOnline(navigator.onLine);
    };

    window.addEventListener('online', checkOnlineStatus);
    window.addEventListener('offline', checkOnlineStatus);

    // Check initial status
    checkOnlineStatus();

    // Cleanup subscriptions
    return () => {
      console.log('Unsubscribing from online status...');
      window.removeEventListener('online', checkOnlineStatus);
      window.removeEventListener('offline', checkOnlineStatus);
    };
  }, []); // Run once on mount

  if (!user) return <div>Loading...</div>;

  return (
    <div className="user-profile">
      <h2>{user.name}</h2>
      <p>Email: {user.email}</p>
      <p>Status: {online ? '🟢 Online' : '🔴 Offline'}</p>

      <h3>Posts</h3>
      <ul>
        {posts.map(post => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}

export default UserProfile;
```

### Example 9: Window Resize Handler

```jsx
import { useState, useEffect } from 'react';

function WindowSize() {
  const [windowSize, setWindowSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });

  useEffect(() => {
    // Handler to update state
    const handleResize = () => {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight
      });
    };

    // Add event listener
    window.addEventListener('resize', handleResize);

    // Cleanup event listener on unmount
    return () => window.removeEventListener('resize', handleResize);
  }, []); // Empty array = only set up once

  return (
    <div className="window-size">
      <h2>Window Dimensions</h2>
      <p>Width: {windowSize.width}px</p>
      <p>Height: {windowSize.height}px</p>
    </div>
  );
}

export default WindowSize;
```

## Practical Exercises

### Exercise 1: Live Clock

Create a component that displays the current time and updates every second.

**Requirements:**
- Display current time (hours:minutes:seconds)
- Update every second using `setInterval`
- Clean up the interval when component unmounts
- Add a "Stop" button to pause the clock
- Bonus: Add date display and 12/24 hour format toggle

### Exercise 2: Dark Mode Toggle

Create a dark mode feature that persists in localStorage.

**Requirements:**
- Toggle between light and dark mode
- Save preference to localStorage
- Apply dark mode class to document body
- Load saved preference on component mount
- Clean up any effects properly

### Exercise 3: Scroll Progress Indicator

Create a progress bar that shows how far the user has scrolled down the page.

**Requirements:**
- Add scroll event listener to window
- Calculate scroll percentage
- Display progress bar at top of page
- Clean up event listener on unmount
- Bonus: Add smooth animation

### Exercise 4: Auto-Save Form

Create a form that automatically saves to localStorage.

**Requirements:**
- Create form with multiple inputs (name, email, message)
- Save form data to localStorage on every change
- Debounce the save operation (wait 500ms after user stops typing)
- Load saved data when component mounts
- Show "Saved" indicator after each save
- Bonus: Add a "Clear Form" button

### Exercise 5: Online/Offline Detector

Create a component that detects and displays the user's connection status.

**Requirements:**
- Listen to online/offline events
- Display connection status with visual indicator
- Show notification when status changes
- Clean up event listeners properly
- Bonus: Add reconnection attempt counter

## Common Mistakes and Best Practices

### Mistakes to Avoid:

```jsx
// ❌ DON'T: Forget cleanup for subscriptions
useEffect(() => {
  const interval = setInterval(() => {
    console.log('Tick');
  }, 1000);
  // Missing cleanup - will cause memory leak!
}, []);

// ✅ DO: Always clean up subscriptions
useEffect(() => {
  const interval = setInterval(() => {
    console.log('Tick');
  }, 1000);

  return () => clearInterval(interval);
}, []);
```

```jsx
// ❌ DON'T: Forget dependencies
function BadComponent() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setCount(count + 1); // Uses stale count value!
    }, 1000);

    return () => clearInterval(interval);
  }, []); // Missing 'count' dependency

  return <div>{count}</div>;
}

// ✅ DO: Include all dependencies OR use functional update
function GoodComponent() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setCount(prevCount => prevCount + 1); // Uses callback
    }, 1000);

    return () => clearInterval(interval);
  }, []); // No dependency needed with functional update

  return <div>{count}</div>;
}
```

```jsx
// ❌ DON'T: Perform side effects directly in render
function BadComponent() {
  const [data, setData] = useState(null);

  // This runs on every render - infinite loop!
  fetch('/api/data')
    .then(res => res.json())
    .then(data => setData(data));

  return <div>{data}</div>;
}

// ✅ DO: Use useEffect for side effects
function GoodComponent() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(data => setData(data));
  }, []); // Runs once on mount

  return <div>{data}</div>;
}
```

### Best Practices:

1. **Always Clean Up**: Return a cleanup function for subscriptions, timers, and listeners
2. **Use Dependency Arrays Correctly**: Include all values used inside the effect
3. **Separate Concerns**: Use multiple effects for unrelated logic
4. **Avoid Infinite Loops**: Be careful with dependencies that trigger state updates
5. **Use Functional Updates**: When updating state based on previous state in effects
6. **Keep Effects Simple**: If an effect is complex, consider breaking it into multiple effects

## Dependency Array Rules

```mermaid
graph TD
    A[useEffect Dependencies] --> B[No Array]
    A --> C[Empty Array]
    A --> D[With Dependencies]

    B --> B1[Runs after every render]
    C --> C1[Runs once on mount]
    C --> C2[Cleanup on unmount]
    D --> D1[Runs on mount]
    D --> D2[Runs when deps change]
    D --> D3[Cleanup before re-run]

    style A fill:#FF6B6B,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#4ECDC4,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#95E1D3,stroke:#333,stroke-width:2px,color:#000
    style D fill:#F38181,stroke:#333,stroke-width:2px,color:#fff
```

## Key Takeaways

1. **useEffect handles side effects** - Any operation that affects the outside world
2. **Three execution patterns** - No deps (every render), empty deps (once), with deps (on change)
3. **Always clean up** - Prevent memory leaks by cleaning up subscriptions and listeners
4. **Dependency arrays matter** - Include all values used in the effect
5. **Separate concerns** - Use multiple effects for different purposes
6. **Runs after render** - Effects execute after the DOM has been updated
7. **Return cleanup function** - Runs before next effect and on unmount
8. **Use functional updates** - When state depends on previous state in effects

## useEffect Flow Chart

```mermaid
flowchart TD
    A[Component Renders] --> B{Has useEffect?}
    B -->|No| C[Done]
    B -->|Yes| D[Execute useEffect]
    D --> E{Has Dependencies?}
    E -->|No deps| F[Run on every render]
    E -->|Empty array| G[Run once on mount]
    E -->|With deps| H[Run when deps change]

    F --> I{Has Cleanup?}
    G --> I
    H --> I

    I -->|Yes| J[Execute cleanup before next run]
    I -->|No| K[No cleanup needed]

    J --> L[Component Updates/Unmounts]
    K --> L

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style I fill:#FFC107,stroke:#333,stroke-width:2px,color:#000
```

## Cleanup Examples Summary

| Effect Type | Needs Cleanup | Example |
|-------------|---------------|---------|
| setInterval/setTimeout | ✅ Yes | `clearInterval(interval)` |
| Event Listeners | ✅ Yes | `removeEventListener()` |
| WebSocket Connections | ✅ Yes | `socket.close()` |
| API Subscriptions | ✅ Yes | `subscription.unsubscribe()` |
| Document Title | ❌ No | Safe without cleanup |
| localStorage | ❌ No | Safe without cleanup |
| Console Logs | ❌ No | Safe without cleanup |

## Additional Resources

- [React Docs: useEffect](https://react.dev/reference/react/useEffect)
- [React Docs: Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React Docs: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [Complete Guide to useEffect by Dan Abramov](https://overreacted.io/a-complete-guide-to-useeffect/)

## Next Lesson

Continue to [Lesson 10: Fetching Data from APIs](../10-fetching-data/README.md) to learn how to fetch and manage external data in React.

---

**Navigation:**
- [← Previous: Props and Component Reuse](../08-props/README.md)
- [→ Next: Fetching Data from APIs](../10-fetching-data/README.md)
- [↑ Back to Course Overview](../../README.md)
