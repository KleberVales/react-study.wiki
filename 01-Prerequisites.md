# 1. HTML e CSS

## 1.1 HTML
### Basic Structure
### Text Elements
### Lists
### Images and media
### Forms
### Semantic HTML
### Tables
### Generic Elements
### Important Attributes

## 1.2 CSS
### How to Apply CSS
### Selectors
### Text and color properties
### Units
### Box Model (fundamental)
### Display
### Flexbox (essential)
### Grid
### Positioning
### Responsiveness
### CSS Variables
### Basic Transitions and Animations
### Specificity and cascading

# 2. JavaScript

## 1. Variables and Data Types
## 2. Operators and Conditionals
## 3. Functions
## 4. Objects
## 5. Arrays
## 6. Destructuring
## 7. Spread and Rest (`...`)
## 8. Template Strings
## 9. Optional Chaining
## 10. Modules (`import` / `export`)
## 11. Asynchronous JavaScript
## 12. The DOM and Events (basic)
## 13. Other Useful Topics



# 3. Node.js e npm

## 1. What is Node.js?
## 2. Installing Node.js
## 3. Basic Terminal Commands
## 4. What is npm?
## 5. Essential npm Commands
## 6. The `package.json` File
## 7. Other Important Files and Folders
## 8. Semantic Versioning
## 9. Creating a React Project
## 10. Environment Variables
## 11. Common Problems
## 12. Optional: Node.js Itself

# 4. Asynchronization

## 1. Synchronous vs. Asynchronous
## 2. How It Works: The Event Loop (Basic Idea)
## 3. Callbacks (the Old Way)
## 4. Promises
## 5. `async` / `await` (the Modern Way)
## 6. Error Handling
## 7. The Fetch API
## 8. Running Promises in Parallel
## 9. Timers
## 10. Common Mistakes
## 11. Connection to React
## 12. Advanced Topics (Later)


---

.\
.\
.\
.\
.

---

# 1. HTML e CSS

Every React component ultimately produces HTML and is styled with CSS. Therefore, you don't need to be an expert, but you do need to master the essentials.

---

# HTML

## 1. Basic Structure

```html
<!DOCTYPE html>
<html lang="pt-BR">

<head>
<meta charset="UTF-8" />

<title>My Page</title>

</head>

<body>
<h1>Hello, World</h1>

</body>
</html>
```

- `head`: page information (title, metadata, CSS)
- `body`: visible content

## 2. Text Elements

- Titles: `h1` to `h6`
- Paragraph: `p`
- Emphasis: `strong`, `em`
- Line Break: `br`
- Links: `<a href="...">`

## 3. Lists
```html
<ul> <!-- unordered list -->

<li>Item</li>
</ul>

<ol> <!-- numbered list -->

<li>Item</li>
</ol>
```
Very important: in React you will generate `<li>` with `map`.

## 4. Images and media
```html
<img src="foto.jpg" alt="Image description" />
```
The `alt` attribute is essential for accessibility.

## 5. Forms
One of the most important topics for React:

```html
<form>

<label for="email">E-mail</label>

<input type="email" id="email" placeholder="your@email.com" />

<select>

<option value="sp">São Paulo</option>

</select>

<textarea></textarea>

<input type="checkbox" />
<input type="radio" />

<button type="submit">Submit</button>
</form>

```

Types of `input` to know: `text`, `email`, `password`, `number`, `date`, `checkbox`, `radio`.

## 6. Semantic HTML
Use the right tag for each function, instead of `div` for everything:

| Tag | Usage |
|---|---|
| `header` | Header |
| `nav` | Navigation menu |
| `main` | Main content |
| `section` | Content section |
| `article` | Standalone content |
| `aside` | Sidebar content |
| `footer` | Footer |

This improves accessibility and SEO.

## 7. Tables
`table`, `thead`, `tbody`, `tr`, `th`, `td`

## 8. Generic Elements
- `div`: generic block
- `span`: generic inline text

## 9. Important Attributes

`id`, `class`, `href`, `src`, `alt`, `type`, `value`, `disabled`, `required`

> **Attention:** In React, `class` becomes `className` and `for` becomes `htmlFor`, because JSX is JavaScript and these words are reserved.

---

# CSS

## 1. How to Apply CSS
```html
<!-- Inline (avoid) -->
<p style="color: red;">Text</p>

<!-- External file (most common) -->
<link rel="stylesheet" href="estilo.css" />
```

## 2. Selectors
```css
   p { } /* per tag */
   .card { } /* per class */
   #titulo { } /* per id */
   div p { } /* descendant */
   .btn:hover { } /* pseudo-class */
   a::after { } /* pseudo-element */
```

Prefer **classes** for styling. It's what you'll use most in React.

## 3. Text and color properties

```css
.title { 
   color: #333; 
   font-family: Arial, sans-serif; 
   font-size: 24px; 
   font-weight: bold; 
   text-align: center; 
   background-color: #f5f5f5;
}

```

## 4. Units
- `px`: fixed
- `rem`: relative to the base font size (recommended)
- `%`: relative to the parent element
- `vh` / `vw`: relative to the screen

## 5. Box Model (fundamental)

Every element is a box with 4 layers:

```
margin (outer space)
└ border (border)
└ padding (inner space)
└ content
```

```css
.box {

   margin: 16px;
   padding: 12px;
   border: 1px solid #ccc;
   border-radius: 8px;

}

* {
box-sizing: border-box; /* greatly simplifies size calculations */
}
```

## 6. Display

```css
display: block; /* occupies the entire line */
display: inline; /* stays on the line */
display: inline-block;

display: none; /* hides */
display: flex;

display: grid;

```

## 7. Flexbox (essential)

Aligns items in **one direction**. You will use this all the time.

``css
.container {
display: flex;
flex-direction: row; /* or column */
justify-content: space-between; /* primary axis */
align-items: center; /* secondary axis */
gap: 16px;

}
```

Classic example: centering something on the screen.

``css
.center {
display: flex;
justify-content: center;

align-items: center;
height: 100vh;

}
```

## 8. Grid

Organizes into **rows and columns**:

```css
.galeria {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 16px;

}
```

## 9. Positioning

```css
position: static; /* default */
position: relative;
position: absolute;
position: fixed; /* fixed on screen */
position: sticky; /* sticks when scrolling */
```

## 10. Responsiveness
Make the site work on mobile, tablet and desktop:

```css
.container {
width: 100%;
max-width: 1200px;
margin: 0 auto;

}

/* Media query */
@media (max-width: 768px) {

.menu {
flex-direction: column;

}
}
```

Tip: think **mobile first** (start with mobile and then adapt to larger screens).

## 11. CSS Variables

```css
:root {
--main-color: #6366f1;

}

.button {
background: var(--main-color);

}
```

## 12. Basic Transitions and Animations
```css
.button {
transition: background 0.3s;

}
.button:hover {
background: #4f46e5;
}
```

## 13. Specificity and cascading

Understanding which rule wins when there is a conflict:

`inline` > `#id` > `.class` > `tag`


# 2. JavaScript


React is "just JavaScript" with some extra syntax on top. The better you know JS, the easier React feels. Here's what to master, in order of importance.

---

## 1. Variables and Data Types

```javascript
const name = "Ana";      // cannot be reassigned (use by default)
let age = 25;            // can be reassigned
// avoid var
```

**Primitive types:** `string`, `number`, `boolean`, `null`, `undefined`

**Complex types:** `object`, `array`, `function`

**Key concept:** primitives are copied by value, objects and arrays are passed by **reference**. This is the root of many React bugs (like mutating state).

---

## 2. Operators and Conditionals

```javascript
// Equality: always use === (strict)
5 === "5"   // false
5 == "5"    // true (avoid)

// Conditionals
if (age >= 18) { } else { }

// Ternary (used constantly in JSX)
const status = age >= 18 ? "adult" : "minor";

// Logical operators
isLoggedIn && showDashboard();   // runs only if true
const user = name || "Guest";    // fallback if falsy
const city = address ?? "Unknown"; // fallback only if null/undefined
```

**Truthy/falsy:** falsy values are `false`, `0`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy.

---

## 3. Functions

```javascript
// Declaration
function sum(a, b) {
  return a + b;
}

// Arrow function (the standard in React)
const sum = (a, b) => a + b;

// Default parameters
const greet = (name = "Guest") => `Hello, ${name}`;
```

**Concepts to understand:**
- Return values and implicit returns
- Functions as values (you can pass them as arguments)
- **Callbacks**: functions passed to other functions (e.g., `onClick={handleClick}`)
- **Higher-order functions**: functions that receive or return functions
- **Closures**: a function remembers variables from where it was created (essential for understanding hooks)

```javascript
function counter() {
  let count = 0;
  return () => ++count;   // remembers "count"
}
const next = counter();
next(); // 1
next(); // 2
```

---

## 4. Objects

```javascript
const user = {
  name: "Ana",
  age: 25,
  address: { city: "São Paulo" },
  greet() { return `Hi, ${this.name}`; }
};

user.name;            // dot notation
user["age"];          // bracket notation
user.address.city;    // nested
```

Useful methods: `Object.keys()`, `Object.values()`, `Object.entries()`

---

## 5. Arrays

The basics: indexing, `push`, `pop`, `length`, `slice`, `splice`, `join`, `includes`.

The most important ones for React are the **iteration methods** (`map`, `filter`, `find`, `reduce`, `some`, `every`), which we covered earlier.

---

## 6. Destructuring

Extracts values from objects and arrays into variables. You'll see this in nearly every React component.

```javascript
// Objects
const { name, age } = user;
const { name: userName } = user;      // rename
const { city = "N/A" } = user.address; // default value

// Arrays
const [first, second] = [10, 20];

// In function parameters (this is how props work)
const Card = ({ title, price }) => { };

// useState uses array destructuring
const [count, setCount] = useState(0);
```

---

## 7. Spread and Rest (`...`)

```javascript
// Spread: copy/merge arrays and objects
const newArray = [...oldArray, 4];
const newUser = { ...user, age: 26 };   // copy and override

// Rest: collect the remaining values
const sumAll = (...numbers) => numbers.reduce((a, b) => a + b, 0);
const { name, ...others } = user;
```

**Why it matters:** in React you never mutate state directly. You create a new copy with spread.

```javascript
setUser({ ...user, age: 26 });
setItems([...items, newItem]);
```

---

## 8. Template Strings

```javascript
const message = `Hello, ${name}! You are ${age} years old.`;
```

Supports multiple lines and any JS expression inside `${}`.

---

## 9. Optional Chaining

Prevents errors when accessing properties that might not exist:

```javascript
user?.address?.city        // undefined instead of throwing an error
users?.[0]?.name
callback?.()               // calls only if it exists
```

Very common when working with API data that hasn't loaded yet.

---

## 10. Modules (`import` / `export`)

```javascript
// utils.js
export const sum = (a, b) => a + b;     // named export
export default function format() { }    // default export

// app.js
import format, { sum } from "./utils.js";
import React from "react";
```

In React, each component usually lives in its own file and uses `export default`.

---

## 11. Asynchronous JavaScript

Essential for calling APIs.

```javascript
// Promises
fetch("https://api.example.com/users")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));

// async/await (cleaner, preferred)
async function getUsers() {
  try {
    const response = await fetch("https://api.example.com/users");
    const data = await response.json();
    return data;
  } catch (error) {
    console.error(error);
  }
}
```

**Concepts to understand:**
- JavaScript is single-threaded, but non-blocking
- The **event loop** (at a basic level)
- `setTimeout` and `setInterval`
- `Promise.all` for parallel requests

---

## 12. The DOM and Events (basic)

Even though React abstracts the DOM, understanding it helps a lot.

```javascript
const button = document.querySelector("#btn");
button.addEventListener("click", (event) => {
  console.log("Clicked!");
});
```

Know these ideas: elements, selecting, events, the `event` object, `preventDefault()`, and event bubbling.

---

## 13. Other Useful Topics

- **Immutability**: creating new data instead of changing existing data
- **Scope**: global, function, and block scope (`let`/`const`)
- **`this` keyword**: less needed in modern React, but good to know
- **Classes**: only basic knowledge needed (old React used class components)
- **JSON**: `JSON.stringify()` and `JSON.parse()`
- **`localStorage`**: saving data in the browser
- **Error handling**: `try/catch/finally`
- **Date and Math objects**

---

## What to Prioritize

If you want to start React soon, make sure you're comfortable with these first:

1. Arrow functions
2. Array methods (`map`, `filter`)
3. Destructuring
4. Spread operator
5. `async/await` and `fetch`
6. Modules (`import`/`export`)
7. Ternary and `&&`
8. Optional chaining

---

## Suggested Practice

1. **Calculator** or **tip calculator**: functions, conditionals, DOM
2. **To-do list** (vanilla JS): arrays, objects, events, `localStorage`
3. **Weather or country app**: `fetch`, `async/await`, JSON, DOM updates
4. **Quiz game**: arrays, objects, state tracking
5. Solve small exercises on **Codewars** or **freeCodeCamp** using array methods

**Great resources:**
- **javascript.info**: the best free, in-depth guide
- **MDN Web Docs**: reference documentation
- **freeCodeCamp**: JavaScript Algorithms and Data Structures course
- **Eloquent JavaScript**: free online book


# 3. Node.js e npm


You don't need to master Node.js to learn React, but you'll use it as your development tool every day. Here's what to know.


## 1. What is Node.js?

Node.js lets you run JavaScript **outside the browser**, using the same V8 engine that powers Chrome.

**What it does for a React developer:**
- Runs your local development server (Vite, Next.js)
- Installs libraries
- Builds your project for production
- Runs tests and linters

React itself runs in the browser. Node is the tooling around it.


## 2. Installing Node.js

- Download the **LTS** (Long Term Support) version from **nodejs.org**
- Or use a version manager (recommended for flexibility): **nvm** (Mac/Linux), **nvm-windows**, or **fnm**

Verify the installation:

```bash
node -v
npm -v
```


## 3. Basic Terminal Commands

You'll need these to navigate and run projects:

```bash
pwd            # show current folder
ls             # list files (dir on Windows CMD)
cd folder      # enter a folder
cd ..          # go back one level
mkdir name     # create a folder
```

Useful shortcuts: **Tab** (autocomplete), **Ctrl + C** (stop a running process), **↑** (previous command).


## 4. What is npm?

**npm** (Node Package Manager) comes bundled with Node.js. It does two things:
- A **registry**: a huge online library of open-source packages (React itself is one)
- A **command-line tool** to install and manage them

Alternatives you'll see: **yarn**, **pnpm** (faster and saves disk space), and **bun**. They all work similarly, so learning npm is enough.


## 5. Essential npm Commands

```bash
   npm init -y                  # create a package.json
   npm install                  # install all dependencies of a project
   npm install axios            # install a package
   npm install -D vitest        # install as a dev dependency
   npm uninstall axios          # remove a package
   npm run dev                  # run a script
   npm run build                # build for production
   npm update                   # update packages
   npx create-something         # run a package without installing it globally
```

`npm install` can be shortened to `npm i`.


## 6. The `package.json` File

The "identity card" of your project. Here's a typical one from a Vite + React project:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "vite": "^5.4.0"
  }
}
```

- **`scripts`**: shortcuts you run with `npm run <name>`
- **`dependencies`**: packages needed for the app to run
- **`devDependencies`**: packages only needed during development (build tools, tests, linters)


## 7. Other Important Files and Folders

| Item | What it is |
|---|---|
| `node_modules/` | Where all installed packages live. Huge, never edit it, never commit it |
| `package-lock.json` | Locks exact versions so everyone gets the same install. **Do** commit it |
| `.gitignore` | Lists what Git should ignore (must include `node_modules`) |
| `.env` | Environment variables like API URLs and keys. Never commit secrets |

If `node_modules` breaks, the classic fix is to delete it and run `npm install` again.


## 8. Semantic Versioning

Versions look like `18.3.1` = **major.minor.patch**

- **Patch** (18.3.**1**): bug fixes
- **Minor** (18.**3**.0): new features, backward compatible
- **Major** (**18**.0.0): breaking changes

Symbols in `package.json`:
- `^18.3.1`: accepts minor and patch updates (most common)
- `~18.3.1`: accepts only patch updates
- `18.3.1`: exact version


## 9. Creating a React Project

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

This starts a dev server (usually at `http://localhost:5173`) with **hot reload**: the page updates as you save.


## 10. Environment Variables

Used for API URLs and configuration that change between environments:

```bash
# .env
VITE_API_URL=https://api.example.com
```

```javascript
// in your code (Vite)
const url = import.meta.env.VITE_API_URL;
```

In Vite, variables must start with `VITE_` to be exposed. **Never put secrets in frontend env variables**: anything shipped to the browser is visible to users.


## 11. Common Problems

- **`command not found: npm`**: Node isn't installed or isn't in your PATH
- **Port already in use**: another server is running; stop it or use another port
- **Dependency conflicts**: read the error, try `npm install --legacy-peer-deps` as a last resort
- **Weird errors after switching branches**: delete `node_modules` and reinstall
- **Permission errors**: avoid `sudo npm`; use nvm instead


## 12. Optional: Node.js Itself

Only if you want to go further (backend or fullstack):

- Running scripts: `node file.js`
- CommonJS (`require`) vs ES Modules (`import`)
- Built-in modules: `fs`, `path`, `http`
- Building APIs with **Express**, **Fastify**, or **NestJS**
- Connecting to databases


## What to Prioritize

1. Install Node (LTS) and check versions
2. Basic terminal navigation
3. `npm install`, `npm run dev`, `npm run build`
4. Understand `package.json` and `node_modules`
5. Use `.env` and `.gitignore` correctly


## Suggested Practice

1. Install Node and create a Vite + React project from scratch
2. Install a package (like `axios` or `dayjs`) and see how `package.json` changes
3. Add a custom script to `package.json` and run it
4. Delete `node_modules`, then restore it with `npm install`
5. Create a `.env` file and read a variable in your code

**Resources:** **nodejs.org/learn**, **docs.npmjs.com**, and the **Vite** docs at **vite.dev**.

# 4. Asynchronization

# Asynchronous JavaScript

Asynchronous code lets JavaScript start a slow task (like a network request) and keep running other code while it waits. In React, almost everything involving data (APIs, databases, timers) is asynchronous, so this topic is essential.

## 1. Synchronous vs. Asynchronous

**Synchronous:** each line waits for the previous one to finish.

```javascript
console.log("1");
console.log("2");
console.log("3");
// 1, 2, 3
```

**Asynchronous:** some tasks are started and finished later.

```javascript
console.log("1");
setTimeout(() => console.log("2"), 1000);
console.log("3");
// 1, 3, 2
```

Even though the timeout is 1 second, `"3"` prints before `"2"`. JavaScript doesn't stop and wait.

**Why it matters:** if JS waited for every API call, the page would freeze. Async keeps the UI responsive.


## 2. How It Works: The Event Loop (Basic Idea)

JavaScript is **single-threaded** (one thing at a time), but it handles waiting tasks cleverly:

1. **Call stack**: where your code runs, line by line
2. **Web APIs / background**: timers, network requests run here, outside the stack
3. **Queue**: when a task finishes, its callback waits in line
4. **Event loop**: moves callbacks from the queue to the stack when the stack is empty

```javascript
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C");
// A, C, B  (even with 0ms, B waits until the stack is empty)
```

**Detail worth knowing:** Promise callbacks (microtasks) run **before** `setTimeout` callbacks (macrotasks).


## 3. Callbacks (the Old Way)

A function passed to another function, to be called when the work finishes.

```javascript
function getUser(id, callback) {
  setTimeout(() => {
    callback({ id, name: "Ana" });
  }, 1000);
}

getUser(1, (user) => console.log(user));
```

**Problem: callback hell.** Nested async steps become hard to read:

```javascript
getUser(1, (user) => {
  getPosts(user.id, (posts) => {
    getComments(posts[0].id, (comments) => {
      // deeper and deeper...
    });
  });
});
```

Promises were created to fix this.


## 4. Promises

A **Promise** represents a value that will exist in the future. It has three states:

- **Pending**: still working
- **Fulfilled**: finished successfully
- **Rejected**: failed

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    const success = true;
    if (success) resolve("Data loaded");
    else reject("Something went wrong");
  }, 1000);
});

promise
  .then(result => console.log(result))   // runs on success
  .catch(error => console.error(error))  // runs on failure
  .finally(() => console.log("Done"));   // runs always
```

**Chaining** flattens callback hell:

```javascript
getUser(1)
  .then(user => getPosts(user.id))
  .then(posts => getComments(posts[0].id))
  .then(comments => console.log(comments))
  .catch(error => console.error(error));
```

Most of the time you **consume** promises (from `fetch`, Axios) rather than create them.

## 5. `async` / `await` (the Modern Way)

Syntax built on top of promises that makes async code look synchronous.

```javascript
async function loadData() {
  const response = await fetch("https://api.example.com/users");
  const data = await response.json();
  return data;
}
```

**Rules:**
- `await` only works inside an `async` function (or at the top level of ES modules)
- `await` pauses **that function** until the promise settles, not the whole program
- An `async` function **always returns a promise**

Arrow function version:

```javascript
const loadData = async () => {
  const response = await fetch(url);
  return response.json();
};
```

## 6. Error Handling

With `async/await`, use `try/catch/finally`:

```javascript
async function loadUsers() {
  try {
    const response = await fetch("https://api.example.com/users");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Failed:", error.message);
  } finally {
    console.log("Request finished");
  }
}
```

**Important gotcha:** `fetch` only rejects on **network failures**. A 404 or 500 response is **not** an error to `fetch`, so you must check `response.ok` yourself. (Axios throws on these automatically.)


## 7. The Fetch API

Built into browsers for HTTP requests.

```javascript
// GET
const response = await fetch("https://api.example.com/users");
const users = await response.json();

// POST
const response = await fetch("https://api.example.com/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Ana", age: 25 })
});
```

Other methods: `PUT`, `PATCH`, `DELETE`.

Know the basics of HTTP too: methods, status codes (200, 201, 400, 401, 404, 500), headers, and JSON.


## 8. Running Promises in Parallel

**Sequential** (slow, each waits for the previous):

```javascript
const users = await getUsers();
const products = await getProducts();
```

**Parallel** (faster, when requests are independent):

```javascript
const [users, products] = await Promise.all([
  getUsers(),
  getProducts()
]);
```

Other helpers:

| Method | Behavior |
|---|---|
| `Promise.all` | Waits for all; **fails if any fails** |
| `Promise.allSettled` | Waits for all; gives each result, success or failure |
| `Promise.race` | Returns the first one to finish |
| `Promise.any` | Returns the first one to **succeed** |


## 9. Timers

```javascript
const timeoutId = setTimeout(() => console.log("Once"), 2000);
clearTimeout(timeoutId);   // cancel it

const intervalId = setInterval(() => console.log("Repeat"), 1000);
clearInterval(intervalId); // stop it
```

In React, always **clear timers in the `useEffect` cleanup**, or you'll get memory leaks and bugs.


## 10. Common Mistakes

**Forgetting `await`:**
```javascript
const data = fetch(url).json();       // wrong
const data = await (await fetch(url)).json();  // right
```

**Using `await` inside `forEach`** (it doesn't wait):
```javascript
// wrong
items.forEach(async (item) => { await save(item); });

// right: sequential
for (const item of items) { await save(item); }

// right: parallel
await Promise.all(items.map(item => save(item)));
```

**Not handling errors:** unhandled rejections crash silently or break the app.

**Forgetting `response.ok`** with `fetch`.


## 11. Connection to React

This is where it all comes together:

```jsx
import { useState, useEffect } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function loadUsers() {
      try {
        const response = await fetch("https://api.example.com/users");
        if (!response.ok) throw new Error("Request failed");
        setUsers(await response.json());
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    loadUsers();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

**Notes:**
- The function passed to `useEffect` **cannot be `async` directly**, so define an async function inside and call it
- You'll always manage three states: **loading**, **error**, **data**
- Later, **TanStack Query** will handle most of this for you


## 12. Advanced Topics (Later)

- **AbortController**: cancel requests (avoids race conditions in React)
- **Axios**: popular alternative to `fetch`
- **Debouncing**: waiting before firing a request (search inputs)
- **Race conditions** in effects
- **Async iterators** and **generators** (rarely needed)
- **Web Workers**


## What to Prioritize

1. Understand sync vs. async and the basic event loop
2. Promises: `.then`, `.catch`, `.finally`
3. **`async/await` with `try/catch`** (most important)
4. `fetch` with `response.ok` and JSON
5. `Promise.all`
6. `setTimeout` and `setInterval` with cleanup


## Suggested Practice

1. Predict the output order of code mixing `console.log`, `setTimeout`, and promises
2. Build a function that returns a promise resolving after N seconds (a "sleep" function)
3. Fetch data from a public API (**PokéAPI**, **ViaCEP**, **JSONPlaceholder**) and display it
4. Handle errors: request a wrong URL and show a friendly message
5. Fetch from 3 endpoints at once with `Promise.all`
6. Build a search box that calls an API as you type

**Resources:** **javascript.info** (Promises, async/await chapters), **MDN: Using Promises**, and **Jake Archibald's event loop talk** ("In The Loop") on YouTube.


