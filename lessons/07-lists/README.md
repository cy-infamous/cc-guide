# Module 07: Rendering Lists

## Learning Objectives

By the end of this lesson, you will be able to:
- Render arrays of data as lists in React
- Understand the importance of keys in lists
- Use the map() method effectively
- Filter and sort lists
- Handle empty states
- Render nested lists
- Build dynamic, interactive lists
- Optimize list rendering performance
- Follow best practices for list rendering

## Why Render Lists?

Most applications need to display collections of data:
- Todo items
- User profiles
- Product catalogs
- Blog posts
- Comments
- Navigation menus
- Search results

```mermaid
graph LR
    A[Array of Data] --> B[map Method]
    B --> C[JSX for Each Item]
    C --> D[Rendered List]
```

## The map() Method

The `map()` method transforms an array into a new array, making it perfect for converting data into JSX.

### Basic Syntax

```jsx
const numbers = [1, 2, 3, 4, 5]
const doubled = numbers.map(num => num * 2)
// Result: [2, 4, 6, 8, 10]
```

### In React

```jsx
function NumberList() {
  const numbers = [1, 2, 3, 4, 5]

  return (
    <ul>
      {numbers.map(number => (
        <li key={number}>{number}</li>
      ))}
    </ul>
  )
}
```

## Simple List Examples

### Example 1: List of Strings

```jsx
function FruitList() {
  const fruits = ['Apple', 'Banana', 'Orange', 'Mango', 'Grapes']

  return (
    <div>
      <h2>Fruits</h2>
      <ul>
        {fruits.map((fruit, index) => (
          <li key={index}>{fruit}</li>
        ))}
      </ul>
    </div>
  )
}
```

### Example 2: List of Numbers

```jsx
function ScoreList() {
  const scores = [95, 87, 92, 78, 89]

  return (
    <div>
      <h2>Test Scores</h2>
      <ul>
        {scores.map((score, index) => (
          <li key={index}>
            Test {index + 1}: {score}%
            {score >= 90 && ' 🌟'}
          </li>
        ))}
      </ul>
      <p>Average: {(scores.reduce((a, b) => a + b) / scores.length).toFixed(1)}%</p>
    </div>
  )
}
```

### Example 3: List of Objects

```jsx
function UserList() {
  const users = [
    { id: 1, name: 'Alice', email: 'alice@example.com', age: 28 },
    { id: 2, name: 'Bob', email: 'bob@example.com', age: 35 },
    { id: 3, name: 'Charlie', email: 'charlie@example.com', age: 24 }
  ]

  return (
    <div>
      <h2>Users</h2>
      <ul>
        {users.map(user => (
          <li key={user.id}>
            <strong>{user.name}</strong> ({user.age})
            <br />
            <a href={`mailto:${user.email}`}>{user.email}</a>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## Understanding Keys

Keys help React identify which items have changed, been added, or removed. They give elements a stable identity.

### Why Keys Matter

```mermaid
graph TD
    A[List Without Keys] --> B[React Can't Track Items]
    B --> C[Re-renders Entire List]
    C --> D[Poor Performance]
    C --> E[Lost Component State]

    F[List With Keys] --> G[React Tracks Each Item]
    G --> H[Updates Only Changed Items]
    H --> I[Better Performance]
    H --> J[Preserves Component State]
```

### Key Requirements

1. **Must be unique** among siblings
2. **Should be stable** (don't change between renders)
3. **Should be predictable** (not random)

### Good Keys vs Bad Keys

```jsx
// ❌ BAD: Using index (only okay if list never changes)
{items.map((item, index) => (
  <li key={index}>{item}</li>
))}

// ❌ BAD: Using random values (breaks React's reconciliation)
{items.map(item => (
  <li key={Math.random()}>{item}</li>
))}

// ✓ GOOD: Using unique ID from data
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}

// ✓ GOOD: Combining properties if no ID exists
{items.map(item => (
  <li key={`${item.name}-${item.email}`}>
    {item.name}
  </li>
))}
```

### When Index as Key is Okay

```jsx
// ✓ Acceptable: Static list that never changes
function Menu() {
  const menuItems = ['Home', 'About', 'Services', 'Contact']

  return (
    <nav>
      {menuItems.map((item, index) => (
        <a key={index} href={`/${item.toLowerCase()}`}>
          {item}
        </a>
      ))}
    </nav>
  )
}
```

## Filtering Lists

### Basic Filtering

```jsx
function FilteredList() {
  const [filter, setFilter] = useState('all')

  const todos = [
    { id: 1, text: 'Learn React', completed: true },
    { id: 2, text: 'Build a project', completed: false },
    { id: 3, text: 'Deploy app', completed: false }
  ]

  const filteredTodos = todos.filter(todo => {
    if (filter === 'completed') return todo.completed
    if (filter === 'active') return !todo.completed
    return true // 'all'
  })

  return (
    <div>
      <h2>Todo List</h2>

      <div className="filters">
        <button onClick={() => setFilter('all')}>
          All ({todos.length})
        </button>
        <button onClick={() => setFilter('active')}>
          Active ({todos.filter(t => !t.completed).length})
        </button>
        <button onClick={() => setFilter('completed')}>
          Completed ({todos.filter(t => t.completed).length})
        </button>
      </div>

      <ul>
        {filteredTodos.map(todo => (
          <li key={todo.id}>
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### Search Filtering

```jsx
function SearchableList() {
  const [searchTerm, setSearchTerm] = useState('')

  const products = [
    { id: 1, name: 'Laptop', category: 'Electronics', price: 999 },
    { id: 2, name: 'Phone', category: 'Electronics', price: 699 },
    { id: 3, name: 'Desk', category: 'Furniture', price: 299 },
    { id: 4, name: 'Chair', category: 'Furniture', price: 199 }
  ]

  const filteredProducts = products.filter(product =>
    product.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    product.category.toLowerCase().includes(searchTerm.toLowerCase())
  )

  return (
    <div>
      <h2>Products</h2>

      <input
        type="text"
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search products..."
      />

      {filteredProducts.length === 0 ? (
        <p>No products found</p>
      ) : (
        <ul>
          {filteredProducts.map(product => (
            <li key={product.id}>
              <strong>{product.name}</strong> - {product.category}
              <br />
              ${product.price}
            </li>
          ))}
        </ul>
      )}

      <p>Showing {filteredProducts.length} of {products.length} products</p>
    </div>
  )
}
```

## Sorting Lists

### Basic Sorting

```jsx
function SortableList() {
  const [sortBy, setSortBy] = useState('name')
  const [sortOrder, setSortOrder] = useState('asc')

  const items = [
    { id: 1, name: 'Banana', price: 2.99, rating: 4.5 },
    { id: 2, name: 'Apple', price: 1.99, rating: 4.8 },
    { id: 3, name: 'Orange', price: 3.49, rating: 4.2 },
    { id: 4, name: 'Mango', price: 4.99, rating: 4.9 }
  ]

  const sortedItems = [...items].sort((a, b) => {
    const aValue = a[sortBy]
    const bValue = b[sortBy]

    if (sortOrder === 'asc') {
      return aValue > bValue ? 1 : -1
    } else {
      return aValue < bValue ? 1 : -1
    }
  })

  return (
    <div>
      <h2>Fruits</h2>

      <div className="sorting-controls">
        <label>
          Sort by:
          <select value={sortBy} onChange={(e) => setSortBy(e.target.value)}>
            <option value="name">Name</option>
            <option value="price">Price</option>
            <option value="rating">Rating</option>
          </select>
        </label>

        <label>
          Order:
          <select value={sortOrder} onChange={(e) => setSortOrder(e.target.value)}>
            <option value="asc">Ascending</option>
            <option value="desc">Descending</option>
          </select>
        </label>
      </div>

      <ul>
        {sortedItems.map(item => (
          <li key={item.id}>
            {item.name} - ${item.price} ⭐ {item.rating}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## Dynamic Lists with State

### Adding and Removing Items

```jsx
function DynamicList() {
  const [items, setItems] = useState([
    { id: 1, text: 'Item 1' },
    { id: 2, text: 'Item 2' }
  ])
  const [inputValue, setInputValue] = useState('')

  // Add item
  const addItem = () => {
    if (inputValue.trim()) {
      const newItem = {
        id: Date.now(),
        text: inputValue
      }
      setItems([...items, newItem])
      setInputValue('')
    }
  }

  // Remove item
  const removeItem = (id) => {
    setItems(items.filter(item => item.id !== id))
  }

  // Update item
  const updateItem = (id, newText) => {
    setItems(items.map(item =>
      item.id === id ? { ...item, text: newText } : item
    ))
  }

  return (
    <div>
      <h2>Dynamic List</h2>

      <div>
        <input
          type="text"
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addItem()}
          placeholder="Add new item"
        />
        <button onClick={addItem}>Add</button>
      </div>

      <ul>
        {items.map(item => (
          <li key={item.id}>
            <span>{item.text}</span>
            <button onClick={() => removeItem(item.id)}>Delete</button>
          </li>
        ))}
      </ul>

      <p>Total items: {items.length}</p>
    </div>
  )
}
```

## Nested Lists

### Example: Categories with Items

```jsx
function NestedList() {
  const categories = [
    {
      id: 1,
      name: 'Fruits',
      items: ['Apple', 'Banana', 'Orange']
    },
    {
      id: 2,
      name: 'Vegetables',
      items: ['Carrot', 'Broccoli', 'Spinach']
    },
    {
      id: 3,
      name: 'Dairy',
      items: ['Milk', 'Cheese', 'Yogurt']
    }
  ]

  return (
    <div>
      <h2>Grocery List</h2>
      {categories.map(category => (
        <div key={category.id} className="category">
          <h3>{category.name}</h3>
          <ul>
            {category.items.map((item, index) => (
              <li key={index}>{item}</li>
            ))}
          </ul>
        </div>
      ))}
    </div>
  )
}
```

## Handling Empty States

### Empty List Message

```jsx
function ListWithEmptyState() {
  const [items, setItems] = useState([])

  return (
    <div>
      <h2>My List</h2>

      {items.length === 0 ? (
        <div className="empty-state">
          <p>No items yet</p>
          <button onClick={() => setItems([{ id: 1, text: 'First item' }])}>
            Add First Item
          </button>
        </div>
      ) : (
        <ul>
          {items.map(item => (
            <li key={item.id}>{item.text}</li>
          ))}
        </ul>
      )}
    </div>
  )
}
```

## Practical Examples

### Example 1: Task Manager

```jsx
function TaskManager() {
  const [tasks, setTasks] = useState([
    { id: 1, title: 'Learn React', priority: 'high', completed: false },
    { id: 2, title: 'Build project', priority: 'medium', completed: false },
    { id: 3, title: 'Deploy app', priority: 'low', completed: false }
  ])
  const [newTask, setNewTask] = useState('')
  const [filter, setFilter] = useState('all')
  const [sortBy, setSortBy] = useState('priority')

  const addTask = () => {
    if (newTask.trim()) {
      const task = {
        id: Date.now(),
        title: newTask,
        priority: 'medium',
        completed: false
      }
      setTasks([...tasks, task])
      setNewTask('')
    }
  }

  const toggleTask = (id) => {
    setTasks(tasks.map(task =>
      task.id === id ? { ...task, completed: !task.completed } : task
    ))
  }

  const deleteTask = (id) => {
    setTasks(tasks.filter(task => task.id !== id))
  }

  const changePriority = (id, priority) => {
    setTasks(tasks.map(task =>
      task.id === id ? { ...task, priority } : task
    ))
  }

  // Filter tasks
  const filteredTasks = tasks.filter(task => {
    if (filter === 'completed') return task.completed
    if (filter === 'active') return !task.completed
    return true
  })

  // Sort tasks
  const sortedTasks = [...filteredTasks].sort((a, b) => {
    if (sortBy === 'priority') {
      const priorityOrder = { high: 1, medium: 2, low: 3 }
      return priorityOrder[a.priority] - priorityOrder[b.priority]
    }
    return 0
  })

  const stats = {
    total: tasks.length,
    completed: tasks.filter(t => t.completed).length,
    active: tasks.filter(t => !t.completed).length,
    high: tasks.filter(t => t.priority === 'high').length
  }

  return (
    <div className="task-manager">
      <h2>Task Manager</h2>

      {/* Add Task */}
      <div className="add-task">
        <input
          type="text"
          value={newTask}
          onChange={(e) => setNewTask(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addTask()}
          placeholder="Add new task"
        />
        <button onClick={addTask}>Add</button>
      </div>

      {/* Stats */}
      <div className="stats">
        <span>Total: {stats.total}</span>
        <span>Active: {stats.active}</span>
        <span>Completed: {stats.completed}</span>
        <span>High Priority: {stats.high}</span>
      </div>

      {/* Filters */}
      <div className="filters">
        <button onClick={() => setFilter('all')}>All</button>
        <button onClick={() => setFilter('active')}>Active</button>
        <button onClick={() => setFilter('completed')}>Completed</button>
      </div>

      {/* Task List */}
      {sortedTasks.length === 0 ? (
        <p>No tasks to show</p>
      ) : (
        <ul className="task-list">
          {sortedTasks.map(task => (
            <li key={task.id} className={`task ${task.completed ? 'completed' : ''}`}>
              <input
                type="checkbox"
                checked={task.completed}
                onChange={() => toggleTask(task.id)}
              />

              <span className="task-title">{task.title}</span>

              <select
                value={task.priority}
                onChange={(e) => changePriority(task.id, e.target.value)}
                disabled={task.completed}
              >
                <option value="low">Low</option>
                <option value="medium">Medium</option>
                <option value="high">High</option>
              </select>

              <span className={`priority priority-${task.priority}`}>
                {task.priority}
              </span>

              <button onClick={() => deleteTask(task.id)}>Delete</button>
            </li>
          ))}
        </ul>
      )}
    </div>
  )
}
```

### Example 2: Contact List

```jsx
function ContactList() {
  const [contacts, setContacts] = useState([
    { id: 1, name: 'Alice Johnson', phone: '555-0001', email: 'alice@email.com', favorite: false },
    { id: 2, name: 'Bob Smith', phone: '555-0002', email: 'bob@email.com', favorite: true },
    { id: 3, name: 'Charlie Brown', phone: '555-0003', email: 'charlie@email.com', favorite: false }
  ])
  const [searchTerm, setSearchTerm] = useState('')
  const [showFavorites, setShowFavorites] = useState(false)

  const toggleFavorite = (id) => {
    setContacts(contacts.map(contact =>
      contact.id === id ? { ...contact, favorite: !contact.favorite } : contact
    ))
  }

  const deleteContact = (id) => {
    if (window.confirm('Delete this contact?')) {
      setContacts(contacts.filter(contact => contact.id !== id))
    }
  }

  // Filter contacts
  let filteredContacts = contacts.filter(contact =>
    contact.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    contact.phone.includes(searchTerm) ||
    contact.email.toLowerCase().includes(searchTerm.toLowerCase())
  )

  if (showFavorites) {
    filteredContacts = filteredContacts.filter(contact => contact.favorite)
  }

  // Sort by name
  filteredContacts.sort((a, b) => a.name.localeCompare(b.name))

  return (
    <div className="contact-list">
      <h2>Contacts ({contacts.length})</h2>

      {/* Search */}
      <input
        type="text"
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search contacts..."
      />

      {/* Filter */}
      <label>
        <input
          type="checkbox"
          checked={showFavorites}
          onChange={(e) => setShowFavorites(e.target.checked)}
        />
        Show favorites only
      </label>

      {/* Contacts */}
      {filteredContacts.length === 0 ? (
        <p>No contacts found</p>
      ) : (
        <div className="contacts">
          {filteredContacts.map(contact => (
            <div key={contact.id} className="contact-card">
              <button
                onClick={() => toggleFavorite(contact.id)}
                className="favorite-btn"
              >
                {contact.favorite ? '⭐' : '☆'}
              </button>

              <div className="contact-info">
                <h3>{contact.name}</h3>
                <p>📞 {contact.phone}</p>
                <p>📧 {contact.email}</p>
              </div>

              <button onClick={() => deleteContact(contact.id)}>
                Delete
              </button>
            </div>
          ))}
        </div>
      )}
    </div>
  )
}
```

### Example 3: Shopping Cart

```jsx
function ShoppingCart() {
  const [cart, setCart] = useState([
    { id: 1, name: 'Laptop', price: 999, quantity: 1 },
    { id: 2, name: 'Mouse', price: 29, quantity: 2 }
  ])

  const updateQuantity = (id, change) => {
    setCart(cart.map(item => {
      if (item.id === id) {
        const newQuantity = item.quantity + change
        return newQuantity > 0 ? { ...item, quantity: newQuantity } : item
      }
      return item
    }))
  }

  const removeItem = (id) => {
    setCart(cart.filter(item => item.id !== id))
  }

  const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0)

  return (
    <div className="shopping-cart">
      <h2>Shopping Cart</h2>

      {cart.length === 0 ? (
        <p>Your cart is empty</p>
      ) : (
        <>
          <table>
            <thead>
              <tr>
                <th>Product</th>
                <th>Price</th>
                <th>Quantity</th>
                <th>Subtotal</th>
                <th>Actions</th>
              </tr>
            </thead>
            <tbody>
              {cart.map(item => (
                <tr key={item.id}>
                  <td>{item.name}</td>
                  <td>${item.price}</td>
                  <td>
                    <button onClick={() => updateQuantity(item.id, -1)}>-</button>
                    <span>{item.quantity}</span>
                    <button onClick={() => updateQuantity(item.id, 1)}>+</button>
                  </td>
                  <td>${(item.price * item.quantity).toFixed(2)}</td>
                  <td>
                    <button onClick={() => removeItem(item.id)}>Remove</button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>

          <div className="cart-summary">
            <h3>Total: ${total.toFixed(2)}</h3>
            <button className="checkout-btn">Proceed to Checkout</button>
          </div>
        </>
      )}
    </div>
  )
}
```

## Exercises

### Exercise 1: Build a Comment Section

Create a comment section with:
- Add new comments
- Delete comments
- Like/unlike comments
- Sort by newest/oldest/most liked

### Exercise 2: Create a Product Filter

Build a product list with:
- Filter by category
- Filter by price range
- Sort by price, name, rating
- Search functionality

### Exercise 3: Build a Playlist

Create a music playlist with:
- Add/remove songs
- Reorder songs (move up/down)
- Mark songs as playing
- Show total duration

### Exercise 4: Create a Leaderboard

Build a leaderboard with:
- List of players and scores
- Sort by score
- Highlight top 3
- Add new scores
- Filter by team

## Key Takeaways

1. **Use map()** to transform arrays into JSX
2. **Always provide keys** for list items
3. **Keys should be unique** and stable
4. **Use item IDs** for keys when available
5. **Index as key** only for static lists
6. **Filter before mapping** for conditional rendering
7. **Sort creates new array** - use spread operator
8. **Handle empty states** gracefully
9. **Nested lists** need keys at each level
10. **Performance matters** for large lists

## Common Mistakes

### ❌ Mistake 1: Missing Keys
```jsx
// Wrong
{items.map(item => <li>{item}</li>)}

// Right
{items.map(item => <li key={item.id}>{item}</li>)}
```

### ❌ Mistake 2: Non-Unique Keys
```jsx
// Wrong - multiple items might have same value
{items.map(item => <li key={item.name}>{item.name}</li>)}

// Right - use unique ID
{items.map(item => <li key={item.id}>{item.name}</li>)}
```

### ❌ Mistake 3: Mutating State
```jsx
// Wrong
items.push(newItem)
setItems(items)

// Right
setItems([...items, newItem])
```

## Best Practices

1. **Extract list items** into separate components
2. **Use descriptive variable names** in map
3. **Provide meaningful keys**
4. **Handle empty arrays** explicitly
5. **Filter and sort efficiently**
6. **Avoid inline functions** for performance-critical lists
7. **Use React.memo** for expensive list items (covered later)
8. **Paginate or virtualize** very large lists

## Performance Tips

For lists with thousands of items, consider:
- **Pagination**: Show items in pages
- **Infinite scroll**: Load more as user scrolls
- **Virtualization**: Only render visible items (react-window, react-virtualized)
- **Memoization**: Prevent unnecessary re-renders

## What's Next?

Congratulations! You've completed the fundamentals of React. Next, we'll learn about passing data between components with props!

**Next Lesson:** [Module 08: Props and Component Communication](../08-props/README.md)

---

**Happy Coding! 📋**
