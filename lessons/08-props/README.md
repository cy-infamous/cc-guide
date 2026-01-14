# Lesson 08: Props and Component Reuse

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what props are and why they're essential in React
- Pass data from parent components to child components
- Use props to make components reusable and dynamic
- Destructure props for cleaner code
- Work with different types of props (strings, numbers, objects, arrays, functions)
- Understand the unidirectional data flow in React
- Apply prop validation and default props

## What Are Props?

Props (short for "properties") are arguments passed into React components. They work similarly to function parameters, allowing you to pass data from a parent component to a child component. Props make components reusable and dynamic.

### Key Characteristics of Props:
- **Read-only**: Props cannot be modified by the child component
- **Unidirectional**: Data flows from parent to child (one-way data binding)
- **Immutable**: Once passed, props should not be changed
- **Dynamic**: Props can be any JavaScript value (strings, numbers, objects, arrays, functions)

## Component Communication Flow

```mermaid
graph TD
    A[Parent Component] -->|Props| B[Child Component]
    A -->|Props| C[Child Component]
    B -->|Cannot modify props| B
    C -->|Cannot modify props| C

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
```

## Theory Explanation

### Why Props Matter

Without props, every component would have to manage its own data and state independently. This would lead to:
- Code duplication
- Difficulty in maintaining consistency
- Lack of component reusability

Props solve these problems by allowing components to receive external data, making them flexible and reusable.

### Prop Data Flow

```mermaid
sequenceDiagram
    participant Parent
    participant Child

    Parent->>Child: Pass props
    Child->>Child: Read props
    Child->>Child: Render with props
    Note over Child: Cannot modify props
    Child-->>Parent: Can call callback functions
```

## Code Examples

### Basic Props Example

```jsx
// Child Component - BlogPost.jsx
// This component receives props and displays them
function BlogPost(props) {
  return (
    <article>
      <h2>{props.title}</h2>
      <p className="author">By {props.author}</p>
      <p>{props.content}</p>
    </article>
  );
}

export default BlogPost;
```

```jsx
// Parent Component - App.jsx
import BlogPost from './BlogPost';

function App() {
  return (
    <div className="blog-container">
      <h1>My Blog</h1>

      {/* Passing props to BlogPost component */}
      <BlogPost
        title="Getting Started with React"
        author="John Doe"
        content="React is a powerful JavaScript library for building user interfaces..."
      />

      <BlogPost
        title="Understanding Props"
        author="Jane Smith"
        content="Props allow you to pass data between components..."
      />
    </div>
  );
}

export default App;
```

### Props Destructuring

Destructuring props makes your code cleaner and more readable:

```jsx
// Without destructuring (verbose)
function BlogPost(props) {
  return (
    <article>
      <h2>{props.title}</h2>
      <p>{props.author}</p>
      <p>{props.content}</p>
    </article>
  );
}

// With destructuring (cleaner)
function BlogPost({ title, author, content }) {
  return (
    <article>
      <h2>{title}</h2>
      <p className="author">By {author}</p>
      <p>{content}</p>
    </article>
  );
}
```

### Different Types of Props

```jsx
// UserCard.jsx - Component accepting various prop types
function UserCard({
  name,           // String
  age,            // Number
  isActive,       // Boolean
  hobbies,        // Array
  address,        // Object
  onButtonClick   // Function
}) {
  return (
    <div className="user-card">
      <h3>{name}</h3>
      <p>Age: {age}</p>

      {/* Conditional rendering based on boolean prop */}
      <p>Status: {isActive ? 'Active' : 'Inactive'}</p>

      {/* Rendering array prop */}
      <div>
        <h4>Hobbies:</h4>
        <ul>
          {hobbies.map((hobby, index) => (
            <li key={index}>{hobby}</li>
          ))}
        </ul>
      </div>

      {/* Accessing object prop properties */}
      <p>Location: {address.city}, {address.country}</p>

      {/* Using function prop */}
      <button onClick={onButtonClick}>View Profile</button>
    </div>
  );
}

export default UserCard;
```

```jsx
// App.jsx - Parent component passing various types of props
import UserCard from './UserCard';

function App() {
  const handleViewProfile = () => {
    alert('Viewing profile...');
  };

  return (
    <div>
      <UserCard
        name="Alice Johnson"
        age={28}
        isActive={true}
        hobbies={['Reading', 'Cycling', 'Photography']}
        address={{ city: 'New York', country: 'USA' }}
        onButtonClick={handleViewProfile}
      />
    </div>
  );
}

export default App;
```

### Reusable Button Component

```jsx
// Button.jsx - A reusable button component
function Button({ text, variant, size, onClick, disabled }) {
  // Determine classes based on props
  const buttonClass = `btn btn-${variant} btn-${size}`;

  return (
    <button
      className={buttonClass}
      onClick={onClick}
      disabled={disabled}
    >
      {text}
    </button>
  );
}

// Setting default props
Button.defaultProps = {
  variant: 'primary',
  size: 'medium',
  disabled: false
};

export default Button;
```

```jsx
// App.jsx - Using the reusable Button component
import Button from './Button';

function App() {
  const handleSave = () => console.log('Saved!');
  const handleDelete = () => console.log('Deleted!');
  const handleCancel = () => console.log('Cancelled!');

  return (
    <div className="button-demo">
      <Button
        text="Save"
        variant="primary"
        size="large"
        onClick={handleSave}
      />

      <Button
        text="Delete"
        variant="danger"
        size="medium"
        onClick={handleDelete}
      />

      <Button
        text="Cancel"
        variant="secondary"
        size="small"
        onClick={handleCancel}
      />

      <Button
        text="Disabled"
        variant="primary"
        disabled={true}
        onClick={() => {}}
      />
    </div>
  );
}

export default App;
```

### Props with Children

The special `children` prop allows you to pass content between component tags:

```jsx
// Card.jsx - Component that uses children prop
function Card({ title, children }) {
  return (
    <div className="card">
      <div className="card-header">
        <h3>{title}</h3>
      </div>
      <div className="card-body">
        {/* children represents any content passed between <Card></Card> tags */}
        {children}
      </div>
    </div>
  );
}

export default Card;
```

```jsx
// App.jsx - Using Card with children
import Card from './Card';

function App() {
  return (
    <div className="dashboard">
      <Card title="User Stats">
        <p>Total Users: 1,234</p>
        <p>Active Today: 567</p>
        <button>View Details</button>
      </Card>

      <Card title="Revenue">
        <h2>$45,678</h2>
        <p className="trend">↑ 12% from last month</p>
      </Card>

      <Card title="Tasks">
        <ul>
          <li>Complete project proposal</li>
          <li>Review code changes</li>
          <li>Update documentation</li>
        </ul>
      </Card>
    </div>
  );
}

export default App;
```

### Prop Drilling Example

```jsx
// Grandparent Component
function App() {
  const user = { name: 'Alice', role: 'Admin' };

  return <Parent user={user} />;
}

// Parent Component - passes props down
function Parent({ user }) {
  return (
    <div>
      <h1>Parent Component</h1>
      <Child user={user} />
    </div>
  );
}

// Child Component - receives props from grandparent
function Child({ user }) {
  return (
    <div>
      <h2>Child Component</h2>
      <p>User: {user.name} ({user.role})</p>
    </div>
  );
}
```

**Note**: Deep prop drilling can become cumbersome. In later lessons, you'll learn about Context API and state management solutions to handle this better.

## Practical Exercises

### Exercise 1: Product Card Component

Create a reusable `ProductCard` component that displays product information.

**Requirements:**
- Accept props: `name`, `price`, `imageUrl`, `description`, `inStock`
- Display a product image, name, price, and description
- Show "In Stock" or "Out of Stock" based on the `inStock` prop
- Add a "Add to Cart" button that's disabled when out of stock
- Use destructuring for props

**Bonus**: Add a `rating` prop (1-5) and display stars

### Exercise 2: Navbar Component

Create a `Navbar` component that accepts an array of navigation items.

**Requirements:**
- Accept a `navItems` prop (array of objects with `label` and `url`)
- Accept a `logo` prop (string or image URL)
- Render navigation links dynamically
- Accept an `onSearch` function prop for a search bar
- Style active/inactive states

### Exercise 3: Weather Widget

Create a `WeatherWidget` component that displays weather information.

**Requirements:**
- Accept props: `city`, `temperature`, `condition`, `humidity`, `windSpeed`
- Display all weather information in a formatted card
- Use conditional rendering to show different icons based on weather condition
- Accept a `unit` prop ('C' or 'F') to display temperature in Celsius or Fahrenheit

### Exercise 4: Comment Component

Build a comment system with nested components.

**Requirements:**
- Create a `Comment` component that accepts: `author`, `text`, `timestamp`, `avatar`
- Create a `CommentList` component that accepts an array of comments
- Use the `children` prop to allow nested comments (replies)
- Add a `likeCount` prop and a callback function `onLike`

### Exercise 5: Form Input Components

Create reusable form input components.

**Requirements:**
- Create a `TextInput` component with props: `label`, `value`, `onChange`, `placeholder`, `error`
- Create a `Checkbox` component with props: `label`, `checked`, `onChange`
- Create a `Select` component with props: `label`, `options`, `value`, `onChange`
- Display error messages when the `error` prop is present
- Make all components reusable and styled

## Common Mistakes and Best Practices

### Mistakes to Avoid:

```jsx
// ❌ DON'T: Try to modify props directly
function BadComponent({ count }) {
  count = count + 1; // This is wrong!
  return <div>{count}</div>;
}

// ✅ DO: Use state if you need to modify values
function GoodComponent({ initialCount }) {
  const [count, setCount] = useState(initialCount);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

```jsx
// ❌ DON'T: Forget to pass required props
<UserCard name="John" /> // Missing other required props

// ✅ DO: Pass all required props or use default values
<UserCard
  name="John"
  age={30}
  email="john@example.com"
/>
```

### Best Practices:

1. **Use Destructuring**: Makes code cleaner and shows exactly what props are used
2. **Provide Default Props**: Use default values for optional props
3. **Use PropTypes**: Add runtime type checking (we'll cover this in advanced lessons)
4. **Keep Props Simple**: Don't pass too many props; consider restructuring if needed
5. **Name Props Clearly**: Use descriptive names that indicate purpose
6. **Use Callback Props**: For child-to-parent communication

```jsx
// Good example of best practices
function UserProfile({
  name,
  email,
  avatar = '/default-avatar.png', // Default value
  isVerified = false,              // Default value
  onEdit
}) {
  return (
    <div className="user-profile">
      <img src={avatar} alt={name} />
      <h2>{name} {isVerified && '✓'}</h2>
      <p>{email}</p>
      <button onClick={onEdit}>Edit Profile</button>
    </div>
  );
}
```

## Key Takeaways

1. **Props enable component reusability** - Write once, use many times with different data
2. **Props are read-only** - Never modify props inside a component
3. **Data flows down** - From parent to child (unidirectional data flow)
4. **Props can be any type** - Strings, numbers, booleans, objects, arrays, functions
5. **Destructuring improves readability** - Extract props directly in function parameters
6. **children is a special prop** - Allows passing JSX content between component tags
7. **Use default props** - Provide fallback values for optional props
8. **Callback props enable communication** - Child can trigger parent functions

## Props vs State

| Props | State |
|-------|-------|
| Passed from parent | Managed within component |
| Read-only | Can be updated |
| Used for component configuration | Used for component data that changes |
| Cannot be changed by component | Changed using setState/useState |

## Visual Summary

```mermaid
graph LR
    A[Props Characteristics] --> B[Read-Only]
    A --> C[Unidirectional]
    A --> D[Immutable]
    A --> E[Any JavaScript Type]

    F[Props Usage] --> G[Component Configuration]
    F --> H[Data Passing]
    F --> I[Event Handlers]
    F --> J[Component Reusability]

    style A fill:#FF6B6B,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#4ECDC4,stroke:#333,stroke-width:2px,color:#fff
```

## Additional Resources

- [React Docs: Components and Props](https://react.dev/learn/passing-props-to-a-component)
- [React Docs: Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [JavaScript Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

## Next Lesson

Continue to [Lesson 09: useEffect Hook](../09-useeffect/README.md) to learn about side effects and component lifecycle in React.

---

**Navigation:**
- [← Previous: Event Handling](../07-lists/README.md)
- [→ Next: useEffect Hook](../09-useeffect/README.md)
- [↑ Back to Course Overview](../../README.md)
