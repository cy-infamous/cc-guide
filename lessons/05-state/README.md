# Module 05: State Management with useState

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand what state is and why it's needed
- Use the useState hook to manage component state
- Update state correctly and understand immutability
- Handle multiple state variables
- Work with different data types in state (strings, numbers, booleans, arrays, objects)
- Understand state updates are asynchronous
- Debug common state-related issues
- Apply best practices for state management

## What is State?

**State** is data that changes over time in your component. When state changes, React automatically re-renders the component to reflect the new data.

Think of state as your component's memory - it remembers information between renders.

```mermaid
graph LR
    A[User Action] --> B[State Changes]
    B --> C[Component Re-renders]
    C --> D[UI Updates]
    D --> A
```

### State vs Props

| Feature | Props | State |
|---------|-------|-------|
| Definition | Data passed from parent | Data managed within component |
| Mutability | Read-only | Can be changed |
| Control | Controlled by parent | Controlled by component |
| Usage | Receive data | Manage data |

```jsx
// Props example - data flows down
function Parent() {
  return <Child name="Alice" /> // Props
}

function Child({ name }) {
  return <h1>{name}</h1> // Can't change name
}

// State example - data managed internally
function Counter() {
  const [count, setCount] = useState(0) // State
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  )
}
```

## The useState Hook

### Basic Syntax

```jsx
import { useState } from 'react'

function Component() {
  const [state, setState] = useState(initialValue)
  // state: current value
  // setState: function to update state
  // initialValue: starting value

  return <div>{state}</div>
}
```

### Breaking Down useState

```jsx
const [count, setCount] = useState(0)
//     ↑       ↑              ↑
//   current  updater    initial value
//   value   function
```

This uses **array destructuring**. It's equivalent to:

```jsx
const countState = useState(0)
const count = countState[0]      // Current value
const setCount = countState[1]    // Update function
```

## Simple State Examples

### Example 1: Counter

```jsx
import { useState } from 'react'

function Counter() {
  // Declare state variable
  const [count, setCount] = useState(0)

  // Functions to update state
  const increment = () => setCount(count + 1)
  const decrement = () => setCount(count - 1)
  const reset = () => setCount(0)

  return (
    <div className="counter">
      <h2>Count: {count}</h2>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  )
}

export default Counter
```

### Example 2: Toggle

```jsx
function Toggle() {
  // Boolean state
  const [isOn, setIsOn] = useState(false)

  const toggle = () => setIsOn(!isOn)

  return (
    <div>
      <p>The light is {isOn ? 'ON' : 'OFF'}</p>
      <button onClick={toggle}>
        {isOn ? 'Turn OFF' : 'Turn ON'}
      </button>
    </div>
  )
}
```

### Example 3: Text Input

```jsx
function NameInput() {
  // String state
  const [name, setName] = useState('')

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter your name"
      />
      <p>Hello, {name || 'stranger'}!</p>
    </div>
  )
}
```

## How State Updates Work

### The Update Process

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant React

    User->>Component: Click button
    Component->>React: Call setState()
    React->>React: Schedule update
    React->>Component: Re-render with new state
    Component->>User: Display updated UI
```

### State Updates are Asynchronous

```jsx
function Counter() {
  const [count, setCount] = useState(0)

  const handleClick = () => {
    setCount(count + 1)
    console.log(count) // Still shows OLD value!
    // State updates are scheduled, not immediate
  }

  return (
    <button onClick={handleClick}>
      Count: {count}
    </button>
  )
}
```

### Functional Updates

When new state depends on previous state, use the functional form:

```jsx
function Counter() {
  const [count, setCount] = useState(0)

  // ❌ Not reliable for rapid updates
  const incrementWrong = () => {
    setCount(count + 1)
    setCount(count + 1) // Both use same count value!
    // Result: count increases by 1, not 2
  }

  // ✓ Correct way
  const incrementRight = () => {
    setCount(prevCount => prevCount + 1)
    setCount(prevCount => prevCount + 1)
    // Result: count increases by 2
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={incrementRight}>+2</button>
    </div>
  )
}
```

## Managing Different Data Types

### Numbers

```jsx
function Calculator() {
  const [result, setResult] = useState(0)

  return (
    <div>
      <p>Result: {result}</p>
      <button onClick={() => setResult(result + 10)}>Add 10</button>
      <button onClick={() => setResult(result * 2)}>Double</button>
      <button onClick={() => setResult(Math.sqrt(result))}>Square Root</button>
      <button onClick={() => setResult(0)}>Clear</button>
    </div>
  )
}
```

### Booleans

```jsx
function Features() {
  const [darkMode, setDarkMode] = useState(false)
  const [notifications, setNotifications] = useState(true)
  const [autoSave, setAutoSave] = useState(true)

  return (
    <div className={darkMode ? 'dark' : 'light'}>
      <h2>Settings</h2>

      <label>
        <input
          type="checkbox"
          checked={darkMode}
          onChange={(e) => setDarkMode(e.target.checked)}
        />
        Dark Mode
      </label>

      <label>
        <input
          type="checkbox"
          checked={notifications}
          onChange={(e) => setNotifications(e.target.checked)}
        />
        Notifications
      </label>

      <label>
        <input
          type="checkbox"
          checked={autoSave}
          onChange={(e) => setAutoSave(e.target.checked)}
        />
        Auto Save
      </label>
    </div>
  )
}
```

### Strings

```jsx
function TextEditor() {
  const [text, setText] = useState('')
  const [status, setStatus] = useState('idle') // 'idle', 'saving', 'saved'

  const handleSave = () => {
    setStatus('saving')
    // Simulate API call
    setTimeout(() => {
      setStatus('saved')
      setTimeout(() => setStatus('idle'), 2000)
    }, 1000)
  }

  return (
    <div>
      <textarea
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Type something..."
        rows={10}
        cols={50}
      />
      <div>
        <button onClick={handleSave} disabled={status === 'saving'}>
          Save
        </button>
        <span>
          {status === 'saving' && ' Saving...'}
          {status === 'saved' && ' ✓ Saved!'}
        </span>
      </div>
      <p>Character count: {text.length}</p>
      <p>Word count: {text.trim().split(/\s+/).filter(Boolean).length}</p>
    </div>
  )
}
```

### Arrays

```jsx
function TodoList() {
  const [todos, setTodos] = useState([])
  const [inputValue, setInputValue] = useState('')

  // Add new todo
  const addTodo = () => {
    if (inputValue.trim()) {
      const newTodo = {
        id: Date.now(),
        text: inputValue,
        completed: false
      }
      setTodos([...todos, newTodo]) // Create new array
      setInputValue('')
    }
  }

  // Delete todo
  const deleteTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id))
  }

  // Toggle completion
  const toggleTodo = (id) => {
    setTodos(todos.map(todo =>
      todo.id === id
        ? { ...todo, completed: !todo.completed }
        : todo
    ))
  }

  return (
    <div>
      <h2>Todo List ({todos.length})</h2>

      <div>
        <input
          type="text"
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addTodo()}
          placeholder="Enter a todo"
        />
        <button onClick={addTodo}>Add</button>
      </div>

      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span style={{
              textDecoration: todo.completed ? 'line-through' : 'none'
            }}>
              {todo.text}
            </span>
            <button onClick={() => deleteTodo(todo.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### Objects

```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0,
    bio: ''
  })

  // Update individual field
  const updateField = (field, value) => {
    setUser({
      ...user,          // Spread existing properties
      [field]: value    // Update specific field
    })
  }

  // Alternative: using separate handler for each field
  const handleNameChange = (e) => {
    setUser({ ...user, name: e.target.value })
  }

  const handleEmailChange = (e) => {
    setUser({ ...user, email: e.target.value })
  }

  return (
    <div className="user-profile">
      <h2>User Profile</h2>

      <label>
        Name:
        <input
          type="text"
          value={user.name}
          onChange={(e) => updateField('name', e.target.value)}
        />
      </label>

      <label>
        Email:
        <input
          type="email"
          value={user.email}
          onChange={(e) => updateField('email', e.target.value)}
        />
      </label>

      <label>
        Age:
        <input
          type="number"
          value={user.age}
          onChange={(e) => updateField('age', parseInt(e.target.value))}
        />
      </label>

      <label>
        Bio:
        <textarea
          value={user.bio}
          onChange={(e) => updateField('bio', e.target.value)}
        />
      </label>

      <div className="preview">
        <h3>Preview</h3>
        <p><strong>Name:</strong> {user.name}</p>
        <p><strong>Email:</strong> {user.email}</p>
        <p><strong>Age:</strong> {user.age}</p>
        <p><strong>Bio:</strong> {user.bio}</p>
      </div>
    </div>
  )
}
```

## Multiple State Variables

You can use multiple useState hooks in a component.

```jsx
function Registration() {
  // Separate state for each field
  const [username, setUsername] = useState('')
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [agreeToTerms, setAgreeToTerms] = useState(false)
  const [isSubmitting, setIsSubmitting] = useState(false)

  const handleSubmit = (e) => {
    e.preventDefault()
    setIsSubmitting(true)

    // Simulate API call
    setTimeout(() => {
      console.log({
        username,
        email,
        password,
        agreeToTerms
      })
      setIsSubmitting(false)
    }, 2000)
  }

  const isValid = username && email && password && agreeToTerms

  return (
    <form onSubmit={handleSubmit}>
      <h2>Register</h2>

      <input
        type="text"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
        placeholder="Username"
      />

      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />

      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
      />

      <label>
        <input
          type="checkbox"
          checked={agreeToTerms}
          onChange={(e) => setAgreeToTerms(e.target.checked)}
        />
        I agree to terms and conditions
      </label>

      <button type="submit" disabled={!isValid || isSubmitting}>
        {isSubmitting ? 'Registering...' : 'Register'}
      </button>
    </form>
  )
}
```

## State Immutability

**Important:** Always create a new copy when updating arrays or objects.

### Arrays - Right and Wrong

```jsx
function ShoppingCart() {
  const [items, setItems] = useState(['Apple', 'Banana'])

  // ❌ WRONG - Mutates existing array
  const addItemWrong = (item) => {
    items.push(item)        // Don't do this!
    setItems(items)         // React won't detect change
  }

  // ✓ CORRECT - Creates new array
  const addItemRight = (item) => {
    setItems([...items, item])  // Spread operator
  }

  // ✓ CORRECT - Using concat
  const addItemAlternative = (item) => {
    setItems(items.concat(item))
  }

  // ✓ CORRECT - Remove item
  const removeItem = (index) => {
    setItems(items.filter((_, i) => i !== index))
  }

  // ✓ CORRECT - Update item
  const updateItem = (index, newValue) => {
    setItems(items.map((item, i) =>
      i === index ? newValue : item
    ))
  }

  return (
    <div>
      <ul>
        {items.map((item, index) => (
          <li key={index}>
            {item}
            <button onClick={() => removeItem(index)}>Remove</button>
          </li>
        ))}
      </ul>
      <button onClick={() => addItemRight('Orange')}>
        Add Orange
      </button>
    </div>
  )
}
```

### Objects - Right and Wrong

```jsx
function Settings() {
  const [config, setConfig] = useState({
    theme: 'light',
    language: 'en',
    notifications: true
  })

  // ❌ WRONG - Mutates existing object
  const updateThemeWrong = (theme) => {
    config.theme = theme      // Don't do this!
    setConfig(config)         // React won't detect change
  }

  // ✓ CORRECT - Creates new object
  const updateThemeRight = (theme) => {
    setConfig({
      ...config,        // Copy all properties
      theme: theme      // Override theme
    })
  }

  // ✓ CORRECT - Using Object.assign
  const updateThemeAlternative = (theme) => {
    setConfig(Object.assign({}, config, { theme }))
  }

  return (
    <div>
      <p>Current theme: {config.theme}</p>
      <button onClick={() => updateThemeRight('dark')}>
        Dark Theme
      </button>
      <button onClick={() => updateThemeRight('light')}>
        Light Theme
      </button>
    </div>
  )
}
```

### Nested Objects

```jsx
function UserSettings() {
  const [user, setUser] = useState({
    profile: {
      name: 'Alice',
      email: 'alice@example.com'
    },
    preferences: {
      theme: 'light',
      language: 'en'
    }
  })

  // Update nested property
  const updateEmail = (newEmail) => {
    setUser({
      ...user,
      profile: {
        ...user.profile,
        email: newEmail
      }
    })
  }

  const updateTheme = (newTheme) => {
    setUser({
      ...user,
      preferences: {
        ...user.preferences,
        theme: newTheme
      }
    })
  }

  return (
    <div>
      <input
        type="email"
        value={user.profile.email}
        onChange={(e) => updateEmail(e.target.value)}
      />
      <p>Theme: {user.preferences.theme}</p>
      <button onClick={() => updateTheme('dark')}>Dark</button>
      <button onClick={() => updateTheme('light')}>Light</button>
    </div>
  )
}
```

## Practical Examples

### Example 1: Color Picker

```jsx
function ColorPicker() {
  const [color, setColor] = useState('#3498db')
  const [colors, setColors] = useState([])

  const addColor = () => {
    if (!colors.includes(color)) {
      setColors([...colors, color])
    }
  }

  const removeColor = (colorToRemove) => {
    setColors(colors.filter(c => c !== colorToRemove))
  }

  return (
    <div>
      <h2>Color Picker</h2>

      <div style={{
        width: '200px',
        height: '200px',
        backgroundColor: color,
        border: '2px solid #000',
        marginBottom: '20px'
      }}>
      </div>

      <input
        type="color"
        value={color}
        onChange={(e) => setColor(e.target.value)}
      />

      <button onClick={addColor}>Add to Palette</button>

      <h3>Your Palette:</h3>
      <div style={{ display: 'flex', gap: '10px', flexWrap: 'wrap' }}>
        {colors.map((c, index) => (
          <div
            key={index}
            style={{
              width: '50px',
              height: '50px',
              backgroundColor: c,
              border: '1px solid #000',
              cursor: 'pointer',
              position: 'relative'
            }}
            onClick={() => setColor(c)}
          >
            <button
              onClick={(e) => {
                e.stopPropagation()
                removeColor(c)
              }}
              style={{
                position: 'absolute',
                top: '-5px',
                right: '-5px',
                borderRadius: '50%',
                width: '20px',
                height: '20px'
              }}
            >
              ×
            </button>
          </div>
        ))}
      </div>
    </div>
  )
}
```

### Example 2: Multi-Step Form

```jsx
function MultiStepForm() {
  const [step, setStep] = useState(1)
  const [formData, setFormData] = useState({
    // Step 1
    firstName: '',
    lastName: '',
    // Step 2
    email: '',
    phone: '',
    // Step 3
    address: '',
    city: '',
    zipCode: ''
  })

  const updateField = (field, value) => {
    setFormData({ ...formData, [field]: value })
  }

  const nextStep = () => setStep(step + 1)
  const prevStep = () => setStep(step - 1)

  const handleSubmit = () => {
    console.log('Form submitted:', formData)
    alert('Form submitted successfully!')
  }

  return (
    <div className="multi-step-form">
      <h2>Registration Form</h2>
      <p>Step {step} of 3</p>

      {step === 1 && (
        <div>
          <h3>Personal Information</h3>
          <input
            type="text"
            placeholder="First Name"
            value={formData.firstName}
            onChange={(e) => updateField('firstName', e.target.value)}
          />
          <input
            type="text"
            placeholder="Last Name"
            value={formData.lastName}
            onChange={(e) => updateField('lastName', e.target.value)}
          />
          <button onClick={nextStep}>Next</button>
        </div>
      )}

      {step === 2 && (
        <div>
          <h3>Contact Information</h3>
          <input
            type="email"
            placeholder="Email"
            value={formData.email}
            onChange={(e) => updateField('email', e.target.value)}
          />
          <input
            type="tel"
            placeholder="Phone"
            value={formData.phone}
            onChange={(e) => updateField('phone', e.target.value)}
          />
          <button onClick={prevStep}>Back</button>
          <button onClick={nextStep}>Next</button>
        </div>
      )}

      {step === 3 && (
        <div>
          <h3>Address</h3>
          <input
            type="text"
            placeholder="Street Address"
            value={formData.address}
            onChange={(e) => updateField('address', e.target.value)}
          />
          <input
            type="text"
            placeholder="City"
            value={formData.city}
            onChange={(e) => updateField('city', e.target.value)}
          />
          <input
            type="text"
            placeholder="ZIP Code"
            value={formData.zipCode}
            onChange={(e) => updateField('zipCode', e.target.value)}
          />
          <button onClick={prevStep}>Back</button>
          <button onClick={handleSubmit}>Submit</button>
        </div>
      )}
    </div>
  )
}
```

### Example 3: Quiz App

```jsx
function Quiz() {
  const questions = [
    {
      question: 'What is React?',
      options: ['Library', 'Framework', 'Language', 'Database'],
      correct: 0
    },
    {
      question: 'What does JSX stand for?',
      options: ['Java Syntax Extension', 'JavaScript XML', 'JSON Extension', 'JavaScript Extra'],
      correct: 1
    },
    {
      question: 'Which hook manages state?',
      options: ['useEffect', 'useContext', 'useState', 'useRef'],
      correct: 2
    }
  ]

  const [currentQuestion, setCurrentQuestion] = useState(0)
  const [selectedAnswer, setSelectedAnswer] = useState(null)
  const [score, setScore] = useState(0)
  const [showResult, setShowResult] = useState(false)

  const handleAnswer = (index) => {
    setSelectedAnswer(index)

    if (index === questions[currentQuestion].correct) {
      setScore(score + 1)
    }

    setTimeout(() => {
      if (currentQuestion < questions.length - 1) {
        setCurrentQuestion(currentQuestion + 1)
        setSelectedAnswer(null)
      } else {
        setShowResult(true)
      }
    }, 1000)
  }

  const restart = () => {
    setCurrentQuestion(0)
    setSelectedAnswer(null)
    setScore(0)
    setShowResult(false)
  }

  if (showResult) {
    return (
      <div className="quiz-result">
        <h2>Quiz Complete!</h2>
        <p>Your score: {score} out of {questions.length}</p>
        <p>
          {score === questions.length
            ? 'Perfect! 🎉'
            : score >= questions.length / 2
            ? 'Good job! 👍'
            : 'Keep practicing! 💪'}
        </p>
        <button onClick={restart}>Try Again</button>
      </div>
    )
  }

  const question = questions[currentQuestion]

  return (
    <div className="quiz">
      <h2>Question {currentQuestion + 1} of {questions.length}</h2>
      <p className="question">{question.question}</p>

      <div className="options">
        {question.options.map((option, index) => (
          <button
            key={index}
            onClick={() => handleAnswer(index)}
            disabled={selectedAnswer !== null}
            className={
              selectedAnswer === index
                ? index === question.correct
                  ? 'correct'
                  : 'incorrect'
                : ''
            }
          >
            {option}
          </button>
        ))}
      </div>

      <p>Score: {score}</p>
    </div>
  )
}
```

## Exercises

### Exercise 1: Counter with History

Create a counter that keeps track of all previous values.

```jsx
function CounterWithHistory() {
  const [count, setCount] = useState(0)
  const [history, setHistory] = useState([0])

  const updateCount = (newCount) => {
    setCount(newCount)
    setHistory([...history, newCount])
  }

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => updateCount(count + 1)}>+</button>
      <button onClick={() => updateCount(count - 1)}>-</button>

      <h3>History:</h3>
      <p>{history.join(' → ')}</p>
    </div>
  )
}
```

### Exercise 2: Shopping Cart

Build a shopping cart with add/remove functionality.

### Exercise 3: Dark Mode Toggle

Create a theme switcher that persists across components.

### Exercise 4: Timer

Build a countdown timer with start, pause, and reset.

## Key Takeaways

1. **useState creates reactive state** that triggers re-renders
2. **Always use setter function** to update state
3. **State updates are asynchronous** - don't rely on immediate values
4. **Use functional updates** when new state depends on old state
5. **Never mutate state directly** - always create new copies
6. **Multiple useState calls** are perfectly fine
7. **State is local** to the component
8. **Each render has its own state** (closure)

## Common Mistakes

### ❌ Mistake 1: Mutating State Directly
```jsx
// Wrong
items.push(newItem)
setItems(items)

// Right
setItems([...items, newItem])
```

### ❌ Mistake 2: Using State Immediately After Setting
```jsx
// Wrong
setCount(count + 1)
console.log(count) // Still old value!

// Right
setCount(count + 1)
// Access count in next render
```

### ❌ Mistake 3: Missing Dependency in Functional Update
```jsx
// Risky
setCount(count + 1)

// Better
setCount(prevCount => prevCount + 1)
```

## Best Practices

1. **Keep state minimal** - derive what you can
2. **Group related state** into objects
3. **Use multiple useState** for unrelated data
4. **Name state variables descriptively**
5. **Initialize state properly**
6. **Use functional updates** for dependent updates
7. **Keep state as close as possible** to where it's used

## What's Next?

Now that you understand state, we'll learn about handling events!

**Next Lesson:** [Module 06: Handling Events](../06-events/README.md)

---

**Happy Coding! 🚀**
