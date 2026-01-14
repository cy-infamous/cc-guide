# Module 04: JSX Templates

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what JSX is and why it's used
- Write valid JSX syntax
- Embed JavaScript expressions in JSX
- Use conditional rendering
- Render lists and keys
- Understand JSX vs HTML differences
- Apply inline styles and dynamic classes
- Handle JSX fragments
- Follow JSX best practices

## What is JSX?

JSX stands for **JavaScript XML**. It's a syntax extension for JavaScript that allows you to write HTML-like code in your JavaScript files.

```jsx
// This is JSX
const element = <h1>Hello, World!</h1>

// JSX gets compiled to JavaScript
const element = React.createElement('h1', null, 'Hello, World!')
```

### Why JSX?

```mermaid
graph TD
    A[JSX Benefits] --> B[Intuitive Syntax]
    A --> C[Full JavaScript Power]
    A --> D[Type Safety]
    A --> E[Better Error Messages]
    B --> F[Looks like HTML]
    C --> G[Use JS expressions]
    C --> H[Use JS functions]
```

**Benefits:**
1. **Intuitive** - Looks familiar if you know HTML
2. **Powerful** - Full JavaScript capabilities
3. **Safe** - Prevents injection attacks by escaping values
4. **Fast** - Optimized by build tools

## JSX Syntax Rules

### Rule 1: Must Return a Single Root Element

```jsx
// ❌ WRONG - Multiple root elements
function App() {
  return (
    <h1>Hello</h1>
    <p>World</p>
  )
}

// ✓ CORRECT - Single parent element
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <p>World</p>
    </div>
  )
}

// ✓ ALSO CORRECT - Using Fragment
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>World</p>
    </>
  )
}
```

### Rule 2: Close All Tags

```jsx
// ❌ WRONG - Unclosed tags
<input type="text">
<img src="photo.jpg">
<br>

// ✓ CORRECT - Self-closing tags
<input type="text" />
<img src="photo.jpg" />
<br />
```

### Rule 3: Use camelCase for Attributes

```jsx
// ❌ HTML attributes (won't work in JSX)
<div class="container" onclick="handleClick()">

// ✓ CORRECT - JSX attributes (camelCase)
<div className="container" onClick={handleClick}>
```

### Common HTML vs JSX Differences

| HTML | JSX | Reason |
|------|-----|--------|
| `class` | `className` | `class` is reserved in JavaScript |
| `for` | `htmlFor` | `for` is reserved in JavaScript |
| `onclick` | `onClick` | camelCase convention |
| `tabindex` | `tabIndex` | camelCase convention |
| `maxlength` | `maxLength` | camelCase convention |

```jsx
// Complete example
function Form() {
  return (
    <form>
      <label htmlFor="name">Name:</label>
      <input
        type="text"
        id="name"
        className="form-input"
        maxLength={50}
        tabIndex={1}
      />
    </form>
  )
}
```

## Embedding JavaScript Expressions

Use curly braces `{}` to embed JavaScript expressions in JSX.

### Variables

```jsx
function Welcome() {
  const name = 'Alice'
  const age = 25

  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>You are {age} years old.</p>
    </div>
  )
}
```

### Expressions

```jsx
function Calculator() {
  const x = 10
  const y = 20

  return (
    <div>
      <p>{x} + {y} = {x + y}</p>
      <p>{x} * {y} = {x * y}</p>
      <p>Square of {x} = {x ** 2}</p>
    </div>
  )
}
```

### Function Calls

```jsx
function UserInfo() {
  const formatName = (firstName, lastName) => {
    return `${firstName} ${lastName}`.toUpperCase()
  }

  const getGreeting = () => {
    const hour = new Date().getHours()
    if (hour < 12) return 'Good morning'
    if (hour < 18) return 'Good afternoon'
    return 'Good evening'
  }

  return (
    <div>
      <h1>{getGreeting()}</h1>
      <p>Welcome, {formatName('john', 'doe')}</p>
    </div>
  )
}
```

### Object Properties

```jsx
function Profile() {
  const user = {
    name: 'Sarah',
    age: 28,
    location: 'New York',
    avatar: 'https://i.pravatar.cc/150'
  }

  return (
    <div className="profile">
      <img src={user.avatar} alt={user.name} />
      <h2>{user.name}</h2>
      <p>Age: {user.age}</p>
      <p>Location: {user.location}</p>
    </div>
  )
}
```

### Template Literals

```jsx
function Product() {
  const product = {
    name: 'Laptop',
    price: 999,
    discount: 10
  }

  const finalPrice = product.price - (product.price * product.discount / 100)

  return (
    <div>
      <h3>{product.name}</h3>
      <p>Original: ${product.price}</p>
      <p>Discount: {product.discount}%</p>
      <p className="final-price">
        Final Price: ${finalPrice.toFixed(2)}
      </p>
      <p>{`You save $${(product.price - finalPrice).toFixed(2)}!`}</p>
    </div>
  )
}
```

## Conditional Rendering

### Method 1: if-else (Outside JSX)

```jsx
function Greeting({ isLoggedIn, username }) {
  if (isLoggedIn) {
    return (
      <div>
        <h1>Welcome back, {username}!</h1>
        <button>Logout</button>
      </div>
    )
  } else {
    return (
      <div>
        <h1>Please sign in</h1>
        <button>Login</button>
      </div>
    )
  }
}
```

### Method 2: Ternary Operator (Inside JSX)

```jsx
function Greeting({ isLoggedIn, username }) {
  return (
    <div>
      {isLoggedIn ? (
        <>
          <h1>Welcome back, {username}!</h1>
          <button>Logout</button>
        </>
      ) : (
        <>
          <h1>Please sign in</h1>
          <button>Login</button>
        </>
      )}
    </div>
  )
}
```

### Method 3: Logical AND (&&)

Use when you only want to render something if a condition is true.

```jsx
function Notifications({ count }) {
  return (
    <div>
      <h2>Notifications</h2>
      {count > 0 && (
        <span className="badge">{count} new</span>
      )}
      {count === 0 && (
        <p>No new notifications</p>
      )}
    </div>
  )
}
```

### Method 4: Switch Statement (Outside JSX)

```jsx
function StatusBadge({ status }) {
  let badge

  switch (status) {
    case 'success':
      badge = <span className="badge badge-success">Success</span>
      break
    case 'error':
      badge = <span className="badge badge-error">Error</span>
      break
    case 'warning':
      badge = <span className="badge badge-warning">Warning</span>
      break
    default:
      badge = <span className="badge badge-info">Info</span>
  }

  return <div>{badge}</div>
}
```

### Complex Conditional Example

```jsx
function Dashboard({ user, isLoading, error }) {
  // Handle loading state
  if (isLoading) {
    return <div className="loading">Loading...</div>
  }

  // Handle error state
  if (error) {
    return (
      <div className="error">
        <h2>Error</h2>
        <p>{error.message}</p>
        <button>Try Again</button>
      </div>
    )
  }

  // Handle empty state
  if (!user) {
    return <div className="empty">No user data available</div>
  }

  // Main content
  return (
    <div className="dashboard">
      <h1>Welcome, {user.name}!</h1>
      {user.isPremium && (
        <span className="badge-premium">Premium Member</span>
      )}
      {user.unreadMessages > 0 && (
        <div className="notifications">
          You have {user.unreadMessages} unread messages
        </div>
      )}
    </div>
  )
}
```

## Rendering Lists

### Basic List Rendering

```jsx
function FruitList() {
  const fruits = ['Apple', 'Banana', 'Orange', 'Mango']

  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  )
}
```

### Array of Objects

```jsx
function UserList() {
  const users = [
    { id: 1, name: 'Alice', email: 'alice@example.com' },
    { id: 2, name: 'Bob', email: 'bob@example.com' },
    { id: 3, name: 'Charlie', email: 'charlie@example.com' }
  ]

  return (
    <div className="user-list">
      {users.map(user => (
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  )
}
```

### The Importance of Keys

Keys help React identify which items have changed, been added, or removed.

```mermaid
graph TD
    A[List Without Keys] --> B[React Re-renders Entire List]
    C[List With Keys] --> D[React Updates Only Changed Items]
    D --> E[Better Performance]
    D --> F[Maintains Component State]
```

```jsx
// ❌ BAD - Using index as key (only okay if list never changes)
{items.map((item, index) => (
  <li key={index}>{item}</li>
))}

// ✓ GOOD - Using unique ID
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}
```

### Complex List Example

```jsx
function ProductList() {
  const products = [
    {
      id: 1,
      name: 'Wireless Headphones',
      price: 79.99,
      rating: 4.5,
      inStock: true
    },
    {
      id: 2,
      name: 'Smart Watch',
      price: 199.99,
      rating: 4.8,
      inStock: true
    },
    {
      id: 3,
      name: 'Laptop Stand',
      price: 39.99,
      rating: 4.2,
      inStock: false
    }
  ]

  return (
    <div className="product-list">
      {products.map(product => (
        <div key={product.id} className="product-card">
          <h3>{product.name}</h3>
          <p className="price">${product.price}</p>
          <p className="rating">⭐ {product.rating}</p>
          {product.inStock ? (
            <button className="btn-buy">Add to Cart</button>
          ) : (
            <p className="out-of-stock">Out of Stock</p>
          )}
        </div>
      ))}
    </div>
  )
}
```

### Filtering Lists

```jsx
function TodoList() {
  const todos = [
    { id: 1, text: 'Learn React', completed: true },
    { id: 2, text: 'Build a project', completed: false },
    { id: 3, text: 'Deploy app', completed: false }
  ]

  const activeTodos = todos.filter(todo => !todo.completed)
  const completedTodos = todos.filter(todo => todo.completed)

  return (
    <div>
      <h2>Active Tasks ({activeTodos.length})</h2>
      <ul>
        {activeTodos.map(todo => (
          <li key={todo.id}>{todo.text}</li>
        ))}
      </ul>

      <h2>Completed Tasks ({completedTodos.length})</h2>
      <ul>
        {completedTodos.map(todo => (
          <li key={todo.id} className="completed">
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## JSX Attributes

### Dynamic Attributes

```jsx
function Image({ src, alt, width, height }) {
  return (
    <img
      src={src}
      alt={alt}
      width={width}
      height={height}
      className="responsive-image"
    />
  )
}
```

### Conditional Attributes

```jsx
function Button({ text, disabled, primary }) {
  return (
    <button
      disabled={disabled}
      className={primary ? 'btn-primary' : 'btn-secondary'}
    >
      {text}
    </button>
  )
}
```

### Spread Operator with Props

```jsx
function Input(props) {
  // Spread all props to the input element
  return <input {...props} />
}

// Usage
<Input
  type="email"
  placeholder="Enter email"
  required
  maxLength={50}
/>
```

## Styling in JSX

### Method 1: className

```jsx
function Card({ title, content }) {
  return (
    <div className="card">
      <h3 className="card-title">{title}</h3>
      <p className="card-content">{content}</p>
    </div>
  )
}
```

### Method 2: Dynamic Classes

```jsx
function Alert({ message, type }) {
  // Construct class name based on type
  const alertClass = `alert alert-${type}`

  return (
    <div className={alertClass}>
      {message}
    </div>
  )
}

// Usage
<Alert message="Success!" type="success" />
<Alert message="Error occurred" type="error" />
```

### Method 3: Conditional Classes

```jsx
function Button({ text, primary, large, disabled }) {
  const buttonClass = `
    btn
    ${primary ? 'btn-primary' : 'btn-secondary'}
    ${large ? 'btn-large' : ''}
    ${disabled ? 'btn-disabled' : ''}
  `.trim()

  return (
    <button className={buttonClass} disabled={disabled}>
      {text}
    </button>
  )
}
```

### Method 4: Inline Styles

```jsx
function ProgressBar({ percentage, color }) {
  const progressStyle = {
    width: `${percentage}%`,
    backgroundColor: color,
    height: '20px',
    borderRadius: '10px',
    transition: 'width 0.3s ease'
  }

  return (
    <div className="progress-bar-container">
      <div style={progressStyle}>
        {percentage}%
      </div>
    </div>
  )
}

// Usage
<ProgressBar percentage={75} color="#4CAF50" />
```

### Method 5: Style Objects

```jsx
function StyledCard({ title, content, backgroundColor }) {
  const cardStyle = {
    backgroundColor: backgroundColor,
    padding: '20px',
    borderRadius: '8px',
    boxShadow: '0 2px 4px rgba(0,0,0,0.1)',
    marginBottom: '20px'
  }

  const titleStyle = {
    fontSize: '24px',
    fontWeight: 'bold',
    marginBottom: '10px',
    color: '#333'
  }

  const contentStyle = {
    fontSize: '16px',
    lineHeight: '1.6',
    color: '#666'
  }

  return (
    <div style={cardStyle}>
      <h3 style={titleStyle}>{title}</h3>
      <p style={contentStyle}>{content}</p>
    </div>
  )
}
```

## Fragments

Fragments let you group elements without adding extra nodes to the DOM.

### Long Syntax

```jsx
import { Fragment } from 'react'

function List() {
  return (
    <Fragment>
      <li>Item 1</li>
      <li>Item 2</li>
      <li>Item 3</li>
    </Fragment>
  )
}
```

### Short Syntax (Preferred)

```jsx
function List() {
  return (
    <>
      <li>Item 1</li>
      <li>Item 2</li>
      <li>Item 3</li>
    </>
  )
}
```

### When to Use Fragments

```jsx
// ❌ Adds unnecessary div
function Table() {
  return (
    <table>
      <tbody>
        <tr>
          <Columns />
        </tr>
      </tbody>
    </table>
  )
}

function Columns() {
  return (
    <div> {/* This breaks table structure! */}
      <td>Column 1</td>
      <td>Column 2</td>
    </div>
  )
}

// ✓ Fragments don't add extra nodes
function Columns() {
  return (
    <>
      <td>Column 1</td>
      <td>Column 2</td>
    </>
  )
}
```

### Fragments with Keys

When you need to add a key to a Fragment, use the long syntax:

```jsx
function DefinitionList({ items }) {
  return (
    <dl>
      {items.map(item => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.definition}</dd>
        </Fragment>
      ))}
    </dl>
  )
}
```

## Comments in JSX

```jsx
function Example() {
  return (
    <div>
      {/* This is a comment in JSX */}
      <h1>Hello</h1>

      {/*
        Multi-line comment
        in JSX
      */}
      <p>World</p>

      {
        // Single line comment
        // (must be inside curly braces)
      }
    </div>
  )
}
```

## JSX Anti-Patterns to Avoid

### ❌ Don't Use Statements Inside JSX

```jsx
// ❌ WRONG - if statement inside JSX
function Example({ user }) {
  return (
    <div>
      {if (user) { return <h1>Hello</h1> }} {/* Syntax error! */}
    </div>
  )
}

// ✓ CORRECT - Use ternary or logical operators
function Example({ user }) {
  return (
    <div>
      {user && <h1>Hello, {user.name}</h1>}
    </div>
  )
}
```

### ❌ Don't Mutate Props

```jsx
// ❌ WRONG
function UserCard({ user }) {
  user.name = user.name.toUpperCase() // Don't mutate!
  return <h2>{user.name}</h2>
}

// ✓ CORRECT
function UserCard({ user }) {
  const displayName = user.name.toUpperCase()
  return <h2>{displayName}</h2>
}
```

### ❌ Don't Forget Keys in Lists

```jsx
// ❌ WRONG
{items.map(item => <div>{item.name}</div>)}

// ✓ CORRECT
{items.map(item => <div key={item.id}>{item.name}</div>)}
```

## Practical Exercises

### Exercise 1: Build a Weather Card

```jsx
function WeatherCard({ city, temperature, condition, humidity }) {
  // Determine emoji based on condition
  const getWeatherEmoji = (condition) => {
    const emojis = {
      sunny: '☀️',
      cloudy: '☁️',
      rainy: '🌧️',
      snowy: '❄️',
      stormy: '⛈️'
    }
    return emojis[condition] || '🌤️'
  }

  // Determine text color based on temperature
  const tempColor = temperature > 30 ? 'red' :
                    temperature > 20 ? 'orange' :
                    temperature > 10 ? 'yellow' : 'blue'

  return (
    <div className="weather-card">
      <h2>{city}</h2>
      <div className="weather-icon">
        {getWeatherEmoji(condition)}
      </div>
      <p className="temperature" style={{ color: tempColor }}>
        {temperature}°C
      </p>
      <p className="condition">{condition}</p>
      <p className="humidity">Humidity: {humidity}%</p>
    </div>
  )
}

// Usage
<WeatherCard
  city="New York"
  temperature={28}
  condition="sunny"
  humidity={60}
/>
```

### Exercise 2: Create a Score Board

```jsx
function ScoreBoard({ homeTeam, awayTeam, homeScore, awayScore }) {
  const winner = homeScore > awayScore ? homeTeam :
                 awayScore > homeScore ? awayTeam : null

  return (
    <div className="scoreboard">
      <div className={`team ${winner === homeTeam ? 'winner' : ''}`}>
        <h3>{homeTeam}</h3>
        <span className="score">{homeScore}</span>
      </div>

      <div className="separator">VS</div>

      <div className={`team ${winner === awayTeam ? 'winner' : ''}`}>
        <h3>{awayTeam}</h3>
        <span className="score">{awayScore}</span>
      </div>

      {winner ? (
        <p className="winner-message">{winner} wins!</p>
      ) : (
        <p className="tie-message">It's a tie!</p>
      )}
    </div>
  )
}
```

### Exercise 3: Build a Tag List

```jsx
function TagList({ tags, onTagClick }) {
  // Color mapping for tags
  const tagColors = {
    javascript: '#f7df1e',
    react: '#61dafb',
    css: '#1572b6',
    html: '#e34f26',
    node: '#339933'
  }

  return (
    <div className="tag-list">
      {tags.map((tag, index) => (
        <span
          key={index}
          className="tag"
          style={{
            backgroundColor: tagColors[tag.toLowerCase()] || '#gray',
            color: 'white'
          }}
          onClick={() => onTagClick(tag)}
        >
          {tag}
        </span>
      ))}
    </div>
  )
}

// Usage
<TagList
  tags={['JavaScript', 'React', 'CSS']}
  onTagClick={(tag) => console.log(`Clicked: ${tag}`)}
/>
```

### Exercise 4: Create a Timeline

```jsx
function Timeline({ events }) {
  return (
    <div className="timeline">
      {events.map(event => (
        <div key={event.id} className="timeline-item">
          <div className="timeline-marker" />
          <div className="timeline-content">
            <h4>{event.title}</h4>
            <time>{event.date}</time>
            <p>{event.description}</p>
            {event.completed && (
              <span className="badge-completed">✓ Completed</span>
            )}
          </div>
        </div>
      ))}
    </div>
  )
}

// Usage
const events = [
  {
    id: 1,
    title: 'Project Kickoff',
    date: '2024-01-15',
    description: 'Initial planning meeting',
    completed: true
  },
  {
    id: 2,
    title: 'Development Phase',
    date: '2024-02-01',
    description: 'Building core features',
    completed: false
  }
]

<Timeline events={events} />
```

## Key Takeaways

1. **JSX combines HTML and JavaScript** in a intuitive way
2. **Single root element** required (use Fragments if needed)
3. **All tags must be closed** (self-closing for single tags)
4. **Use camelCase** for attributes (`className`, `onClick`)
5. **Curly braces** embed JavaScript expressions
6. **Conditional rendering** uses ternary, &&, or if-else
7. **Lists need keys** for efficient updates
8. **Multiple styling methods** (className, inline, CSS modules)
9. **Fragments** group elements without extra DOM nodes
10. **Comments use** `{/* */}` syntax

## Best Practices

1. **Keep JSX readable** - Break complex JSX into smaller components
2. **Use meaningful variable names** in expressions
3. **Extract complex logic** outside JSX
4. **Use fragments** instead of unnecessary divs
5. **Provide unique keys** when rendering lists
6. **Use conditional rendering** appropriately
7. **Consistent formatting** - Use Prettier
8. **Comment complex logic** but avoid obvious comments

## Common JSX Patterns

### Pattern 1: Conditional Classes

```jsx
const className = `base-class ${isActive ? 'active' : ''} ${isLarge ? 'large' : ''}`
```

### Pattern 2: Default Values

```jsx
const displayName = user.name || 'Guest'
```

### Pattern 3: Optional Chaining

```jsx
<p>{user?.profile?.bio || 'No bio available'}</p>
```

### Pattern 4: Rendering Nothing

```jsx
{showElement && <div>Content</div>}
// or
{showElement ? <div>Content</div> : null}
```

## What's Next?

Now that you understand JSX, we'll learn about state management!

**Next Lesson:** [Module 05: State Management with useState](../05-state/README.md)

---

**Happy Coding! ✨**
