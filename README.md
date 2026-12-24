# React Interview Questions and Answers

[Русская версия](README.ru.md)

486 React, JavaScript and TypeScript interview questions across 24 topics, from junior to senior, each with a short answer. Every question links to its full answer and code on **[irbisa.com](https://irbisa.com/react/)**, where you can also practice them with spaced repetition, timed mock interviews and a 5-minute diagnostic that finds your weak topics.

**By level:** [Junior React](https://irbisa.com/react/junior/) · [Middle React](https://irbisa.com/react/middle/) · [Senior React](https://irbisa.com/react/senior/)

## Contents

- [Most asked questions](#most-asked-questions)
- [All topics](#all-topics)
- [Practice](#practice)

## Most asked questions

The React questions that come up most often in real interviews.

### 1. What is React, and what does it mean that React is declarative?

React is a JavaScript library for building user interfaces out of components. It is declarative: you describe what the UI should look like for the current data, and React works out which DOM changes bring the screen there.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-react-and-what-does-it-mean-that-react-is-declarative/) · [React Fundamentals](topics/react-fundamentals.md)

### 2. What is the virtual DOM, and does it make React faster than the real DOM?

The virtual DOM is the tree of plain JavaScript objects (React elements) that your components return. On each render React compares the new tree with the previous one and applies only the differences to the real DOM.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-the-virtual-dom/) · [React Fundamentals](topics/react-fundamentals.md)

### 3. What is JSX, and what does it compile to?

JSX is a syntax extension that lets you write markup inside JavaScript. A compiler (Babel, SWC, esbuild or TypeScript) turns each tag into a function call that creates a React element, a plain object describing what to render.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-jsx-and-what-does-it-compile-to/) · [React Fundamentals](topics/react-fundamentals.md)

### 4. What are props, and why can a component not change its own props?

Props are the inputs a parent passes to a child component, like arguments to a function. They are read-only: the parent owns that data, and a component must render the same output for the same props, so changing them in the child would break the single source of truth.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-are-props-and-why-can-a-component-not-change-its-own-props/) · [React Fundamentals](topics/react-fundamentals.md)

### 5. What is the difference between props and state?

Props are data a component receives from its parent and cannot change; state is data a component owns and changes itself through a setter, such as the one `useState` returns. A change in either makes React render the component again.

[Full answer →](https://irbisa.com/topic/react-fundamentals/what-is-the-difference-between-props-and-state/) · [React Fundamentals](topics/react-fundamentals.md)

### 6. How do you render a list in React, and why does each item need a `key`?

You map an array to JSX: `items.map(item => <Row key={item.id} ... />)`. The `key` tells React which item is which between renders, so when items are added, removed or reordered it moves the right DOM nodes and keeps each item's state with that item.

[Full answer →](https://irbisa.com/topic/react-fundamentals/how-do-you-render-a-list-in-react/) · [React Fundamentals](topics/react-fundamentals.md)

### 7. What is the difference between `var`, `let` and `const`, and what is the temporal dead zone?

`var` is function-scoped, hoisted with the value `undefined` and can be redeclared. `let` and `const` are block-scoped and sit in a temporal dead zone until their declaration runs, so reading them earlier throws a `ReferenceError`; `const` also cannot be reassigned.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-var-let-and-const/) · [JavaScript for React](topics/javascript-essentials.md)

### 8. What is the difference between `==` and `===` in JavaScript?

`===` compares without type conversion: the values must have the same type and value. `==` first converts the operands to a common type, so `'1' == 1` and `0 == ''` are `true`. Use `===`; the one common exception is `x == null`, which matches both `null` and `undefined`.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-and-in-javascript/) · [JavaScript for React](topics/javascript-essentials.md)

### 9. What is the difference between primitive and reference types in JavaScript?

Primitives (`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`) are immutable values copied on assignment. Objects, arrays and functions are reference types: a variable holds a reference, so copying the variable shares the same object.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-primitive-and-reference-types-in-javascript/) · [JavaScript for React](topics/javascript-essentials.md)

### 10. What is a closure, and where do closures show up in React?

A closure is a function together with the variables of the scope where it was created. The function keeps access to those variables even after the outer function has returned.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-a-closure/) · [JavaScript for React](topics/javascript-essentials.md)

### 11. How is `this` determined in JavaScript, and how do arrow functions differ?

For a regular function `this` depends on the call: `obj.method()` gives `obj`, `call`, `apply` and `bind` set it explicitly, `new` gives the new object, and a plain call gives `undefined` in strict mode. An arrow function has no own `this` and takes it from the scope where it was defined.

[Full answer →](https://irbisa.com/topic/javascript-essentials/how-is-this-determined-in-javascript/) · [JavaScript for React](topics/javascript-essentials.md)

### 12. What is a Promise, and how does `async`/`await` relate to it?

A Promise is an object for a value that arrives later: it starts `pending` and settles once, either `fulfilled` with a value or `rejected` with an error. `async`/`await` is syntax over promises: an `async` function always returns a promise, and `await` pauses that function until a promise settles.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-a-promise/) · [JavaScript for React](topics/javascript-essentials.md)

### 13. How does the JavaScript event loop work: what are the call stack, microtasks and macrotasks?

JavaScript runs one piece of code at a time on a call stack. When the stack is empty, the event loop first runs all queued microtasks (promise callbacks, `await` continuations, `queueMicrotask`), then lets the browser render if needed, then takes the next macrotask (a timer, an event, a message).

[Full answer →](https://irbisa.com/topic/javascript-essentials/how-does-the-javascript-event-loop-work/) · [JavaScript for React](topics/javascript-essentials.md)

### 14. What is state in React, and how does `useState` work?

State is data a component remembers between renders and that changes over time. `useState(initial)` returns a pair, the current value and a setter; calling the setter stores the new value and schedules a re-render of that component.

[Full answer →](https://irbisa.com/topic/react-state-events/what-is-state-in-react/) · [State & Events](topics/react-state-events.md)

### 15. Why must you update state immutably instead of changing an object or array in place?

React decides whether to re-render by comparing the old and new state with `Object.is`, so a mutated object is still the same reference and the update can be skipped. New objects also keep old snapshots intact, which memoization, effect dependencies and concurrent rendering rely on.

[Full answer →](https://irbisa.com/topic/react-state-events/why-must-you-update-state-immutably-instead-of-changing-an-object-or-array/) · [State & Events](topics/react-state-events.md)

### 16. What is the updater function form of a state setter, and when should you use it?

Instead of a value you pass a function, `setCount((c) => c + 1)`, and React calls it with the latest pending state while it processes the update queue. Use it when the next state depends on the previous one and several updates can happen before a re-render.

[Full answer →](https://irbisa.com/topic/react-state-events/what-is-the-updater-function-form-of-a-state-setter/) · [State & Events](topics/react-state-events.md)

### 17. How do `static`, `relative`, `absolute`, `fixed` and `sticky` positioning differ, and what is an absolute element positioned against?

`static` is normal flow; `relative` stays in the flow and shifts visually by `top` and `left`; `absolute` leaves the flow and is placed against its nearest positioned ancestor; `fixed` against the viewport; `sticky` scrolls normally until it reaches its `top` offset, then sticks inside its parent.

[Full answer →](https://irbisa.com/topic/html-css/how-do-static-relative-absolute-fixed-and-sticky-positioning-differ/) · [HTML & CSS](topics/html-css.md)

### 18. How do you center an element horizontally and vertically, and which way would you pick today?

Make the parent a grid with `place-items: center`, or a flex container with `justify-content: center` and `align-items: center`. Both center a child of any size on both axes without knowing its dimensions.

[Full answer →](https://irbisa.com/topic/html-css/how-do-you-center-an-element-horizontally-and-vertically/) · [HTML & CSS](topics/html-css.md)

### 19. Introduce yourself as a frontend developer: what do you build, and with which stack?

Frame yourself through **what users see**: the product you build now and the part you own, the earlier job that led you here, and why this frontend role comes next.

[Full answer →](https://irbisa.com/topic/frontend-behavioral-interview/introduce-yourself-as-a-frontend-developer/) · [Behavioral Interview](topics/frontend-behavioral-interview.md)

### 20. What has you leaving your current company, and what about our frontend team caught your attention?

Give one **reason framed as growth** and two concrete observations about this company's product or frontend practice, so the move sounds deliberate.

[Full answer →](https://irbisa.com/topic/frontend-behavioral-interview/what-has-you-leaving-your-current-company/) · [Behavioral Interview](topics/frontend-behavioral-interview.md)

### 21. If we opened one page you built, which one should it be, and what part of it was yours?

Pick a project where **users felt the difference**, such as a faster page or an easier form, explain what you built yourself and prove the effect with an A/B test or a metric.

[Full answer →](https://irbisa.com/topic/frontend-behavioral-interview/if-we-opened-one-page-you-built-which-one-should-it-be/) · [Behavioral Interview](topics/frontend-behavioral-interview.md)

### 22. What pay range are you expecting for this frontend position?

Answer with a **range based on research** for frontend engineers at your level, be clear about gross versus net and the period, and note that benefits and equity can move it.

[Full answer →](https://irbisa.com/topic/frontend-behavioral-interview/what-pay-range-are-you-expecting-for-this-frontend-position/) · [Behavioral Interview](topics/frontend-behavioral-interview.md)

### 23. What is `useEffect` for, and when does it run?

`useEffect` synchronizes a component with something outside React: a subscription, a timer, a browser API, a network connection. It runs after React commits a render to the screen, first after mount and then after every render in which one of its dependencies changed.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-useeffect-for/) · [Effects & Refs](topics/react-effects-refs.md)

### 24. How does the dependency array of `useEffect` work: no array, an empty array, and a list of values?

With no array the effect runs after every render; with `[]` it runs once after mount, plus cleanup on unmount; with `[a, b]` it runs after mount and after every render in which `a` or `b` changed. React compares each dependency with its previous value using `Object.is`.

[Full answer →](https://irbisa.com/topic/react-effects-refs/how-does-the-dependency-array-of-useeffect-work/) · [Effects & Refs](topics/react-effects-refs.md)

### 25. What is the cleanup function of an effect, and when does React call it?

The cleanup is the function you return from the effect; it undoes what the effect set up: unsubscribes, clears a timer, aborts a request. React calls it before running the effect again with new dependencies and once when the component unmounts.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-the-cleanup-function-of-an-effect/) · [Effects & Refs](topics/react-effects-refs.md)

### 26. What is `useRef`, and how is it different from state?

`useRef(initial)` returns a mutable object `{ current }` that lives as long as the component and keeps the same identity across renders. Changing `ref.current` does not cause a re-render, so a ref holds values the screen does not show, while state holds the values it does.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-useref-and-how-is-it-different-from-state/) · [Effects & Refs](topics/react-effects-refs.md)

### 27. What are the rules of hooks, and why does React need them?

Call hooks only at the top level of a React function component or a custom hook, never inside conditions, loops, nested functions or after an early `return`. React identifies each hook by the order of calls, so that order must be the same on every render.

[Full answer →](https://irbisa.com/topic/react-hooks/what-are-the-rules-of-hooks/) · [Hooks in Depth](topics/react-hooks.md)

### 28. What is a custom hook, and when should you extract one?

A custom hook is a function whose name starts with `use` and that calls other hooks. It shares stateful logic between components, not state: each component that calls it gets its own copy of that state.

[Full answer →](https://irbisa.com/topic/react-hooks/what-is-a-custom-hook/) · [Hooks in Depth](topics/react-hooks.md)

### 29. What is the difference between `useMemo` and `useCallback`, and when are they worth using?

`useMemo(fn, deps)` caches the result of calling `fn`; `useCallback(fn, deps)` caches the function itself, and is the same as `useMemo(() => fn, deps)`. Both return the previous value until a dependency changes by `Object.is`.

[Full answer →](https://irbisa.com/topic/react-hooks/what-is-the-difference-between-usememo-and-usecallback/) · [Hooks in Depth](topics/react-hooks.md)

### 30. How do you type a component's props, and do you need `React.FC` for it?

Describe the props with an `interface` or a `type` alias and annotate the function's props parameter; TypeScript then checks every place the component is used. `React.FC` is not needed: a plain function with typed props is the common convention.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-a-components-props/) · [TypeScript with React](topics/typescript-react.md)

## All topics

| Topic | Level | Questions |
|---|---|---:|
| [React Fundamentals](topics/react-fundamentals.md) | Junior | 21 |
| [JavaScript for React](topics/javascript-essentials.md) | Junior | 21 |
| [State & Events](topics/react-state-events.md) | Junior | 20 |
| [HTML & CSS](topics/html-css.md) | Junior | 18 |
| [Git & Team Workflow](topics/frontend-git-workflow.md) | Junior | 18 |
| [Behavioral Interview](topics/frontend-behavioral-interview.md) | Junior | 17 |
| [Effects & Refs](topics/react-effects-refs.md) | Middle | 19 |
| [Hooks in Depth](topics/react-hooks.md) | Middle | 19 |
| [TypeScript with React](topics/typescript-react.md) | Middle | 22 |
| [Forms & Actions](topics/react-forms.md) | Middle | 22 |
| [Data Fetching](topics/react-data-fetching.md) | Middle | 21 |
| [State Management](topics/react-state-management.md) | Middle | 22 |
| [Routing](topics/react-routing.md) | Middle | 21 |
| [Testing React](topics/react-testing.md) | Middle | 21 |
| [Web Platform & Security](topics/web-platform.md) | Middle | 25 |
| [Advanced JavaScript](topics/javascript-advanced.md) | Middle | 19 |
| [TypeScript Type System](topics/typescript-type-system.md) | Middle | 18 |
| [Frontend Tooling & Build](topics/frontend-tooling.md) | Middle | 18 |
| [OOP, SOLID & Design Patterns](topics/frontend-design-patterns.md) | Middle | 21 |
| [Rendering & Reconciliation](topics/react-rendering.md) | Senior | 20 |
| [Performance](topics/react-performance.md) | Senior | 20 |
| [Server Components & Next.js](topics/react-server-components.md) | Senior | 22 |
| [Patterns & Architecture](topics/react-architecture.md) | Senior | 20 |
| [Frontend System Design](topics/frontend-system-design.md) | Senior | 21 |

## Practice

Reading answers is not the same as giving one. On [irbisa.com](https://irbisa.com/react/) you answer first, then check yourself against the answer; the questions you miss come back until they stick.

---

Questions and answers are written and kept up to date at [irbisa.com](https://irbisa.com/). This list is generated from the same source.
