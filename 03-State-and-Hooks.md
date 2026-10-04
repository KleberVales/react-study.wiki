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

# 4. useContext: share data without prop drilling

# 5. useReducer: more complex states

# 6. useMemo and useCallback: optimization

# 7. Custom hooks: extract and reuse logic

# 8. Hooks Rules