# 1. What is React and why use it (componentization, virtual DOM)

## 1. The Problem React Solves
## 2. Declarative vs. Imperative
## 3. Componentization
## 4. The Virtual DOM
## 5. JSX
## 6. One-Way Data Flow
## 7. Why Use React
## 8. Trade-offs (When Not to Use It)
## 9. React vs. Others (Quick Comparison)

# 2. Creating a project (Vite is the most recommended option today)

# 3. JSX: syntax, expressions, rules

## 1. What JSX Looks Like
## 2. Basic Syntax Rules
## 3. Expressions with `{ }`
## 4. Double Curly Braces: Inline Styles
## 5. Conditional Rendering
## 6. Rendering Lists
## 7. Passing Props
## 8. Events in JSX
## 9. Comments in JSX
## 10. Whitespace Behavior
## 11. Special Characters
## 12. JSX Is Safe from Injection
## 13. JSX Is an Expression


# 4. Components: functional, composition, reusability

## 1. What Is a Component?
## 2. Functional Components
## 3. Rules of Components
## 4. Props: Passing Data to Components
## 5. The `children` Prop
## 6. Composition
## 7. Reusability
## 8. When to Split a Component
## 9. Component Organization
## 10. Common Patterns (Preview)

# 5. Props: data passing, children, default values

## 1. What Are Props?
## 2. Passing Data
## 3. Props Are Read-Only
## 4. Default Values
## 5. The `children` Prop
## 6. Passing Functions (Callbacks) as Props
## 7. Forwarding Extra Props with `...rest`
## 8. Special Props You Can't Read
## 9. Props Design Tips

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


Real apps constantly decide **what to show** (logged in or not, loading or loaded, empty or full) and **how many to show** (a list of products, messages, users). These are two of the most common things you'll do in React.

---

## Part 1: Conditional Rendering

In React there is no special template syntax like `v-if` or `*ngIf`. You use **plain JavaScript** (`if`, ternary, `&&`) to decide what JSX to return.

## 1. `if` Statements (Outside JSX)

Best for larger decisions, since you can use any statement:

```jsx
function Profile({ user }) {
  if (!user) {
    return <p>Please log in.</p>;
  }

  return <h1>Welcome, {user.name}!</h1>;
}
```

This is called an **early return**. It keeps the main case unindented and easy to read.

#### Returning `null`

A component can render **nothing** by returning `null`:

```jsx
function Banner({ message }) {
  if (!message) return null;
  return <div className="banner">{message}</div>;
}
```

---

## 2. Ternary Operator (`condition ? A : B`)

The go-to choice **inside JSX** when you need one of two outputs:

```jsx
<p>{isLoggedIn ? "Welcome back!" : "Please sign in."}</p>

{isLoggedIn ? <Dashboard /> : <Login />}
```

#### Switching attributes and styles

```jsx
<button className={isActive ? "tab active" : "tab"}>Home</button>
<input disabled={isLoading ? true : false} />   // simplify: disabled={isLoading}
<div style={{ color: hasError ? "red" : "green" }}>Status</div>
```

#### Multi-line ternary

```jsx
{isLoading ? (
  <Spinner />
) : (
  <Content data={data} />
)}
```

#### Avoid nesting ternaries

```jsx
// Hard to read
{status === "loading" ? <Spinner /> : status === "error" ? <Error /> : <Data />}
```

Use `if` statements or a variable instead (see below).

---

## 3. Logical AND (`&&`): Show or Nothing

When there's no "else" case:

```jsx
{isAdmin && <AdminPanel />}
{hasNotifications && <Badge count={count} />}
{error && <p className="error">{error}</p>}
```

How it works: if the left side is truthy, JavaScript returns the right side. If it's falsy, it returns the left side, and React renders nothing for `false`, `null`, or `undefined`.

### The `0` trap

```jsx
{count && <Badge />}        // if count is 0, it renders "0" on screen
{count > 0 && <Badge />}    // right
{!!count && <Badge />}      // right: converts to boolean
{count ? <Badge /> : null}  // right
```

Same for empty strings and `NaN`. Always make the left side a **real boolean**.

```jsx
{items.length && <List />}      // renders 0 when empty
{items.length > 0 && <List />}  // right
```

---

## 4. Logical OR (`||`) and Nullish Coalescing (`??`)

For **fallback values**:

```jsx
<p>{user.nickname || "Anonymous"}</p>      // falls back for "", 0, null, undefined
<p>{user.age ?? "Unknown"}</p>             // falls back only for null/undefined
```

Use `??` when `0` or `""` are valid values.

---

## 5. Storing JSX in Variables

Useful for multiple branches:

```jsx
function Status({ status }) {
  let content;

  if (status === "loading") {
    content = <Spinner />;
  } else if (status === "error") {
    content = <ErrorMessage />;
  } else if (status === "empty") {
    content = <EmptyState />;
  } else {
    content = <DataTable />;
  }

  return <section>{content}</section>;
}
```

---

## 6. Lookup Objects and `switch`

When mapping one value to many outputs, an object is cleaner than a chain of conditionals:

```jsx
const icons = {
  success: <CheckIcon />,
  warning: <WarningIcon />,
  error: <ErrorIcon />,
};

function Alert({ type, message }) {
  return (
    <div className={`alert ${type}`}>
      {icons[type]}
      {message}
    </div>
  );
}
```

`switch` also works inside a helper function:

```jsx
function renderStep(step) {
  switch (step) {
    case 1: return <StepOne />;
    case 2: return <StepTwo />;
    default: return <Done />;
  }
}

return <div>{renderStep(currentStep)}</div>;
```

---

## 7. Extracting Conditional Logic into Components

If the conditions get messy, move them into a small component:

```jsx
function ItemStatus({ item }) {
  if (item.isPacked) return <span>✓ Packed</span>;
  return <span>Pending</span>;
}

<li>{item.name} <ItemStatus item={item} /></li>
```

---

## 8. The Classic Trio: Loading, Error, Data

Almost every data-fetching component has these states:

```jsx
function Users() {
  const { data, isLoading, error } = useUsers();

  if (isLoading) return <Spinner />;
  if (error) return <p>Something went wrong: {error.message}</p>;
  if (data.length === 0) return <p>No users found.</p>;

  return (
    <ul>
      {data.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

Don't forget the **empty state**. Users should see a helpful message instead of a blank screen.

---

## 9. Conditional Rendering and State Preservation

Important to understand: React preserves state **by position in the tree**.

```jsx
{isFancy ? <Counter isFancy /> : <Counter />}
```

Both branches render `<Counter>` in the same position, so React treats it as the **same component** and **keeps its state** when `isFancy` toggles.

If you want it to **reset**, give each a different `key`:

```jsx
{isFancy ? <Counter key="fancy" /> : <Counter key="plain" />}
```

Conversely, rendering `null` in one branch **destroys** the component and its state:

```jsx
{show && <Counter />}   // Counter's state is lost every time show becomes false
```

If you only want to **hide** it while keeping state, use CSS (`display: none`) or lift the state up.

---

## 10. Conditional Rendering Cheat Sheet

| Situation | Best tool |
|---|---|
| Show A or B | Ternary: `cond ? <A /> : <B />` |
| Show A or nothing | `cond && <A />` |
| Bail out early | `if (!x) return null;` |
| Many branches | `if/else` with a variable, or lookup object |
| Fallback value | `value ?? "default"` or `value \|\| "default"` |
| Toggle class/style | Ternary in the attribute |
| Complex logic | Extract a component |

---

# Part 2: Lists and Keys

## 11. Rendering a List with `map`

Convert an array into an array of JSX elements:

```jsx
const fruits = ["Apple", "Banana", "Cherry"];

function FruitList() {
  return (
    <ul>
      {fruits.map(fruit => (
        <li key={fruit}>{fruit}</li>
      ))}
    </ul>
  );
}
```

React renders an array of elements just like separate siblings.

### Lists of objects

```jsx
const products = [
  { id: 1, name: "Keyboard", price: 49 },
  { id: 2, name: "Mouse", price: 25 },
  { id: 3, name: "Monitor", price: 199 },
];

<div className="grid">
  {products.map(product => (
    <ProductCard
      key={product.id}
      name={product.name}
      price={product.price}
    />
  ))}
</div>
```

### Implicit vs. explicit return in `map`

```jsx
// Parentheses: implicit return of JSX
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}

// Braces: you need `return`
{items.map(item => {
  const label = item.name.toUpperCase();
  return <li key={item.id}>{label}</li>;
})}
```

Forgetting `return` inside braces is a very common bug (nothing renders).

---

## 12. Filtering, Sorting, and Transforming

Chain array methods **before** rendering:

```jsx
const visible = products
  .filter(p => p.inStock)
  .filter(p => p.name.toLowerCase().includes(search.toLowerCase()))
  .sort((a, b) => a.price - b.price);

return (
  <ul>
    {visible.map(p => <li key={p.id}>{p.name}</li>)}
  </ul>
);
```

**Warning about `sort`:** it **mutates** the original array. Copy it first:

```jsx
const sorted = [...products].sort((a, b) => a.price - b.price);
// or use toSorted() in modern environments
const sorted2 = products.toSorted((a, b) => a.price - b.price);
```

Mutating state or props directly is a bug in React.

### Showing an empty state

```jsx
{visible.length > 0 ? (
  <ul>{visible.map(p => <li key={p.id}>{p.name}</li>)}</ul>
) : (
  <p>No products found.</p>
)}
```

### Rendering a "nested" list

```jsx
{categories.map(category => (
  <section key={category.id}>
    <h2>{category.name}</h2>
    <ul>
      {category.items.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  </section>
))}
```

Each level of `map` needs its own `key` (unique among its **siblings**).

---

## 13. Keys: What and Why

A **key** is a special string or number that identifies each item in a list across renders.

```jsx
<li key={product.id}>...</li>
```

### Why does React need it?

When the list changes, React compares the old and new versions. Keys tell it **which item is which**, so it can:
- Keep the right **state and DOM nodes** attached to the right item
- Move, add, or remove only what changed
- Avoid bugs where inputs, focus, or animations jump to the wrong item

### What happens without keys?
React shows a console warning ("Each child in a list should have a unique key") and falls back to using **position**. That can produce subtle, confusing bugs.

### Example of a key bug

A list of inputs without stable keys:

```jsx
// Using index as key
{items.map((item, index) => (
  <li key={index}>
    <input defaultValue={item.name} />
  </li>
))}
```

If you delete the first item, React sees "the item at position 0 now has different data" and **reuses the input DOM node** at index 0. What you typed in the input of the deleted row may now appear in another row.

With stable ids, React correctly removes the right node.

---

## 14. Rules for Keys

### 1. Keys must be **unique among siblings**
They don't need to be globally unique, only within the same array.

```jsx
// Fine: same keys in different lists
<ul>{teamA.map(p => <li key={p.id}>{p.name}</li>)}</ul>
<ul>{teamB.map(p => <li key={p.id}>{p.name}</li>)}</ul>
```

### 2. Keys must be **stable**
The same item should get the same key on every render.

```jsx
// Wrong: new random key every render, so everything is recreated
{items.map(item => <li key={Math.random()}>{item.name}</li>)}
```

### 3. Don't generate keys during render
`Math.random()`, `crypto.randomUUID()`, and `Date.now()` inside `map` create new keys every render. Generate the id **once**, when the data is created:

```jsx
function handleAdd(text) {
  setTodos([...todos, { id: crypto.randomUUID(), text }]);
}
```

### 4. Keys go on the **outermost element** in `map`

```jsx
{products.map(p => (
  <ProductCard key={p.id} {...p} />      // key on the component
))}

{products.map(p => (
  <div key={p.id}>                       // key on the wrapper div
    <h3>{p.name}</h3>
    <p>{p.price}</p>
  </div>
))}
```

### 5. `key` is not a prop
Your component doesn't receive it. If the child needs the id, pass it separately:

```jsx
<ProductCard key={p.id} id={p.id} />
```

---

## 15. Where Do Keys Come From?

| Source | Example |
|---|---|
| **Database / API ids** (best) | `user.id`, `product.sku` |
| **Locally generated ids** | `crypto.randomUUID()` when creating the item |
| **A unique field in the data** | email, username, slug (if guaranteed unique) |
| **Index** (last resort) | `key={index}` |

### When is the index acceptable?

Using the array index is only safe when **all** of these are true:
1. The list is **static** (never reordered, filtered, inserted into, or removed from)
2. Items have **no state or inputs**
3. Items have no stable id

A fixed menu rendered from a constant array is a good example. For anything dynamic, use real ids.

---

## 16. Fragments with Keys

If each item needs to render **multiple sibling elements** without a wrapper, use the long form of Fragment, because the shorthand `<>` can't take a key:

```jsx
import { Fragment } from "react";

{terms.map(item => (
  <Fragment key={item.id}>
    <dt>{item.term}</dt>
    <dd>{item.definition}</dd>
  </Fragment>
))}
```

---

## 17. Updating Lists in State

Immutable patterns using array methods (these tie into the earlier "array methods" topic):

```jsx
const [todos, setTodos] = useState([]);

// Add
setTodos([...todos, newTodo]);                       // to the end
setTodos([newTodo, ...todos]);                       // to the start

// Remove
setTodos(todos.filter(t => t.id !== id));

// Update one item
setTodos(todos.map(t =>
  t.id === id ? { ...t, done: !t.done } : t
));

// Insert at a position
setTodos([...todos.slice(0, index), newTodo, ...todos.slice(index)]);

// Clear
setTodos([]);
```

Never use `push`, `splice`, or direct assignment on state arrays.

---

## 18. Complete Example

```jsx
import { useState } from "react";

const initialTodos = [
  { id: 1, text: "Learn JSX", done: true },
  { id: 2, text: "Learn props", done: false },
  { id: 3, text: "Learn lists", done: false },
];

function TodoApp() {
  const [todos, setTodos] = useState(initialTodos);
  const [filter, setFilter] = useState("all");

  function toggle(id) {
    setTodos(todos.map(t => (t.id === id ? { ...t, done: !t.done } : t)));
  }

  function remove(id) {
    setTodos(todos.filter(t => t.id !== id));
  }

  const visible = todos.filter(t => {
    if (filter === "done") return t.done;
    if (filter === "pending") return !t.done;
    return true;
  });

  return (
    <div>
      <div>
        {["all", "pending", "done"].map(f => (
          <button
            key={f}
            className={filter === f ? "active" : ""}
            onClick={() => setFilter(f)}
          >
            {f}
          </button>
        ))}
      </div>

      {visible.length === 0 ? (
        <p>Nothing here.</p>
      ) : (
        <ul>
          {visible.map(todo => (
            <li key={todo.id}>
              <input
                type="checkbox"
                checked={todo.done}
                onChange={() => toggle(todo.id)}
              />
              <span style={{ textDecoration: todo.done ? "line-through" : "none" }}>
                {todo.text}
              </span>
              <button onClick={() => remove(todo.id)}>Delete</button>
            </li>
          ))}
        </ul>
      )}

      <p>{todos.filter(t => !t.done).length} remaining</p>
    </div>
  );
}
```

This single example uses ternaries, early empty-state handling, `map` with keys, conditional styles, and immutable updates.

---

## 19. Keys Beyond Lists: Resetting State

A `key` on **any** component tells React "this is a different instance." Changing the key **resets** the component's state:

```jsx
<Profile key={userId} userId={userId} />
```

When `userId` changes, React unmounts the old `Profile` and mounts a fresh one, clearing any form inputs or internal state. This is a clean alternative to writing `useEffect` code to reset state manually.

# 7. Events: onClick, onChange, onSubmit


**Events** are how users interact with your app: clicking, typing, submitting forms, hovering, pressing keys. In React you attach **event handlers** (functions) to elements, and those handlers usually update **state**, which updates the UI.

> Note: these examples use `useState` to make events useful. You'll learn it in depth in the next topic. For now, read `const [x, setX] = useState(initial)` as "a value, and a function to change it."

---

## 1. Basic Syntax

```jsx
function LikeButton() {
  function handleClick() {
    alert("Liked!");
  }

  return <button onClick={handleClick}>Like</button>;
}
```

### Differences from HTML

| HTML | React (JSX) |
|---|---|
| `onclick="handle()"` | `onClick={handle}` |
| Lowercase | **camelCase** (`onClick`, `onChange`, `onMouseEnter`) |
| String of code | A **function** inside braces |

### The most important rule: pass the function, don't call it

```jsx
<button onClick={handleClick}>OK</button>       // right: passes the function
<button onClick={handleClick()}>Wrong</button>  // wrong: runs during render
<button onClick={() => handleClick()}>OK</button> // right: arrow function wrapper
```

With `handleClick()`, the function runs **while rendering**, not on click. React is just receiving whatever the function returned (usually `undefined`).

---

## 2. Ways to Write Handlers

```jsx
// 1. Named function (best for anything non-trivial)
function handleClick() {
  console.log("clicked");
}
<button onClick={handleClick}>Click</button>

// 2. Inline arrow function (fine for short logic)
<button onClick={() => console.log("clicked")}>Click</button>

// 3. Arrow function stored in a variable
const handleClick = () => console.log("clicked");
```

Handlers are usually defined **inside** the component, so they can access props and state.

**Naming conventions:**
- Handler functions: `handleClick`, `handleSubmit`, `handleNameChange`
- Props that receive handlers: `onClick`, `onSubmit`, `onDelete`

---

## 3. `onClick`

Fires when the user clicks an element (mouse, touch, or keyboard activation on buttons).

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### Use the right element for clickable things

```jsx
<button onClick={handle}>Save</button>     // right: accessible, keyboard-friendly
<div onClick={handle}>Save</div>           // avoid: not focusable, no keyboard support
```

Use `<button>` for actions and `<a>` / `<Link>` for navigation. A clickable `div` fails for keyboard and screen reader users.

### Passing arguments to handlers

Wrap the call in an arrow function:

```jsx
function handleDelete(id) {
  console.log("Deleting", id);
}

{items.map(item => (
  <li key={item.id}>
    {item.name}
    <button onClick={() => handleDelete(item.id)}>Delete</button>
  </li>
))}
```

Passing `onClick={handleDelete(item.id)}` would run it immediately for every item during render.

### Passing handlers to child components

```jsx
function Parent() {
  function handleSave() {
    console.log("saved");
  }
  return <Child onSave={handleSave} />;
}

function Child({ onSave }) {
  return <button onClick={onSave}>Save</button>;
}
```

**Remember:** `onClick` on a **component** (`<Button onClick={...} />`) is just a prop. It only does something if the component passes it to a real element like `<button>`.

---

## 4. The Event Object

Every handler receives an **event object** as its first argument.

```jsx
function handleClick(event) {
  console.log(event.type);           // "click"
  console.log(event.target);         // the element that was clicked
  console.log(event.currentTarget);  // the element the handler is attached to
}
```

React wraps the native browser event in a **SyntheticEvent**. It works the same across browsers and has the same interface as native events (`preventDefault`, `stopPropagation`, `target`, etc.). The native event is available as `event.nativeEvent` if you ever need it.

### `target` vs. `currentTarget`

```jsx
<div onClick={handleClick}>
  <button>Click me</button>
</div>
```

If you click the button: `event.target` is the **button** (where the click happened), and `event.currentTarget` is the **div** (where the handler lives). For form fields, `event.target` is what you usually want.

### Passing both the event and arguments

```jsx
<button onClick={(event) => handleDelete(event, item.id)}>Delete</button>
```

---

## 5. `onChange` (Inputs)

Fires when an input's value changes. **In React, `onChange` fires on every keystroke**, unlike the native HTML `change` event, which fires when the field loses focus.

### Controlled input (the standard pattern)

The input's value lives in **state**, and state is the single source of truth:

```jsx
function NameInput() {
  const [name, setName] = useState("");

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(event) => setName(event.target.value)}
      />
      <p>Hello, {name || "stranger"}!</p>
    </div>
  );
}
```

The cycle: user types → `onChange` fires → state updates → React re-renders → input shows the new value.

### Common mistake: `value` without `onChange`

```jsx
<input value={name} />   // read-only: the user can't type, and React warns you
```

If you set `value`, you **must** provide `onChange` (or `readOnly`). If you don't want to control it, use `defaultValue` for an initial value instead.

### Different input types

**Text, email, password, number, textarea, date** all use `event.target.value`:

```jsx
<textarea value={bio} onChange={e => setBio(e.target.value)} />
<input type="number" value={age} onChange={e => setAge(Number(e.target.value))} />
```

`event.target.value` is **always a string**, even for `type="number"`. Convert it when needed.

**Checkbox** uses `checked` and `event.target.checked`:

```jsx
const [agreed, setAgreed] = useState(false);

<input
  type="checkbox"
  checked={agreed}
  onChange={(e) => setAgreed(e.target.checked)}
/>
```

**Radio buttons:**

```jsx
const [size, setSize] = useState("M");

{["S", "M", "L"].map(option => (
  <label key={option}>
    <input
      type="radio"
      name="size"
      value={option}
      checked={size === option}
      onChange={(e) => setSize(e.target.value)}
    />
    {option}
  </label>
))}
```

**Select:**

```jsx
const [country, setCountry] = useState("br");

<select value={country} onChange={(e) => setCountry(e.target.value)}>
  <option value="br">Brazil</option>
  <option value="us">United States</option>
</select>
```

In React, `<select>` uses a `value` prop on the **select itself**, not `selected` on the option.

**File input** (always uncontrolled):

```jsx
<input type="file" onChange={(e) => setFile(e.target.files[0])} />
```

---

## 6. Handling Multiple Inputs with One Handler

Store the form in an object and use the input's `name` attribute:

```jsx
function SignupForm() {
  const [form, setForm] = useState({
    name: "",
    email: "",
    newsletter: false,
  });

  function handleChange(event) {
    const { name, value, type, checked } = event.target;
    setForm({
      ...form,
      [name]: type === "checkbox" ? checked : value,
    });
  }

  return (
    <form>
      <input name="name" value={form.name} onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
      <input
        type="checkbox"
        name="newsletter"
        checked={form.newsletter}
        onChange={handleChange}
      />
    </form>
  );
}
```

Key ideas:
- `[name]: value` is a **computed property name** (JavaScript), which sets the key dynamically
- `...form` copies the other fields so they aren't lost (**immutability**)

---

## 7. `onSubmit` (Forms)

Fires when a form is submitted, either by clicking a submit button **or by pressing Enter** inside a field.

```jsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(event) {
    event.preventDefault();   // stop the page from reloading
    console.log({ email, password });
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        required
      />

      <button type="submit">Log in</button>
    </form>
  );
}
```

### Why `preventDefault()` matters

By default, a browser form submission **reloads the page** and sends data to a URL. In a React app, you almost always want to stop that and handle the data yourself with JavaScript. Forgetting it is one of the most common beginner bugs: the page flashes and your state disappears.

### Use `onSubmit` on the form, not `onClick` on the button

```jsx
<form onSubmit={handleSubmit}>...</form>      // right: works with Enter key too
<button onClick={handleSubmit}>Send</button>  // misses Enter, bypasses validation
```

### Button types

Inside a form, a `<button>` is a **submit** button by default.

```jsx
<button type="submit">Send</button>
<button type="button" onClick={handleCancel}>Cancel</button>   // won't submit the form
<button type="reset">Reset</button>
```

Always set `type="button"` for buttons that should **not** submit the form.

### Reading form data without state: `FormData`

For simple forms, you can skip controlled inputs and read values on submit:

```jsx
function handleSubmit(event) {
  event.preventDefault();
  const formData = new FormData(event.currentTarget);
  const data = Object.fromEntries(formData);
  console.log(data);   // { email: "...", password: "..." }
}

<form onSubmit={handleSubmit}>
  <input name="email" type="email" />
  <input name="password" type="password" />
  <button>Send</button>
</form>
```

Inputs here are **uncontrolled** and need a `name`. This approach is also what libraries like **React Hook Form** build on.

### Async submit with loading state

```jsx
async function handleSubmit(event) {
  event.preventDefault();
  setLoading(true);
  setError(null);

  try {
    const response = await fetch("/api/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    });
    if (!response.ok) throw new Error("Invalid credentials");
    // success: redirect or update state
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
}

<button type="submit" disabled={loading}>
  {loading ? "Sending..." : "Log in"}
</button>
```

Disabling the button during the request prevents duplicate submissions.

### Form Actions (React 19, a preview)

React 19 introduced an `action` prop on forms that can take a function, with hooks like `useActionState` and `useFormStatus`. `onSubmit` is still fully supported and is the right thing to learn first. Look at actions later, after you're comfortable with the basics.

---

## 8. Event Propagation (Bubbling)

Events **bubble up**: after firing on the clicked element, they travel up through its parents.

```jsx
function App() {
  return (
    <div onClick={() => console.log("div")}>
      <button onClick={() => console.log("button")}>Click</button>
    </div>
  );
}
// Clicking the button logs: "button", then "div"
```

### `stopPropagation()`: stop the event from reaching parents

```jsx
<button
  onClick={(event) => {
    event.stopPropagation();
    console.log("button only");
  }}
>
  Click
</button>
```

Common use: a **delete button inside a clickable card**, where clicking delete shouldn't also open the card.

```jsx
<div className="card" onClick={openCard}>
  <button
    onClick={(e) => {
      e.stopPropagation();
      deleteCard();
    }}
  >
    Delete
  </button>
</div>
```

### `preventDefault()` vs. `stopPropagation()`

| Method | What it does | Typical use |
|---|---|---|
| `preventDefault()` | Cancels the browser's **default action** | Form submit, link navigation |
| `stopPropagation()` | Stops the event from **bubbling** to parents | Nested clickable elements |

They are **independent**. One doesn't do the other's job.

### Capture phase
Add `Capture` to the name (`onClickCapture`) to handle an event on the way **down**, before it reaches the target. This is rarely needed.

---

## 9. Other Common Events

### Keyboard
```jsx
<input
  onKeyDown={(e) => {
    if (e.key === "Enter") handleSearch();
    if (e.key === "Escape") handleClear();
  }}
/>
```
Events: `onKeyDown`, `onKeyUp`. Prefer `e.key` (like `"Enter"`, `"Escape"`, `"ArrowDown"`). Avoid the deprecated `onKeyPress` and `keyCode`.

### Focus
```jsx
<input
  onFocus={() => setFocused(true)}
  onBlur={() => setFocused(false)}   // great for validating when the user leaves a field
/>
```

### Mouse
`onMouseEnter`, `onMouseLeave`, `onMouseDown`, `onMouseUp`, `onMouseMove`, `onDoubleClick`, `onContextMenu`

```jsx
<div
  onMouseEnter={() => setHovered(true)}
  onMouseLeave={() => setHovered(false)}
>
  Hover me
</div>
```
For simple hover styling, CSS `:hover` is simpler and better than state.

### Others
- **Touch:** `onTouchStart`, `onTouchEnd`
- **Drag and drop:** `onDragStart`, `onDrop`, `onDragOver`
- **Scroll:** `onScroll`
- **Clipboard:** `onCopy`, `onPaste`
- **Pointer** (unifies mouse, touch, and pen): `onPointerDown`, `onPointerMove`

Not every event exists on every element. For example, `onChange` doesn't apply to a `div`, and `onScroll` needs a scrollable element.

---

## 10. Typical Patterns

### Toggle
```jsx
const [open, setOpen] = useState(false);

<button onClick={() => setOpen(!open)}>Toggle</button>
// safer when multiple updates may happen:
<button onClick={() => setOpen(prev => !prev)}>Toggle</button>
```

### Search on Enter
```jsx
<input
  value={query}
  onChange={e => setQuery(e.target.value)}
  onKeyDown={e => e.key === "Enter" && search(query)}
/>
```

### Live filter
```jsx
const [search, setSearch] = useState("");
const filtered = items.filter(i =>
  i.name.toLowerCase().includes(search.toLowerCase())
);

<input value={search} onChange={e => setSearch(e.target.value)} />
```

### Confirm before deleting
```jsx
function handleDelete(id) {
  if (window.confirm("Are you sure?")) {
    setItems(items.filter(i => i.id !== id));
  }
}
```

### Child-to-parent communication
```jsx
function SearchBar({ onSearch }) {
  const [text, setText] = useState("");

  return (
    <form onSubmit={(e) => { e.preventDefault(); onSearch(text); }}>
      <input value={text} onChange={e => setText(e.target.value)} />
      <button>Search</button>
    </form>
  );
}
```

---

## 11. Important Behavior to Understand

### State updates are not immediate
Inside a handler, state doesn't change until **after** the handler finishes and React re-renders.

```jsx
function handleClick() {
  setCount(count + 1);
  console.log(count);   // still the OLD value
}
```

Calling `setCount(count + 1)` three times in a row adds **1**, not 3, because `count` is the same snapshot each time. To chain updates, use the **updater function**:

```jsx
setCount(prev => prev + 1);
setCount(prev => prev + 1);
setCount(prev => prev + 1);   // adds 3
```

React also **batches** multiple state updates in one handler into a single re-render.

### Handlers run on events, not on render
Handlers are the right place for **side effects** (API calls, logging, navigation). Rendering itself must stay pure.

### Async handlers
Handlers can be `async`:

```jsx
async function handleClick() {
  const data = await fetchData();
  setData(data);
}
```

Just remember to handle errors with `try/catch`.

### No more event pooling
In old React (before 17), you couldn't use `event` after an `await`. This is **no longer a problem** in modern React, but you'll see old advice about `event.persist()`. It's not needed anymore.

---

## 12. Accessibility Tips

- Use **`<button>`** for actions and **`<a>`** for navigation so keyboard and screen readers work automatically
- Connect labels to inputs with **`htmlFor`** and **`id`**
- If you must make a non-button element clickable, add `role="button"`, `tabIndex={0}`, and an `onKeyDown` handler for Enter and Space (better: just use a button)
- Don't rely only on **hover** for important actions, because touch devices have no hover
- Make sure form errors are announced (`aria-live`, `role="alert"`)


