# Module 03: React Components Basics

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what React components are and why they're important
- Create functional components
- Understand the difference between functional and class components
- Export and import components
- Organize components in a project structure
- Pass data to components using props
- Apply styling to components
- Follow component naming conventions and best practices

## What are Components?

Components are the **building blocks** of React applications. They are independent, reusable pieces of code that return HTML elements to be displayed on the page.

Think of components like LEGO blocks - you can combine small, simple pieces to build something complex.

```mermaid
graph TD
    A[React Application] --> B[Header Component]
    A --> C[Main Component]
    A --> D[Footer Component]
    C --> E[Sidebar Component]
    C --> F[Content Component]
    F --> G[Article Component]
    F --> H[Article Component]
    F --> I[Article Component]
```

## Why Components?

### 1. Reusability
Write once, use anywhere:

```jsx
// Create a Button component once
function Button({ text }) {
  return <button className="btn">{text}</button>
}

// Use it multiple times
<Button text="Submit" />
<Button text="Cancel" />
<Button text="Delete" />
```

### 2. Maintainability
Fix bugs in one place:

```jsx
// If you need to update all buttons, just update the Button component
function Button({ text }) {
  return (
    <button className="btn" disabled={false}>
      {text}
    </button>
  )
}
```

### 3. Organization
Break down complex UIs into manageable pieces:

```jsx
function App() {
  return (
    <div>
      <Header />
      <Navigation />
      <MainContent />
      <Sidebar />
      <Footer />
    </div>
  )
}
```

## Types of Components

### Functional Components (Modern Approach)

Functional components are JavaScript functions that return JSX.

```jsx
// Simple functional component
function Welcome() {
  return <h1>Hello, World!</h1>
}

// With props
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>
}

// With destructured props (preferred)
function Welcome({ name }) {
  return <h1>Hello, {name}!</h1>
}

// Arrow function syntax (also common)
const Welcome = ({ name }) => {
  return <h1>Hello, {name}!</h1>
}

// Arrow function with implicit return (concise)
const Welcome = ({ name }) => <h1>Hello, {name}!</h1>
```

### Class Components (Legacy)

Class components were the old way of creating components with state. They're still used in older codebases.

```jsx
// Class component (older approach)
import React, { Component } from 'react'

class Welcome extends Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>
  }
}
```

**Note:** We'll focus on functional components as they're the modern standard.

### Comparison

```mermaid
graph LR
    A[React Components] --> B[Functional Components]
    A --> C[Class Components]
    B --> D[Modern & Simple]
    B --> E[Use Hooks]
    B --> F[Less Code]
    C --> G[Legacy]
    C --> H[More Verbose]
    C --> I[Lifecycle Methods]
```

## Creating Your First Component

### Step 1: Create a Component File

Create `src/components/Greeting.jsx`:

```jsx
// Greeting component - displays a personalized greeting
function Greeting() {
  return (
    <div className="greeting">
      <h1>Welcome to React Components!</h1>
      <p>This is your first custom component.</p>
    </div>
  )
}

// Export the component so it can be used elsewhere
export default Greeting
```

### Step 2: Import and Use the Component

In `src/App.jsx`:

```jsx
// Import the Greeting component
import Greeting from './components/Greeting'
import './App.css'

function App() {
  return (
    <div className="App">
      {/* Use the Greeting component */}
      <Greeting />
    </div>
  )
}

export default App
```

### Component Flow

```mermaid
sequenceDiagram
    participant App
    participant Greeting

    App->>Greeting: Renders <Greeting />
    Greeting->>Greeting: Executes function
    Greeting->>App: Returns JSX
    App->>Browser: Displays HTML
```

## Component Syntax Variations

### 1. Function Declaration

```jsx
function Welcome() {
  return <h1>Hello!</h1>
}

export default Welcome
```

### 2. Arrow Function (Assigned to Constant)

```jsx
const Welcome = () => {
  return <h1>Hello!</h1>
}

export default Welcome
```

### 3. Arrow Function (Implicit Return)

```jsx
// For single-line returns
const Welcome = () => <h1>Hello!</h1>

export default Welcome
```

### 4. Arrow Function (Multi-line Implicit Return)

```jsx
// Use parentheses for multi-line JSX
const Welcome = () => (
  <div>
    <h1>Hello!</h1>
    <p>Welcome to React</p>
  </div>
)

export default Welcome
```

**Best Practice:** Use function declarations for components with logic, and arrow functions for simple presentational components.

## Props: Passing Data to Components

Props (short for "properties") are how you pass data from parent to child components. They make components dynamic and reusable.

### Basic Props Example

```jsx
// UserCard.jsx - Component that receives props
function UserCard(props) {
  return (
    <div className="user-card">
      <h2>{props.name}</h2>
      <p>Email: {props.email}</p>
      <p>Age: {props.age}</p>
    </div>
  )
}

export default UserCard
```

```jsx
// App.jsx - Parent component passing props
import UserCard from './components/UserCard'

function App() {
  return (
    <div>
      <UserCard
        name="Alice Johnson"
        email="alice@example.com"
        age={28}
      />
      <UserCard
        name="Bob Smith"
        email="bob@example.com"
        age={35}
      />
    </div>
  )
}
```

### Destructuring Props (Preferred)

```jsx
// Instead of using props.name, props.email, etc.
// Destructure props in the function parameters
function UserCard({ name, email, age }) {
  return (
    <div className="user-card">
      <h2>{name}</h2>
      <p>Email: {email}</p>
      <p>Age: {age}</p>
    </div>
  )
}

export default UserCard
```

### Props Data Flow

```mermaid
graph TD
    A[Parent Component] -->|"Props: name='Alice'"| B[Child Component]
    A -->|"Props: email='alice@..'"| B
    A -->|Props: age=28| B
    B -->|Returns JSX| C[Rendered Output]
```

### Different Types of Props

```jsx
function ProductCard({
  name,           // String
  price,          // Number
  inStock,        // Boolean
  tags,           // Array
  details,        // Object
  onBuy           // Function
}) {
  return (
    <div className="product-card">
      <h3>{name}</h3>
      <p>${price}</p>
      <p>{inStock ? 'In Stock' : 'Out of Stock'}</p>

      {/* Rendering an array */}
      <div className="tags">
        {tags.map((tag, index) => (
          <span key={index}>{tag}</span>
        ))}
      </div>

      {/* Accessing object properties */}
      <p>Brand: {details.brand}</p>
      <p>Weight: {details.weight}g</p>

      {/* Using a function prop */}
      <button onClick={onBuy}>Buy Now</button>
    </div>
  )
}

// Using the component
<ProductCard
  name="Wireless Mouse"
  price={29.99}
  inStock={true}
  tags={['Electronics', 'Computers', 'Accessories']}
  details={{ brand: 'TechCo', weight: 85 }}
  onBuy={() => console.log('Product purchased!')}
/>
```

### Default Props

```jsx
function Button({ text = 'Click Me', color = 'blue' }) {
  return (
    <button style={{ backgroundColor: color }}>
      {text}
    </button>
  )
}

// Usage
<Button />                           // Uses defaults
<Button text="Submit" />             // Custom text, default color
<Button text="Delete" color="red" /> // Both custom
```

### Props are Read-Only

**Important:** Props cannot be modified by the child component. They are immutable.

```jsx
// ❌ WRONG - Never modify props
function UserCard({ name }) {
  name = name.toUpperCase() // This won't work as expected
  return <h2>{name}</h2>
}

// ✓ CORRECT - Create a new variable
function UserCard({ name }) {
  const displayName = name.toUpperCase()
  return <h2>{displayName}</h2>
}
```

## Component Composition

Components can contain other components, creating a component tree.

### Example: Blog Post

```jsx
// Author.jsx
function Author({ name, avatar }) {
  return (
    <div className="author">
      <img src={avatar} alt={name} />
      <span>{name}</span>
    </div>
  )
}

export default Author
```

```jsx
// PostContent.jsx
function PostContent({ title, body }) {
  return (
    <div className="post-content">
      <h2>{title}</h2>
      <p>{body}</p>
    </div>
  )
}

export default PostContent
```

```jsx
// BlogPost.jsx - Composing multiple components
import Author from './Author'
import PostContent from './PostContent'

function BlogPost({ author, title, body, date }) {
  return (
    <article className="blog-post">
      <Author name={author.name} avatar={author.avatar} />
      <PostContent title={title} body={body} />
      <time>{date}</time>
    </article>
  )
}

export default BlogPost
```

```jsx
// App.jsx - Using the composed component
import BlogPost from './components/BlogPost'

function App() {
  const post = {
    author: {
      name: 'Jane Doe',
      avatar: 'https://i.pravatar.cc/150?img=1'
    },
    title: 'Understanding React Components',
    body: 'Components are the building blocks of React applications...',
    date: '2024-01-15'
  }

  return (
    <div className="App">
      <BlogPost {...post} />
    </div>
  )
}
```

**Note:** `{...post}` is the spread operator - it passes all properties of the post object as individual props.

## Styling Components

### Method 1: CSS Files

```jsx
// Button.jsx
import './Button.css'

function Button({ text, variant = 'primary' }) {
  return (
    <button className={`btn btn-${variant}`}>
      {text}
    </button>
  )
}

export default Button
```

```css
/* Button.css */
.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn:hover {
  opacity: 0.8;
  transform: translateY(-2px);
}
```

### Method 2: Inline Styles

```jsx
function Alert({ message, type }) {
  const alertStyles = {
    padding: '15px',
    marginBottom: '20px',
    borderRadius: '4px',
    backgroundColor: type === 'error' ? '#f8d7da' : '#d4edda',
    color: type === 'error' ? '#721c24' : '#155724',
    border: `1px solid ${type === 'error' ? '#f5c6cb' : '#c3e6cb'}`
  }

  return (
    <div style={alertStyles}>
      {message}
    </div>
  )
}
```

### Method 3: CSS Modules (Scoped Styles)

```jsx
// Card.jsx
import styles from './Card.module.css'

function Card({ title, content }) {
  return (
    <div className={styles.card}>
      <h3 className={styles.title}>{title}</h3>
      <p className={styles.content}>{content}</p>
    </div>
  )
}

export default Card
```

```css
/* Card.module.css */
.card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.title {
  color: #333;
  margin-bottom: 10px;
}

.content {
  color: #666;
  line-height: 1.6;
}
```

## Organizing Components

### Recommended Folder Structure

```
src/
├── components/
│   ├── common/              # Reusable components
│   │   ├── Button.jsx
│   │   ├── Button.css
│   │   ├── Card.jsx
│   │   └── Card.css
│   ├── layout/              # Layout components
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   └── Sidebar.jsx
│   └── features/            # Feature-specific components
│       ├── UserProfile/
│       │   ├── UserProfile.jsx
│       │   ├── UserProfile.css
│       │   └── index.js
│       └── BlogPost/
│           ├── BlogPost.jsx
│           ├── BlogPost.css
│           └── index.js
├── App.jsx
└── main.jsx
```

### Index Files for Cleaner Imports

```jsx
// components/features/UserProfile/index.js
export { default } from './UserProfile'
```

```jsx
// Now you can import like this:
import UserProfile from './components/features/UserProfile'

// Instead of:
import UserProfile from './components/features/UserProfile/UserProfile'
```

## Naming Conventions

### Component Names
- **PascalCase**: `UserCard`, `BlogPost`, `NavigationBar`
- **Descriptive**: Name should describe what the component does
- **Specific**: Avoid generic names like `Component1`, `Thing`

### File Names
- **Match component name**: `UserCard.jsx`, `BlogPost.jsx`
- **Use .jsx extension**: Makes it clear the file contains JSX

### Props Names
- **camelCase**: `firstName`, `isActive`, `onButtonClick`
- **Boolean props**: Prefix with `is`, `has`, or `should`
  ```jsx
  <Button isDisabled={true} hasIcon={false} />
  ```
- **Event handlers**: Prefix with `on`
  ```jsx
  <Button onClick={handleClick} onHover={handleHover} />
  ```

## Practical Examples

### Example 1: Profile Card Component

```jsx
// ProfileCard.jsx
function ProfileCard({ user }) {
  return (
    <div className="profile-card">
      {/* Profile image */}
      <img
        src={user.avatar}
        alt={`${user.name}'s avatar`}
        className="profile-avatar"
      />

      {/* User information */}
      <div className="profile-info">
        <h2>{user.name}</h2>
        <p className="profile-title">{user.title}</p>
        <p className="profile-bio">{user.bio}</p>
      </div>

      {/* Social links */}
      <div className="profile-links">
        {user.website && (
          <a href={user.website}>Website</a>
        )}
        {user.github && (
          <a href={user.github}>GitHub</a>
        )}
        {user.twitter && (
          <a href={user.twitter}>Twitter</a>
        )}
      </div>

      {/* Stats */}
      <div className="profile-stats">
        <div className="stat">
          <span className="stat-value">{user.followers}</span>
          <span className="stat-label">Followers</span>
        </div>
        <div className="stat">
          <span className="stat-value">{user.following}</span>
          <span className="stat-label">Following</span>
        </div>
        <div className="stat">
          <span className="stat-value">{user.posts}</span>
          <span className="stat-label">Posts</span>
        </div>
      </div>
    </div>
  )
}

export default ProfileCard
```

```jsx
// App.jsx
import ProfileCard from './components/ProfileCard'

function App() {
  const userData = {
    name: 'Sarah Johnson',
    title: 'Full Stack Developer',
    bio: 'Passionate about building amazing web applications with React.',
    avatar: 'https://i.pravatar.cc/150?img=5',
    website: 'https://sarahjohnson.dev',
    github: 'https://github.com/sarahj',
    twitter: 'https://twitter.com/sarahj',
    followers: 1234,
    following: 567,
    posts: 89
  }

  return (
    <div className="App">
      <ProfileCard user={userData} />
    </div>
  )
}

export default App
```

### Example 2: Product Grid

```jsx
// ProductCard.jsx
function ProductCard({ product }) {
  return (
    <div className="product-card">
      <img src={product.image} alt={product.name} />
      <h3>{product.name}</h3>
      <p className="price">${product.price}</p>
      <p className="description">{product.description}</p>
      <button className="btn-buy">Add to Cart</button>
    </div>
  )
}

export default ProductCard
```

```jsx
// ProductGrid.jsx
import ProductCard from './ProductCard'

function ProductGrid({ products }) {
  return (
    <div className="product-grid">
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  )
}

export default ProductGrid
```

```jsx
// App.jsx
import ProductGrid from './components/ProductGrid'

function App() {
  const products = [
    {
      id: 1,
      name: 'Wireless Headphones',
      price: 79.99,
      image: 'https://via.placeholder.com/200',
      description: 'High-quality wireless headphones'
    },
    {
      id: 2,
      name: 'Smart Watch',
      price: 199.99,
      image: 'https://via.placeholder.com/200',
      description: 'Feature-rich smartwatch'
    },
    {
      id: 3,
      name: 'Laptop Stand',
      price: 39.99,
      image: 'https://via.placeholder.com/200',
      description: 'Ergonomic laptop stand'
    }
  ]

  return (
    <div className="App">
      <h1>Our Products</h1>
      <ProductGrid products={products} />
    </div>
  )
}

export default App
```

## Practical Exercises

### Exercise 1: Create a Greeting Component

Create a component that displays a personalized greeting.

**Requirements:**
- Accept `name` and `timeOfDay` as props
- Display different greetings based on time of day
- Style it with CSS

```jsx
// Greeting.jsx
function Greeting({ name, timeOfDay }) {
  let greetingMessage

  if (timeOfDay === 'morning') {
    greetingMessage = 'Good morning'
  } else if (timeOfDay === 'afternoon') {
    greetingMessage = 'Good afternoon'
  } else {
    greetingMessage = 'Good evening'
  }

  return (
    <div className="greeting">
      <h2>{greetingMessage}, {name}!</h2>
      <p>Welcome back to your dashboard.</p>
    </div>
  )
}

export default Greeting
```

### Exercise 2: Build a Card Component

Create a reusable Card component that can display any content.

**Requirements:**
- Accept `title`, `content`, and `imageUrl` as props
- Include a "Read More" button
- Make it responsive

```jsx
// Card.jsx
function Card({ title, content, imageUrl }) {
  return (
    <div className="card">
      {imageUrl && <img src={imageUrl} alt={title} />}
      <div className="card-body">
        <h3>{title}</h3>
        <p>{content}</p>
        <button className="btn-primary">Read More</button>
      </div>
    </div>
  )
}

export default Card
```

### Exercise 3: Create a Navigation Bar

Build a navigation component with multiple nav items.

**Requirements:**
- Accept an array of navigation items as props
- Display a logo
- Style with CSS

```jsx
// Navbar.jsx
function Navbar({ logo, navItems }) {
  return (
    <nav className="navbar">
      <div className="navbar-brand">
        <img src={logo} alt="Logo" />
      </div>
      <ul className="navbar-nav">
        {navItems.map((item, index) => (
          <li key={index}>
            <a href={item.url}>{item.label}</a>
          </li>
        ))}
      </ul>
    </nav>
  )
}

export default Navbar
```

```jsx
// App.jsx
import Navbar from './components/Navbar'

function App() {
  const navItems = [
    { label: 'Home', url: '/' },
    { label: 'About', url: '/about' },
    { label: 'Services', url: '/services' },
    { label: 'Contact', url: '/contact' }
  ]

  return (
    <div>
      <Navbar
        logo="https://via.placeholder.com/100x40"
        navItems={navItems}
      />
    </div>
  )
}
```

### Exercise 4: Build a Comment Component

Create a component for displaying user comments.

```jsx
// Comment.jsx
function Comment({ author, avatar, content, timestamp, likes }) {
  return (
    <div className="comment">
      <img src={avatar} alt={author} className="comment-avatar" />
      <div className="comment-content">
        <div className="comment-header">
          <span className="comment-author">{author}</span>
          <span className="comment-time">{timestamp}</span>
        </div>
        <p className="comment-text">{content}</p>
        <div className="comment-actions">
          <button>👍 {likes}</button>
          <button>Reply</button>
        </div>
      </div>
    </div>
  )
}

export default Comment
```

## Key Takeaways

1. **Components are reusable** - Write once, use anywhere
2. **Functional components** are the modern standard
3. **Props pass data** from parent to child (one-way flow)
4. **Props are immutable** - they cannot be changed by the child
5. **Destructure props** for cleaner code
6. **Component composition** builds complex UIs from simple parts
7. **Naming conventions** improve code readability
8. **Organize components** in logical folder structures
9. **Multiple styling methods** - CSS files, inline styles, CSS modules
10. **Components should be focused** - do one thing well

## Common Mistakes to Avoid

### ❌ Mistake 1: Modifying Props
```jsx
function UserCard({ name }) {
  name = name.toUpperCase() // Don't do this!
  return <h2>{name}</h2>
}
```

### ✓ Correct Approach
```jsx
function UserCard({ name }) {
  const displayName = name.toUpperCase()
  return <h2>{displayName}</h2>
}
```

### ❌ Mistake 2: Using Lowercase Component Names
```jsx
function button() { // Wrong! Components must start with uppercase
  return <button>Click</button>
}
```

### ✓ Correct Approach
```jsx
function Button() { // Correct!
  return <button>Click</button>
}
```

### ❌ Mistake 3: Not Using Keys in Lists
```jsx
function List({ items }) {
  return (
    <ul>
      {items.map(item => <li>{item}</li>)} // Missing key!
    </ul>
  )
}
```

### ✓ Correct Approach
```jsx
function List({ items }) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item}</li>
      ))}
    </ul>
  )
}
```

## Best Practices

1. **Keep components small and focused**
2. **Use descriptive prop names**
3. **Provide default prop values when appropriate**
4. **Extract reusable logic into separate components**
5. **Use consistent naming conventions**
6. **Comment complex logic**
7. **Group related components in folders**
8. **One component per file**

## What's Next?

Now that you understand components, we'll learn about JSX in detail!

**Next Lesson:** [Module 04: JSX Templates](../04-templates/README.md)

---

**Happy Coding! 🎨**
