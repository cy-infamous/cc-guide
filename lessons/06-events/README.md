# Module 06: Handling Events

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand React event handling
- Handle common events (click, change, submit, etc.)
- Access event objects and their properties
- Prevent default behavior and stop propagation
- Pass arguments to event handlers
- Handle keyboard and mouse events
- Work with form events
- Implement event delegation patterns
- Follow event handling best practices

## Introduction to React Events

Events are actions that happen in your application, such as:
- User clicks a button
- User types in an input field
- Form is submitted
- Mouse hovers over an element
- Key is pressed

React handles events similarly to DOM events, but with some important differences.

```mermaid
graph LR
    A[User Action] --> B[Event Triggered]
    B --> C[Event Handler Called]
    C --> D[State Updated]
    D --> E[Component Re-renders]
    E --> F[UI Updates]
```

## React Events vs DOM Events

### Syntax Differences

```jsx
// ❌ HTML - string, lowercase
<button onclick="handleClick()">Click</button>

// ✓ React - function reference, camelCase
<button onClick={handleClick}>Click</button>
```

### Key Differences

| Feature | DOM Events | React Events |
|---------|------------|--------------|
| Naming | lowercase | camelCase |
| Handler | String | Function reference |
| preventDefault | Return false | Call `e.preventDefault()` |
| Event object | Native event | SyntheticEvent (wrapper) |
| Performance | Can be slow | Optimized with delegation |

## Common Event Types

### Click Events

```jsx
function ClickExample() {
  const handleClick = () => {
    console.log('Button clicked!')
  }

  const handleDoubleClick = () => {
    console.log('Button double-clicked!')
  }

  const handleRightClick = (e) => {
    e.preventDefault() // Prevent context menu
    console.log('Right-clicked!')
  }

  return (
    <div>
      <button onClick={handleClick}>
        Click Me
      </button>

      <button onDoubleClick={handleDoubleClick}>
        Double Click Me
      </button>

      <div onContextMenu={handleRightClick}>
        Right Click Me
      </div>
    </div>
  )
}
```

### Change Events

```jsx
function ChangeExample() {
  const [text, setText] = useState('')
  const [selectedOption, setSelectedOption] = useState('')
  const [isChecked, setIsChecked] = useState(false)

  return (
    <div>
      {/* Text input */}
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Type something"
      />
      <p>You typed: {text}</p>

      {/* Select dropdown */}
      <select
        value={selectedOption}
        onChange={(e) => setSelectedOption(e.target.value)}
      >
        <option value="">Choose...</option>
        <option value="option1">Option 1</option>
        <option value="option2">Option 2</option>
      </select>
      <p>Selected: {selectedOption}</p>

      {/* Checkbox */}
      <label>
        <input
          type="checkbox"
          checked={isChecked}
          onChange={(e) => setIsChecked(e.target.checked)}
        />
        Accept terms
      </label>
      <p>Accepted: {isChecked ? 'Yes' : 'No'}</p>
    </div>
  )
}
```

### Submit Events

```jsx
function SubmitExample() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')

  const handleSubmit = (e) => {
    e.preventDefault() // Prevent page reload

    console.log('Form submitted:', { email, password })

    // Reset form
    setEmail('')
    setPassword('')
  }

  return (
    <form onSubmit={handleSubmit}>
      <h2>Login</h2>

      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
        required
      />

      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
        required
      />

      <button type="submit">Login</button>
    </form>
  )
}
```

### Mouse Events

```jsx
function MouseEvents() {
  const [position, setPosition] = useState({ x: 0, y: 0 })
  const [isHovering, setIsHovering] = useState(false)

  const handleMouseMove = (e) => {
    setPosition({
      x: e.clientX,
      y: e.clientY
    })
  }

  const handleMouseEnter = () => {
    setIsHovering(true)
  }

  const handleMouseLeave = () => {
    setIsHovering(false)
  }

  return (
    <div>
      <div
        style={{
          width: '300px',
          height: '200px',
          backgroundColor: isHovering ? 'lightblue' : 'lightgray',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center'
        }}
        onMouseMove={handleMouseMove}
        onMouseEnter={handleMouseEnter}
        onMouseLeave={handleMouseLeave}
      >
        {isHovering ? 'Mouse is inside!' : 'Hover over me'}
      </div>

      <p>Mouse position: X: {position.x}, Y: {position.y}</p>
    </div>
  )
}
```

### Keyboard Events

```jsx
function KeyboardEvents() {
  const [key, setKey] = useState('')
  const [input, setInput] = useState('')

  const handleKeyDown = (e) => {
    setKey(e.key)
    console.log('Key pressed:', e.key)

    // Handle special keys
    if (e.key === 'Enter') {
      console.log('Enter pressed!')
    }
    if (e.key === 'Escape') {
      setInput('')
    }
  }

  const handleKeyPress = (e) => {
    // Enter key submits
    if (e.key === 'Enter') {
      e.preventDefault()
      console.log('Submitted:', input)
    }
  }

  return (
    <div>
      <input
        type="text"
        value={input}
        onChange={(e) => setInput(e.target.value)}
        onKeyDown={handleKeyDown}
        onKeyPress={handleKeyPress}
        placeholder="Type something (press Esc to clear)"
      />

      <p>Last key pressed: {key}</p>
      <p>Press Escape to clear input</p>
    </div>
  )
}
```

### Focus Events

```jsx
function FocusEvents() {
  const [isFocused, setIsFocused] = useState(false)
  const [value, setValue] = useState('')

  const handleFocus = () => {
    setIsFocused(true)
    console.log('Input focused')
  }

  const handleBlur = () => {
    setIsFocused(false)
    console.log('Input blurred')
  }

  return (
    <div>
      <input
        type="text"
        value={value}
        onChange={(e) => setValue(e.target.value)}
        onFocus={handleFocus}
        onBlur={handleBlur}
        placeholder="Click to focus"
        style={{
          border: isFocused ? '2px solid blue' : '1px solid gray'
        }}
      />

      <p>Input is {isFocused ? 'focused' : 'not focused'}</p>
    </div>
  )
}
```

## The Event Object

React wraps native browser events in a `SyntheticEvent` object.

### Common Event Properties

```jsx
function EventProperties() {
  const handleClick = (e) => {
    console.log('Event type:', e.type)           // 'click'
    console.log('Target element:', e.target)     // The clicked element
    console.log('Current target:', e.currentTarget)
    console.log('Client X:', e.clientX)          // Mouse X position
    console.log('Client Y:', e.clientY)          // Mouse Y position
    console.log('Timestamp:', e.timeStamp)
  }

  const handleInput = (e) => {
    console.log('Input value:', e.target.value)
    console.log('Input name:', e.target.name)
    console.log('Input type:', e.target.type)
  }

  return (
    <div>
      <button onClick={handleClick}>
        Click to see event properties
      </button>

      <input
        type="text"
        name="username"
        onChange={handleInput}
        placeholder="Type to see input properties"
      />
    </div>
  )
}
```

### Accessing Input Values

```jsx
function InputValues() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    age: 0
  })

  const handleChange = (e) => {
    const { name, value, type } = e.target

    setFormData({
      ...formData,
      [name]: type === 'number' ? Number(value) : value
    })
  }

  return (
    <div>
      <input
        type="text"
        name="username"
        value={formData.username}
        onChange={handleChange}
        placeholder="Username"
      />

      <input
        type="email"
        name="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <input
        type="number"
        name="age"
        value={formData.age}
        onChange={handleChange}
        placeholder="Age"
      />

      <pre>{JSON.stringify(formData, null, 2)}</pre>
    </div>
  )
}
```

## Preventing Default Behavior

```jsx
function PreventDefaultExample() {
  const handleLinkClick = (e) => {
    e.preventDefault() // Prevent navigation
    console.log('Link clicked, but navigation prevented')
  }

  const handleFormSubmit = (e) => {
    e.preventDefault() // Prevent page reload
    console.log('Form submitted without page reload')
  }

  const handleRightClick = (e) => {
    e.preventDefault() // Prevent context menu
    console.log('Context menu prevented')
  }

  return (
    <div>
      <a href="https://example.com" onClick={handleLinkClick}>
        Click me (navigation prevented)
      </a>

      <form onSubmit={handleFormSubmit}>
        <input type="text" placeholder="Type something" />
        <button type="submit">Submit</button>
      </form>

      <div onContextMenu={handleRightClick}>
        Right-click me (context menu prevented)
      </div>
    </div>
  )
}
```

## Event Propagation

Events in React bubble up from child to parent.

```jsx
function EventPropagation() {
  const handleParentClick = () => {
    console.log('Parent clicked')
  }

  const handleChildClick = (e) => {
    console.log('Child clicked')
    // Uncomment to stop propagation:
    // e.stopPropagation()
  }

  return (
    <div
      onClick={handleParentClick}
      style={{ padding: '50px', backgroundColor: 'lightblue' }}
    >
      Parent
      <button
        onClick={handleChildClick}
        style={{ margin: '20px' }}
      >
        Child
      </button>
    </div>
  )
}
```

```mermaid
graph TD
    A[Child Element Clicked] --> B[Child Handler Runs]
    B --> C{stopPropagation?}
    C -->|No| D[Parent Handler Runs]
    C -->|Yes| E[Propagation Stopped]
    D --> F[Grandparent Handler Runs]
```

### Stopping Propagation

```jsx
function StopPropagation() {
  const handleOuterClick = () => {
    console.log('Outer clicked')
  }

  const handleInnerClick = (e) => {
    e.stopPropagation() // Prevent parent handler
    console.log('Inner clicked')
  }

  return (
    <div
      onClick={handleOuterClick}
      style={{
        padding: '50px',
        backgroundColor: 'lightcoral'
      }}
    >
      Outer
      <div
        onClick={handleInnerClick}
        style={{
          padding: '20px',
          backgroundColor: 'lightgreen',
          margin: '20px'
        }}
      >
        Inner (click won't trigger outer)
      </div>
    </div>
  )
}
```

## Passing Arguments to Event Handlers

### Method 1: Arrow Function in JSX

```jsx
function ArgumentExample() {
  const handleClick = (id, name) => {
    console.log(`Clicked item ${id}: ${name}`)
  }

  return (
    <div>
      <button onClick={() => handleClick(1, 'Item 1')}>
        Item 1
      </button>
      <button onClick={() => handleClick(2, 'Item 2')}>
        Item 2
      </button>
    </div>
  )
}
```

### Method 2: Bind Method

```jsx
function BindExample() {
  const handleClick = (id, name, e) => {
    console.log(`Clicked item ${id}: ${name}`)
    console.log('Event:', e)
  }

  return (
    <div>
      <button onClick={handleClick.bind(null, 1, 'Item 1')}>
        Item 1
      </button>
    </div>
  )
}
```

### Method 3: Data Attributes

```jsx
function DataAttributeExample() {
  const handleClick = (e) => {
    const id = e.target.dataset.id
    const name = e.target.dataset.name
    console.log(`Clicked item ${id}: ${name}`)
  }

  return (
    <div>
      <button data-id="1" data-name="Item 1" onClick={handleClick}>
        Item 1
      </button>
      <button data-id="2" data-name="Item 2" onClick={handleClick}>
        Item 2
      </button>
    </div>
  )
}
```

### Method 4: Currying

```jsx
function CurryingExample() {
  const handleClick = (id, name) => (e) => {
    console.log(`Clicked item ${id}: ${name}`)
    console.log('Event:', e)
  }

  return (
    <div>
      <button onClick={handleClick(1, 'Item 1')}>
        Item 1
      </button>
      <button onClick={handleClick(2, 'Item 2')}>
        Item 2
      </button>
    </div>
  )
}
```

## Practical Examples

### Example 1: Todo List with Events

```jsx
function TodoList() {
  const [todos, setTodos] = useState([])
  const [input, setInput] = useState('')

  const handleSubmit = (e) => {
    e.preventDefault()
    if (input.trim()) {
      const newTodo = {
        id: Date.now(),
        text: input,
        completed: false
      }
      setTodos([...todos, newTodo])
      setInput('')
    }
  }

  const handleToggle = (id) => {
    setTodos(todos.map(todo =>
      todo.id === id
        ? { ...todo, completed: !todo.completed }
        : todo
    ))
  }

  const handleDelete = (id) => {
    setTodos(todos.filter(todo => todo.id !== id))
  }

  const handleKeyDown = (e) => {
    if (e.key === 'Escape') {
      setInput('')
    }
  }

  return (
    <div className="todo-app">
      <h2>Todo List</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyDown={handleKeyDown}
          placeholder="Add a todo (Esc to clear)"
        />
        <button type="submit">Add</button>
      </form>

      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => handleToggle(todo.id)}
            />
            <span
              style={{
                textDecoration: todo.completed ? 'line-through' : 'none'
              }}
            >
              {todo.text}
            </span>
            <button onClick={() => handleDelete(todo.id)}>
              Delete
            </button>
          </li>
        ))}
      </ul>

      <p>Total: {todos.length}, Completed: {todos.filter(t => t.completed).length}</p>
    </div>
  )
}
```

### Example 2: Interactive Card

```jsx
function InteractiveCard() {
  const [likes, setLikes] = useState(0)
  const [isBookmarked, setIsBookmarked] = useState(false)
  const [comments, setComments] = useState([])
  const [commentInput, setCommentInput] = useState('')

  const handleLike = () => {
    setLikes(likes + 1)
  }

  const handleDoubleClick = () => {
    setLikes(likes + 1)
    // Show animation
    console.log('❤️ Double-clicked!')
  }

  const handleBookmark = () => {
    setIsBookmarked(!isBookmarked)
  }

  const handleCommentSubmit = (e) => {
    e.preventDefault()
    if (commentInput.trim()) {
      setComments([...comments, {
        id: Date.now(),
        text: commentInput,
        timestamp: new Date().toLocaleTimeString()
      }])
      setCommentInput('')
    }
  }

  const handleCommentDelete = (id) => {
    setComments(comments.filter(comment => comment.id !== id))
  }

  return (
    <div className="card">
      <div
        className="card-image"
        onDoubleClick={handleDoubleClick}
        style={{
          width: '300px',
          height: '200px',
          backgroundColor: '#ddd',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
          cursor: 'pointer'
        }}
      >
        Double-click to like
      </div>

      <div className="card-actions">
        <button onClick={handleLike}>
          ❤️ {likes}
        </button>
        <button onClick={handleBookmark}>
          {isBookmarked ? '🔖' : '📑'} Bookmark
        </button>
      </div>

      <div className="card-comments">
        <h4>Comments ({comments.length})</h4>

        <form onSubmit={handleCommentSubmit}>
          <input
            type="text"
            value={commentInput}
            onChange={(e) => setCommentInput(e.target.value)}
            placeholder="Add a comment..."
          />
          <button type="submit">Post</button>
        </form>

        <ul>
          {comments.map(comment => (
            <li key={comment.id}>
              <p>{comment.text}</p>
              <small>{comment.timestamp}</small>
              <button onClick={() => handleCommentDelete(comment.id)}>
                Delete
              </button>
            </li>
          ))}
        </ul>
      </div>
    </div>
  )
}
```

### Example 3: Draggable Element

```jsx
function DraggableBox() {
  const [position, setPosition] = useState({ x: 0, y: 0 })
  const [isDragging, setIsDragging] = useState(false)
  const [dragStart, setDragStart] = useState({ x: 0, y: 0 })

  const handleMouseDown = (e) => {
    setIsDragging(true)
    setDragStart({
      x: e.clientX - position.x,
      y: e.clientY - position.y
    })
  }

  const handleMouseMove = (e) => {
    if (isDragging) {
      setPosition({
        x: e.clientX - dragStart.x,
        y: e.clientY - dragStart.y
      })
    }
  }

  const handleMouseUp = () => {
    setIsDragging(false)
  }

  return (
    <div
      onMouseMove={handleMouseMove}
      onMouseUp={handleMouseUp}
      style={{
        width: '100vw',
        height: '100vh',
        position: 'relative'
      }}
    >
      <div
        onMouseDown={handleMouseDown}
        style={{
          position: 'absolute',
          left: `${position.x}px`,
          top: `${position.y}px`,
          width: '100px',
          height: '100px',
          backgroundColor: isDragging ? 'lightblue' : 'lightcoral',
          cursor: isDragging ? 'grabbing' : 'grab',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
          userSelect: 'none'
        }}
      >
        Drag me!
      </div>
    </div>
  )
}
```

### Example 4: Search Filter

```jsx
function SearchFilter() {
  const [searchTerm, setSearchTerm] = useState('')
  const [items] = useState([
    'Apple', 'Banana', 'Cherry', 'Date',
    'Elderberry', 'Fig', 'Grape', 'Honeydew'
  ])

  const handleSearch = (e) => {
    setSearchTerm(e.target.value)
  }

  const handleClear = () => {
    setSearchTerm('')
  }

  const filteredItems = items.filter(item =>
    item.toLowerCase().includes(searchTerm.toLowerCase())
  )

  return (
    <div>
      <h2>Search Fruits</h2>

      <div className="search-box">
        <input
          type="text"
          value={searchTerm}
          onChange={handleSearch}
          placeholder="Search..."
        />
        {searchTerm && (
          <button onClick={handleClear}>Clear</button>
        )}
      </div>

      <p>Found {filteredItems.length} items</p>

      <ul>
        {filteredItems.map((item, index) => (
          <li key={index}>
            {item}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## Exercises

### Exercise 1: Button Click Counter

Create a button that counts clicks with different modifiers:
- Normal click: +1
- Shift + click: +10
- Ctrl/Cmd + click: +100

```jsx
function ClickCounter() {
  const [count, setCount] = useState(0)

  const handleClick = (e) => {
    if (e.shiftKey) {
      setCount(count + 10)
    } else if (e.ctrlKey || e.metaKey) {
      setCount(count + 100)
    } else {
      setCount(count + 1)
    }
  }

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={handleClick}>
        Click (Shift+Click for +10, Ctrl+Click for +100)
      </button>
    </div>
  )
}
```

### Exercise 2: Form Validation

Create a form with real-time validation.

### Exercise 3: Keyboard Navigation

Build a list where you can navigate with arrow keys.

### Exercise 4: Modal Dialog

Create a modal that opens/closes with events.

## Key Takeaways

1. **React events use camelCase** (onClick, onChange, onSubmit)
2. **Pass function references**, not calls (`onClick={handleClick}`, not `onClick={handleClick()}`)
3. **Event object is synthetic** - React wraps native events
4. **Use preventDefault()** to prevent default behavior
5. **Use stopPropagation()** to prevent event bubbling
6. **Access input values** with `e.target.value`
7. **Pass arguments** using arrow functions or currying
8. **Handle multiple inputs** with name attributes
9. **Form submission** requires `e.preventDefault()`
10. **Events are essential** for interactivity

## Common Mistakes

### ❌ Mistake 1: Calling Function Instead of Passing Reference
```jsx
// Wrong - calls immediately
<button onClick={handleClick()}>Click</button>

// Right - passes reference
<button onClick={handleClick}>Click</button>

// Right - if you need arguments
<button onClick={() => handleClick(arg)}>Click</button>
```

### ❌ Mistake 2: Forgetting preventDefault
```jsx
// Wrong - page reloads
<form onSubmit={handleSubmit}>

// Right
<form onSubmit={(e) => {
  e.preventDefault()
  handleSubmit()
}}>
```

### ❌ Mistake 3: Not Handling Synthetic Events
```jsx
// Wrong - event object is nullified
const handleClick = (e) => {
  setTimeout(() => {
    console.log(e.type) // null!
  }, 1000)
}

// Right - store value first
const handleClick = (e) => {
  const eventType = e.type
  setTimeout(() => {
    console.log(eventType) // Works!
  }, 1000)
}
```

## Best Practices

1. **Name handlers with "handle" prefix** (`handleClick`, `handleSubmit`)
2. **Keep handlers simple** - extract complex logic
3. **Use meaningful names** for event handlers
4. **Prevent unnecessary re-renders** with useCallback (covered later)
5. **Clean up event listeners** for non-React events
6. **Use controlled components** for forms
7. **Validate user input** on change or submit
8. **Provide feedback** for user actions

## What's Next?

Now that you can handle events, we'll learn about rendering lists efficiently!

**Next Lesson:** [Module 07: Rendering Lists](../07-lists/README.md)

---

**Happy Coding! 🎯**
