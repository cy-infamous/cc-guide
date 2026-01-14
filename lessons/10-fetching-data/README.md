# Lesson 10: Fetching Data from APIs

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand how to fetch data from external APIs in React
- Use the Fetch API and async/await syntax
- Manage loading states, error handling, and data display
- Implement proper data fetching patterns with useEffect
- Handle different API response scenarios
- Work with JSON data and transform API responses
- Implement best practices for data fetching in React
- Understand when to fetch data and how to prevent common pitfalls

## What is Data Fetching?

Data fetching is the process of requesting data from an external source (usually an API) and displaying it in your React application. Most modern web applications rely on fetching data from backend servers or third-party APIs.

### Common Use Cases:
- Loading user profiles
- Fetching product listings
- Retrieving blog posts or articles
- Getting weather data
- Loading comments or reviews
- Fetching real-time updates

## Data Fetching Flow

```mermaid
sequenceDiagram
    participant Component
    participant useEffect
    participant API
    participant State

    Component->>Component: Mount
    Component->>useEffect: Run effect
    useEffect->>State: Set loading = true
    useEffect->>API: Fetch request
    Note over API: Processing...

    alt Success
        API-->>useEffect: Return data
        useEffect->>State: Set data
        useEffect->>State: Set loading = false
    else Error
        API-->>useEffect: Return error
        useEffect->>State: Set error
        useEffect->>State: Set loading = false
    end

    State->>Component: Trigger re-render
    Component->>Component: Display data/error
```

## Theory Explanation

### The Fetch API

The Fetch API is a modern JavaScript interface for making HTTP requests. It returns a Promise that resolves to the Response object.

**Basic Fetch Syntax:**
```javascript
fetch(url)
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

### Async/Await Syntax

Async/await makes asynchronous code look and behave more like synchronous code, improving readability.

```javascript
async function fetchData() {
  try {
    const response = await fetch(url);
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
```

### Three States of Data Fetching

Every data fetch should manage three states:

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Success: Data received
    Loading --> Error: Request failed
    Success --> [*]
    Error --> [*]

    state Loading {
        [*] --> FetchingData
        FetchingData --> WaitingForResponse
    }

    state Success {
        [*] --> DataLoaded
        DataLoaded --> DisplayData
    }

    state Error {
        [*] --> ErrorOccurred
        ErrorOccurred --> DisplayError
    }
```

## Code Examples

### Example 1: Basic Data Fetching

```jsx
import { useState, useEffect } from 'react';

function UserList() {
  // State to store fetched data
  const [users, setUsers] = useState([]);
  // State to track loading status
  const [loading, setLoading] = useState(true);
  // State to store any errors
  const [error, setError] = useState(null);

  useEffect(() => {
    // Fetch data when component mounts
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(response => {
        // Check if request was successful
        if (!response.ok) {
          throw new Error('Failed to fetch users');
        }
        return response.json();
      })
      .then(data => {
        setUsers(data);
        setLoading(false);
      })
      .catch(error => {
        setError(error.message);
        setLoading(false);
      });
  }, []); // Empty dependency array = fetch once on mount

  // Loading state
  if (loading) {
    return <div className="loading">Loading users...</div>;
  }

  // Error state
  if (error) {
    return <div className="error">Error: {error}</div>;
  }

  // Success state - display data
  return (
    <div className="user-list">
      <h2>Users</h2>
      <ul>
        {users.map(user => (
          <li key={user.id}>
            <strong>{user.name}</strong> - {user.email}
          </li>
        ))}
      </ul>
    </div>
  );
}

export default UserList;
```

### Example 2: Using Async/Await

```jsx
import { useState, useEffect } from 'react';

function PostsList() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Define async function inside useEffect
    const fetchPosts = async () => {
      try {
        setLoading(true);

        const response = await fetch(
          'https://jsonplaceholder.typicode.com/posts'
        );

        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }

        const data = await response.json();
        setPosts(data);
        setError(null);
      } catch (error) {
        setError(error.message);
        setPosts([]);
      } finally {
        // This runs whether success or error
        setLoading(false);
      }
    };

    // Call the async function
    fetchPosts();
  }, []);

  if (loading) return <div>Loading posts...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div className="posts-list">
      <h2>Blog Posts</h2>
      {posts.map(post => (
        <article key={post.id} className="post-card">
          <h3>{post.title}</h3>
          <p>{post.body}</p>
        </article>
      ))}
    </div>
  );
}

export default PostsList;
```

### Example 3: Fetching with Parameters

```jsx
import { useState, useEffect } from 'react';

function UserPosts({ userId }) {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Fetch posts for specific user
    const fetchUserPosts = async () => {
      try {
        setLoading(true);

        const response = await fetch(
          `https://jsonplaceholder.typicode.com/posts?userId=${userId}`
        );

        if (!response.ok) {
          throw new Error('Failed to fetch posts');
        }

        const data = await response.json();
        setPosts(data);
        setError(null);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    };

    fetchUserPosts();
  }, [userId]); // Re-fetch when userId changes

  if (loading) return <div>Loading posts...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div className="user-posts">
      <h3>Posts by User {userId}</h3>
      {posts.length === 0 ? (
        <p>No posts found</p>
      ) : (
        <ul>
          {posts.map(post => (
            <li key={post.id}>
              <strong>{post.title}</strong>
              <p>{post.body}</p>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default UserPosts;
```

### Example 4: Abort Controller (Cleanup)

```jsx
import { useState, useEffect } from 'react';

function SearchResults({ searchTerm }) {
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Don't search if term is empty
    if (!searchTerm) {
      setResults([]);
      return;
    }

    // Create AbortController to cancel request if needed
    const controller = new AbortController();

    const searchPosts = async () => {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          `https://jsonplaceholder.typicode.com/posts?q=${searchTerm}`,
          { signal: controller.signal } // Pass abort signal
        );

        if (!response.ok) {
          throw new Error('Search failed');
        }

        const data = await response.json();
        setResults(data);
      } catch (error) {
        // Don't set error if request was aborted
        if (error.name !== 'AbortError') {
          setError(error.message);
        }
      } finally {
        setLoading(false);
      }
    };

    searchPosts();

    // Cleanup function: abort fetch if component unmounts
    // or searchTerm changes before request completes
    return () => {
      controller.abort();
    };
  }, [searchTerm]);

  if (loading) return <div>Searching...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div className="search-results">
      <h3>Results for "{searchTerm}"</h3>
      {results.length === 0 ? (
        <p>No results found</p>
      ) : (
        <ul>
          {results.map(result => (
            <li key={result.id}>{result.title}</li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default SearchResults;
```

### Example 5: Loading Skeleton

```jsx
import { useState, useEffect } from 'react';

// Skeleton component for loading state
function PostSkeleton() {
  return (
    <div className="post-skeleton">
      <div className="skeleton-title"></div>
      <div className="skeleton-body"></div>
      <div className="skeleton-body"></div>
    </div>
  );
}

function PostsWithSkeleton() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        // Simulate slower network
        await new Promise(resolve => setTimeout(resolve, 1500));

        const response = await fetch(
          'https://jsonplaceholder.typicode.com/posts?_limit=5'
        );

        if (!response.ok) throw new Error('Failed to fetch');

        const data = await response.json();
        setPosts(data);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    };

    fetchPosts();
  }, []);

  if (error) return <div className="error">Error: {error}</div>;

  return (
    <div className="posts-container">
      <h2>Latest Posts</h2>

      {loading ? (
        // Show skeleton loaders while loading
        <>
          <PostSkeleton />
          <PostSkeleton />
          <PostSkeleton />
        </>
      ) : (
        // Show actual posts when loaded
        posts.map(post => (
          <article key={post.id} className="post-card">
            <h3>{post.title}</h3>
            <p>{post.body}</p>
          </article>
        ))
      )}
    </div>
  );
}

export default PostsWithSkeleton;
```

### Example 6: Pagination

```jsx
import { useState, useEffect } from 'react';

function PaginatedPosts() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);

  const postsPerPage = 10;

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        setLoading(true);

        const response = await fetch(
          `https://jsonplaceholder.typicode.com/posts?_page=${page}&_limit=${postsPerPage}`
        );

        if (!response.ok) throw new Error('Failed to fetch');

        const data = await response.json();

        // Check if there are more posts
        if (data.length < postsPerPage) {
          setHasMore(false);
        }

        setPosts(data);
        setError(null);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    };

    fetchPosts();
  }, [page]); // Re-fetch when page changes

  const goToNextPage = () => {
    if (hasMore) setPage(prevPage => prevPage + 1);
  };

  const goToPrevPage = () => {
    if (page > 1) setPage(prevPage => prevPage - 1);
  };

  if (error) return <div>Error: {error}</div>;

  return (
    <div className="paginated-posts">
      <h2>Posts - Page {page}</h2>

      {loading ? (
        <div>Loading...</div>
      ) : (
        <>
          <div className="posts-grid">
            {posts.map(post => (
              <article key={post.id} className="post-card">
                <h3>{post.title}</h3>
                <p>{post.body}</p>
              </article>
            ))}
          </div>

          <div className="pagination-controls">
            <button
              onClick={goToPrevPage}
              disabled={page === 1 || loading}
            >
              Previous
            </button>

            <span>Page {page}</span>

            <button
              onClick={goToNextPage}
              disabled={!hasMore || loading}
            >
              Next
            </button>
          </div>
        </>
      )}
    </div>
  );
}

export default PaginatedPosts;
```

### Example 7: Multiple API Calls

```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [profile, setProfile] = useState(null);
  const [posts, setPosts] = useState([]);
  const [todos, setTodos] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchAllData = async () => {
      try {
        setLoading(true);

        // Fetch multiple endpoints in parallel
        const [userResponse, postsResponse, todosResponse] = await Promise.all([
          fetch(`https://jsonplaceholder.typicode.com/users/${userId}`),
          fetch(`https://jsonplaceholder.typicode.com/posts?userId=${userId}&_limit=5`),
          fetch(`https://jsonplaceholder.typicode.com/todos?userId=${userId}&_limit=5`)
        ]);

        // Check all responses
        if (!userResponse.ok || !postsResponse.ok || !todosResponse.ok) {
          throw new Error('Failed to fetch data');
        }

        // Parse all responses
        const [userData, postsData, todosData] = await Promise.all([
          userResponse.json(),
          postsResponse.json(),
          todosResponse.json()
        ]);

        setProfile(userData);
        setPosts(postsData);
        setTodos(todosData);
        setError(null);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    };

    fetchAllData();
  }, [userId]);

  if (loading) return <div>Loading profile...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!profile) return <div>No profile found</div>;

  return (
    <div className="user-profile">
      <h2>{profile.name}</h2>
      <p>Email: {profile.email}</p>
      <p>Phone: {profile.phone}</p>

      <section>
        <h3>Recent Posts</h3>
        <ul>
          {posts.map(post => (
            <li key={post.id}>{post.title}</li>
          ))}
        </ul>
      </section>

      <section>
        <h3>Todos</h3>
        <ul>
          {todos.map(todo => (
            <li key={todo.id}>
              <input
                type="checkbox"
                checked={todo.completed}
                readOnly
              />
              {todo.title}
            </li>
          ))}
        </ul>
      </section>
    </div>
  );
}

export default UserProfile;
```

### Example 8: Retry Logic

```jsx
import { useState, useEffect } from 'react';

function DataWithRetry() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [retryCount, setRetryCount] = useState(0);

  const maxRetries = 3;

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          'https://jsonplaceholder.typicode.com/posts/1'
        );

        if (!response.ok) {
          throw new Error('Network response was not ok');
        }

        const result = await response.json();
        setData(result);
        setRetryCount(0); // Reset retry count on success
      } catch (error) {
        setError(error.message);

        // Retry logic
        if (retryCount < maxRetries) {
          console.log(`Retrying... (${retryCount + 1}/${maxRetries})`);
          setTimeout(() => {
            setRetryCount(prev => prev + 1);
          }, 2000); // Wait 2 seconds before retry
        }
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [retryCount]); // Re-run when retryCount changes

  const handleManualRetry = () => {
    setRetryCount(0);
  };

  if (loading) {
    return (
      <div>
        Loading...
        {retryCount > 0 && ` (Retry ${retryCount}/${maxRetries})`}
      </div>
    );
  }

  if (error) {
    return (
      <div className="error">
        <p>Error: {error}</p>
        {retryCount >= maxRetries ? (
          <button onClick={handleManualRetry}>Try Again</button>
        ) : (
          <p>Retrying automatically...</p>
        )}
      </div>
    );
  }

  return (
    <div className="data-display">
      <h2>{data.title}</h2>
      <p>{data.body}</p>
    </div>
  );
}

export default DataWithRetry;
```

## Practical Exercises

### Exercise 1: Weather App

Create a weather application that fetches data from a weather API.

**Requirements:**
- Fetch weather data for a city
- Display temperature, conditions, humidity
- Add a search input to change cities
- Handle loading and error states
- Show appropriate weather icons
- Bonus: Add 5-day forecast

### Exercise 2: GitHub User Finder

Build an app that searches for GitHub users.

**Requirements:**
- Search for users using GitHub API
- Display user avatar, name, bio, followers, following
- Show user's repositories
- Handle "user not found" error
- Add loading skeleton
- Bonus: Implement pagination for repositories

### Exercise 3: Photo Gallery

Create a photo gallery using a photos API.

**Requirements:**
- Fetch photos from JSONPlaceholder or Unsplash
- Display photos in a grid layout
- Implement "Load More" button
- Add lightbox to view full-size images
- Handle loading states with skeleton
- Bonus: Add search/filter functionality

### Exercise 4: News Feed

Build a news feed application.

**Requirements:**
- Fetch articles from a news API
- Display article title, description, image, source
- Implement infinite scroll or pagination
- Add category filters (sports, technology, etc.)
- Handle errors gracefully
- Add refresh button
- Bonus: Save favorites to localStorage

### Exercise 5: Real-time Currency Converter

Create a currency conversion tool.

**Requirements:**
- Fetch exchange rates from an API
- Allow user to select currencies
- Convert amount in real-time
- Update rates periodically (every 5 minutes)
- Display last update time
- Handle API errors
- Bonus: Add historical rate chart

## Common Mistakes and Best Practices

### Mistakes to Avoid:

```jsx
// ❌ DON'T: Fetch data directly in component body
function BadComponent() {
  const [data, setData] = useState(null);

  // This causes infinite loop!
  fetch('/api/data')
    .then(res => res.json())
    .then(data => setData(data));

  return <div>{data}</div>;
}

// ✅ DO: Fetch data in useEffect
function GoodComponent() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(data => setData(data));
  }, []);

  return <div>{data}</div>;
}
```

```jsx
// ❌ DON'T: Forget to check response status
const data = await fetch(url);
const json = await data.json(); // Might fail silently

// ✅ DO: Always check if response is ok
const response = await fetch(url);
if (!response.ok) {
  throw new Error(`HTTP error! status: ${response.status}`);
}
const data = await response.json();
```

```jsx
// ❌ DON'T: Ignore loading and error states
function BadComponent() {
  const [data, setData] = useState([]);

  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(data => setData(data));
  }, []);

  return <div>{data.map(item => <div key={item.id}>{item.name}</div>)}</div>;
}

// ✅ DO: Handle all three states
function GoodComponent() {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      })
      .catch(error => {
        setError(error.message);
        setLoading(false);
      });
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return <div>{data.map(item => <div key={item.id}>{item.name}</div>)}</div>;
}
```

### Best Practices:

1. **Always manage three states**: loading, error, and data
2. **Use AbortController**: Cancel requests when component unmounts
3. **Check response status**: Always verify response.ok before parsing
4. **Provide user feedback**: Show loading indicators and error messages
5. **Use try/catch**: With async/await for clean error handling
6. **Separate concerns**: Create custom hooks for data fetching (next lesson)
7. **Avoid race conditions**: Handle rapid successive requests properly
8. **Cache when appropriate**: Avoid unnecessary re-fetching

## Data Fetching Pattern Comparison

```mermaid
graph TD
    A[Data Fetching Patterns] --> B[On Mount]
    A --> C[On User Action]
    A --> D[On Prop Change]
    A --> E[Polling/Intervals]

    B --> B1[useEffect with empty deps]
    C --> C1[Event handlers trigger fetch]
    D --> D1[useEffect with prop deps]
    E --> E1[setInterval in useEffect]

    style A fill:#FF6B6B,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#4ECDC4,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#95E1D3,stroke:#333,stroke-width:2px,color:#000
    style D fill:#F38181,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#AAA,stroke:#333,stroke-width:2px,color:#fff
```

## Key Takeaways

1. **Use useEffect for fetching** - Never fetch directly in component body
2. **Manage three states** - loading, error, and data
3. **Always check response** - Verify response.ok before parsing JSON
4. **Handle errors gracefully** - Show user-friendly error messages
5. **Use AbortController** - Cancel requests on unmount or dependency change
6. **Async/await is cleaner** - Easier to read than promise chains
7. **Loading feedback matters** - Always show loading indicators
8. **Consider user experience** - Skeleton loaders, retry logic, pagination

## HTTP Status Codes Reference

| Code | Meaning | Action |
|------|---------|--------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 400 | Bad Request | Check request parameters |
| 401 | Unauthorized | User needs to authenticate |
| 404 | Not Found | Resource doesn't exist |
| 500 | Server Error | Backend issue, retry later |

## Additional Resources

- [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN: Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [JSONPlaceholder - Free API for testing](https://jsonplaceholder.typicode.com/)
- [React Docs: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

## Next Lesson

Continue to [Lesson 11: Creating Custom Hooks](../11-custom-hooks/README.md) to learn how to extract and reuse data fetching logic.

---

**Navigation:**
- [← Previous: useEffect Hook](../09-useeffect/README.md)
- [→ Next: Creating Custom Hooks](../11-custom-hooks/README.md)
- [↑ Back to Course Overview](../../README.md)
