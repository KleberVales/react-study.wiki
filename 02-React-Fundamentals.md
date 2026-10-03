# 1. What is React and why use it (componentization, virtual DOM)

# 2. Creating a project (Vite is the most recommended option today)

# 3. JSX: syntax, expressions, rules

# 4. Components: functional, composition, reusability

# 5. Props: data passing, children, default values

# 6. Conditional rendering and lists with keys

# 7. Events: onClick, onChange, onSubmit

---

.\
.\
.\
.\
.

---

# 1. What is React and why use it (componentization, virtual DOM)


React is a **JavaScript library for building user interfaces**. It was created at Facebook (now Meta) in 2013 and is now one of the most widely used tools in frontend development.

Note the word **library**, not framework. React focuses on one thing: the UI layer. Routing, data fetching, and state management are handled by other tools (React Router, TanStack Query, Zustand), or by a framework built on React like Next.js.

---

## 1. The Problem React Solves

Before React, building interactive pages meant manipulating the DOM manually:

```javascript
// Vanilla JS: you describe HOW to update the page, step by step
const button = document.querySelector("#btn");
const counter = document.querySelector("#counter");
let count = 0;

button.addEventListener("click", () => {
  count++;
  counter.textContent = count;   // you must remember to update the screen
});
```

This works for small pages. In big apps, with dozens of pieces of data that appear in many places, it becomes a mess: you forget to update one spot, the screen and the data get out of sync, and bugs multiply.

---

## 2. Declarative vs. Imperative

This is the core idea of React.

- **Imperative** (vanilla JS): you tell the browser *how* to change the screen, step by step.
- **Declarative** (React): you describe *what* the screen should look like for a given state, and React figures out how to update it.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```

You never touch the DOM. You change the **state**, and the UI updates automatically.

> **UI = f(state)**: the interface is a function of your data.

---

## 3. Componentization

A **component** is a reusable, self-contained piece of UI. You build an app by combining small components, like LEGO blocks.

```jsx
function Button({ label }) {
  return <button className="btn">{label}</button>;
}

function ProductCard({ name, price }) {
  return (
    <div className="card">
      <h2>{name}</h2>
      <p>${price}</p>
      <Button label="Buy now" />
    </div>
  );
}

function App() {
  return (
    <div>
      <ProductCard name="Keyboard" price={49} />
      <ProductCard name="Mouse" price={25} />
      <ProductCard name="Monitor" price={199} />
    </div>
  );
}
```

One component, used three times with different data (**props**).

**Example of a page as a tree of components:**

```
App
├── Header
│   ├── Logo
│   └── Navbar
├── ProductList
│   ├── ProductCard
│   ├── ProductCard
│   └── ProductCard
└── Footer
```

**Benefits of components:**
- **Reusability**: write once, use anywhere
- **Maintainability**: fix a bug in one place and it's fixed everywhere
- **Isolation**: each piece has its own logic, markup, and styles
- **Readability**: small pieces are easier to understand than a giant HTML file
- **Team work**: different people can work on different components
- **Testability**: you can test each piece alone

---

## 4. The Virtual DOM

### First, what's the DOM?
The **DOM** (Document Object Model) is the browser's tree representation of your HTML. Changing it is relatively expensive because the browser may need to recalculate layout and repaint the screen.

### What's the Virtual DOM?
The **Virtual DOM** is a lightweight copy of the UI kept in memory as plain JavaScript objects.

```javascript
// Roughly what React keeps internally
{
  type: "button",
  props: { className: "btn", children: "Clicked 3 times" }
}
```

### How it works

1. State changes (e.g., the user clicks a button)
2. React builds a **new** virtual tree with the updated UI
3. React **compares** it with the previous one (this is called **diffing**, or reconciliation)
4. React finds the minimal set of differences
5. React updates **only those parts** of the real DOM

```
State changes
     ↓
New Virtual DOM  ←→  Old Virtual DOM   (diff)
     ↓
Only the changes are applied to the real DOM
```

**Example:** if you have a list of 1,000 items and one changes, React updates that one item, not the whole list.

### Important nuance
The Virtual DOM is not "magic fast." Its real value is that it lets you write declarative code **without** manually optimizing DOM updates, and React does the efficient thing for you. Other tools (Svelte, Solid) reach great performance without a virtual DOM, so don't think of it as the only reason React is good.

---

## 5. JSX

React lets you write markup inside JavaScript using **JSX**:

```jsx
const element = <h1>Hello, {name}!</h1>;
```

It's not HTML. It's syntax that compiles to JavaScript function calls. The idea is that markup and the logic that controls it live **together**, grouped by component, instead of separating HTML, CSS, and JS into different files by technology.

---

## 6. One-Way Data Flow

Data flows **down** from parent to child through props:

```
Parent (owns the data)
   │ props
   ▼
Child (receives and displays it)
```

Children cannot modify props. If a child needs to change something in the parent, the parent passes down a function. This makes data flow predictable and easy to debug: you always know where a value came from.

---

## 7. Why Use React

**Technical reasons**
- Declarative code that's easier to reason about
- Reusable components
- Predictable data flow
- Efficient updates through the Virtual DOM
- Huge ecosystem (routing, forms, state, UI kits, testing)
- Great developer tools (React DevTools, hot reload)
- Works with TypeScript very well

**Practical and career reasons**
- One of the **most in-demand** frontend skills in the job market
- Massive community: answers to almost any problem exist online
- Backed by Meta and a huge open-source community
- Backed by many large companies (Netflix, Airbnb, Instagram, Uber, Spotify and others use it)
- **React Native** lets you use the same concepts to build mobile apps
- **Next.js** lets you build fullstack apps with React
- Skills transfer: learning React makes it easier to learn Vue, Svelte, or Angular later

---

## 8. Trade-offs (When Not to Use It)

Being honest about the downsides:

- **Learning curve**: JSX, hooks, and the "React way of thinking" take time
- **Overkill for simple sites**: a static landing page or blog doesn't need React
- **Many decisions to make**: because it's only a library, you choose your own router, state manager, and so on
- **SEO and initial load**: pure client-side React renders in the browser, which can hurt SEO and first load. Frameworks like **Next.js** solve this with server rendering
- **Ecosystem churn**: best practices change over time

**Rule of thumb:** use React for interactive, data-heavy applications (dashboards, social apps, e-commerce, admin panels). For mostly static content, plain HTML or a tool like Astro may fit better.

---

## 9. React vs. Others (Quick Comparison)

| | React | Vue | Angular | Svelte |
|---|---|---|---|---|
| Type | Library | Framework | Full framework | Compiler/framework |
| Language | JS/TS + JSX | JS/TS + templates | TypeScript | JS/TS + templates |
| Learning curve | Medium | Easier | Steeper | Easier |
| Job market | Very large | Medium | Large | Smaller |
| Flexibility | High | Medium | Opinionated | Medium |

No option is "best." React is the safest choice for job opportunities and community support.

---

## 10. Key Terms to Know

| Term | Meaning |
|---|---|
| **Component** | Reusable piece of UI, written as a function |
| **Props** | Data passed from parent to child |
| **State** | Data that changes over time and triggers re-renders |
| **Render** | Running a component to produce its UI description |
| **Virtual DOM** | In-memory representation of the UI |
| **Reconciliation** | The process of diffing and updating the real DOM |
| **JSX** | Markup-like syntax inside JavaScript |
| **Hook** | Special function (`useState`, `useEffect`) that adds features to components |



# 2. Creating a project (Vite is the most recommended option today)

# 3. JSX: syntax, expressions, rules


**JSX** (JavaScript XML) is a syntax extension that lets you write markup inside JavaScript. It looks like HTML, but it is not HTML. A build tool (Vite uses a compiler like esbuild/Babel/SWC) converts it into regular JavaScript function calls before the browser sees it.

---

## 1. What JSX Looks Like

```jsx
const element = <h1 className="title">Hello, React!</h1>;
```

The compiler turns it into something like:

```javascript
const element = jsx("h1", { className: "title", children: "Hello, React!" });
```

You could write React without JSX, but it would be painful. JSX keeps the markup and the logic that controls it **together** in the same component.

---

## 2. Basic Syntax Rules

### Rule 1: Return a single root element

A component must return **one** parent element.

```jsx
// Wrong: two siblings
return (
  <h1>Title</h1>
  <p>Text</p>
);

// Right: wrap in a div
return (
  <div>
    <h1>Title</h1>
    <p>Text</p>
  </div>
);
```

### Fragments: a wrapper that adds no extra HTML

If you don't want an extra `div` in the page, use a **Fragment**:

```jsx
return (
  <>
    <h1>Title</h1>
    <p>Text</p>
  </>
);
```

`<>...</>` is shorthand for `<Fragment>...</Fragment>`. Use the long form when you need a `key`:

```jsx
import { Fragment } from "react";

<Fragment key={item.id}>
  <dt>{item.term}</dt>
  <dd>{item.description}</dd>
</Fragment>
```

### Rule 2: Close every tag

HTML lets you skip closing some tags. JSX does not.

```jsx
<img src="photo.jpg" alt="Photo" />
<input type="text" />
<br />
```

Self-closing tags need the `/` at the end. Components follow the same rule: `<Header />`.

### Rule 3: Use camelCase for attributes

Because JSX becomes JavaScript, attribute names follow JavaScript conventions.

| HTML | JSX |
|---|---|
| `class` | `className` |
| `for` | `htmlFor` |
| `onclick` | `onClick` |
| `onchange` | `onChange` |
| `tabindex` | `tabIndex` |
| `maxlength` | `maxLength` |
| `readonly` | `readOnly` |
| `autofocus` | `autoFocus` |

Exceptions: `data-*` and `aria-*` attributes keep their hyphens (`data-id`, `aria-label`).

### Rule 4: Components start with a capital letter

```jsx
<div />       // lowercase: built-in HTML element
<Header />    // uppercase: your component
```

If you write `<header />`, React treats it as the HTML tag. If you write `<Header />`, it looks for a component named `Header`.

### Rule 5: Wrap multi-line JSX in parentheses

```jsx
return (
  <div>
    <h1>Hello</h1>
  </div>
);
```

Without parentheses, a line break after `return` can make JavaScript return `undefined` (automatic semicolon insertion).

---

## 3. Expressions with `{ }`

Curly braces let you **embed JavaScript** inside JSX. Anything that produces a value works.

```jsx
const name = "Ana";
const price = 49.9;

<h1>Hello, {name}!</h1>
<p>Total: ${price * 2}</p>
<p>{name.toUpperCase()}</p>
<p>{2 + 2}</p>
<p>{new Date().getFullYear()}</p>
<p>{formatPrice(price)}</p>
```

### Where you can use `{ }`

**1. As content between tags:**
```jsx
<p>{message}</p>
```

**2. As attribute values:**
```jsx
<img src={user.avatar} alt={user.name} />
<button disabled={isLoading}>Save</button>
<a href={`/users/${user.id}`}>Profile</a>
```

**Don't mix quotes and braces.** Use one or the other:
```jsx
<img src="photo.jpg" />      // fixed string: quotes
<img src={photoUrl} />       // dynamic value: braces
<img src="{photoUrl}" />     // wrong: this is a literal string
```

### What you can't put inside `{ }`

Only **expressions** (things that produce a value). **Statements** like `if`, `for`, and `switch` don't work directly:

```jsx
// Wrong
<p>{ if (isAdmin) { "Admin" } }</p>

// Right: use a ternary
<p>{isAdmin ? "Admin" : "User"}</p>
```

### What gets rendered

| Value | Result |
|---|---|
| strings, numbers | Displayed |
| `true`, `false`, `null`, `undefined` | **Nothing** (ignored) |
| arrays | Each item is rendered |
| objects | **Error** ("Objects are not valid as a React child") |

```jsx
<p>{user}</p>            // error if user is an object
<p>{user.name}</p>       // right
<p>{JSON.stringify(user)}</p>  // fine for debugging
```

**Gotcha with `0`:** the number `0` **is** rendered (more on this below).

---

## 4. Double Curly Braces: Inline Styles

When you see `{{ }}`, it isn't special syntax. It's an **object** inside the expression braces.

```jsx
<div style={{ color: "red", fontSize: "20px", marginTop: 10 }}>
  Styled text
</div>
```

- Outer `{}`: "JavaScript expression starts here"
- Inner `{}`: a JavaScript object

**Rules for the `style` prop:**
- It takes an **object**, not a string
- Property names are **camelCase**: `backgroundColor`, not `background-color`
- Numbers become pixels automatically: `marginTop: 10` → `10px`
- Prefer CSS classes for most styling; use inline styles for dynamic values

```jsx
<div style={{ width: `${progress}%` }} />
```

---

## 5. Conditional Rendering

### Ternary operator

```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```

### Logical AND (`&&`): show something or nothing

```jsx
{isAdmin && <AdminPanel />}
{items.length > 0 && <List items={items} />}
```

**The `0` trap:**
```jsx
{count && <Badge />}       // if count is 0, it renders "0"!
{count > 0 && <Badge />}   // right
```

### Early return

```jsx
function Profile({ user }) {
  if (!user) return <p>Loading...</p>;

  return <h1>{user.name}</h1>;
}
```

### Variables holding JSX

```jsx
let content;
if (status === "loading") content = <Spinner />;
else if (status === "error") content = <ErrorMessage />;
else content = <Data />;

return <div>{content}</div>;
```

### Rendering nothing

```jsx
return null;
```

---

## 6. Rendering Lists

Use `map` to turn arrays into JSX. Each item needs a unique `key`.

```jsx
const fruits = [
  { id: 1, name: "Apple" },
  { id: 2, name: "Banana" },
];

<ul>
  {fruits.map(fruit => (
    <li key={fruit.id}>{fruit.name}</li>
  ))}
</ul>
```

**About `key`:**
- It helps React track which items changed, were added, or were removed
- Use a **stable, unique** value like a database `id`
- Avoid using the array index when the list can be reordered, filtered, or edited
- The `key` goes on the **outermost element returned** by `map`
- `key` is not passed to your component as a prop

Filtering and mapping together:

```jsx
{products
  .filter(p => p.inStock)
  .map(p => <ProductCard key={p.id} {...p} />)}
```

---

## 7. Passing Props

```jsx
<Button label="Save" size="large" disabled />
<Button label={text} onClick={handleSave} count={5} />
<Button config={{ color: "blue" }} items={[1, 2, 3]} />
```

- **String literals** use quotes: `label="Save"`
- **Everything else** uses braces: numbers, booleans, variables, functions, objects, arrays
- A prop with no value is `true`: `<Button disabled />` is the same as `disabled={true}`

### Spread props

```jsx
const props = { label: "Save", size: "large" };
<Button {...props} />
```

Use it carefully. Spreading everything can hide what a component actually receives.

### Children

Content between tags is available as `children`:

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Title</h2>
  <p>Content</p>
</Card>
```

---

## 8. Events in JSX

Pass a **function**, don't call it.

```jsx
<button onClick={handleClick}>Click</button>           // right
<button onClick={handleClick()}>Click</button>         // wrong: runs immediately

// Inline arrow function: needed to pass arguments
<button onClick={() => deleteItem(item.id)}>Delete</button>
```

Prevent form submission default behavior:

```jsx
function handleSubmit(event) {
  event.preventDefault();
  // ...
}

<form onSubmit={handleSubmit}>...</form>
```

---

## 9. Comments in JSX

Inside JSX, comments need braces:

```jsx
return (
  <div>
    {/* This is a comment inside JSX */}
    <h1>Title</h1>
  </div>
);
```

Outside JSX (in the JavaScript part), normal `//` and `/* */` comments work.

---

## 10. Whitespace Behavior

JSX trims whitespace and line breaks at the beginning and end of lines. To keep a space between elements on separate lines, use `{" "}`:

```jsx
<p>
  Hello, <strong>{name}</strong>
  {" "}
  welcome back.
</p>
```

---

## 11. Special Characters

Use `&nbsp;`, `&copy;` and similar HTML entities directly, or use `{"\u00A0"}`. To show a literal curly brace, put it inside a string expression: `{"{"}`.

---

## 12. JSX Is Safe from Injection

React **escapes** values embedded in JSX before rendering them, which protects against XSS (cross-site scripting).

```jsx
const input = "<script>alert('hacked')</script>";
<p>{input}</p>   // shown as plain text, not executed
```

The exception is `dangerouslySetInnerHTML`, named that way as a warning. Avoid it unless you fully control or sanitize the content.

---

## 13. JSX Is an Expression

Because JSX compiles to values, you can treat it like any other value:

```jsx
const title = <h1>Hello</h1>;                    // store in a variable
const list = items.map(i => <li key={i}>{i}</li>);   // build arrays
function getIcon() { return <Icon />; }          // return from functions
<Layout header={<Header />} />                   // pass as props
```

# 4. Components: functional, composition, reusability


A **component** is a JavaScript function that returns JSX. It's the main building block of every React app: you build a UI by writing small components and combining them into bigger ones.

---

## 1. What Is a Component?

```jsx
function Welcome() {
  return <h1>Hello, world!</h1>;
}
```

That's a complete component. Use it like an HTML tag:

```jsx
<Welcome />
```

A component:
- Is a **function** (name starts with a capital letter)
- **Returns JSX** (or `null` to render nothing)
- Can receive data through **props**
- Can remember data through **state** (using hooks)
- Can be used as many times as you want

---

## 2. Functional Components

### Ways to write them

```jsx
// Function declaration (most common)
function Greeting({ name }) {
  return <h2>Hello, {name}!</h2>;
}

// Arrow function
const Greeting = ({ name }) => {
  return <h2>Hello, {name}!</h2>;
};

// Arrow function with implicit return
const Greeting = ({ name }) => <h2>Hello, {name}!</h2>;
```

All three behave the same. Pick one style and stay consistent. Function declarations are slightly easier to read in stack traces and are hoisted.

### Class components (legacy)

Before hooks (2019), components were written as classes:

```jsx
class Greeting extends React.Component {
  render() {
    return <h2>Hello, {this.props.name}!</h2>;
  }
}
```

You'll see them in old code, but **write functional components** for everything new. Hooks only work in functional components.

---

## 3. Rules of Components

### Rule 1: Capitalize the name
```jsx
function userCard() {}   // wrong: React treats <userCard /> as an HTML tag
function UserCard() {}   // right
```

### Rule 2: Define components at the top level
Never declare a component inside another component.

```jsx
// Wrong: Child is recreated on every render, losing its state
function Parent() {
  function Child() {
    return <p>Hi</p>;
  }
  return <Child />;
}

// Right
function Child() {
  return <p>Hi</p>;
}

function Parent() {
  return <Child />;
}
```

### Rule 3: Keep components pure
A component should return the same JSX for the same props and state, and shouldn't change things outside itself while rendering.

```jsx
// Wrong: mutates an external variable during render
let count = 0;
function Counter() {
  count++;
  return <p>{count}</p>;
}

// Right: use state for data that changes
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

Side effects (API calls, timers, subscriptions) belong in **event handlers** or **`useEffect`**, not in the render body.

### Rule 4: Never call components as functions
```jsx
{Greeting({ name: "Ana" })}   // wrong
<Greeting name="Ana" />       // right
```

### Rule 5: One component, one file (usually)
Small helper components can share a file, but the common convention is one component per file, named after the component, using `export default`.

---

## 4. Props: Passing Data to Components

Props are the **inputs** of a component, passed like HTML attributes.

```jsx
function ProductCard({ name, price, inStock = true }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>${price}</p>
      {!inStock && <span>Out of stock</span>}
    </div>
  );
}

<ProductCard name="Keyboard" price={49} />
<ProductCard name="Monitor" price={199} inStock={false} />
```

Key points:
- Props arrive as **one object**, and destructuring in the parameter list is the common style
- You can set **default values** in the destructuring
- Props are **read-only**: a component never changes its own props
- Props can be **anything**: strings, numbers, objects, arrays, functions, even other components

```jsx
// Without destructuring (same thing)
function ProductCard(props) {
  return <h3>{props.name}</h3>;
}
```

### Passing functions as props

This is how a child communicates **up** to its parent:

```jsx
function Parent() {
  function handleDelete(id) {
    console.log("Deleting", id);
  }
  return <Item id={5} onDelete={handleDelete} />;
}

function Item({ id, onDelete }) {
  return <button onClick={() => onDelete(id)}>Delete</button>;
}
```

Naming convention: props that receive functions start with `on` (`onDelete`, `onSave`), and the handler inside the parent starts with `handle` (`handleDelete`).

---

## 5. The `children` Prop

Whatever you put **between** a component's tags becomes `children`.

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
    </div>
  );
}

<Card title="Profile">
  <img src="avatar.png" alt="Avatar" />
  <p>Software developer</p>
</Card>
```

`children` can be text, elements, other components, arrays, or a mix. This is the foundation of flexible, reusable layouts.

---

## 6. Composition

**Composition** means building complex UIs by **combining** simple components, instead of making one giant component or relying on inheritance.

### Containment (using `children`)

```jsx
function Layout({ children }) {
  return (
    <div className="layout">
      <Header />
      <main>{children}</main>
      <Footer />
    </div>
  );
}

function HomePage() {
  return (
    <Layout>
      <h1>Welcome</h1>
      <ProductList />
    </Layout>
  );
}
```

`Layout` doesn't know or care what goes inside. That's what makes it reusable.

### Slots (components as props)

When you need several "holes," pass JSX through named props:

```jsx
function Page({ header, sidebar, children }) {
  return (
    <div className="page">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<Page
  header={<Navbar />}
  sidebar={<Filters />}
>
  <ProductGrid />
</Page>
```

### Specialization (a specific version of a generic component)

```jsx
function Button({ children, variant = "primary", ...rest }) {
  return <button className={`btn btn-${variant}`} {...rest}>{children}</button>;
}

function DeleteButton(props) {
  return <Button variant="danger" {...props}>Delete</Button>;
}
```

### Composition over inheritance
React's team recommends **composition** for sharing behavior. You almost never need class inheritance. If two components share logic, extract a **custom hook** or a shared child component.

### Example: a page as a component tree

```jsx
function App() {
  return (
    <Layout>
      <SearchBar />
      <ProductList>
        {products.map(p => (
          <ProductCard key={p.id} {...p}>
            <AddToCartButton productId={p.id} />
          </ProductCard>
        ))}
      </ProductList>
    </Layout>
  );
}
```

---

## 7. Reusability

A good reusable component is written **once** and works in many places with different data.

### Step 1: Spot repetition

```jsx
// Repetitive
<div className="card">
  <h3>Keyboard</h3>
  <p>$49</p>
</div>
<div className="card">
  <h3>Mouse</h3>
  <p>$25</p>
</div>
```

### Step 2: Extract and parameterize

```jsx
function ProductCard({ name, price }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>${price}</p>
    </div>
  );
}
```

### Step 3: Use it with data

```jsx
{products.map(p => (
  <ProductCard key={p.id} name={p.name} price={p.price} />
))}
```

### Designing a flexible component

A reusable `Button`:

```jsx
function Button({
  children,
  variant = "primary",
  size = "md",
  disabled = false,
  onClick,
  ...rest
}) {
  return (
    <button
      className={`btn btn-${variant} btn-${size}`}
      disabled={disabled}
      onClick={onClick}
      {...rest}
    >
      {children}
    </button>
  );
}

<Button>Save</Button>
<Button variant="danger" size="sm" onClick={handleDelete}>Delete</Button>
<Button type="submit" disabled={loading}>Send</Button>
```

Techniques used here:
- **Default values** so simple uses stay simple
- **Variants** to change appearance via props
- **`children`** instead of a `label` prop, so content can be text or icons
- **`...rest`** to forward extra attributes (`type`, `aria-label`, `id`) to the underlying element

### Reuse logic, too

Components reuse **UI**. **Custom hooks** reuse **logic**:

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = () => setOn(prev => !prev);
  return [on, toggle];
}
```

---

## 8. When to Split a Component

Create a new component when:
- The same JSX appears **more than once**
- A component becomes **long or hard to read** (a rough sign: past 100–150 lines)
- A piece has **its own state or logic**
- A piece has a **clear name and purpose** ("this is the SearchBar")
- You want to **test or reuse** it separately

**Don't over-split.** Tiny components that are used once and add no clarity just create files to jump between. Split when it helps readability or reuse.

### Example: refactoring

```jsx
// Before: one big component
function Dashboard() {
  return (
    <div>
      <header>...</header>
      <nav>...</nav>
      <section>... stats ...</section>
      <section>... table ...</section>
      <footer>...</footer>
    </div>
  );
}

// After
function Dashboard() {
  return (
    <div>
      <Header />
      <Sidebar />
      <StatsOverview />
      <OrdersTable />
      <Footer />
    </div>
  );
}
```

---

## 9. Component Organization

A common folder structure for small and medium projects:

```
src/
├── components/
│   ├── Button.jsx
│   ├── Card.jsx
│   ├── Navbar.jsx
│   └── ProductCard.jsx
├── pages/
│   ├── Home.jsx
│   └── Products.jsx
└── App.jsx
```

For larger projects, group by **feature**:

```
src/
├── features/
│   ├── products/
│   │   ├── ProductCard.jsx
│   │   ├── ProductList.jsx
│   │   └── useProducts.js
│   └── cart/
└── components/        ← shared UI (Button, Modal, Input)
```

**Types of components** you'll naturally notice:
- **UI/presentational**: only display things (`Button`, `Card`)
- **Container/smart**: fetch data and manage state (`ProductsPage`)
- **Layout**: arrange other components (`Layout`, `Sidebar`)
- **Pages**: one per route

---

## 10. Common Patterns (Preview)

You'll meet these later, but it's useful to recognize them:

- **Compound components**: related components that work together (`<Tabs>`, `<Tabs.Tab>`, `<Tabs.Panel>`)
- **Render props**: passing a function that returns JSX
- **Controlled components**: parent controls the value through props
- **Higher-order components (HOCs)**: older pattern, mostly replaced by hooks

# 5. Props: data passing, children, default values


**Props** (short for "properties") are the inputs of a component. They let a parent pass data and behavior down to a child, so the same component can render different things.

> If a component is a function, props are its **arguments**.

---

## 1. What Are Props?

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

<Greeting name="Ana" />
<Greeting name="Carlos" />
```

Under the hood, React collects all attributes into **one object** and passes it as the first argument:

```jsx
<Greeting name="Ana" age={25} />
// React calls: Greeting({ name: "Ana", age: 25 })
```

That's why you can read them two ways:

```jsx
// 1. The props object
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// 2. Destructuring (the common style)
function Greeting({ name, age }) {
  return <h1>Hello, {name}!</h1>;
}
```

---

## 2. Passing Data

### Different types of values

```jsx
<Profile
  name="Ana"                          // string (quotes)
  age={25}                            // number (braces)
  isAdmin={true}                      // boolean
  isOnline                            // shorthand for isOnline={true}
  hobbies={["music", "chess"]}        // array
  address={{ city: "São Paulo" }}     // object (double braces)
  onSave={handleSave}                 // function
  icon={<StarIcon />}                 // JSX element
  avatar={user.avatar}                // variable or expression
/>
```

**Rule of thumb:** string literals use quotes. Everything else uses braces.

### Spread syntax: pass an object as props

```jsx
const user = { name: "Ana", age: 25, city: "São Paulo" };

<Profile {...user} />
// same as: <Profile name="Ana" age={25} city="São Paulo" />
```

Handy, but use it with care. Spreading everything makes it unclear what a component actually needs.

### Passing props through layers

```jsx
function App() {
  const user = { name: "Ana" };
  return <Page user={user} />;
}

function Page({ user }) {
  return <Header user={user} />;
}

function Header({ user }) {
  return <p>{user.name}</p>;
}
```

When many layers only forward data they don't use, that's called **prop drilling**. Fixes include composition (see section 5) and **Context** (a later topic).

---

## 3. Props Are Read-Only

A component must **never modify its own props.**

```jsx
function Greeting({ name }) {
  name = name.toUpperCase();   // reassigning is a bad habit
  props.name = "x";            // mutating: breaks React's rules
  return <h1>{name}</h1>;
}

// Right: compute a new value
function Greeting({ name }) {
  const displayName = name.toUpperCase();
  return <h1>{displayName}</h1>;
}
```

This is the **pure function** idea from earlier: same input, same output.

### How do values change then?
- **State** holds data that changes over time
- When state changes, the parent re-renders and passes **new props** to the child

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <Display value={count} />   {/* gets new props each render */}
    </>
  );
}
```

**Props vs. State**

| | Props | State |
|---|---|---|
| Owned by | The **parent** | The **component itself** |
| Can the component change it? | No | Yes (via setter) |
| Purpose | Configure a component | Remember changing data |

---

## 4. Default Values

When a prop isn't passed, its value is `undefined`. Defaults provide a fallback.

### The modern way: default parameters in destructuring

```jsx
function Button({ label = "Click me", variant = "primary", size = "md" }) {
  return <button className={`btn btn-${variant} btn-${size}`}>{label}</button>;
}

<Button />                     // label "Click me", variant "primary", size "md"
<Button label="Save" />        // label "Save", others default
<Button size="lg" />
```

### Important details

**Defaults only apply to `undefined`.** They do **not** apply to `null`, `0`, `""`, or `false`:

```jsx
function Counter({ start = 10 }) {
  return <p>{start}</p>;
}

<Counter />                  // 10
<Counter start={undefined}/> // 10
<Counter start={null} />     // null: nothing renders
<Counter start={0} />        // 0
```

**Defaults for objects or arrays:** be careful, because `= {}` or `= []` creates a **new object on every render**, which can cause unnecessary re-renders or effect loops when passed to hooks:

```jsx
// Creates a new array every render
function List({ items = [] }) { }

// Stable reference
const EMPTY = [];
function List({ items = EMPTY }) { }
```

For simple display components this rarely matters, but it's good to know.

**Nested defaults:**

```jsx
function Card({ user: { name = "Guest", role = "viewer" } = {} }) {
  return <p>{name} ({role})</p>;
}
```

### `defaultProps` (old way)

```jsx
Button.defaultProps = { variant: "primary" };   // avoid
```

`defaultProps` is **deprecated for function components** and removed in React 19. You'll see it in older tutorials, so just use default parameters.

### Defaults vs. required props

If a prop is essential, don't hide the problem behind a default. In TypeScript you mark it required, and without TypeScript you can document it with a comment or validate it:

```tsx
type ButtonProps = {
  label: string;               // required
  variant?: "primary" | "danger";  // optional
};
```

(Types come in the TypeScript topic. The older `prop-types` package does a similar job in JavaScript but is rarely used now.)

---

## 5. The `children` Prop

Anything between a component's opening and closing tags becomes `props.children`.

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Title</h2>
  <p>Some text</p>
</Card>
```

`children` can be:

```jsx
<Card>Just text</Card>                      // a string
<Card><p>An element</p></Card>              // one element
<Card><Title /><Body /></Card>              // several elements
<Card>{items.map(i => <Item key={i} />)}</Card>  // an array
<Card>{isOpen && <Menu />}</Card>           // conditional
<Card />                                    // undefined (nothing)
```

### Why children matter
They make components **generic**. `Card` doesn't need to know what's inside. That solves **prop drilling** in many cases:

```jsx
// Drilling: Layout must receive `user` just to pass it down
<Layout user={user} />

// Composition: App passes the finished element
<Layout>
  <Avatar user={user} />
</Layout>
```

### Combining children with other props

```jsx
function Modal({ title, isOpen, onClose, children }) {
  if (!isOpen) return null;

  return (
    <div className="modal">
      <header>
        <h2>{title}</h2>
        <button onClick={onClose}>×</button>
      </header>
      <div className="modal-body">{children}</div>
    </div>
  );
}

<Modal title="Delete item?" isOpen={show} onClose={() => setShow(false)}>
  <p>This action cannot be undone.</p>
  <button onClick={confirmDelete}>Confirm</button>
</Modal>
```

### Named "slots": JSX in other props

When you need multiple insertion points, pass JSX through regular props:

```jsx
function Panel({ header, footer, children }) {
  return (
    <section>
      <div className="header">{header}</div>
      <div className="body">{children}</div>
      <div className="footer">{footer}</div>
    </section>
  );
}

<Panel
  header={<h2>Settings</h2>}
  footer={<button>Save</button>}
>
  <Form />
</Panel>
```

### Children as a function (render props)

Sometimes the child is a function, so the parent can pass data back:

```jsx
function MouseTracker({ children }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}>
      {children(pos)}
    </div>
  );
}

<MouseTracker>
  {pos => <p>Mouse at {pos.x}, {pos.y}</p>}
</MouseTracker>
```

This is the **render props** pattern. It's less common now since custom hooks cover most cases, but you'll meet it in libraries.

### Working with children (advanced)

`React.Children` helpers (`map`, `count`, `toArray`) exist but are rarely needed and can be fragile. Prefer passing explicit props or using composition.

---

## 6. Passing Functions (Callbacks) as Props

Data flows **down** via props. To send information **up**, the parent passes a function and the child calls it.

```jsx
function TodoApp() {
  const [todos, setTodos] = useState([]);

  function handleAdd(text) {
    setTodos([...todos, { id: Date.now(), text }]);
  }

  return (
    <>
      <TodoForm onAdd={handleAdd} />
      <TodoList todos={todos} />
    </>
  );
}

function TodoForm({ onAdd }) {
  const [text, setText] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    onAdd(text);      // child calls the parent's function
    setText("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={e => setText(e.target.value)} />
      <button>Add</button>
    </form>
  );
}
```

**Naming conventions:**
- Props that receive functions: `onSomething` (`onAdd`, `onChange`, `onDelete`)
- Handlers defined in the parent: `handleSomething`

**Passing arguments:**

```jsx
{todos.map(todo => (
  <TodoItem
    key={todo.id}
    todo={todo}
    onDelete={() => handleDelete(todo.id)}   // wrap to bind the id
  />
))}

// or let the child pass the id back:
<TodoItem todo={todo} onDelete={handleDelete} />
// inside TodoItem: onClick={() => onDelete(todo.id)}
```

---

## 7. Forwarding Extra Props with `...rest`

Reusable UI components should accept standard HTML attributes without listing each one:

```jsx
function Input({ label, ...rest }) {
  return (
    <label>
      {label}
      <input {...rest} />
    </label>
  );
}

<Input label="Email" type="email" placeholder="you@mail.com" required />
```

`label` is pulled out, and everything else (`type`, `placeholder`, `required`) goes straight to `<input>`.

**Order matters:**

```jsx
<button className="btn" {...rest} />   // rest can override className
<button {...rest} className="btn" />   // className always "btn"
```

**Merging classNames** is a common need:

```jsx
function Button({ className = "", ...rest }) {
  return <button className={`btn ${className}`} {...rest} />;
}
```

(Libraries like **clsx** or **classnames** make this cleaner.)

### `ref` as a prop
In React 19, function components can receive `ref` as a regular prop. In earlier versions you needed `forwardRef`. You'll learn this with `useRef`.

---

## 8. Special Props You Can't Read

- **`key`**: used by React to identify list items. It is **not** passed to your component. If the child needs the id, pass it separately (`<Item key={id} id={id} />`).
- **`ref`**: handled specially in older React versions (see above).

---

## 9. Props Design Tips

**Keep the API small.** Few, clear props beat many confusing ones.

**Prefer meaningful names.** `isLoading`, `onSubmit`, `variant`, not `flag1` or `data2`.

**Booleans start with `is`, `has`, `should`:** `isOpen`, `hasError`, `disabled`.

**Avoid boolean explosion.** Instead of `primary`, `danger`, `success` as separate booleans, use one prop:

```jsx
<Button variant="danger" />
```

**Pass what the component needs, not more.**

```jsx
// Needs the entire user object just to show the name
<Welcome user={user} />

// Simpler and more reusable
<Welcome name={user.name} />
```

Passing the whole object is fine when the component really uses many fields.

**Don't copy props into state** unless you truly need an editable initial value:

```jsx
// Anti-pattern: state won't update when the prop changes
const [name, setName] = useState(props.name);

// Just use the prop directly, or derive values from it
```

**Too many props?** If a component takes 10+ props, consider composition (`children`, slots), grouping related props in an object, or splitting the component.

**Pass objects/arrays sparingly inline:** `style={{...}}` or `items={[1,2,3]}` creates new references each render. This is fine for basics, and only matters for performance tuning later.

# 6. Conditional rendering and lists with keys

# 7. Events: onClick, onChange, onSubmit
