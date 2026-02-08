# React Todo List - Learning React Basics

## Introduction

Welcome! In this workshop, we'll build a fully functional **Todo List application** to learn the fundamental concepts of React. By the end, you'll understand how to manage state, handle events, work with forms, and persist data.

## What You'll Learn

- **useState** - Managing component state
- **useEffect** - Handling side effects and localStorage
- **Component Composition** - Breaking UI into reusable pieces
- **Props** - Passing data between components
- **Event Handling** - Responding to user interactions
- **List Rendering** - Using `.map()` to render arrays
- **Conditional Rendering** - Showing/hiding elements
- **Forms** - Controlled components and form submission
- **Array Manipulation** - Adding, updating, and deleting items

## Prerequisites

This tutorial assumes you have already:
- Created a React app using Vite (`npm create vite@latest`)
- Installed dependencies (`npm install`)
- Started the dev server (`npm run dev`)

## Final App Features

Our Todo List will have:
- Display list of todos
- Add new todos
- Mark todos as complete/incomplete
- Delete todos
- Filter todos (All/Active/Completed)
- Persist todos to localStorage (survives page refresh)

---

# Part 1: Building the Todo App (Follow Along)

## Step 1: Set Up Initial State

First, let's clear out the default Vite code and set up our todos state.

**Open `src/App.jsx` and replace everything with:**

```javascript
import { useState } from 'react'
import './App.css'

function App() {
  // Initialize state with sample todos
  const [todos, setTodos] = useState([
    { id: 1, title: 'Learn React basics', completed: false },
    { id: 2, title: 'Build a todo app', completed: false },
    { id: 3, title: 'Master React hooks', completed: true }
  ])

  return (
    <div className="app">
      <h1>My Todo List</h1>
      <p>Total todos: {todos.length}</p>
    </div>
  )
}

export default App
```

**What's happening here?**
- `useState([...])` creates a state variable called `todos` with initial data
- Each todo object has: `id`, `title`, and `completed` status
- `setTodos` is the function we'll use to update our todos
- We display the total count to verify our state is working

**Check your browser** - you should see "Total todos: 3"

---

## Step 2: Display the Todo List

Now let's render our todos on the screen.

**Update your `App.jsx` return statement:**

```javascript
return (
  <div className="app">
    <h1>My Todo List</h1>
    
    <div className="todo-list">
      {todos.map((todo) => (
        <div key={todo.id} className="todo-item">
          <input 
            type="checkbox" 
            checked={todo.completed}
            readOnly
          />
          <span style={{ 
            textDecoration: todo.completed ? 'line-through' : 'none' 
          }}>
            {todo.title}
          </span>
        </div>
      ))}
    </div>
  </div>
)
```

**What's happening here?**
- `todos.map()` loops through each todo and returns JSX for it
- `key={todo.id}` is required by React to track each item (must be unique!)
- `checked={todo.completed}` makes the checkbox reflect the todo's status
- Inline style adds line-through for completed todos
- `readOnly` prevents checkbox interaction for now (we'll fix this next)

**Check your browser** - you should see your 3 todos listed!

---

## Step 3: Add Toggle Complete Functionality

Let's make the checkboxes work by allowing users to toggle todos complete/incomplete.

**Add this function in your `App` component (before the return):**

```javascript
const toggleTodo = (id) => {
  setTodos(todos.map(todo => 
    todo.id === id 
      ? { ...todo, completed: !todo.completed }
      : todo
  ))
}
```

**Update the checkbox in your JSX:**

```javascript
<input 
  type="checkbox" 
  checked={todo.completed}
  onChange={() => toggleTodo(todo.id)}
/>
```

**What's happening here?**
- `toggleTodo(id)` finds the todo with matching id
- `{ ...todo, completed: !todo.completed }` creates a **new** object with flipped completed status
- We must create a new array/object (immutability) - don't modify the original!
- `onChange` connects the checkbox to our function

**Check your browser** - click checkboxes, todos should toggle!

---

## Step 4: Add Delete Functionality

Let's add the ability to delete todos.

**Add this function in your `App` component:**

```javascript
const deleteTodo = (id) => {
  setTodos(todos.filter(todo => todo.id !== id))
}
```

**Update your todo item JSX:**

```javascript
<div key={todo.id} className="todo-item">
  <input 
    type="checkbox" 
    checked={todo.completed}
    onChange={() => toggleTodo(todo.id)}
  />
  <span style={{ 
    textDecoration: todo.completed ? 'line-through' : 'none' 
  }}>
    {todo.title}
  </span>
  <button onClick={() => deleteTodo(todo.id)}>Delete</button>
</div>
```

**What's happening here?**
- `filter()` creates a new array excluding the todo with matching id
- The delete button calls `deleteTodo` with the specific todo's id
- React re-renders automatically when state changes

**Check your browser** - delete buttons should work!

---

## Step 5: Create a Form to Add New Todos

Time to add new todos! We'll create a form with an input field.

**Add a new state for the input and the addTodo function:**

```javascript
function App() {
  const [todos, setTodos] = useState([...])
  const [inputValue, setInputValue] = useState('')  // Add this!

  // ... other functions ...

  const addTodo = (e) => {
    e.preventDefault()  // Prevent page refresh
    
    if (inputValue.trim() === '') return  // Don't add empty todos
    
    const newTodo = {
      id: Date.now(),  // Simple unique ID
      title: inputValue,
      completed: false
    }
    
    setTodos([...todos, newTodo])  // Add to end of array
    setInputValue('')  // Clear input
  }

  return (
    // JSX below...
  )
}
```

**Add the form to your JSX (before the todo list):**

```javascript
<form onSubmit={addTodo} className="todo-form">
  <input 
    type="text"
    value={inputValue}
    onChange={(e) => setInputValue(e.target.value)}
    placeholder="What needs to be done?"
  />
  <button type="submit">Add</button>
</form>
```

**What's happening here?**
- `inputValue` state tracks what user types
- `value={inputValue}` makes it a **controlled component** (React controls the input)
- `onChange` updates state as user types
- `onSubmit` triggers when user presses Enter or clicks Add
- `e.preventDefault()` stops page from refreshing
- `Date.now()` generates a simple unique ID
- `[...todos, newTodo]` creates new array with new todo at the end

**Check your browser** - add some todos!

---

## Step 6: Add Filtering (All/Active/Completed)

Let's add buttons to filter our todos.

**Add filter state and filtering logic:**

```javascript
function App() {
  const [todos, setTodos] = useState([...])
  const [inputValue, setInputValue] = useState('')
  const [filter, setFilter] = useState('all')  // Add this!

  // ... other functions ...

  // Add this computed value
  const filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed
    if (filter === 'completed') return todo.completed
    return true  // 'all' - show everything
  })

  return (
    // JSX below...
  )
}
```

**Add filter buttons before the todo list:**

```javascript
<div className="filter-buttons">
  <button 
    onClick={() => setFilter('all')}
    className={filter === 'all' ? 'active' : ''}
  >
    All
  </button>
  <button 
    onClick={() => setFilter('active')}
    className={filter === 'active' ? 'active' : ''}
  >
    Active
  </button>
  <button 
    onClick={() => setFilter('completed')}
    className={filter === 'completed' ? 'active' : ''}
  >
    Completed
  </button>
</div>
```

**Update the todo list to use filteredTodos:**

```javascript
<div className="todo-list">
  {filteredTodos.map((todo) => (
    // ... todo item JSX ...
  ))}
</div>
```

**What's happening here?**
- `filter` state tracks which button is active ('all', 'active', or 'completed')
- `filteredTodos` is a **computed value** - it's calculated from state, not stored in state
- `filter === 'all' ? 'active' : ''` adds CSS class to highlight active button
- We render `filteredTodos` instead of `todos`

**Check your browser** - filter buttons should work!

---

## Step 7: Persist Data with localStorage

Let's save todos to localStorage so they survive page refreshes.

**Add useEffect import and two effects:**

```javascript
import { useState, useEffect } from 'react'  // Update import

function App() {
  // Load todos from localStorage on mount
  const [todos, setTodos] = useState(() => {
    const saved = localStorage.getItem('todos')
    return saved ? JSON.parse(saved) : [
      { id: 1, title: 'Learn React basics', completed: false },
      { id: 2, title: 'Build a todo app', completed: false },
      { id: 3, title: 'Master React hooks', completed: true }
    ]
  })
  
  const [inputValue, setInputValue] = useState('')
  const [filter, setFilter] = useState('all')

  // Save todos to localStorage whenever they change
  useEffect(() => {
    localStorage.setItem('todos', JSON.stringify(todos))
  }, [todos])  // Dependency array - run when todos changes

  // ... rest of your code ...
}
```

**What's happening here?**
- `useState(() => {...})` - lazy initialization, only runs once on mount
- `localStorage.getItem('todos')` reads saved data
- `JSON.parse()` converts string back to array
- `useEffect(() => {...}, [todos])` runs whenever `todos` changes
- `JSON.stringify(todos)` converts array to string for storage
- **Dependency array `[todos]`** tells React when to re-run the effect

**Check your browser** - add/delete todos, refresh page - they persist!

---

## Step 8: Add Some Styling (Optional)

**Update `src/App.css` to make it look better:**

```css
.app {
  max-width: 600px;
  margin: 50px auto;
  padding: 20px;
  font-family: system-ui, -apple-system, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
}

.todo-form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.todo-form input {
  flex: 1;
  padding: 10px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 4px;
}

.todo-form button {
  padding: 10px 20px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.todo-form button:hover {
  background-color: #45a049;
}

.filter-buttons {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  justify-content: center;
}

.filter-buttons button {
  padding: 8px 16px;
  background-color: #f0f0f0;
  border: 2px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.filter-buttons button.active {
  background-color: #2196F3;
  color: white;
  border-color: #2196F3;
}

.todo-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 15px;
  background-color: #f9f9f9;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.todo-item input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.todo-item span {
  flex: 1;
  font-size: 16px;
}

.todo-item button {
  padding: 6px 12px;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.todo-item button:hover {
  background-color: #da190b;
}
```

---

# Congratulations!

You now have a fully functional todo app! Let's review what we built:

## Key Concepts Covered

1. **useState** - Managing todos, input, and filter state
2. **useEffect** - Saving to localStorage on changes
3. **Event Handling** - onClick, onChange, onSubmit
4. **List Rendering** - Using .map() with keys
5. **Conditional Rendering** - Filtering todos, styling
6. **Immutability** - Creating new arrays/objects instead of mutating
7. **Controlled Components** - Input value controlled by React state
8. **Computed Values** - filteredTodos derived from state

---

# Part 2: Your Turn! Mini Exercises

Now it's time to practice what you've learned! Complete these exercises to reinforce your understanding.

---

## Exercise 1: Clear Completed Button (Easy)

**Goal:** Add a button that removes all completed todos at once.

**Requirements:**
- Add a "Clear Completed" button (you can place it near the filter buttons)
- When clicked, remove all todos where `completed === true`
- Only show the button when there is at least one completed todo

**Hints:**
- Create a `clearCompleted` function that uses `.filter()`
- Use conditional rendering with `&&` to show/hide the button
- Check if any todos are completed: `todos.some(todo => todo.completed)`

**Bonus Challenge:** 
- Add a confirmation prompt before clearing
- Display count of completed todos on the button (e.g., "Clear Completed (3)")

---

## Exercise 2: Todo Statistics (Medium)

**Goal:** Display helpful statistics about your todos.

**Requirements:**
- Show the number of active (incomplete) todos
- Show the number of completed todos
- Display these stats in a nice format (e.g., "3 active tasks • 2 completed")
- Place the stats somewhere visible (above or below the todo list)

**Hints:**
- Use `.filter()` to count active todos: `todos.filter(todo => !todo.completed).length`
- Use `.filter()` to count completed todos: `todos.filter(todo => todo.completed).length`
- You can calculate these as variables before the return statement

**Bonus Challenge:**
- Change the color of the active count based on how many tasks are pending (e.g., red if > 5)
- Add a completion percentage (e.g., "67% complete")
- Show total tasks as well

---

## Exercise 3: Edit Todo Feature (Challenging)

**Goal:** Allow users to edit existing todo titles.

**Requirements:**
- Double-click on a todo title to enter "edit mode"
- Show an input field with the current title
- Press Enter to save the changes
- Press Escape to cancel editing without saving
- Update the todo title in state when saved

**Hints:**
- Add a new state: `const [editingId, setEditingId] = useState(null)`
- Add another state: `const [editText, setEditText] = useState('')`
- Use conditional rendering to show input when `editingId === todo.id`
- Create an `updateTodo` function similar to `toggleTodo`
- Handle `onDoubleClick` event on the todo title
- Handle `onKeyDown` event on the input to detect Enter/Escape

**Example updateTodo function structure:**
```javascript
const updateTodo = (id, newTitle) => {
  setTodos(todos.map(todo => 
    todo.id === id 
      ? { ...todo, title: newTitle }
      : todo
  ))
  setEditingId(null)  // Exit edit mode
}
```

**Bonus Challenge:**
- Use `useRef` to auto-focus the input field when entering edit mode
- Don't allow saving empty titles
- Add an "Edit" button as an alternative to double-click

---

## Stretch Goals (If You Finish Early)

Want to keep learning? Try these advanced features:

1. **Add Todo Priority** - Add low/medium/high priority with color coding
2. **Add Due Dates** - Use a date input and show overdue tasks differently
3. **Add Categories/Tags** - Group todos by category
4. **Drag and Drop** - Reorder todos by dragging
5. **Multiple Lists** - Create separate lists (Work, Personal, Shopping)
6. **Undo Delete** - Keep deleted todos in state and allow undo
7. **Search/Filter by Text** - Add a search input to filter todos by title

---

## Solutions

Solutions to the mini exercises can be found at the end of this document or in a separate file. Try to complete them on your own first!

<details>
<summary>Click to reveal Exercise 1 Solution</summary>

```javascript
// Add this function
const clearCompleted = () => {
  setTodos(todos.filter(todo => !todo.completed))
}

// Add this JSX (near filter buttons)
{todos.some(todo => todo.completed) && (
  <button onClick={clearCompleted} className="clear-completed">
    Clear Completed
  </button>
)}
```

</details>

<details>
<summary>Click to reveal Exercise 2 Solution</summary>

```javascript
// Add before return
const activeCount = todos.filter(todo => !todo.completed).length
const completedCount = todos.filter(todo => todo.completed).length

// Add this JSX
<div className="stats">
  <span>{activeCount} active tasks</span>
  <span> • </span>
  <span>{completedCount} completed</span>
</div>
```

</details>

<details>
<summary>Click to reveal Exercise 3 Solution</summary>

```javascript
// Add states
const [editingId, setEditingId] = useState(null)
const [editText, setEditText] = useState('')

// Add function
const updateTodo = (id, newTitle) => {
  if (newTitle.trim() === '') return
  setTodos(todos.map(todo => 
    todo.id === id ? { ...todo, title: newTitle } : todo
  ))
  setEditingId(null)
}

const handleEdit = (todo) => {
  setEditingId(todo.id)
  setEditText(todo.title)
}

// Update todo item span
{editingId === todo.id ? (
  <input
    type="text"
    value={editText}
    onChange={(e) => setEditText(e.target.value)}
    onKeyDown={(e) => {
      if (e.key === 'Enter') updateTodo(todo.id, editText)
      if (e.key === 'Escape') setEditingId(null)
    }}
    onBlur={() => updateTodo(todo.id, editText)}
    autoFocus
  />
) : (
  <span 
    style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}
    onDoubleClick={() => handleEdit(todo)}
  >
    {todo.title}
  </span>
)}
```

</details>

---

## Resources for Further Learning

- [React Official Documentation](https://react.dev/)
- [React Hooks Reference](https://react.dev/reference/react)
- [JavaScript Array Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)

---

