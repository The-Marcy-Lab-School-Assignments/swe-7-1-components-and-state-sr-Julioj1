# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A React component is a reusable piece of code that defines part of a user interface. Components allow developers to split an application into smaller, organized pieces that can manage their own content and behavior.

For example, a `Button` component or a `Navbar` component can be reused throughout an application.

React components are usually written as JavaScript functions:

```js
function Welcome() {
  return <h1>Hello, world!</h1>;
}
```

`JSX` is a syntax extension for `JavaScript` used in `React` to describe what the UI should look like.

It looks similar to `HTML`, but it is actually `JavaScript` under the hood. `React` converts `JSX` into regular `JavaScript` using tools like Babel.

Although `JSX` looks like `HTML`, there are important differences:

1. `JSX` uses `className` instead of `class`

For example in `HTML`:

```html
<div class="card"></div>
```

In `JSX`:

```js
<div className="card"></div>
```

This is because class is a reserved keyword in `JavaScript`.

2. `JSX` allows `JavaScript` expressions inside `{}`

You can dynamically display values:

```js
function Welcome() {
  const name = "Julio";

  return <h1>Hello, {name}!</h1>;
}
```

`HTML` alone cannot embed `JavaScript` like this directly.

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

A browser cannot run a `.jsx` file directly because browsers only understand standard `JavaScript`, `HTML`, and `CSS`. `JSX` is not valid `JavaScript` syntax by itself, it contains special syntax like HTML-like tags inside `JavaScript` code. If you write:

```js
const element = <h1>Hello</h1>;
```

Here the browser does not know what `<h1>` means inside a `JavaScript` file, so it would throw an error.

The build step is the process where tools like Vite, Webpack, or Babel transform your code into code the browser can understand.

During this step:

- `JSX` is converted into regular `JavaScript`
- Modern `JavaScript` features may be converted for older browsers
- Files may be optimized for performance

To compile code means to translate code written in one form into another form that the computer or browser can execute.

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

`useState` returns the current state value and a function to update that value

You use the state value to render information in the `UI` and the updater function to change the data and trigger a re-render.

```js
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
```

1. `useState(0)` creates a state variable starting at 0
2. `count` stores the current value
3. `setCount` updates the value

React updates the state and the component re-renders and displays the new count

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

“Lifting state up” means moving state from a child component to a shared parent component so multiple components can access and update the same data.

This is necessary when two or more components need to share the same state or one component updates the data and another component needs to display it

Instead of each component having its own separate copy of the state, the parent becomes the “source of truth” and passes the data down through props.

Imagine a shopping app with a `SearchBar` component and a `ProductList` component.

The user types into the search bar, and the product list updates based on the search term.

If `SearchBar` stores the search term inside itself:

```js
function SearchBar() {
  const [search, setSearch] = useState("");
}
```

Now `ProductList` cannot access that value.

The components do not share state.

Move the state to the parent component:

```js
function App() {
  const [search, setSearch] = useState("");

  return (
    <>
      <SearchBar search={search} setSearch={setSearch} />
      <ProductList search={search} />
    </>
  );
}
```

Now `SearchBar` can update the search term,`ProductList` can read the search term and both stay synchronized.

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    items.push("cherries");
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

The bug is that the code is mutating the existing state array directly using `.push()`.

In React, state should be treated as immutable, meaning you should create a new array instead of modifying the existing one. `.push()` changes the original array in memory. After that, `setItems(items)` passes the same array reference back to React.

Because React compares state by reference, it does not detect that anything changed, so the component does not re-render correctly.

```js
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    setItems([...items, "cherries"]);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>

      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

This creates a new array containing all existing items along with the new "cherries" item.

Now React receives a new reference in memory, so it knows the state changed and re-renders the component.
