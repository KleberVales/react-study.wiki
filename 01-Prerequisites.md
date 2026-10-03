# 1. HTML e CSS
# 2. JavaScript
# 3. Node.js e npm
# 4. Assincronismo

---

.\
.\
.\
.\
.

---

# 1. HTML e CSS

# HTML and CSS for React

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
# 4. Assincronismo