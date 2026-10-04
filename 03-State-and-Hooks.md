# 1. useState: local state

# 2. useEffect: side effects, dependency array, cleanup

# 3. useRef: DOM references and mutable values

# 4. useContext: share data without prop drilling

# 5. useReducer: more complex states

# 6. useMemo and useCallback: optimization

# 7. Custom hooks: extract and reuse logic

# 8. Hooks Rules

---

.\
.\
.\
.\
.

---

# 1. useState: local state

**State** is data that a component remembers between renders and that, when changed, makes React re-render the component. `useState` is the hook that gives a function component this memory.

> **UI = f(state)**: you change the state, and React updates the screen.

---

## 1. Why Regular Variables Don't Work

```jsx
function Counter() {
  let count = 0;

  function handleClick() {
    count = count + 1;
    console.log(count);   // logs 1, 2, 3... but the screen never changes
  }

  return <button onClick={handleClick}>Clicked {count} times</button>;
}
```

Two problems:

1. **Local variables don't persist.** Every time the component function runs (renders), `count` starts again from `0`.
2. **Changing a variable doesn't trigger a re-render.** React has no idea anything changed.

`useState` solves both: it **keeps the value** between renders and **triggers a re-render** when you update it.

---

## 2. Basic Syntax

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```

Breaking down `const [count, setCount] = useState(0);`:

| Part | Meaning |
|---|---|
| `useState(0)` | Declares state with an **initial value** of `0` |
| `count` | The **current value** of the state |
| `setCount` | The **setter function** that updates it and triggers a re-render |
| `[ , ]` | **Array destructuring**. `useState` returns a two-item array |

**Naming convention:** `[thing, setThing]`, like `[user, setUser]`, `[isOpen, setIsOpen]`, `[todos, setTodos]`.

---

## 3. How It Works: The Render Cycle

1. **First render:** React runs your component. `useState(0)` returns `[0, setCount]`.
2. **User clicks:** the handler calls `setCount(1)`.
3. **React schedules a re-render** with the new value.
4. **Re-render:** React runs your component again. This time `useState(0)` returns `[1, setCount]`. The `0` is ignored because React already has stored state for this component.
5. **React updates the DOM** with the differences.

```
Render (count = 0) → click → setCount(1) → Render (count = 1) → update screen
```

The initial value is only used on the **first** render.

### Rules and key facts
- State belongs to the **component instance**. Two `<Counter />` components each have their **own independent** `count`.
- State is **private**: a parent can't read it unless the child tells it, or the state is moved up.
- State is lost when the component is **removed from the screen** (unmounted).

---

## 4. State as a Snapshot

This is the most important mental model. **Each render has its own fixed snapshot of state.** Inside a render, `count` never changes, no matter what you do.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    console.log(count);   // still 0! (the snapshot of this render)
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

`setCount` doesn't change the variable `count` in the running function. It tells React to **render again** with a new value. The new `count` only exists in the *next* render.

### The "add 3" surprise

```jsx
function handleClick() {
  setCount(count + 1);   // setCount(0 + 1)
  setCount(count + 1);   // setCount(0 + 1)
  setCount(count + 1);   // setCount(0 + 1)
}
// Result: count becomes 1, not 3
```

All three calls used the same snapshot (`count` is `0` in this render).

### The fix: updater functions

Pass a **function** that receives the latest pending value:

```jsx
function handleClick() {
  setCount(prev => prev + 1);   // 0 → 1
  setCount(prev => prev + 1);   // 1 → 2
  setCount(prev => prev + 1);   // 2 → 3
}
// Result: count becomes 3
```

**When to use the updater form:**
- When the new value **depends on the previous value**, especially with multiple updates in a row
- When updating inside **async code, timers, or intervals** where `count` may be stale

```jsx
// Common patterns
setCount(prev => prev + 1);
setOpen(prev => !prev);
setItems(prev => [...prev, newItem]);
```

For simple cases like `setCount(count + 1)` in a single click handler, both work fine.

### Batching
React **batches** multiple state updates in the same event into **one re-render**. This is automatic and efficient (including inside timeouts and promises in React 18+).

```jsx
function handleClick() {
  setName("Ana");
  setAge(30);
  setLoggedIn(true);
}
// One re-render, not three
```

---

## 5. Initial State

### Any type of value

```jsx
const [name, setName] = useState("");                 // string
const [age, setAge] = useState(0);                    // number
const [isOpen, setIsOpen] = useState(false);          // boolean
const [user, setUser] = useState(null);               // null (no user yet)
const [items, setItems] = useState([]);               // array
const [form, setForm] = useState({ name: "", email: "" });  // object
```

### Initial value from props

```jsx
function Counter({ initialCount = 0 }) {
  const [count, setCount] = useState(initialCount);
}
```

Note that the prop is only used **once**. If `initialCount` changes later, the state does **not** update. This is why copying props into state is usually a mistake (more below).

### Lazy initialization

If the initial value is **expensive to compute**, pass a **function**:

```jsx
// Runs getInitialTodos() on EVERY render (result ignored after the first)
const [todos, setTodos] = useState(getInitialTodos());

// Runs it only once, on the first render
const [todos, setTodos] = useState(() => getInitialTodos());

// Practical example: reading from localStorage
const [theme, setTheme] = useState(() => {
  return localStorage.getItem("theme") ?? "light";
});
```

Pass the **function itself** (`() => ...` or `getInitialTodos`), not its result.

---

## 6. State Types and Patterns

### Numbers and booleans

```jsx
const [count, setCount] = useState(0);
setCount(count + 1);
setCount(prev => prev - 1);
setCount(0);

const [isOpen, setIsOpen] = useState(false);
setIsOpen(true);
setIsOpen(prev => !prev);   // toggle
```

### Strings (inputs)

```jsx
const [name, setName] = useState("");
<input value={name} onChange={e => setName(e.target.value)} />
```

### `null` for "nothing yet"

```jsx
const [user, setUser] = useState(null);

if (!user) return <p>Please log in</p>;
return <p>{user.name}</p>;
```

---

## 7. Updating Objects (Immutability)

**Rule: never mutate state. Always create a new object or array.**

React decides whether to re-render by comparing the **old and new values**. If you mutate an object, the reference stays the same, so React thinks nothing changed.

```jsx
const [user, setUser] = useState({ name: "Ana", age: 25 });

// Wrong: mutation
user.age = 26;
setUser(user);        // same reference, no re-render

// Right: new object with spread
setUser({ ...user, age: 26 });
```

`{ ...user, age: 26 }` copies all existing properties and **overrides** `age`.

### Nested objects

Each level you change must be copied:

```jsx
const [person, setPerson] = useState({
  name: "Ana",
  address: { city: "São Paulo", zip: "01000" },
});

setPerson({
  ...person,
  address: {
    ...person.address,
    city: "Rio de Janeiro",
  },
});
```

If nesting gets deep and painful, consider **flattening** the state, using **`useReducer`**, or a library like **Immer** (`use-immer`) that lets you write "mutating" code safely.

### Updating one field from an input

```jsx
function handleChange(e) {
  setForm({ ...form, [e.target.name]: e.target.value });
}

// Safer with updater function:
setForm(prev => ({ ...prev, [e.target.name]: e.target.value }));
```

Careful with a React pitfall: if you use the updater form and read `e.target` inside it, extract the values **first** (`const { name, value } = e.target;`) so you don't rely on the event object later.

---

## 8. Updating Arrays (Immutability)

| Action | Avoid (mutates) | Use (returns new array) |
|---|---|---|
| Add | `push`, `unshift` | `[...arr, item]`, `[item, ...arr]` |
| Remove | `pop`, `shift`, `splice` | `filter` |
| Replace/Update | `arr[i] = x` | `map` |
| Sort / reverse | `sort`, `reverse` | Copy first: `[...arr].sort()` or `toSorted()` / `toReversed()` |

```jsx
const [todos, setTodos] = useState([]);

// Add
setTodos([...todos, { id: crypto.randomUUID(), text: "Learn React", done: false }]);

// Remove
setTodos(todos.filter(t => t.id !== id));

// Update one item
setTodos(todos.map(t => (t.id === id ? { ...t, done: !t.done } : t)));

// Insert at a specific position
setTodos([...todos.slice(0, 2), newTodo, ...todos.slice(2)]);

// Clear
setTodos([]);
```

Remember: even `{ ...t, done: true }` creates a **new object** for the changed item, and `map` returns a **new array**. Both are needed.

---

## 9. Multiple State Variables

You can call `useState` as many times as you need:

```jsx
function Form() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);
}
```

### One state variable or many?

**Separate variables** when values are **unrelated** and updated independently (`isOpen`, `searchText`).

**One object** when values **change together** or describe one thing (`form`, `position: { x, y }`).

```jsx
// These always change together: group them
const [position, setPosition] = useState({ x: 0, y: 0 });
```

Note that, unlike old class components, `setState` here **replaces** the value instead of merging, so with objects you must spread the old fields yourself.

---

## 10. Principles for Structuring State

### 1. Keep the minimum state; **derive** the rest

If a value can be computed from existing state or props, **don't store it in state**:

```jsx
// Redundant state: easy to get out of sync
const [items, setItems] = useState([]);
const [count, setCount] = useState(0);        // count is just items.length
const [filtered, setFiltered] = useState([]); // computed from items + search

// Derived during render
const [items, setItems] = useState([]);
const [search, setSearch] = useState("");

const count = items.length;
const filtered = items.filter(i => i.name.includes(search));
```

This is one of the most valuable habits in React.

### 2. Don't duplicate state

```jsx
// Selected item copied: when the item is edited, `selected` is stale
const [items, setItems] = useState(initialItems);
const [selected, setSelected] = useState(items[0]);

// Store only the id
const [selectedId, setSelectedId] = useState(items[0].id);
const selected = items.find(i => i.id === selectedId);
```

### 3. Don't copy props into state (usually)

```jsx
// Won't update when props.name changes
function Greeting({ name }) {
  const [currentName, setCurrentName] = useState(name);
}

// Use the prop directly
function Greeting({ name }) {
  return <h1>{name}</h1>;
}
```

The exception: the prop is explicitly an **initial value** (name it `initialX` or `defaultX`).

### 4. Avoid contradictory state

```jsx
// Possible impossible combos (isLoading and isError both true?)
const [isLoading, setIsLoading] = useState(false);
const [isError, setIsError] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);

// One status that can only be one thing at a time
const [status, setStatus] = useState("idle");  // "idle" | "loading" | "error" | "success"
```

### 5. Avoid deeply nested state
Flat structures are far easier to update. Normalize data when needed (store items by id).

### 6. Put state where it's needed

Keep state in the **lowest component** that needs it. If two siblings need the same state, **lift it up** to their closest common parent.

---

## 11. Lifting State Up

When two components need to share or sync state, move it to their **common parent** and pass it down via props.

```jsx
function Parent() {
  const [query, setQuery] = useState("");

  return (
    <>
      <SearchBar query={query} onQueryChange={setQuery} />
      <ResultsList query={query} />
    </>
  );
}

function SearchBar({ query, onQueryChange }) {
  return (
    <input value={query} onChange={e => onQueryChange(e.target.value)} />
  );
}

function ResultsList({ query }) {
  // filters results using the shared query
}
```

The state has **one owner** (the parent). Children read it through props and request changes by calling functions. If lifting gets too far (many levels of prop drilling), you'll use **Context** or a state library later.

---

## 12. State Is Isolated and Tied to Position

Each rendered instance has its own state:

```jsx
<Counter />
<Counter />   {/* a separate counter, separate state */}
```

React tracks state by **position in the tree**:
- Same component in the same position across renders → state is **preserved**
- Component removed or replaced by a different type → state is **destroyed**
- Different `key` → treated as a **new instance** → state **resets**

```jsx
<Form key={userId} />   // switching user resets the form's state
```

---

## 13. Rules of Hooks

`useState` is a hook, so the **Rules of Hooks** apply:

1. **Only call hooks at the top level** of a component, not inside `if`, loops, nested functions, or after an early `return`
2. **Only call hooks from React function components** (or custom hooks)

```jsx
function Bad({ show }) {
  if (show) {
    const [x, setX] = useState(0);   // conditional hook: breaks React
  }
}
```

React identifies each `useState` by the **order** it's called, so that order must be identical on every render. The ESLint plugin `eslint-plugin-react-hooks` (included in Vite templates) catches these mistakes.

---

## 14. Common Patterns

### Toggle
```jsx
const [isOpen, setIsOpen] = useState(false);
<button onClick={() => setIsOpen(prev => !prev)}>Toggle</button>
{isOpen && <Menu />}
```

### Controlled input
```jsx
const [text, setText] = useState("");
<input value={text} onChange={e => setText(e.target.value)} />
```

### Loading / error / data
```jsx
const [data, setData] = useState(null);
const [isLoading, setIsLoading] = useState(true);
const [error, setError] = useState(null);
```

### Tabs / selected item
```jsx
const [activeTab, setActiveTab] = useState("profile");
```

### Reset to initial state
```jsx
const initialForm = { name: "", email: "" };
const [form, setForm] = useState(initialForm);
function reset() { setForm(initialForm); }
```

### Counter with limits
```jsx
setCount(prev => Math.min(prev + 1, 10));
setCount(prev => Math.max(prev - 1, 0));
```

---

## 15. Complete Example

```jsx
import { useState } from "react";

function ShoppingCart() {
  const [items, setItems] = useState([]);
  const [name, setName] = useState("");
  const [price, setPrice] = useState("");

  // Derived values: not stored in state
  const total = items.reduce((sum, item) => sum + item.price * item.qty, 0);
  const itemCount = items.reduce((sum, item) => sum + item.qty, 0);

  function handleAdd(e) {
    e.preventDefault();
    if (!name.trim() || !price) return;

    setItems(prev => [
      ...prev,
      { id: crypto.randomUUID(), name: name.trim(), price: Number(price), qty: 1 },
    ]);
    setName("");
    setPrice("");
  }

  function changeQty(id, amount) {
    setItems(prev =>
      prev
        .map(item => (item.id === id ? { ...item, qty: item.qty + amount } : item))
        .filter(item => item.qty > 0)    // remove when quantity hits 0
    );
  }

  function remove(id) {
    setItems(prev => prev.filter(item => item.id !== id));
  }

  return (
    <div>
      <form onSubmit={handleAdd}>
        <input
          placeholder="Item name"
          value={name}
          onChange={e => setName(e.target.value)}
        />
        <input
          type="number"
          placeholder="Price"
          value={price}
          onChange={e => setPrice(e.target.value)}
        />
        <button type="submit">Add</button>
      </form>

      {items.length === 0 ? (
        <p>Your cart is empty.</p>
      ) : (
        <ul>
          {items.map(item => (
            <li key={item.id}>
              {item.name} — ${item.price} × {item.qty}
              <button onClick={() => changeQty(item.id, -1)}>-</button>
              <button onClick={() => changeQty(item.id, 1)}>+</button>
              <button onClick={() => remove(item.id)}>Remove</button>
            </li>
          ))}
        </ul>
      )}

      <p>{itemCount} items · Total: ${total.toFixed(2)}</p>
    </div>
  );
}
```

This example shows multiple state variables, immutable array updates, updater functions, derived values (`total`, `itemCount`), and controlled inputs, all in one component.

---

## 16. How `useState` Relates to Other Hooks

- **`useEffect`**: run side effects *after* state changes (next topic)
- **`useReducer`**: better for complex state with many related updates
- **`useRef`**: stores a value that persists but **doesn't trigger re-renders**
- **`useContext`**: shares state across many components without passing props
- **Libraries** (Zustand, Redux Toolkit, TanStack Query): global state and server state

**`useState` vs. `useRef`:** if changing the value should update the screen, use state. If it shouldn't (a timer id, a previous value), use a ref.


# 2. useEffect: side effects, dependency array, cleanup


`useEffect` lets a component **synchronize with something outside React**: a server, the browser, a timer, a third-party library. It runs code **after** React has rendered and updated the screen.

> Mental model: rendering describes the UI. Effects keep the outside world **in sync** with what was rendered.

---

## 1. What Is a Side Effect?

Rendering must be **pure**: given the same props and state, a component returns the same JSX and changes nothing else. A **side effect** is anything that reaches outside that pure calculation:

- Fetching data from an API
- Setting up a timer (`setInterval`) or a subscription (WebSocket)
- Adding a global event listener (`window.addEventListener`)
- Changing the document title
- Reading/writing `localStorage`
- Controlling a non-React widget (a map, a chart, a video player)

```jsx
function Bad() {
  document.title = "Hello";   // side effect during render: not allowed
  return <h1>Hi</h1>;
}
```

You put these in either **event handlers** or **`useEffect`**.

### Event handler or effect?

| Question | Where it goes |
|---|---|
| Caused by a **specific user action** (click, submit)? | **Event handler** |
| Needed because the component **is on screen** or some value changed? | **`useEffect`** |

Example: sending a form is a handler. Loading a user's profile because the page appeared is an effect.

---

## 2. Basic Syntax

```jsx
import { useEffect } from "react";

function Page() {
  useEffect(() => {
    document.title = "My Page";   // runs after render
  });

  return <h1>Hello</h1>;
}
```

```jsx
useEffect(setup, dependencies?)
```

| Argument | Meaning |
|---|---|
| `setup` | A function containing the effect code. It can **return a cleanup function** |
| `dependencies` | Optional array of values that control **when** the effect re-runs |

**When does it run?** After React renders and the browser paints (so it doesn't block the screen from updating).

---

## 3. The Dependency Array

The second argument decides **when the effect runs**.

### Three forms

```jsx
// 1. No array: runs after EVERY render
useEffect(() => {
  console.log("every render");
});

// 2. Empty array: runs once, after the FIRST render (on mount)
useEffect(() => {
  console.log("only on mount");
}, []);

// 3. With values: runs on mount AND whenever any listed value changes
useEffect(() => {
  console.log("userId changed:", userId);
}, [userId]);
```

### How React compares dependencies
React compares each value with its previous one using `Object.is` (like `===`):
- **Primitives** (strings, numbers, booleans) compare by value
- **Objects, arrays, and functions** compare by **reference**, and a new object created each render counts as "changed"

```jsx
function Bad({ id }) {
  const options = { id };            // new object every render

  useEffect(() => {
    fetchData(options);
  }, [options]);                     // runs after every render
}
```

Fix: depend on the primitive values (`[id]`), move the object inside the effect, or move it outside the component if it's constant.

### The golden rule: dependencies describe what the effect uses

**Every reactive value used inside the effect must be in the array.** Reactive values are props, state, and anything computed from them in the component body.

```jsx
function Results({ query }) {
  const [page, setPage] = useState(1);

  useEffect(() => {
    fetchResults(query, page);
  }, [query, page]);                 // both are used, so both are listed
}
```

You don't "choose" dependencies. The code tells you what they are. If you lie to React (leaving out a value), you get **stale values** and subtle bugs. The `react-hooks/exhaustive-deps` ESLint rule, included in Vite's React template, warns you. **Don't silence it**: fix the code instead.

What does **not** need to be a dependency:
- State **setters** (`setCount`), which are stable
- Refs (`useRef`) objects
- Values defined **outside** the component (constants, imports)
- Values defined **inside** the effect

---

## 4. Cleanup Functions

If the effect sets something up, it should be able to **undo it**. Return a function:

```jsx
useEffect(() => {
  // setup
  const id = setInterval(() => console.log("tick"), 1000);

  // cleanup
  return () => clearInterval(id);
}, []);
```

### When does cleanup run?

1. **Before the effect runs again** (because a dependency changed), using the values from the *previous* render
2. **When the component unmounts** (leaves the screen)

```
Mount          → setup runs
Dependency changes → cleanup (old) → setup (new)
Dependency changes → cleanup (old) → setup (new)
Unmount        → cleanup runs
```

### Why cleanup matters

Without it you get **memory leaks**, duplicated listeners, timers that keep running, and updates to components that no longer exist.

```jsx
// Event listener
useEffect(() => {
  function handleResize() {
    setWidth(window.innerWidth);
  }
  window.addEventListener("resize", handleResize);
  return () => window.removeEventListener("resize", handleResize);
}, []);

// WebSocket
useEffect(() => {
  const socket = new WebSocket(`wss://example.com/chat/${roomId}`);
  socket.onmessage = e => setMessages(prev => [...prev, e.data]);
  return () => socket.close();
}, [roomId]);   // switching rooms closes the old connection and opens a new one
```

Rule of thumb: **every `addEventListener`, `setInterval`, `setTimeout`, subscription, or connection needs a matching cleanup.**

---

## 5. Fetching Data

```jsx
import { useState, useEffect } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUser() {
      try {
        setLoading(true);
        setError(null);

        const res = await fetch(`https://api.example.com/users/${userId}`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);

        setUser(await res.json());
      } catch (err) {
        if (err.name !== "AbortError") setError(err.message);
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    }

    loadUser();

    return () => controller.abort();   // cancel the request on cleanup
  }, [userId]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  return <h1>{user.name}</h1>;
}
```

Key points:
- **The effect function can't be `async`** itself (it must return nothing or a cleanup function, not a promise). Define an async function inside and call it.
- `userId` is in the dependencies, so the data reloads whenever it changes.
- **`AbortController`** cancels the request on cleanup.

### Race conditions

Without cleanup, this can happen: you switch from user 1 to user 2 quickly, request 2 finishes first, and then request 1 finishes **late** and overwrites the screen with the wrong user.

A simpler alternative to `AbortController` is an "ignore" flag:

```jsx
useEffect(() => {
  let ignore = false;

  async function load() {
    const res = await fetch(`/api/users/${userId}`);
    const data = await res.json();
    if (!ignore) setUser(data);   // ignore results from outdated effects
  }
  load();

  return () => { ignore = true; };
}, [userId]);
```

**In real projects:** data fetching with raw `useEffect` is verbose and easy to get wrong (caching, retries, deduplication, race conditions). Libraries like **TanStack Query**, **SWR**, or framework loaders handle it much better. Learn the effect version to understand the mechanics, then use a library.

---

## 6. Common Use Cases

### Document title
```jsx
useEffect(() => {
  document.title = `${count} new messages`;
}, [count]);
```

### Save to `localStorage`
```jsx
useEffect(() => {
  localStorage.setItem("theme", theme);
}, [theme]);
```

### Timer
```jsx
function Clock() {
  const [time, setTime] = useState(new Date());

  useEffect(() => {
    const id = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(id);
  }, []);

  return <p>{time.toLocaleTimeString()}</p>;
}
```

### Debounced search
```jsx
useEffect(() => {
  const timeout = setTimeout(() => {
    search(query);
  }, 500);

  return () => clearTimeout(timeout);   // typing again cancels the previous timer
}, [query]);
```

### Keyboard shortcut
```jsx
useEffect(() => {
  function onKeyDown(e) {
    if (e.key === "Escape") onClose();
  }
  document.addEventListener("keydown", onKeyDown);
  return () => document.removeEventListener("keydown", onKeyDown);
}, [onClose]);
```

### Focus an input on mount (with `useRef`)
```jsx
const inputRef = useRef(null);
useEffect(() => {
  inputRef.current.focus();
}, []);
```

---

## 7. Stale Values and the Updater Function

A classic bug: an interval that reads an old `count`.

```jsx
// Bug: count is always 0 inside the interval
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1);        // closure captured count = 0
  }, 1000);
  return () => clearInterval(id);
}, []);                          // lint warns: missing dependency "count"
```

Fix 1: use the **updater function** so the effect doesn't need `count`:

```jsx
useEffect(() => {
  const id = setInterval(() => {
    setCount(prev => prev + 1);
  }, 1000);
  return () => clearInterval(id);
}, []);   // correct: no reactive values used
```

Fix 2: add `count` to dependencies (the interval is recreated every second, which works but is wasteful here).

Each render has its own snapshot of props and state, and the effect from that render sees **that** snapshot. This is why the dependency array matters.

---

## 8. React StrictMode: Why Effects Run Twice in Development

In development, React's `<StrictMode>` (included in the Vite template) **mounts, unmounts, and re-mounts** each component once to check that your effects clean up properly.

```
setup → cleanup → setup      (development only)
```

So `console.log` inside an effect appears **twice** on mount. This is intentional. In production, it runs once.

How to react to this:
- **Don't remove StrictMode** or add hacks to avoid the double run
- If it breaks your app (duplicate requests, double subscriptions), it means your **cleanup is missing or wrong**. Fix the cleanup, and the effect works correctly under any number of re-runs.
- A fetch that runs twice in dev is fine. Abort or ignore the first response.

---

## 9. You Might Not Need an Effect

Effects are an **escape hatch**, and beginners overuse them. In many cases there's a simpler way.

### Don't use an effect to derive data from props/state

```jsx
// Unnecessary effect + extra state + extra render
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(firstName + " " + lastName);
}, [firstName, lastName]);

// Just compute it during render
const fullName = firstName + " " + lastName;
```

```jsx
// Filtered list in state
useEffect(() => {
  setVisible(items.filter(i => i.active));
}, [items]);

// Derived during render (use useMemo only if it's genuinely expensive)
const visible = items.filter(i => i.active);
```

### Don't use an effect to handle user events

```jsx
// Reacting to a click via state + effect
useEffect(() => {
  if (submitted) sendToServer(form);
}, [submitted]);

// Do it directly in the handler
function handleSubmit(e) {
  e.preventDefault();
  sendToServer(form);
}
```

### Don't use an effect to reset state when a prop changes

```jsx
// Effect to reset
useEffect(() => { setComment(""); }, [userId]);

// Use a key: React resets the component for you
<Profile key={userId} userId={userId} />
```

### Don't use an effect to notify the parent

```jsx
// Effect chain
useEffect(() => { onChange(value); }, [value]);

// Call onChange in the same handler that changed the value
function handleChange(e) {
  setValue(e.target.value);
  onChange(e.target.value);
}
```

### Don't chain effects that set state to trigger other effects
This causes extra renders and tangled logic. Calculate everything you can during rendering or in the handler.

**Good reasons to use an effect:**
- Synchronizing with an **external system** (network, browser APIs, subscriptions, third-party widgets, timers)
- Data fetching (when not using a library)
- Analytics that should fire because a screen was **displayed**

# 3. useRef: DOM references and mutable values


`useRef` gives you a **box that holds a value across renders without causing a re-render when it changes**. It has two main uses:

1. **Referencing a DOM element** (focus an input, scroll to something, measure size)
2. **Storing a mutable value** that React doesn't need to display (timer ids, previous values, flags)

> **State** is memory that triggers re-renders. A **ref** is memory that doesn't.

---

## 1. Basic Syntax

```jsx
import { useRef } from "react";

const ref = useRef(initialValue);
```

`useRef` returns a plain object with a single property:

```javascript
{ current: initialValue }
```

```jsx
const countRef = useRef(0);

console.log(countRef.current);  // 0
countRef.current = 5;           // change it freely
console.log(countRef.current);  // 5
```

Key facts:
- The **same object** is returned on every render, so the value persists
- You can **read and write `.current`** at any time
- Changing `.current` does **not** trigger a re-render
- Unlike a regular variable, it **isn't reset** when the component re-renders

---

## 2. Ref vs. State vs. Regular Variable

| | `useState` | `useRef` | Regular variable |
|---|---|---|---|
| Persists between renders | Yes | Yes | **No** (reset each render) |
| Changing it re-renders | **Yes** | **No** | No |
| Mutable directly | No (use setter) | **Yes** (`.current = x`) | Yes |
| Use for | Data shown on screen | Data **not** shown on screen | Temporary calculations |

```jsx
function Demo() {
  const [stateCount, setStateCount] = useState(0);
  const refCount = useRef(0);
  let plainCount = 0;

  function handleClick() {
    setStateCount(stateCount + 1);   // re-renders, screen updates
    refCount.current += 1;           // persists, no re-render
    plainCount += 1;                 // lost on the next render
  }
}
```

**Decision rule:** if the value affects what the user **sees**, use state. If it's just something React needs to **remember** behind the scenes, use a ref.

---

## 3. Use Case 1: Accessing DOM Elements

Attach a ref to a JSX element with the `ref` attribute. After React creates the DOM node, it sets `ref.current` to that node.

```jsx
function SearchBox() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={handleClick}>Focus the input</button>
    </>
  );
}
```

Flow:
1. First render: `inputRef.current` is `null` (the DOM node doesn't exist yet)
2. React creates the `<input>` and sets `inputRef.current` to it
3. In event handlers and effects, you can safely use `inputRef.current`
4. When the element is removed, React sets `current` back to `null`

### Common DOM operations

```jsx
// Focus
inputRef.current.focus();

// Select text
inputRef.current.select();

// Scroll an element into view
sectionRef.current.scrollIntoView({ behavior: "smooth" });

// Measure size and position
const { width, height } = boxRef.current.getBoundingClientRect();

// Play and pause media
videoRef.current.play();
videoRef.current.pause();

// Read an uncontrolled input's value
const value = inputRef.current.value;
```

### Focus on mount

```jsx
function LoginForm() {
  const emailRef = useRef(null);

  useEffect(() => {
    emailRef.current.focus();
  }, []);

  return <input ref={emailRef} type="email" />;
}
```

(For this specific case, the HTML `autoFocus` attribute is simpler, but the ref approach gives you control.)

### Uncontrolled inputs

Instead of storing every keystroke in state, read the value only when needed:

```jsx
function QuickForm() {
  const nameRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(nameRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />
      <button>Send</button>
    </form>
  );
}
```

Use `defaultValue`, not `value`, with uncontrolled inputs. Controlled inputs (state) are still the standard for forms that need validation or live feedback.

### File inputs

File inputs are always uncontrolled, so refs are a natural fit:

```jsx
const fileRef = useRef(null);

<input type="file" ref={fileRef} hidden />
<button onClick={() => fileRef.current.click()}>Choose file</button>
```

This is a popular trick for building custom upload buttons.

---

## 4. Use Case 2: Storing Mutable Values

Refs are perfect for values that must **survive re-renders** but **shouldn't cause them**.

### Timer and interval ids

```jsx
function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const intervalRef = useRef(null);

  function start() {
    if (intervalRef.current) return;   // already running
    intervalRef.current = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
  }

  function stop() {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  }

  useEffect(() => {
    return () => clearInterval(intervalRef.current);   // cleanup on unmount
  }, []);

  return (
    <div>
      <p>{seconds}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

Why not state? The interval id is never displayed, and updating it as state would cause pointless re-renders. A regular variable would be reset each render and you'd lose the id needed to stop the timer.

### Remembering the previous value

```jsx
function usePrevious(value) {
  const ref = useRef();

  useEffect(() => {
    ref.current = value;     // runs AFTER render
  }, [value]);

  return ref.current;        // returns the value from the previous render
}

function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);

  return <p>Now: {count}, before: {prevCount}</p>;
}
```

### Tracking render counts or "has this run already?"

```jsx
const renderCount = useRef(0);
renderCount.current += 1;       // fine for debugging

const hasLoaded = useRef(false);
useEffect(() => {
  if (hasLoaded.current) { /* skip the first run */ }
  hasLoaded.current = true;
}, [value]);
```

### Keeping the latest value in async code

```jsx
const latestQuery = useRef(query);
latestQuery.current = query;       // see note below

// inside a timeout or event callback:
setTimeout(() => {
  console.log(latestQuery.current);   // always the newest value
}, 3000);
```

### Storing objects that shouldn't re-render

Examples: a `WebSocket` instance, a map or chart instance from a third-party library, an `AbortController`, a `Map` or cache.

```jsx
const socketRef = useRef(null);

useEffect(() => {
  socketRef.current = new WebSocket(url);
  return () => socketRef.current.close();
}, [url]);

function sendMessage(text) {
  socketRef.current.send(text);
}
```

### Other examples
- Previous scroll position
- Whether the user has interacted yet
- A flag to ignore stale async results
- The latest callback (an "event handler ref")

---

## 5. Rule: Don't Read or Write `ref.current` During Rendering

React expects rendering to be **pure**. Reading or writing `ref.current` while rendering makes your component unpredictable.

```jsx
function Bad() {
  const ref = useRef(0);
  ref.current = ref.current + 1;     // writing during render
  return <p>{ref.current}</p>;       // reading during render
}
```

Do refs work in:

| Place | Safe? |
|---|---|
| **Event handlers** | Yes |
| **`useEffect`** | Yes |
| **Callbacks, timers** | Yes |
| **During render** (reading/writing `current`) | **No** (except initialization, below) |

If you need to **display** a value, it belongs in state.

### The one exception: lazy initialization

```jsx
const ref = useRef(null);
if (ref.current === null) {
  ref.current = new ExpensiveThing();    // OK: only set once
}
```

`useRef(new ExpensiveThing())` would create a new object every render (and throw it away), which is wasteful. The check above avoids that.

(Some of my earlier snippets, such as `renderCount.current += 1` and `latestQuery.current = query`, are common patterns shown for debugging and simple cases. They technically write during render. The cleanest approach for "latest value" is to update the ref inside an effect, or use the newer `useEffectEvent` where available.)

---

## 6. Refs and Re-Renders

Changing a ref **doesn't update the screen**. This is a frequent surprise:

```jsx
function Broken() {
  const countRef = useRef(0);

  return (
    <button onClick={() => { countRef.current += 1; }}>
      Clicked {countRef.current} times     {/* never updates visually */}
    </button>
  );
}
```

The value changes, but React doesn't know to re-render, so the screen stays stale until something else triggers a render (and then it suddenly "catches up"). If the user needs to see it, use `useState`.

---

## 7. Refs on Components: Passing `ref` Down

### React 19: `ref` is a regular prop

Function components can receive `ref` directly as a prop:

```jsx
function MyInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}

function Form() {
  const inputRef = useRef(null);
  return (
    <>
      <MyInput ref={inputRef} placeholder="Name" />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

### React 18 and earlier: `forwardRef`

In older versions, `ref` was **not** passed as a prop, and you had to wrap the component:

```jsx
import { forwardRef } from "react";

const MyInput = forwardRef(function MyInput(props, ref) {
  return <input ref={ref} {...props} />;
});
```

`forwardRef` still works in newer versions but is no longer needed in React 19 for new code. You'll see it a lot in existing codebases and libraries (check which React version your project uses).

### Don't reach into other components' internals

By default, a parent should **not** manipulate a child's DOM. Expose only what's needed. For limited control, use `useImperativeHandle`:

```jsx
import { useImperativeHandle, useRef } from "react";

function FancyInput({ ref }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() { inputRef.current.focus(); },   // only expose focus, nothing else
  }));

  return <input ref={inputRef} />;
}
```

Use it sparingly. It's an escape hatch, and passing props or state is usually a cleaner design.

---

## 8. Refs in Lists

You can't call `useRef` inside a loop or `map` (Rules of Hooks). To track many elements, use a **ref callback** and a `Map`:

```jsx
function ItemList({ items }) {
  const itemsRef = useRef(new Map());

  function scrollTo(id) {
    itemsRef.current.get(id)?.scrollIntoView({ behavior: "smooth" });
  }

  return (
    <ul>
      {items.map(item => (
        <li
          key={item.id}
          ref={node => {
            itemsRef.current.set(item.id, node);
            return () => itemsRef.current.delete(item.id);   // cleanup (React 19)
          }}
        >
          {item.name}
        </li>
      ))}
    </ul>
  );
}
```

---

## 9. Callback Refs

Instead of a ref object, you can pass a **function** to `ref`. React calls it with the DOM node when it's attached, and (in React 19) the function can **return a cleanup function** that runs when it's removed.

```jsx
<div
  ref={node => {
    if (node) {
      console.log("Mounted", node);
    }
    return () => console.log("Unmounted");   // React 19 cleanup
  }}
/>
```

In React 18 and earlier, React calls the function with `null` on removal instead. Callback refs are useful when you need to run code at the exact moment an element appears (for example, measuring it or observing it), and when elements are rendered conditionally or in dynamic lists.

```jsx
// Measure an element when it appears
const [height, setHeight] = useState(0);

const measuredRef = useCallback(node => {
  if (node !== null) setHeight(node.getBoundingClientRect().height);
}, []);

<div ref={measuredRef}>Content</div>
```

A plain ref object won't tell you when `current` gets set, which is why a callback is better here.

---

## 10. Refs and Updating the DOM

React manages the DOM for you, so changing it manually through refs can conflict with React.

**Safe, non-destructive operations:** `focus()`, `scrollIntoView()`, `play()`, measuring, selection, and calling methods on third-party widgets.

**Avoid:** manually adding or removing DOM nodes React manages, or changing `innerHTML` and attributes that React also controls.

```jsx
// Don't do this
ref.current.remove();
ref.current.innerHTML = "<p>Hi</p>";
```

If you remove a node React is tracking, you can crash the app on the next render. Control content through **state and JSX**.

### `flushSync`

State updates are batched, so the DOM isn't updated immediately after `setState`. When you need to act on the DOM **right after** a state change (like scrolling to a newly added item), use `flushSync`:

```jsx
import { flushSync } from "react-dom";

flushSync(() => {
  setTodos([...todos, newTodo]);
});
listRef.current.lastChild.scrollIntoView();
```

Use it sparingly. It can hurt performance.

---

## 11. Common Patterns

### Click outside to close a dropdown

```jsx
function Dropdown() {
  const [open, setOpen] = useState(false);
  const containerRef = useRef(null);

  useEffect(() => {
    function handleClick(e) {
      if (containerRef.current && !containerRef.current.contains(e.target)) {
        setOpen(false);
      }
    }
    document.addEventListener("mousedown", handleClick);
    return () => document.removeEventListener("mousedown", handleClick);
  }, []);

  return (
    <div ref={containerRef}>
      <button onClick={() => setOpen(prev => !prev)}>Menu</button>
      {open && <ul>...</ul>}
    </div>
  );
}
```

### Auto-scroll to the bottom of a chat

```jsx
function Chat({ messages }) {
  const bottomRef = useRef(null);

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  return (
    <div>
      {messages.map(m => <p key={m.id}>{m.text}</p>)}
      <div ref={bottomRef} />
    </div>
  );
}
```

### Skip the first run of an effect

```jsx
const isFirstRender = useRef(true);

useEffect(() => {
  if (isFirstRender.current) {
    isFirstRender.current = false;
    return;
  }
  saveData(value);
}, [value]);
```

Note: StrictMode runs effects twice in development, so this trick can behave unexpectedly in dev. Often there's a better design that doesn't need it.

### Custom hook for a stable interval

```jsx
function useInterval(callback, delay) {
  const savedCallback = useRef(callback);

  useEffect(() => {
    savedCallback.current = callback;      // always the latest callback
  }, [callback]);

  useEffect(() => {
    if (delay === null) return;
    const id = setInterval(() => savedCallback.current(), delay);
    return () => clearInterval(id);
  }, [delay]);
}
```

This is a classic use of refs to avoid stale closures without restarting the interval.

### Controlling a video

```jsx
const videoRef = useRef(null);

<video ref={videoRef} src="movie.mp4" />
<button onClick={() => videoRef.current.play()}>Play</button>
<button onClick={() => videoRef.current.pause()}>Pause</button>
```

### Integrating a third-party library

```jsx
const containerRef = useRef(null);

useEffect(() => {
  const chart = new SomeChartLibrary(containerRef.current, data);
  return () => chart.destroy();
}, [data]);

return <div ref={containerRef} />;
```

---

## 12. Ref vs. State: How to Choose

Ask: **"Does the screen need to change when this value changes?"**

| Yes → `useState` | No → `useRef` |
|---|---|
| Input text, counters, toggles | Timer and interval ids |
| Lists, selected items | DOM nodes |
| Loading and error status | Previous values |
| Anything rendered in JSX | Instances (sockets, chart objects) |
| | "Has this happened?" flags |

If you find yourself using a ref and wishing the UI would update, you almost certainly want state.

# 4. useContext: share data without prop drilling


**Context** lets a component make data available to **every component below it** in the tree, no matter how deep, without passing props through each layer. `useContext` is the hook that reads that data.

> Props are like handing something to your child. Context is like putting it on a shelf in the house that anyone inside can reach.

---

## 1. The Problem: Prop Drilling

```jsx
function App() {
  const [user, setUser] = useState({ name: "Ana" });
  return <Page user={user} />;
}

function Page({ user }) {
  return <Sidebar user={user} />;      // doesn't use user, just forwards it
}

function Sidebar({ user }) {
  return <Profile user={user} />;      // doesn't use it either
}

function Profile({ user }) {
  return <p>{user.name}</p>;           // finally uses it
}
```

`Page` and `Sidebar` carry a prop they don't care about. This is **prop drilling**. It gets painful when:
- Many layers sit between the data's owner and its consumer
- Many components need the same data (theme, current user, language)
- Adding a new piece of data means editing every layer

### Try composition first

Before reaching for context, consider passing finished JSX with `children`:

```jsx
function App() {
  const [user] = useState({ name: "Ana" });
  return (
    <Page>
      <Sidebar>
        <Profile user={user} />
      </Sidebar>
    </Page>
  );
}
```

Now `Page` and `Sidebar` never see `user`. This is often simpler than context. Use context when the data is needed by **many components at different depths**.

---

## 2. The Three Steps of Context

### Step 1: Create the context

```jsx
// ThemeContext.jsx
import { createContext } from "react";

export const ThemeContext = createContext("light");   // "light" is the default value
```

### Step 2: Provide a value

Wrap part of your tree with the context's Provider and pass a `value`:

```jsx
function App() {
  const [theme, setTheme] = useState("dark");

  return (
    <ThemeContext value={theme}>
      <Page />
    </ThemeContext>
  );
}
```

**Syntax by version:**
- **React 19:** you can render the context itself as the provider: `<ThemeContext value={...}>`
- **React 18 and earlier:** use `<ThemeContext.Provider value={...}>`. This still works in newer versions, and you'll see it in most existing code.

### Step 3: Consume it anywhere below

```jsx
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";

function Button() {
  const theme = useContext(ThemeContext);
  return <button className={`btn-${theme}`}>Click</button>;
}
```

No props needed. `Button` can sit 10 levels deep and still reads the nearest provider's value.

---

## 3. How It Works

- `useContext(SomeContext)` returns the **value of the closest Provider above** the component
- If there is **no Provider above**, it returns the **default value** passed to `createContext`
- When the Provider's `value` changes, **every component that reads that context re-renders**, even if intermediate components are memoized
- You can nest providers, and the closest one wins:

```jsx
<ThemeContext value="dark">
  <Page />                        {/* sees "dark" */}
  <ThemeContext value="light">
    <Footer />                    {/* sees "light" */}
  </ThemeContext>
</ThemeContext>
```

The default value is only used when a component is rendered **outside any provider**. In practice, it's often `null` or a placeholder.

---

## 4. Passing State and Updaters Through Context

Context only delivers a value. To make it **changeable**, put **state** in the provider and pass both the value and the function that updates it.

```jsx
// ThemeContext.jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  function toggleTheme() {
    setTheme(prev => (prev === "light" ? "dark" : "light"));
  }

  return (
    <ThemeContext value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (context === null) {
    throw new Error("useTheme must be used inside a ThemeProvider");
  }
  return context;
}
```

```jsx
// main.jsx
<ThemeProvider>
  <App />
</ThemeProvider>
```

```jsx
// Anywhere in the app
function ThemeToggle() {
  const { theme, toggleTheme } = useTheme();
  return <button onClick={toggleTheme}>Current: {theme}</button>;
}
```

### Why this is the recommended pattern

1. **`ThemeProvider` component:** encapsulates the state and logic in one place
2. **`children` prop:** keeps the provider generic, and avoids re-rendering the whole tree when the provider's own state changes
3. **Custom hook (`useTheme`):** hides the context object, gives a clean API, and lets you throw a helpful error if used outside the provider
4. **One file per context:** easy to find and maintain

---

## 5. Realistic Example: Auth Context

```jsx
// AuthContext.jsx
import { createContext, useContext, useState, useEffect } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  // Restore session on load
  useEffect(() => {
    async function loadUser() {
      try {
        const res = await fetch("/api/me");
        if (res.ok) setUser(await res.json());
      } finally {
        setLoading(false);
      }
    }
    loadUser();
  }, []);

  async function login(email, password) {
    const res = await fetch("/api/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    });
    if (!res.ok) throw new Error("Invalid credentials");
    setUser(await res.json());
  }

  function logout() {
    setUser(null);
  }

  return (
    <AuthContext value={{ user, loading, login, logout }}>
      {children}
    </AuthContext>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error("useAuth must be used within AuthProvider");
  return context;
}
```

```jsx
function Navbar() {
  const { user, logout } = useAuth();

  return user ? (
    <>
      <span>Hi, {user.name}</span>
      <button onClick={logout}>Log out</button>
    </>
  ) : (
    <a href="/login">Log in</a>
  );
}

function PrivateRoute({ children }) {
  const { user, loading } = useAuth();
  if (loading) return <p>Loading...</p>;
  return user ? children : <Navigate to="/login" />;
}
```

(Real apps handle tokens and cookies more carefully. This shows the context structure, not a complete auth solution.)

---

## 6. Common Use Cases

Context is best for data that is **global-ish, changes infrequently, and is read by many components**:

- **Theme** (light/dark)
- **Current user / authentication**
- **Language / i18n** (locale)
- **Feature flags**
- **Router information** (React Router uses context internally)
- **Form state shared across nested fields**
- **Toast / notification system** (`useToast()`)
- **Modal manager**
- **Shopping cart** (for small and medium apps)

---

## 7. Performance: What to Know

### The key rule

**When the context `value` changes, every component that calls `useContext` for it re-renders.** React compares the value by reference.

### Common trap: new object on every render

```jsx
function Provider({ children }) {
  const [user, setUser] = useState(null);

  return (
    <UserContext value={{ user, setUser }}>   {/* new object every render */}
      {children}
    </UserContext>
  );
}
```

Whenever `Provider` re-renders (for any reason), it creates a new `{ user, setUser }` object, so **all consumers re-render**, even if `user` didn't change.

Fix with `useMemo`:

```jsx
const value = useMemo(() => ({ user, setUser }), [user]);

return <UserContext value={value}>{children}</UserContext>;
```

If you pass functions defined in the provider, wrap them in `useCallback` too so the memoized value stays stable.

**Note:** if you use the React Compiler, it often memoizes this for you. For learning and small apps, don't over-optimize until you see a real problem.

### Split contexts that change at different rates

If one context holds both frequently changing and rarely changing data, every consumer re-renders on each change. Splitting helps:

```jsx
const UserContext = createContext(null);          // changes rarely
const CartContext = createContext(null);          // changes often
```

Or split **state** and **dispatch/actions** into two contexts. The actions are stable, so components that only trigger actions don't re-render when the data changes:

```jsx
const TodosStateContext = createContext(null);
const TodosDispatchContext = createContext(null);
```

### `children` helps avoid extra re-renders

```jsx
function Provider({ children }) {
  const [count, setCount] = useState(0);
  return <Ctx value={...}>{children}</Ctx>;   // children elements are created elsewhere
}
```

Because `children` comes from the parent, React reuses those elements when the provider's own state changes, and only context consumers re-render.

### Context is not a performance-optimized state manager

There's no built-in way to subscribe to just **part** of a context value. If you have large, frequently changing global state, libraries like **Zustand**, **Redux Toolkit**, or **Jotai** let components subscribe to slices and avoid unnecessary re-renders.

---

## 8. Context with `useReducer`

For complex state logic, combine context with `useReducer`. This gives you a small "Redux-like" setup using only React:

```jsx
import { createContext, useContext, useReducer } from "react";

const CartContext = createContext(null);

function cartReducer(state, action) {
  switch (action.type) {
    case "added":
      return [...state, action.item];
    case "removed":
      return state.filter(i => i.id !== action.id);
    case "cleared":
      return [];
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

export function CartProvider({ children }) {
  const [cart, dispatch] = useReducer(cartReducer, []);

  return (
    <CartContext value={{ cart, dispatch }}>
      {children}
    </CartContext>
  );
}

export function useCart() {
  const ctx = useContext(CartContext);
  if (!ctx) throw new Error("useCart must be used inside CartProvider");
  return ctx;
}
```

```jsx
function AddButton({ product }) {
  const { dispatch } = useCart();
  return (
    <button onClick={() => dispatch({ type: "added", item: product })}>
      Add to cart
    </button>
  );
}
```

(`useReducer` has its own topic coming up.)

---

## 9. Multiple Contexts

You can use as many contexts as you need. Compose providers in one place:

```jsx
function AppProviders({ children }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <CartProvider>
          {children}
        </CartProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}

// main.jsx
<AppProviders>
  <App />
</AppProviders>
```

**Order matters** when one provider depends on another. For example, if `CartProvider` calls `useAuth()`, it must be **inside** `AuthProvider`.

---

## 10. Reading Context Conditionally (`use` in React 19)

`useContext` follows the Rules of Hooks (top level only). React 19 adds the **`use`** API, which can read context **conditionally**, even after an early return or inside an `if`:

```jsx
import { use } from "react";

function Heading({ children }) {
  if (children == null) return null;

  const theme = use(ThemeContext);   // allowed after an early return
  return <h1 className={theme}>{children}</h1>;
}
```

`useContext` still works and is perfectly fine. Reach for `use` only when you need that flexibility. (`use` also reads promises, which belongs to a later topic on Suspense and data fetching.)

---

## 11. Context and Testing

Wrap components in the provider (or a test version of it):

```jsx
render(
  <ThemeContext value="dark">
    <Button />
  </ThemeContext>
);
```

Good practice: export a small `renderWithProviders` helper so every test gets the same setup.

---

## 12. TypeScript Preview

```tsx
type Theme = "light" | "dark";

type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within ThemeProvider");
  return ctx;   // narrowed: never null for consumers
}
```

The `null` check in the custom hook is also what gives TypeScript users a clean, non-nullable type.


# 5. useReducer: more complex states


`useReducer` is an alternative to `useState` for state with **many related updates** or **non-trivial update logic**. Instead of calling setters all over your component, you **describe what happened** (an *action*) and put all the update logic in one function (a *reducer*).

> `useState`: "set the state to this value."
> `useReducer`: "this event happened; the reducer decides the new state."

---

## 1. The Problem: State Logic Spreading Everywhere

```jsx
function TodoApp() {
  const [todos, setTodos] = useState([]);

  function handleAdd(text) {
    setTodos([...todos, { id: crypto.randomUUID(), text, done: false }]);
  }
  function handleToggle(id) {
    setTodos(todos.map(t => (t.id === id ? { ...t, done: !t.done } : t)));
  }
  function handleEdit(id, text) {
    setTodos(todos.map(t => (t.id === id ? { ...t, text } : t)));
  }
  function handleDelete(id) {
    setTodos(todos.filter(t => t.id !== id));
  }
  function handleClearDone() {
    setTodos(todos.filter(t => !t.done));
  }
  // ...and these handlers get passed to many children
}
```

As the component grows, the update logic is scattered across many handlers. It becomes hard to see **all the ways state can change**, and hard to test.

---

## 2. The Solution: Reducer + Actions

```jsx
import { useReducer } from "react";

// 1. Reducer: ALL update logic in one place
function todosReducer(todos, action) {
  switch (action.type) {
    case "added":
      return [...todos, { id: action.id, text: action.text, done: false }];
    case "toggled":
      return todos.map(t => (t.id === action.id ? { ...t, done: !t.done } : t));
    case "edited":
      return todos.map(t => (t.id === action.id ? { ...t, text: action.text } : t));
    case "deleted":
      return todos.filter(t => t.id !== action.id);
    case "cleared_done":
      return todos.filter(t => !t.done);
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// 2. Component: just dispatches actions
function TodoApp() {
  const [todos, dispatch] = useReducer(todosReducer, []);

  return (
    <>
      <button onClick={() => dispatch({ type: "added", id: crypto.randomUUID(), text: "New" })}>
        Add
      </button>
      {todos.map(t => (
        <li key={t.id}>
          <input
            type="checkbox"
            checked={t.done}
            onChange={() => dispatch({ type: "toggled", id: t.id })}
          />
          {t.text}
          <button onClick={() => dispatch({ type: "deleted", id: t.id })}>×</button>
        </li>
      ))}
    </>
  );
}
```

Now your event handlers are short and **say what happened**. The reducer explains **how state changes**.

---

## 3. Syntax and Vocabulary

```jsx
const [state, dispatch] = useReducer(reducer, initialState, init?);
```

| Piece | Meaning |
|---|---|
| **`state`** | The current state (a snapshot, like with `useState`) |
| **`dispatch`** | A function you call with an **action** to request a change |
| **`reducer`** | A function `(state, action) => newState` |
| **`initialState`** | The starting value |
| **`init`** (optional) | A function for lazy initialization |
| **action** | A plain object describing what happened, usually `{ type: "...", ...data }` |

```jsx
function reducer(state, action) {
  // return the NEW state
}
```

### The cycle

```
User clicks → dispatch(action) → React calls reducer(state, action) → new state → re-render
```

You never call the reducer yourself. React calls it with the **current state** and the **action** you dispatched.

---

## 4. Writing Reducers: The Rules

A reducer must be a **pure function**:

1. **Same inputs, same output:** it depends only on `state` and `action`
2. **No side effects:** no API calls, timers, random values, `Date.now()`, or logging state changes. (Generate ids and timestamps **before** dispatching and include them in the action.)
3. **No mutation:** return a **new** object or array. Never modify `state` directly.

```jsx
// Wrong: mutates state
case "added":
  state.push(action.item);
  return state;

// Right: returns a new array
case "added":
  return [...state, action.item];
```

Because reducers are pure, they're easy to **test** (just call the function and check the result) and easy to **debug**.

### Always return something

Every branch must return the next state. Forgetting a `return` makes state `undefined`, which usually crashes the app.

### Handle unknown actions

```jsx
default:
  throw new Error(`Unknown action: ${action.type}`);
```

Throwing makes typos in action names fail loudly instead of silently doing nothing.

### Use braces for cases with local variables

```jsx
case "moved": {
  const { id, x, y } = action;
  return state.map(item => (item.id === id ? { ...item, x, y } : item));
}
```

---

## 5. Designing Actions

### Describe **what happened**, not what to set

```jsx
// Setter-style ("how")
dispatch({ type: "set_todos", todos: newArray });

// Event-style ("what happened"): recommended
dispatch({ type: "added", text: "Buy milk" });
dispatch({ type: "toggled", id: 7 });
```

Good action names read like a log of user intent: `added_todo`, `item_removed`, `form_submitted`, `field_changed`.

### Action shape

```jsx
{ type: "toggled", id: 7 }
{ type: "field_changed", field: "email", value: "ana@mail.com" }
{ type: "login_succeeded", user: { name: "Ana" } }
{ type: "reset" }
```

The `type` string is a convention, not a requirement. You could dispatch any value, but a `type` field plus data is the standard pattern.

### One action, one user event

If a single click changes several fields, dispatch **one** action and let the reducer update everything together. This avoids inconsistent in-between states.

---

## 6. Example: Counter (Simple First Look)

```jsx
function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "decrement":
      return { count: state.count - 1 };
    case "reset":
      return { count: 0 };
    default:
      throw new Error("Unknown action");
  }
}

function Counter() {
  const [state, dispatch] = useReducer(counterReducer, { count: 0 });

  return (
    <>
      <p>{state.count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "decrement" })}>-</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </>
  );
}
```

A counter doesn't *need* `useReducer`, since `useState` is simpler here. It's shown to illustrate the mechanics.

---

## 7. Example: Form with Many Fields

```jsx
const initialForm = { name: "", email: "", age: "", agreed: false };

function formReducer(state, action) {
  switch (action.type) {
    case "field_changed":
      return { ...state, [action.field]: action.value };
    case "reset":
      return initialForm;
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function SignupForm() {
  const [form, dispatch] = useReducer(formReducer, initialForm);

  function handleChange(e) {
    const { name, value, type, checked } = e.target;
    dispatch({
      type: "field_changed",
      field: name,
      value: type === "checkbox" ? checked : value,
    });
  }

  return (
    <form>
      <input name="name" value={form.name} onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
      <input name="age" value={form.age} onChange={handleChange} />
      <input name="agreed" type="checkbox" checked={form.agreed} onChange={handleChange} />
      <button type="button" onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </form>
  );
}
```

---

## 8. Example: Data Fetching with Status

`useReducer` shines at preventing **impossible states**. Instead of separate booleans that can contradict each other, model the whole request in one state:

```jsx
const initialState = { status: "idle", data: null, error: null };

function fetchReducer(state, action) {
  switch (action.type) {
    case "fetch_started":
      return { status: "loading", data: null, error: null };
    case "fetch_succeeded":
      return { status: "success", data: action.data, error: null };
    case "fetch_failed":
      return { status: "error", data: null, error: action.error };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Users() {
  const [state, dispatch] = useReducer(fetchReducer, initialState);

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      dispatch({ type: "fetch_started" });
      try {
        const res = await fetch("https://jsonplaceholder.typicode.com/users", {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        dispatch({ type: "fetch_succeeded", data: await res.json() });
      } catch (err) {
        if (err.name !== "AbortError") {
          dispatch({ type: "fetch_failed", error: err.message });
        }
      }
    }

    load();
    return () => controller.abort();
  }, []);

  if (state.status === "loading") return <p>Loading...</p>;
  if (state.status === "error") return <p>Error: {state.error}</p>;
  if (state.status === "success") {
    return <ul>{state.data.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
  }
  return null;
}
```

`dispatch` is **stable** (its identity never changes), so it doesn't need to go in dependency arrays, just like `setState`.

---

## 9. State Machines (Where Reducers Really Help)

A reducer can enforce **which transitions are allowed**:

```jsx
function reducer(state, action) {
  switch (state.status) {
    case "idle":
      if (action.type === "submit") return { status: "submitting" };
      return state;
    case "submitting":
      if (action.type === "success") return { status: "done" };
      if (action.type === "failure") return { status: "error", error: action.error };
      return state;           // ignore a second "submit" while already submitting
    case "error":
      if (action.type === "submit") return { status: "submitting" };
      return state;
    default:
      return state;
  }
}
```

Returning the **same state** (`return state`) tells React "nothing changed," and it skips the re-render. This pattern prevents double submissions and other invalid flows.

---

## 10. Lazy Initialization

The third argument is an `init` function, called **once** with `initialArg`:

```jsx
function init(initialTodos) {
  return initialTodos.map(t => ({ ...t, createdAt: Date.now() }));
}

const [todos, dispatch] = useReducer(todosReducer, savedTodos, init);
```

This avoids doing expensive work on every render. It also lets you reuse `init` in a `"reset"` action:

```jsx
case "reset":
  return init(action.payload);
```

---

## 11. `useReducer` + Context: Scalable Shared State

Combine them to share state **and** its update logic across a whole subtree without prop drilling. This is the "Redux-like" pattern built from React's own tools. Splitting state and dispatch into two contexts avoids unnecessary re-renders: components that only dispatch don't re-render when state changes.

```jsx
import { createContext, useContext, useReducer } from "react";

const TodosContext = createContext(null);
const TodosDispatchContext = createContext(null);

export function TodosProvider({ children }) {
  const [todos, dispatch] = useReducer(todosReducer, []);

  return (
    <TodosContext value={todos}>
      <TodosDispatchContext value={dispatch}>
        {children}
      </TodosDispatchContext>
    </TodosContext>
  );
}

export function useTodos() {
  const ctx = useContext(TodosContext);
  if (ctx === null) throw new Error("useTodos must be used within TodosProvider");
  return ctx;
}

export function useTodosDispatch() {
  const ctx = useContext(TodosDispatchContext);
  if (ctx === null) throw new Error("useTodosDispatch must be used within TodosProvider");
  return ctx;
}
```

```jsx
function AddTodo() {
  const dispatch = useTodosDispatch();   // doesn't re-render when todos change
  return (
    <button onClick={() => dispatch({ type: "added", id: crypto.randomUUID(), text: "New" })}>
      Add
    </button>
  );
}

function TodoList() {
  const todos = useTodos();
  return todos.map(t => <TodoItem key={t.id} todo={t} />);
}
```

(With React 18, use `<TodosContext.Provider value={...}>` instead.)

---

## 12. Updating Complex Nested State

Reducers don't remove the need for immutable updates, but all the "spread gymnastics" live in one place:

```jsx
case "address_city_changed":
  return {
    ...state,
    user: {
      ...state.user,
      address: { ...state.user.address, city: action.city },
    },
  };
```

For deeply nested state, **Immer** makes reducers much easier to write. With **`use-immer`**'s `useImmerReducer`, you can "mutate" a draft safely:

```jsx
import { useImmerReducer } from "use-immer";

function reducer(draft, action) {
  switch (action.type) {
    case "toggled": {
      const todo = draft.find(t => t.id === action.id);
      todo.done = !todo.done;     // looks like mutation, but it's safe
      break;                       // no return needed
    }
  }
}
```

---

## 13. `useState` vs. `useReducer`

| | `useState` | `useReducer` |
|---|---|---|
| **Code size** | Less code up front | More boilerplate up front |
| **Best for** | Simple, independent values | Complex or related state |
| **Update logic** | In handlers, scattered | Centralized in the reducer |
| **Readability** | Great for simple cases | Great when there are many handlers |
| **Testing** | Test through the component | Test the reducer as a plain function |
| **Debugging** | Add logs in many places | Log in one place (the reducer) |
| **Next state depends on previous** | Use updater function | Built in |
| **Passing logic to children** | Many setters/handlers | Just `dispatch` (stable) |

### When to choose `useReducer`

- Many pieces of state that **change together**
- **Many different ways** to update the same state (add, edit, delete, reorder, filter...)
- The next state **depends on complex logic** or on multiple previous values
- You want to **prevent impossible states** (status machines)
- You want to **centralize and test** the logic
- You need to share state and updates through **context**
- You keep finding bugs from inconsistent updates

### When to stay with `useState`

- A few independent values
- Straightforward updates (`setOpen(true)`, `setName(e.target.value)`)
- Small components where a reducer would be overkill

You can also **mix them**: `useState` for simple inputs, `useReducer` for the complicated part. Many developers start with `useState` and **refactor to `useReducer`** when the handlers become messy.

---

## 14. Related Tools and Next Steps

- **Zustand, Redux Toolkit**: global state with reducers or actions at app scale (Redux uses this exact reducer concept)
- **XState**: full state machines
- **TanStack Query**: for server state, instead of reducers for fetching
- **React 19 `useActionState`**: a hook for form actions that uses a reducer-like function `(prevState, formData) => newState`

Understanding `useReducer` makes Redux, Zustand actions, and `useActionState` much easier to learn.

# 6. useMemo and useCallback: optimization


`useMemo` and `useCallback` are hooks that **remember (cache) a value or a function between renders**, so React can skip work or avoid passing a "new" value to a child when nothing relevant changed.

> **Important:** they are **performance tools, not requirements**. Most components don't need them. Learn *what they do* and *when they actually help*, so you don't litter your code with them.

---

## 1. First, Understand Re-Rendering

To know why these hooks exist, you need to know how React renders.

- A component **re-renders** when its **state** changes, its **parent re-renders**, or a **context** it reads changes.
- When a component re-renders, **all of its children re-render too**, by default, even if their props didn't change.
- On each render, the **function body runs again from the top**. Every variable, object, array, and function declared inside is **created anew**.

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  const user = { name: "Ana" };              // new object every render
  const handleClick = () => console.log("hi"); // new function every render

  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      <Child user={user} onClick={handleClick} />
    </>
  );
}
```

Every time `count` changes, `Parent` re-renders, creates a **new** `user` object and a **new** `handleClick` function, and re-renders `Child`.

**Re-rendering is usually fast.** React is designed for it. Optimization matters only when it causes a **measurable problem**.

### JavaScript reference equality (the root of everything)

```javascript
{} === {}                // false: two different objects
[] === []                // false
(() => {}) === (() => {}) // false: two different functions
"a" === "a"              // true: primitives compare by value
```

Each render creates a **new** object or function with a new identity. React sees "different value," even if the content is identical. This is why memoization exists.

---

## 2. `useMemo`: Cache a Calculated Value

```jsx
const cachedValue = useMemo(() => calculateSomething(a, b), [a, b]);
```

| Piece | Meaning |
|---|---|
| **Function** | Runs the calculation. Its **return value** is cached |
| **Dependency array** | Values the calculation uses. When any changes, it recalculates |
| **Returns** | The cached value (recomputed only if dependencies changed) |

```jsx
function ProductList({ products, search }) {
  const filtered = useMemo(() => {
    return products.filter(p =>
      p.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [products, search]);

  return filtered.map(p => <ProductCard key={p.id} {...p} />);
}
```

If the component re-renders for an **unrelated** reason (like a toggled modal), React reuses the previous `filtered` array instead of re-filtering.

### How it works
1. First render: runs the function, stores the result and dependencies
2. Later renders: compares dependencies to the previous ones (`Object.is`)
3. **Unchanged:** returns the cached result, no calculation
4. **Changed:** runs the function again and caches the new result

---

## 3. When `useMemo` Helps

### Use case 1: Genuinely expensive calculations

Sorting or filtering **thousands** of items, heavy math, parsing large data, building a big tree.

```jsx
const sorted = useMemo(
  () => [...bigList].sort((a, b) => a.score - b.score),
  [bigList]
);
```

**How to know if it's expensive?** Measure it:

```jsx
console.time("filter");
const visible = filterTodos(todos, tab);
console.timeEnd("filter");
```

As a rough guide, if the calculation takes about **1 ms or more** consistently (test with CPU throttling in DevTools, since your machine is likely faster than users' phones), memoization may be worth it. Filtering 100 items is nearly free, so don't memoize it.

### Use case 2: Keeping a stable reference for a memoized child

```jsx
const MemoChart = memo(Chart);

function Dashboard({ data }) {
  const config = useMemo(() => ({ theme: "dark", data }), [data]);
  return <MemoChart config={config} />;   // same object unless data changes
}
```

Without `useMemo`, `config` is a new object every render, so `memo(Chart)` would **never** skip a re-render (more on `memo` below).

### Use case 3: Stable dependency for other hooks

```jsx
const options = useMemo(() => ({ roomId, serverUrl }), [roomId, serverUrl]);

useEffect(() => {
  const connection = createConnection(options);
  connection.connect();
  return () => connection.disconnect();
}, [options]);        // reconnects only when roomId or serverUrl truly change
```

(Often better: avoid the object entirely and depend on the primitives `[roomId, serverUrl]`, creating the object **inside** the effect.)

### Use case 4: Context values

```jsx
const value = useMemo(() => ({ user, login, logout }), [user]);
return <AuthContext value={value}>{children}</AuthContext>;
```

Covered in the `useContext` topic: this prevents every consumer from re-rendering whenever the provider re-renders for unrelated reasons.

---

## 4. `useCallback`: Cache a Function

```jsx
const cachedFn = useCallback(function, [dependencies]);
```

It returns the **same function instance** across renders until a dependency changes.

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState("");

  const handleSave = useCallback(() => {
    saveToServer(text);
  }, [text]);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      <input value={text} onChange={e => setText(e.target.value)} />
      <SaveButton onSave={handleSave} />
    </>
  );
}
```

### The key relationship

```jsx
useCallback(fn, deps)   // is equivalent to:   useMemo(() => fn, deps)
```

`useCallback` is just a shortcut for memoizing a **function** (memoizing the function itself, not its result).

---

## 5. `React.memo`: The Missing Piece

`useMemo` and `useCallback` rarely help by themselves. They matter when combined with **`React.memo`**.

`memo` wraps a component so it **skips re-rendering if its props are shallowly equal** to the previous ones:

```jsx
import { memo } from "react";

const ExpensiveList = memo(function ExpensiveList({ items, onSelect }) {
  console.log("ExpensiveList rendered");
  return items.map(i => (
    <li key={i.id} onClick={() => onSelect(i.id)}>{i.name}</li>
  ));
});
```

### Without stable props, `memo` does nothing

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  const items = [{ id: 1, name: "A" }];      // new array every render
  const handleSelect = id => console.log(id); // new function every render

  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      <ExpensiveList items={items} onSelect={handleSelect} />
    </>
  );
}
```

`ExpensiveList` is wrapped in `memo`, but it **still re-renders** on every click, because `items` and `handleSelect` are new references each time.

### With stable props, `memo` works

```jsx
const items = useMemo(() => [{ id: 1, name: "A" }], []);
const handleSelect = useCallback(id => console.log(id), []);

<ExpensiveList items={items} onSelect={handleSelect} />   // skipped when count changes
```

Or move constants **outside** the component, where they're created once:

```jsx
const ITEMS = [{ id: 1, name: "A" }];   // module level: always the same reference
```

**The complete optimization recipe:**
1. Wrap the child in **`memo`**
2. Make every non-primitive prop **stable** (`useMemo`, `useCallback`, or move it out of the component)

If you do one without the other, you've added complexity without any benefit.

---

## 6. Dependencies: Same Rules as `useEffect`

Both hooks take a dependency array, and the **same rules apply**:

```jsx
const total = useMemo(() => price * quantity, [price, quantity]);
```

- **List everything reactive** used inside (props, state, values derived from them)
- **Don't lie** to satisfy the linter. A missing dependency means **stale values**
- `[]` means "compute once and never update," which is only right if nothing reactive is used

### Stale closure bug

```jsx
const handleClick = useCallback(() => {
  console.log(count);       // captured count = 0 forever
}, []);                     // missing [count]
```

The function remembers the `count` from the render where it was created. The ESLint rule `react-hooks/exhaustive-deps` catches this.

### Escape hatches for stale or changing values

**Updater function** (avoids needing the state as a dependency):

```jsx
const increment = useCallback(() => {
  setCount(prev => prev + 1);
}, []);   // no dependencies needed
```

**Move logic inside** and depend on primitives instead of objects:

```jsx
const results = useMemo(() => {
  const options = { sort, filter };        // created inside
  return compute(data, options);
}, [data, sort, filter]);
```

---

## 7. When NOT to Use Them

Memoization has a **cost**: React must store the value, compare dependencies on every render, and your code gets harder to read. If the optimization doesn't pay off, you've made things slightly **slower** and more complicated.

### Don't memoize when:

- The calculation is **cheap** (simple arithmetic, small arrays, string formatting)
- The result is a **primitive** and the work is trivial
- The value is **not passed** to a memoized child, a dependency array, or context
- The child is **not wrapped in `memo`** (it will re-render anyway)
- You haven't **measured** a performance problem

```jsx
// Pointless
const fullName = useMemo(() => `${first} ${last}`, [first, last]);
const double = useMemo(() => count * 2, [count]);
const handleClick = useCallback(() => setOpen(true), []);   // for a plain <button>
<button onClick={handleClick}>Open</button>
```

A **native element** (`button`, `div`, `input`) doesn't benefit from a stable function, since there's no `memo` to skip anything.

### The mindset
> **Write it simply first. Measure. Optimize only what's slow.**

---

## 8. Better Solutions to Try First

Before reaching for `useMemo`/`useCallback`, these often fix the real problem more cleanly:

**1. Move state down.** If only one small part needs the changing state, put the state **in that part**:

```jsx
// Typing re-renders the whole page, including the huge list
function Page() {
  const [text, setText] = useState("");
  return (
    <>
      <input value={text} onChange={e => setText(e.target.value)} />
      <HugeList />
    </>
  );
}

// State lives in its own component: HugeList isn't affected
function SearchInput() {
  const [text, setText] = useState("");
  return <input value={text} onChange={e => setText(e.target.value)} />;
}

function Page() {
  return (
    <>
      <SearchInput />
      <HugeList />
    </>
  );
}
```

**2. Lift content up with `children`.** Elements passed as `children` were created by the parent, so they're skipped when the wrapper's own state changes:

```jsx
function ColorWrapper({ children }) {
  const [color, setColor] = useState("red");
  return <div style={{ color }}>{children}</div>;   // children don't re-render
}
```

**3. Derive instead of syncing.** Compute values during render rather than storing them in state with effects.

**4. Virtualize long lists.** Rendering 10,000 rows is slow no matter what. Libraries like **TanStack Virtual** or **react-window** render only the visible rows.

**5. Keep state minimal and local.** Don't put everything in global state or a high-up component.

**6. Avoid unnecessary effects.** Effects that set state cause extra render cycles.

**7. Use transitions for heavy updates:** `useTransition` and `useDeferredValue` keep typing responsive while expensive rendering happens in the background (a later, more advanced topic).

---

## 9. The React Compiler

**React Compiler** is a build-time tool that **automatically memoizes** components, values, and functions where it's safe. With it enabled, writing `useMemo`, `useCallback`, and `memo` by hand becomes **mostly unnecessary** for new code.

- Vite offers a **`react-compiler`** template variant (we saw it in the Vite topic)
- It works best when you **follow the Rules of React** (pure components, no mutation, proper hooks use)
- Existing manual memoization still works and is generally fine to leave in place
- `useMemo`/`useCallback` are still useful as **escape hatches** when you need precise control, such as a stable dependency for an effect

Check the React docs to see the compiler's current status and setup instructions for your project, since this area has been evolving.

**Takeaway:** understanding these hooks is still important. You'll read them in countless codebases, and the concepts (reference equality, stable props) help you reason about renders even if a compiler does the typing for you.

---

## 10. Measuring Performance

Don't guess. Measure.

- **React DevTools Profiler:** record interactions and see which components rendered, why, and how long it took (enable "Record why each component rendered")
- **"Highlight updates when components render"** in DevTools settings: flashes components as they re-render
- **`console.time` / `console.timeEnd`:** time a specific calculation
- **Browser Performance tab:** find long tasks and slow frames
- **CPU throttling (4x–6x slowdown):** simulates slower devices
- **Test the production build** (`npm run build && npm run preview`). Development mode (with StrictMode, extra checks) is much slower and can mislead you
- **`<Profiler>` component:** programmatic measurement

---

## 11. Quick Decision Guide

```
Is something actually slow or janky?
│
├─ No  → Do nothing. Don't memoize.
│
└─ Yes → Measure it. Then:
    │
    ├─ Is the slow part an expensive CALCULATION in this component?
    │     → useMemo around that calculation
    │
    ├─ Is a heavy child re-rendering with unchanged props?
    │     → memo(Child)
    │       + make object/array props stable (useMemo / move outside)
    │       + make function props stable (useCallback)
    │
    ├─ Is a list huge?
    │     → virtualize it
    │
    ├─ Does state live too high in the tree?
    │     → move state down, or use children composition
    │
    └─ Is a context value changing too often?
          → memoize the value, or split contexts
```

---

## 12. Complete Example

```jsx
import { useState, useMemo, useCallback, memo } from "react";

// Heavy child: re-renders only when its props change
const TodoList = memo(function TodoList({ todos, onToggle }) {
  console.log("TodoList rendered");
  return (
    <ul>
      {todos.map(t => (
        <li key={t.id}>
          <input
            type="checkbox"
            checked={t.done}
            onChange={() => onToggle(t.id)}
          />
          {t.text}
        </li>
      ))}
    </ul>
  );
});

function TodoApp({ allTodos: initial }) {
  const [todos, setTodos] = useState(initial);
  const [filter, setFilter] = useState("all");
  const [theme, setTheme] = useState("light");   // unrelated state

  // Stable function: doesn't depend on `todos` thanks to the updater form
  const handleToggle = useCallback(id => {
    setTodos(prev =>
      prev.map(t => (t.id === id ? { ...t, done: !t.done } : t))
    );
  }, []);

  // Cached derived list: recalculated only when todos or filter change
  const visibleTodos = useMemo(() => {
    if (filter === "done") return todos.filter(t => t.done);
    if (filter === "pending") return todos.filter(t => !t.done);
    return todos;
  }, [todos, filter]);

  return (
    <div className={theme}>
      <button onClick={() => setTheme(t => (t === "light" ? "dark" : "light"))}>
        Toggle theme
      </button>

      <select value={filter} onChange={e => setFilter(e.target.value)}>
        <option value="all">All</option>
        <option value="pending">Pending</option>
        <option value="done">Done</option>
      </select>

      <TodoList todos={visibleTodos} onToggle={handleToggle} />
    </div>
  );
}
```

What's happening:
- Toggling the **theme** re-renders `TodoApp`, but `visibleTodos` and `handleToggle` keep the same references, so the memoized `TodoList` **skips** its render
- Changing the **filter** or toggling a **todo** changes `visibleTodos`, so `TodoList` re-renders as needed
- The updater form (`prev => ...`) lets `handleToggle` have **no dependencies**, so it never changes

Remember: for a 20-item list, none of this is necessary. It becomes valuable when `TodoList` is genuinely expensive.

# 7. Custom hooks: extract and reuse logic

A **custom hook** is a JavaScript function whose name starts with `use` and that calls other hooks inside it. It lets you **extract stateful logic from a component** and reuse it anywhere.

> Components reuse **UI**. Custom hooks reuse **logic**.

---

## 1. The Problem: Repeated Logic

Imagine two components that both track whether the user is online:

```jsx
function StatusBar() {
  const [isOnline, setIsOnline] = useState(true);

  useEffect(() => {
    const on = () => setIsOnline(true);
    const off = () => setIsOnline(false);
    window.addEventListener("online", on);
    window.addEventListener("offline", off);
    return () => {
      window.removeEventListener("online", on);
      window.removeEventListener("offline", off);
    };
  }, []);

  return <h1>{isOnline ? "Online" : "Disconnected"}</h1>;
}

function SaveButton() {
  const [isOnline, setIsOnline] = useState(true);
  // ...the exact same 12 lines again...
  return <button disabled={!isOnline}>Save</button>;
}
```

Copy and pasting means bugs get fixed in one place but not the other, and each component is cluttered with plumbing it shouldn't care about.

---

## 2. The Solution: Extract a Custom Hook

```jsx
// useOnlineStatus.js
import { useState, useEffect } from "react";

export function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(true);

  useEffect(() => {
    const on = () => setIsOnline(true);
    const off = () => setIsOnline(false);
    window.addEventListener("online", on);
    window.addEventListener("offline", off);
    return () => {
      window.removeEventListener("online", on);
      window.removeEventListener("offline", off);
    };
  }, []);

  return isOnline;
}
```

```jsx
function StatusBar() {
  const isOnline = useOnlineStatus();
  return <h1>{isOnline ? "Online" : "Disconnected"}</h1>;
}

function SaveButton() {
  const isOnline = useOnlineStatus();
  return <button disabled={!isOnline}>Save</button>;
}
```

The components now read like a description of **what** they do. The hook holds **how** it works.

---

## 3. The Rules

### Rule 1: The name must start with `use`

```jsx
function useToggle() { }     // a hook
function toggle() { }        // just a function
```

The `use` prefix is a **convention that tools rely on**. The ESLint plugin `eslint-plugin-react-hooks` uses it to check the Rules of Hooks inside your function. Without it, mistakes go undetected.

Also, only name something `use...` if it **actually calls hooks**. A plain helper like `getFullName(user)` should not be called `useFullName`.

### Rule 2: Follow the Rules of Hooks

Inside a custom hook:
- Call hooks **only at the top level** (not in `if`, loops, or after early returns)
- Call hooks **only from components or other custom hooks**

### Rule 3: Call hooks, not hook-like functions, from components

A custom hook is called **during render**, like any other hook. Never call it inside event handlers, effects, or conditions.

```jsx
function Bad() {
  function handleClick() {
    const online = useOnlineStatus();   // wrong: hook inside a handler
  }
}
```

---

## 4. Hooks Share Logic, Not State

This is the most important concept. **Each call to a custom hook gets its own independent state.**

```jsx
function Form() {
  const firstName = useFormInput("Ana");
  const lastName = useFormInput("Silva");
  // two separate states, created by two separate calls
}
```

Using `useOnlineStatus()` in 10 components creates 10 separate `useState`s and 10 separate effects, not one shared value. A custom hook is like a **recipe**, and each component cooks its own meal.

If you need to **share the same state** between components, you need a different tool: lift state up, use **Context**, or use a state library (Zustand, Redux, etc.).

```jsx
// Shared state example: the provider holds the state ONCE
const { user } = useAuth();   // custom hook that reads from Context
```

---

## 5. Hooks Re-Run on Every Render

A custom hook's body runs **each time the component renders**, just like the component's own body. Inside it:
- State persists between renders (that's how `useState` works)
- It always receives the **latest arguments**
- Values it returns are **fresh each render** (unless memoized)

```jsx
function ChatRoom({ roomId }) {
  const [message, setMessage] = useState("");

  useChatConnection(roomId);   // roomId changes → the hook gets the new value
}
```

Because hooks pass **reactive values** through arguments, effects inside them can list those arguments as dependencies and stay in sync automatically.

---

## 6. Parameters and Return Values

A custom hook can take **any arguments** and return **anything**: a value, an array, an object, a function, or nothing.

### Return a single value

```jsx
const isOnline = useOnlineStatus();
const width = useWindowWidth();
const debouncedText = useDebounce(text, 500);
```

### Return an array (like `useState`)

Best when there are **two or three values** and callers will want to **rename them**:

```jsx
const [theme, setTheme] = useLocalStorage("theme", "light");
const [isOpen, toggle] = useToggle(false);
```

### Return an object

Best when there are **many values** or callers may need only some:

```jsx
const { data, loading, error, refetch } = useFetch(url);
```

An object is easier to extend later without breaking existing code, since order doesn't matter.

### Return nothing (just do a side effect)

```jsx
useDocumentTitle("Inbox (3)");
useEventListener("keydown", handleKey);
```

### Return functions: keep them stable

If a hook returns functions, wrap them in `useCallback` so consumers can safely use them in dependency arrays or pass them to memoized children:

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn(prev => !prev), []);
  const setTrue = useCallback(() => setOn(true), []);
  const setFalse = useCallback(() => setOn(false), []);
  return { on, toggle, setTrue, setFalse };
}
```

---

## 7. Useful Hooks to Build

### `useToggle`

```jsx
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue(v => !v), []);
  return [value, toggle];
}

const [isOpen, toggleOpen] = useToggle();
```

### `useLocalStorage`

```jsx
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const stored = localStorage.getItem(key);
      return stored !== null ? JSON.parse(stored) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // storage may be full or unavailable
    }
  }, [key, value]);

  return [value, setValue];
}

const [theme, setTheme] = useLocalStorage("theme", "light");
const [todos, setTodos] = useLocalStorage("todos", []);
```

It uses **lazy initialization** to read storage only once, and wraps access in `try/catch` because storage can fail (private mode, quota, invalid JSON).

### `useDebounce`

Delays updating a value until the user stops changing it. Perfect for search boxes:

```jsx
function useDebounce(value, delay = 500) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);   // typing again cancels the previous timer
  }, [value, delay]);

  return debounced;
}

function Search() {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 400);

  useEffect(() => {
    if (debouncedQuery) searchApi(debouncedQuery);
  }, [debouncedQuery]);   // runs once the user pauses typing

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

### `useFetch`

```jsx
function useFetch(url) {
  const [state, setState] = useState({ data: null, loading: true, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState({ data: null, loading: true, error: null });

    async function load() {
      try {
        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        setState({ data, loading: false, error: null });
      } catch (err) {
        if (err.name !== "AbortError") {
          setState({ data: null, loading: false, error: err.message });
        }
      }
    }

    load();
    return () => controller.abort();
  }, [url]);

  return state;
}

function Users() {
  const { data, loading, error } = useFetch("https://jsonplaceholder.typicode.com/users");

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  return <ul>{data.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

This is great for learning. In production, use **TanStack Query** or **SWR**, which add caching, deduplication, retries, and background refetching. Note that those libraries are themselves **custom hooks** (`useQuery`, `useSWR`).

### `useWindowSize`

```jsx
function useWindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    function handleResize() {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    }
    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return size;
}
```

### `useEventListener`

```jsx
function useEventListener(eventName, handler, element = window) {
  const savedHandler = useRef(handler);

  useEffect(() => {
    savedHandler.current = handler;     // always call the latest handler
  }, [handler]);

  useEffect(() => {
    const listener = event => savedHandler.current(event);
    element.addEventListener(eventName, listener);
    return () => element.removeEventListener(eventName, listener);
  }, [eventName, element]);
}

useEventListener("keydown", e => {
  if (e.key === "Escape") closeModal();
});
```

The **ref trick** keeps the listener attached once while still calling the newest handler, so you avoid stale closures and avoid re-subscribing on every render.

### `useOnClickOutside`

```jsx
function useOnClickOutside(ref, handler) {
  const savedHandler = useRef(handler);

  useEffect(() => {
    savedHandler.current = handler;
  }, [handler]);

  useEffect(() => {
    function listener(e) {
      if (!ref.current || ref.current.contains(e.target)) return;
      savedHandler.current(e);
    }
    document.addEventListener("mousedown", listener);
    return () => document.removeEventListener("mousedown", listener);
  }, [ref]);
}

function Dropdown() {
  const [open, setOpen] = useState(false);
  const ref = useRef(null);
  useOnClickOutside(ref, () => setOpen(false));

  return <div ref={ref}>...</div>;
}
```

### `usePrevious`

```jsx
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value;
  });
  return ref.current;   // the value from the previous render
}
```

### `useInterval`

```jsx
function useInterval(callback, delay) {
  const savedCallback = useRef(callback);

  useEffect(() => {
    savedCallback.current = callback;
  }, [callback]);

  useEffect(() => {
    if (delay === null) return;           // pass null to pause
    const id = setInterval(() => savedCallback.current(), delay);
    return () => clearInterval(id);
  }, [delay]);
}

useInterval(() => setSeconds(s => s + 1), isRunning ? 1000 : null);
```

### `useOnlineStatus` (the right way for external stores)

For subscribing to browser or external data sources, React provides **`useSyncExternalStore`**, which avoids tearing and works correctly with server rendering:

```jsx
import { useSyncExternalStore } from "react";

function subscribe(callback) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

export function useOnlineStatus() {
  return useSyncExternalStore(
    subscribe,
    () => navigator.onLine,   // client snapshot
    () => true                // server snapshot
  );
}
```

### `useMediaQuery`

```jsx
function useMediaQuery(query) {
  const [matches, setMatches] = useState(() => window.matchMedia(query).matches);

  useEffect(() => {
    const mql = window.matchMedia(query);
    const onChange = e => setMatches(e.matches);
    mql.addEventListener("change", onChange);
    setMatches(mql.matches);
    return () => mql.removeEventListener("change", onChange);
  }, [query]);

  return matches;
}

const isMobile = useMediaQuery("(max-width: 768px)");
```

### `useForm` (combining hooks)

```jsx
function useForm(initialValues) {
  const [values, setValues] = useState(initialValues);

  const handleChange = useCallback(e => {
    const { name, value, type, checked } = e.target;
    setValues(prev => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));
  }, []);

  const reset = useCallback(() => setValues(initialValues), [initialValues]);

  return { values, handleChange, reset, setValues };
}

function Signup() {
  const { values, handleChange, reset } = useForm({ name: "", email: "" });

  return (
    <form>
      <input name="name" value={values.name} onChange={handleChange} />
      <input name="email" value={values.email} onChange={handleChange} />
    </form>
  );
}
```

For real forms with validation, look at **React Hook Form**, itself a custom-hook-based library.

---

## 8. Hooks Compose

Custom hooks can **call other custom hooks**, which lets you build complex behavior from simple pieces.

```jsx
function useSearch(url) {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 400);                       // custom hook
  const { data, loading, error } = useFetch(
    debouncedQuery ? `${url}?q=${encodeURIComponent(debouncedQuery)}` : null
  );                                                                     // custom hook
  return { query, setQuery, results: data ?? [], loading, error };
}

function SearchPage() {
  const { query, setQuery, results, loading } = useSearch("/api/products");
  // component stays clean and focused on UI
}
```

Each hook does **one thing well**, and bigger hooks combine them.

---

## 9. Domain-Specific Hooks

Custom hooks aren't only for generic utilities. They're also a clean way to organize **application logic**:

```jsx
function useCart() {
  const { cart, dispatch } = useContext(CartContext);

  const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

  return {
    items: cart,
    total,
    add: item => dispatch({ type: "added", item }),
    remove: id => dispatch({ type: "removed", id }),
    clear: () => dispatch({ type: "cleared" }),
  };
}

function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used within AuthProvider");
  return ctx;
}

function useProducts(category) {
  return useQuery({
    queryKey: ["products", category],
    queryFn: () => api.getProducts(category),
  });
}
```

Components then call `useCart()`, `useAuth()`, and `useProducts()` without caring whether the data comes from Context, a reducer, or a server library. You can change the internals later and leave components untouched.

---

## 10. When to Extract a Custom Hook

Extract when:
- The **same stateful logic** appears in more than one component
- A component has a **block of related state, effects, and handlers** that forms a clear unit (even if used once), and extracting it gives it a **meaningful name**
- You want to **test** the logic separately
- You want to **hide a messy implementation** behind a simple interface
- You're repeating the **same `useEffect` setup/cleanup pattern**

### Extract with a clear purpose, not mechanically

A good hook has a **specific, well-named job**: `useOnlineStatus`, `useDebounce`, `useLocalStorage`.

Avoid vague lifecycle hooks like this:

```jsx
// Bad: it's just a wrapper that hides what's going on
function useMount(fn) {
  useEffect(() => { fn(); }, []);   // lint warnings get hidden, intent is lost
}
```

Prefer hooks that describe **what you are synchronizing or computing**, not **when** it runs.

### When NOT to extract

- The logic is used **once** and is short and clear. Inlining is fine.
- The hook would just wrap a **single built-in hook** with no added meaning
- You're creating abstractions "just in case" (wait until you see repetition)
- A **plain function** would do. If no hooks are called inside, it's not a hook.

---

## 11. Hooks vs. Other Reuse Patterns

| Pattern | Reuses | Notes |
|---|---|---|
| **Component** | UI (and its logic) | Use when you reuse markup too |
| **Custom hook** | Stateful logic | Use when only the logic is shared |
| **Plain function** | Pure computation | No hooks inside |
| **Context** | Shared **state** across the tree | Hooks don't share state |
| **HOC / render props** | Logic (older patterns) | Mostly replaced by hooks |
| **Library** | Complex, well-tested logic | TanStack Query, React Hook Form, Zustand |

---

## 12. Organizing Custom Hooks

```
src/
├── hooks/
│   ├── useToggle.js
│   ├── useDebounce.js
│   ├── useLocalStorage.js
│   └── useFetch.js
├── features/
│   └── cart/
│       ├── useCart.js         ← feature-specific hooks live with the feature
│       └── CartProvider.jsx
└── components/
```

- **One hook per file**, with the file named after the hook
- Generic hooks go in `hooks/`. Feature-specific hooks stay near the feature.
- Use **named exports** (`export function useToggle`), which are easier to find and refactor
- If you use TypeScript, the file extension is `.ts` (no JSX), or `.tsx` if the file contains JSX

---

## 13. Testing Custom Hooks

Hooks can't be called outside a component, so tests need a wrapper. **React Testing Library** provides `renderHook`:

```jsx
import { renderHook, act } from "@testing-library/react";
import { useToggle } from "./useToggle";

test("toggles the value", () => {
  const { result } = renderHook(() => useToggle(false));

  expect(result.current[0]).toBe(false);

  act(() => {
    result.current[1]();      // call toggle
  });

  expect(result.current[0]).toBe(true);
});
```

`act` makes sure state updates are processed before you check the result. For hooks that depend on a Provider, pass a `wrapper` option.

---

## 14. TypeScript Preview

```tsx
function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored !== null ? (JSON.parse(stored) as T) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;   // `as const` keeps the tuple type
}

const [count, setCount] = useLocalStorage<number>("count", 0);
```

`as const` makes TypeScript infer `[T, Dispatch<...>]` instead of an array union.

---

## 15. Existing Hook Libraries

You don't have to write everything yourself. Popular options include:

- **TanStack Query** or **SWR**: server data fetching and caching
- **React Hook Form**: forms and validation
- **react-use** and **usehooks-ts**: large collections of utility hooks
- **@uidotdev/usehooks**: a modern collection
- **Zustand / Jotai**: state hooks
- **React Router**: `useNavigate`, `useParams`, `useSearchParams`
- **Framer Motion**, **Radix UI**, **Headless UI**: UI behavior hooks

Check the maintenance status of any library before depending on it.


# 8. Hooks Rules

Hooks are regular JavaScript functions with **two strict usage rules**. React doesn't enforce them with special syntax. It relies on you following them, and an ESLint plugin helps catch mistakes.

> Hooks work because React tracks them by **the order they are called**. The rules exist to keep that order identical on every render.

---

## 1. The Two Rules

### Rule 1: Only call Hooks at the top level

Don't call Hooks inside:
- `if` / `else` / ternaries / `&&`
- loops (`for`, `while`, `map`)
- nested functions (event handlers, callbacks)
- after an early `return`
- `try` / `catch` / `finally` blocks
- callbacks passed to `useMemo`, `useEffect`, or `useReducer`

### Rule 2: Only call Hooks from React functions

Allowed places:
- **Function components** (names start with a capital letter)
- **Custom hooks** (names start with `use`)

Not allowed:
- Regular JavaScript functions
- Class components
- Event handlers
- Code outside any component (module level)

---

## 2. Why These Rules Exist

React doesn't know your hooks by **name**. In `const [count, setCount] = useState(0)`, nothing tells React "this is `count`." Instead, React stores each component's hook data in an **ordered list** and matches calls **by position**.

```jsx
function Profile() {
  const [name, setName] = useState("Ana");   // call #1
  const [age, setAge] = useState(25);        // call #2
  useEffect(() => { ... }, []);              // call #3
  const ref = useRef(null);                  // call #4
}
```

React's internal bookkeeping looks roughly like this:

```
Hook #1 → state: "Ana"
Hook #2 → state: 25
Hook #3 → effect: { deps: [] }
Hook #4 → ref: { current: null }
```

On every render, React runs the component again and says: "first hook call → give me slot #1, second call → slot #2," and so on. This only works if the **same hooks are called in the same order every time**.

### What breaks with a conditional hook

```jsx
function Profile({ isAdmin }) {
  const [name, setName] = useState("Ana");        // slot 1

  if (isAdmin) {
    const [role, setRole] = useState("admin");    // slot 2, but only sometimes
  }

  const [age, setAge] = useState(25);             // slot 2 or slot 3?
}
```

```
Render 1 (isAdmin = true):    #1 name, #2 role,  #3 age
Render 2 (isAdmin = false):   #1 name, #2 age    ← age asks for slot #2 and gets role's data!
```

The slots shift, and React hands the wrong state to the wrong variable. Depending on the situation, you get corrupted values, a crash, or an error like *"Rendered fewer hooks than expected"* or *"Rendered more hooks than during the previous render."*

---

## 3. Rule 1 in Detail: Common Violations and Fixes

### Violation: Hook inside a condition

```jsx
// Wrong
function Panel({ show }) {
  if (show) {
    const [open, setOpen] = useState(false);
  }
}

// Right: call the Hook always, use the condition afterward
function Panel({ show }) {
  const [open, setOpen] = useState(false);

  if (!show) return null;
  return <div>{open ? "Open" : "Closed"}</div>;
}
```

### Violation: Hook after an early return

```jsx
// Wrong: on some renders the Hook is skipped
function Profile({ user }) {
  if (!user) return <p>Loading...</p>;

  const [editing, setEditing] = useState(false);   // never reached when user is null
  return <p>{user.name}</p>;
}

// Right: all Hooks first, early returns after
function Profile({ user }) {
  const [editing, setEditing] = useState(false);

  if (!user) return <p>Loading...</p>;
  return <p>{user.name}</p>;
}
```

**Practical habit:** put **all** your Hooks at the top of the component, then do early returns and conditional rendering below them.

### Violation: Conditional logic that belongs *inside* the Hook

```jsx
// Wrong
if (isLoggedIn) {
  useEffect(() => {
    loadProfile();
  }, []);
}

// Right: the condition goes inside the effect
useEffect(() => {
  if (isLoggedIn) {
    loadProfile();
  }
}, [isLoggedIn]);
```

### Violation: Hook inside a loop

```jsx
// Wrong
function Form({ fields }) {
  return fields.map(field => {
    const [value, setValue] = useState("");     // number of calls changes with fields.length
    return <input key={field} value={value} onChange={e => setValue(e.target.value)} />;
  });
}

// Right, option 1: extract a component (each instance has its own Hooks)
function Field({ label }) {
  const [value, setValue] = useState("");
  return <input placeholder={label} value={value} onChange={e => setValue(e.target.value)} />;
}

function Form({ fields }) {
  return fields.map(field => <Field key={field} label={field} />);
}

// Right, option 2: one state holding all values
function Form({ fields }) {
  const [values, setValues] = useState({});

  return fields.map(field => (
    <input
      key={field}
      value={values[field] ?? ""}
      onChange={e => setValues({ ...values, [field]: e.target.value })}
    />
  ));
}
```

**The pattern:** when you need Hooks per item, **make the item a component**.

### Violation: Hook inside an event handler

```jsx
// Wrong
function Button() {
  function handleClick() {
    const [count, setCount] = useState(0);   // Hooks run during render, not on click
  }
  return <button onClick={handleClick}>Click</button>;
}

// Right: declare at the top level, use inside the handler
function Button() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }
  return <button onClick={handleClick}>Click</button>;
}
```

Event handlers run **after** rendering, in response to user actions. Hooks must run **during** rendering.

### Violation: Hook inside another Hook's callback

```jsx
// Wrong
useEffect(() => {
  const [data, setData] = useState(null);     // can't nest Hooks
}, []);

useMemo(() => {
  const theme = useContext(ThemeContext);     // wrong
  return compute(theme);
}, []);

// Right: call the inner Hook at the top level and pass the value in
const theme = useContext(ThemeContext);
const result = useMemo(() => compute(theme), [theme]);
```

### Violation: Hook inside `try` / `catch` / `finally`

```jsx
// Wrong
try {
  const [data, setData] = useState(null);
} catch (e) { }

// Right: call at the top, put risky code in handlers or effects
const [data, setData] = useState(null);

useEffect(() => {
  try {
    riskyOperation();
  } catch (e) {
    setError(e.message);
  }
}, []);
```

### Violation: Hook in a function called conditionally

```jsx
// Wrong
function Parent({ flag }) {
  const value = flag ? useCustomHook() : null;
}

// Right: always call, and let the hook handle the condition
function Parent({ flag }) {
  const value = useCustomHook(flag);   // hook decides what to do when flag is false
}
```

If you can't always call the Hook, the fix is usually to **move the code into a separate component** that you render conditionally:

```jsx
function Parent({ flag }) {
  return flag ? <ChildThatUsesHook /> : null;
}
```

Rendering a component conditionally is fine. Hooks are tied to the component instance, so when the component isn't rendered, its Hooks simply don't exist.

---

## 4. Rule 2 in Detail: Where Hooks Can Live

### Allowed

```jsx
// A function component
function Counter() {
  const [count, setCount] = useState(0);
}

// A custom hook
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  return width;
}
```

### Not allowed

```jsx
// A regular function: React doesn't know to track it
function getUserData() {
  const [user, setUser] = useState(null);   // error
}

// A class component
class Profile extends React.Component {
  render() {
    const [x, setX] = useState(0);          // error: Hooks don't work in classes
  }
}

// Module level, outside any component
const [theme, setTheme] = useState("light"); // error
```

### How to fix it

- If the function needs Hooks and is **logic only**: rename it with the **`use`** prefix (`useUserData`) and call it from a component or another hook
- If it returns **JSX**: make it a **component** with a capital letter and render it as `<UserData />`
- If it doesn't need Hooks: leave it as a **plain function**

### Class components and Hooks

Classes can't use Hooks. If you must use a class (for example, an error boundary, which still requires a class), put the Hook-based logic in a **function component** and render it inside the class, or use a library wrapper.

---

## 5. Why the Naming Convention Matters

The ESLint plugin and React both rely on naming:

| Name | Treated as |
|---|---|
| `Profile` (capital first letter) | A **component** |
| `useProfile` (starts with `use`) | A **custom hook** |
| `getProfile`, `profile` | A **regular function** |

The linter only checks the Rules of Hooks inside components and hooks. A function named `fetchUser` that secretly calls `useState` won't be checked or warned about, but it will still break at runtime. Always follow the naming convention.

The reverse also applies: don't name a function `use...` if it doesn't call any Hook, because it misleads readers and forces the rules on code that doesn't need them.

---

## 6. The `use` API Exception (React 19)

React 19 introduced **`use`**, an API that looks like a Hook but is allowed to break Rule 1 **partially**:

```jsx
import { use } from "react";

function Heading({ children }) {
  if (children == null) return null;

  const theme = use(ThemeContext);   // allowed after an early return
  return <h1 className={theme}>{children}</h1>;
}
```

```jsx
function List({ items, showTheme }) {
  if (showTheme) {
    const theme = use(ThemeContext);   // allowed inside a condition
  }
}
```

Details:
- `use` can be called in **conditions and loops**
- It still must be called from a **component or Hook**
- It **cannot** be called inside a **`try`/`catch`** block
- It reads **Context** or **Promises** (the latter works with Suspense)

All other hooks (`useState`, `useEffect`, `useRef`, `useContext`...) still follow the strict top-level rules.

---

## 7. Enforcing the Rules with ESLint

The package **`eslint-plugin-react-hooks`** checks your code. Vite's React template includes it by default.

It provides two main rules:

| Rule | Level | Checks |
|---|---|---|
| **`react-hooks/rules-of-hooks`** | Error | The two rules in this topic |
| **`react-hooks/exhaustive-deps`** | Warning | Dependency arrays of `useEffect`, `useMemo`, `useCallback` |

Example output:

```
React Hook "useState" is called conditionally. React Hooks must be called
in the exact same order in every component render.
```

Newer versions of the plugin may also include additional rules related to the React Compiler. Check the plugin's documentation for your installed version.

**Treat these lint errors as real bugs.** Don't disable them with `// eslint-disable-next-line`. If you feel the need to, the design usually needs to change (split a component, move logic into an effect, or use a key).

Also use your editor's ESLint integration (VS Code ESLint extension) so you see problems as you type.

---

## 8. Related: The Rules of React

The Rules of Hooks are part of a bigger set of expectations, the **Rules of React**. Following them lets React (and the React Compiler) optimize your app safely.

**1. Components and Hooks must be pure**
Same props, state, and context → same output. No side effects during render.
```jsx
let guest = 0;
function Cup() {
  guest = guest + 1;      // mutating an outside variable during render
  return <h2>Guest #{guest}</h2>;
}
```

**2. React calls components and Hooks, you don't**
```jsx
// Wrong
function App() {
  return <div>{Profile()}</div>;     // calling a component like a function
}
// Right
function App() {
  return <div><Profile /></div>;
}
```

**3. Don't pass Hooks around as regular values**
Hooks should be called directly, not treated as dynamic values (passed as props, stored in variables and chosen at runtime).
```jsx
// Wrong
function Button({ useData }) {
  const data = useData();            // which Hook is this? It can change between renders
}
```
If you need configurable behavior, pass **data or a callback**, or write a wrapper component per variant.

**4. Props and state are immutable**
Never mutate them. Create new copies.

**5. Values passed to Hooks (arguments) and returned from Hooks are immutable**
Don't modify an object after passing it to a Hook, or modify what a Hook returned.

**6. Don't mutate values after they've been used in JSX**
Compute everything first, then render.

---

## 9. Debugging Hook Errors

### Error: "Invalid hook call"

Full message: *"Invalid hook call. Hooks can only be called inside the body of a function component."*

Possible causes:
1. You called a Hook **outside a component** or hook (a handler, a plain function, a class)
2. **Mismatched React and React DOM versions**
3. **Multiple copies of React** in the project (often from a linked or duplicated package). Check with `npm ls react`
4. You **called a component as a function** (`Profile()`), so Hooks ran in the wrong context
5. A bundling issue in a library or monorepo

### Error: "Rendered fewer hooks than expected" / "Rendered more hooks than during the previous render"

Almost always a **conditional Hook** or an **early return before a Hook**. Search your component for Hooks below `if` statements or `return`s.

### Error: "Cannot read properties of null (reading 'useState')"

Usually caused by **duplicate React copies** or an Invalid hook call scenario. Run `npm ls react react-dom` and make sure there's a single version.

### Tips

- Read the **component stack** in the error message to find the component
- Look for `return` statements above any Hook
- Look for Hooks inside `if`, ternaries, `&&`, `map`, and handlers
- Run the ESLint rule and fix everything it reports before debugging further

---

## 10. Quick Mental Checklist

Before writing a Hook call, ask:

1. Am I at the **top level** of the component or custom hook body?
2. Is there any **`return`** above this line that might skip it?
3. Is it inside an **`if`, loop, ternary, `&&`, `try`**, or a **callback**?
4. Am I inside a **component** (capitalized) or a **`use...` function**?
5. Will the **same Hooks run in the same order** on every render?

If every answer is clean, you're following the rules.



