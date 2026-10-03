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

# 4. Components: functional, composition, reusability

# 5. Props: data passing, children, default values

# 6. Conditional rendering and lists with keys

# 7. Events: onClick, onChange, onSubmit
