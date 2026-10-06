# 1. Controlled components vs. Uncontrolled
# 2. Validation
# 3. Libraries: React Hook Form, Zod

---

.\
.\
.\
.\
.

---

# 1. Controlled components vs. Uncontrolled

In React, the difference between controlled and uncontrolled components comes down to **where the single source of truth for the form state lives**: inside the React component's state or directly within the DOM element itself.

---

## Controlled Components

In a controlled component, form element data is managed directly by a React component's state (`useState` or state management libraries). The React component controls what is rendered and handles changes via event handlers.

### Key Characteristics

* **Single Source of Truth:** React state owns the input value.
* **Instant Validation & Feedback:** Since state updates on every keystroke, you can validate, format, or conditionally disable buttons instantly.
* **Explicit Control:** The element's `value` attribute is bound to React state, and changes are pushed through `onChange`.

```jsx
import { useState } from 'react';

function ControlledInput() {
  const [name, setName] = useState('');

  const handleChange = (e) => {
    setName(e.target.value);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Submitted Name:', name);
  };

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Name:
        <input 
          type="text" 
          value={name} 
          onChange={handleChange} 
        />
      </label>
      <button type="submit">Submit</button>
    </form>
  );
}

```

---

## Uncontrolled Components

In an uncontrolled component, form data is handled by the **DOM itself**. Instead of writing an event handler for every state update, you use a React ref (`useRef`) to pull values from the DOM when needed (e.g., on form submission).

### Key Characteristics

* **Single Source of Truth:** The DOM node maintains its own value.
* **Performance/Fewer Re-renders:** Typing in the input does not trigger a React component re-render.
* **Closer to Traditional HTML:** Uses `defaultValue` instead of `value` to specify initial state without locking the DOM value.

```jsx
import { useRef } from 'react';

function UncontrolledInput() {
  const inputRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    // Access the value directly from the DOM node via ref
    console.log('Submitted Name:', inputRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Name:
        <input 
          type="text" 
          defaultValue="John Doe" 
          ref={inputRef} 
        />
      </label>
      <button type="submit">Submit</button>
    </form>
  );
}

```

---

## Core Comparison

| Feature | Controlled | Uncontrolled |
| --- | --- | --- |
| **Source of Truth** | React Component State | DOM Node |
| **Data Access** | Read from state (`value`) | Read via `useRef` on demand |
| **Re-renders** | Re-renders component on every keystroke | No re-renders on keystrokes |
| **Initial Value** | Driven by initial `useState` value | Driven by `defaultValue` or `defaultChecked` |
| **Instant Validation** | Easy (validates on every render/change) | Harder (requires DOM event listeners) |
| **Dynamic Form UI** | Simple (conditional disabling, masked inputs) | Complex |

---

## When to Use Which?

### Use Controlled Components when:

* You need **in-flight validation** (e.g., displaying password strength or checking username availability while typing).
* You need to **dynamically disable or enable** submission buttons based on form validity.
* You need **enforced input formats** (e.g., auto-formatting credit card numbers or phone numbers as the user types).
* Inputs depend on each other (e.g., selecting Country updates the State/Province dropdown).

### Use Uncontrolled Components when:

* You have **simple forms** where data is only needed upon submission.
* You are integrating with **non-React third-party DOM libraries** or legacy UI code.
* You are optimizing performance for massive forms with dozens of field inputs (though modern form libraries handle this efficiently behind the scenes).
* You are handling **file inputs** (`<input type="file" />`), which are inherently uncontrolled in React because their values are read-only for security reasons.

---

## Connection to Modern Libraries (React Hook Form)

Modern form libraries like **React Hook Form** bridge the gap between these two approaches. By default, React Hook Form uses **uncontrolled components** under the hood via refs to minimize re-renders and maximize performance, while giving you a clean, declarative API for validation, state tracking, and integration with schema validators like Zod.

# 2. Validation
# 3. Libraries: React Hook Form, Zod