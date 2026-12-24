# React Fundamentals interview questions

JSX, components, props, children and composition, conditional rendering, lists and keys, one-way data flow, React 19 basics. Junior · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-fundamentals/)** · [All React topics](../README.md#all-topics)

### 1. What is React, and what does it mean that React is declarative?

React is a JavaScript library for building user interfaces out of components. It is declarative: you describe what the UI should look like for the current data, and React works out which DOM changes bring the screen there.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-react-and-what-does-it-mean-that-react-is-declarative/)

### 2. What is the virtual DOM, and does it make React faster than the real DOM?

The virtual DOM is the tree of plain JavaScript objects (React elements) that your components return. On each render React compares the new tree with the previous one and applies only the differences to the real DOM.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-the-virtual-dom/)

### 3. What is JSX, and what does it compile to?

JSX is a syntax extension that lets you write markup inside JavaScript. A compiler (Babel, SWC, esbuild or TypeScript) turns each tag into a function call that creates a React element, a plain object describing what to render.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-jsx-and-what-does-it-compile-to/)

### 4. What is a React component, and why must its name start with a capital letter?

A component is a JavaScript function that takes props and returns JSX. Its name must be capitalized because JSX treats a lowercase tag such as `<button>` as a built-in HTML element and a capitalized one such as `<Button>` as a variable to call.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-a-react-component/)

### 5. What is the difference between class and function components, and is there anything you still need a class for?

A class component extends `React.Component`, keeps its state in `this.state` and reacts to mounting and updates in lifecycle methods; a function component is a plain function that uses hooks. Function components are the default, and only an error boundary still needs a class.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-the-difference-between-class-and-function-components/)

### 6. What are props, and why can a component not change its own props?

Props are the inputs a parent passes to a child component, like arguments to a function. They are read-only: the parent owns that data, and a component must render the same output for the same props, so changing them in the child would break the single source of truth.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-are-props-and-why-can-a-component-not-change-its-own-props/)

### 7. What is the difference between props and state?

Props are data a component receives from its parent and cannot change; state is data a component owns and changes itself through a setter, such as the one `useState` returns. A change in either makes React render the component again.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-the-difference-between-props-and-state/)

### 8. What is the `children` prop, and why does React prefer composition over inheritance?

`children` is the JSX nested between a component's opening and closing tags, passed to it as a prop. Components reuse each other by wrapping and passing JSX (composition), not by extending classes, which keeps each piece independent and easy to swap.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-the-children-prop/)

### 9. What are the ways to render something conditionally in JSX?

Use plain JavaScript: an `if` with an early `return` before the JSX, the ternary `cond ? <A /> : <B />` inside it, and `cond && <A />` to render something or nothing. Returning `null` renders nothing.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-are-the-ways-to-render-something-conditionally-in-jsx/)

### 10. How do you render a list in React, and why does each item need a `key`?

You map an array to JSX: `items.map(item => <Row key={item.id} ... />)`. The `key` tells React which item is which between renders, so when items are added, removed or reordered it moves the right DOM nodes and keeps each item's state with that item.

[Full answer →](https://irbisa.com/topic/react-fundamentals/how-do-you-render-a-list-in-react/)

### 11. What is a Fragment, and when do you need one?

A Fragment, written `<>...</>` or `<Fragment>`, groups several elements without adding a DOM node. You need it when a component must return several siblings, because a component returns a single root.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-a-fragment/)

### 12. How do you start a new React project in 2026, and why is `create-react-app` deprecated?

Use a framework such as Next.js or React Router when the app needs routing, data loading and server rendering, or Vite for a client-only app. `create-react-app` was deprecated in February 2025: it was unmaintained, slow, and had no answer for routing, data fetching or code splitting.

[Full answer →](https://irbisa.com/topic/react-fundamentals/how-do-you-start-a-new-react-project-in-2026/)

### 13. What does this component render when the cart is empty, and how do you fix it?

```tsx
interface CartProps {
  items: string[];
}

export function Cart({ items }: CartProps) {
  return (
    <div>
      <h2>Cart</h2>
      {items.length && <p>{items.length} items in your cart</p>}
    </div>
  );
}
```

With an empty cart it renders a stray `0` under the heading. `items.length && ...` evaluates to the number `0`, and React renders numbers as text; it skips only `false`, `true`, `null` and `undefined`.

[Full answer →](https://irbisa.com/topic/react-fundamentals/#q-72012)

### 14. Find the bug: after the first row is deleted, the note typed in it shows up in the next row.

```tsx
import { useState } from 'react';

function Row({ title }: { title: string }) {
  const [note, setNote] = useState('');
  return (
    <li>
      {title} <input value={note} onChange={(e) => setNote(e.target.value)} />
    </li>
  );
}

export function List({ items }: { items: { id: string; title: string }[] }) {
  return <ul>{items.map((item, index) => <Row key={index} title={item.title} />)}</ul>;
}
```

The list uses the array index as `key`. After the first item is removed, the second item gets index `0`, so React treats it as the old first row and keeps that `Row` instance, including its `note` state.

[Full answer →](https://irbisa.com/topic/react-fundamentals/#q-72013)

### 15. What does one-way data flow mean in React, and how does a child send data back to its parent?

Data flows down: a parent passes values to its children as props, and the children cannot change them. To report something back, a child calls a callback the parent passed as a prop, and the parent updates its own state, which flows down again.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-does-one-way-data-flow-mean-in-react/)

### 16. Why must a React component be pure, and what counts as a side effect during render?

React may call a component many times, in any order, or throw a render away (StrictMode, concurrent rendering), so rendering must only compute JSX from props, state and context. Changing anything that existed before the render is a side effect and belongs in an event handler or an effect.

[Full answer →](https://irbisa.com/topic/react-fundamentals/why-must-a-react-component-be-pure/)

### 17. Find the bug: the search input loses focus after every keystroke.

```tsx
import { useState } from 'react';

export function SearchPage() {
  const [query, setQuery] = useState('');

  function SearchBox() {
    return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
  }

  return (
    <main>
      <SearchBox />
      <p>Results for {query}</p>
    </main>
  );
}
```

`SearchBox` is declared inside `SearchPage`, so every render creates a new function, which React sees as a new component type. It unmounts the old input and mounts a fresh one, and the fresh input has no focus.

[Full answer →](https://irbisa.com/topic/react-fundamentals/#q-72016)

### 18. What breaks when a component is called as a function, `{Row({ item })}`, instead of rendered as `<Row item={item} />`?

```tsx
import { useState } from 'react';

type Item = { id: string; title: string; details: string };

function Row({ item }: { item: Item }) {
  const [open, setOpen] = useState(false);
  return (
    <li onClick={() => setOpen(!open)}>
      {item.title} {open && item.details}
    </li>
  );
}

export function List({ items }: { items: Item[] }) {
  return <ul>{items.map((item) => Row({ item }))}</ul>;
}
```

`Row` stops being a component: React never sees it, so its `useState` becomes a hook of `List`, one per item. As soon as an item is added, React throws "Rendered more hooks than during the previous render" and the page goes blank.

[Full answer →](https://irbisa.com/topic/react-fundamentals/#q-72020)

### 19. Which class lifecycle methods map to which hooks, and which ones have no direct hook equivalent?

`componentDidMount`, `componentDidUpdate` and `componentWillUnmount` merge into one `useEffect` with a cleanup, `shouldComponentUpdate` becomes `memo`, and constructor state becomes `useState`. `getSnapshotBeforeUpdate`, `getDerivedStateFromError` and `componentDidCatch` have no hook.

[Full answer →](https://irbisa.com/topic/react-fundamentals/which-class-lifecycle-methods-map-to-which-hooks/)

### 20. What changed in React 19 that you notice in everyday component code?

React 19 (December 2024) made `ref` a regular prop, so `forwardRef` is no longer needed, and added Actions with `useActionState`, `useFormStatus` and `useOptimistic`, the `use` API, `<Context>` as a provider and `<title>` and `<meta>` support inside components.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-changed-in-react-19-that-you-notice-in-everyday-component-code/)

### 21. When does React keep a component's state and when does it reset it, and how do you use `key` to force a reset?

React ties state to a component's position in the tree. It keeps the state while the same component type renders at the same position with the same `key`, and resets it when the type at that position changes, the component is removed, or its `key` changes.

[Full answer →](https://irbisa.com/topic/react-fundamentals/when-does-react-keep-a-components-state-and-when-does-it-reset-it/)
