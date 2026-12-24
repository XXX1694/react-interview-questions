# State & Events interview questions

useState, state as a snapshot, batching, updater functions, immutable updates of objects and arrays, lifting state up, events. Junior · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-state-events/)** · [All React topics](../README.md#all-topics)

### 1. What is state in React, and how does `useState` work?

State is data a component remembers between renders and that changes over time. `useState(initial)` returns a pair, the current value and a setter; calling the setter stores the new value and schedules a re-render of that component.

[Full answer →](https://irbisa.com/topic/react-state-events/what-is-state-in-react/)

### 2. Why does changing a regular local variable not update the screen, while `useState` does?

A local variable is recreated on every render, and changing it tells React nothing, so no re-render happens and the next render starts from the initial value again. A state setter both keeps the value between renders and triggers a re-render.

[Full answer →](https://irbisa.com/topic/react-state-events/why-does-changing-a-regular-local-variable-not-update-the-screen-while-usestate/)

### 3. How do you handle events in React, and how do you pass an argument to a handler?

You pass a function to a camelCase prop such as `onClick` or `onChange`, and React calls it with an event object when the event fires. To pass an argument, wrap the call in an arrow function: `onClick={() => remove(item.id)}`.

[Full answer →](https://irbisa.com/topic/react-state-events/how-do-you-handle-events-in-react/)

### 4. Find the bug: this component crashes with "Too many re-renders" on its first render.

```tsx
function Greeting({ name }: { name: string }) {
  const [upper, setUpper] = useState('');

  setUpper(name.toUpperCase());

  return <h1>{upper}</h1>;
}
```

The component calls `setUpper` during render: each call schedules another render, which calls it again, and React stops the loop with "Too many re-renders. React limits the number of renders to prevent an infinite loop."

[Full answer →](https://irbisa.com/topic/react-state-events/#q-72204)

### 5. Why must you update state immutably instead of changing an object or array in place?

React decides whether to re-render by comparing the old and new state with `Object.is`, so a mutated object is still the same reference and the update can be skipped. New objects also keep old snapshots intact, which memoization, effect dependencies and concurrent rendering rely on.

[Full answer →](https://irbisa.com/topic/react-state-events/why-must-you-update-state-immutably-instead-of-changing-an-object-or-array/)

### 6. How do you update an object, including a nested one, stored in state?

Create a new object with spread syntax and the changed field, and pass it to the setter. For a nested field, copy every level on the path to it: the outer object and the inner one.

[Full answer →](https://irbisa.com/topic/react-state-events/how-do-you-update-an-object-including-a-nested-one-stored-in-state/)

### 7. Find the bug: typing in the search box resets the category filter to "All".

```tsx
type Filters = { query?: string; category?: string };

function ProductFilters() {
  const [filters, setFilters] = useState<Filters>({ category: 'books' });

  return (
    <>
      <input value={filters.query ?? ''} onChange={(e) => setFilters({ query: e.target.value })} />
      <select value={filters.category ?? ''} onChange={(e) => setFilters({ category: e.target.value })}>
        <option value="">All</option>
        <option value="books">Books</option>
      </select>
    </>
  );
}
```

The setter of `useState` replaces the state with exactly what you pass; it does not merge. `setFilters({ query })` stores an object that has only `query`, so `category` becomes `undefined` and the select falls back to the empty "All" option.

[Full answer →](https://irbisa.com/topic/react-state-events/#q-72218)

### 8. How do you add, remove and update items in an array stored in state?

Use methods that return a new array: spread to add, `filter` to remove, `map` to update, and pass the result to the setter. Do not call `push`, `splice`, `sort` or assign by index on the state array itself, because they mutate it.

[Full answer →](https://irbisa.com/topic/react-state-events/how-do-you-add-remove-and-update-items-in-an-array-stored-in-state/)

### 9. What does "lifting state up" mean, and when do you do it?

Lifting state up means moving state from two components into their closest common parent and passing it down as props, together with callbacks that change it. You do it when two components must always show or change the same data.

[Full answer →](https://irbisa.com/topic/react-state-events/what-does-lifting-state-up-mean/)

### 10. What does "state is a snapshot" mean in React?

Each render sees a fixed value of state for its whole lifetime: calling the setter does not change the variable you already have, it asks React to render again with the new value. Code after `setCount(count + 1)` in the same handler still reads the old `count`.

[Full answer →](https://irbisa.com/topic/react-state-events/what-does-state-is-a-snapshot-mean-in-react/)

### 11. What is the updater function form of a state setter, and when should you use it?

Instead of a value you pass a function, `setCount((c) => c + 1)`, and React calls it with the latest pending state while it processes the update queue. Use it when the next state depends on the previous one and several updates can happen before a re-render.

[Full answer →](https://irbisa.com/topic/react-state-events/what-is-the-updater-function-form-of-a-state-setter/)

### 12. What does the alert show and what does the button show after one click, and why?

```tsx
function Counter() {
  const [number, setNumber] = useState(0);

  function handleClick() {
    setNumber(number + 5);
    setNumber((n) => n + 1);
    setNumber(number + 1);
    alert(number);
  }

  return <button onClick={handleClick}>{number}</button>;
}
```

The alert shows `0` and the button then shows `1`. Setters do not change `number` in the running handler; they queue updates that React applies in order on the next render: replace with `5`, then `5 + 1 = 6`, then replace with `0 + 1 = 1`.

[Full answer →](https://irbisa.com/topic/react-state-events/#q-72211)

### 13. What is batching in React, and what changed with automatic batching in React 18?

Batching means React groups several state updates into one re-render instead of rendering after every setter call. Since React 18 (`createRoot`) it batches everywhere: in promises, `setTimeout` and native event listeners, not only in React event handlers.

[Full answer →](https://irbisa.com/topic/react-state-events/what-is-batching-in-react/)

### 14. Find the bug: clicking "Add" does not show the new tag until you type in the input.

```tsx
function Tags() {
  const [tags, setTags] = useState<string[]>(['react']);
  const [text, setText] = useState('');

  function handleAdd() {
    tags.push(text);
    setTags(tags);
  }

  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button onClick={handleAdd}>Add</button>
      <p>{tags.join(', ')}</p>
    </>
  );
}
```

`push` mutates the existing array and `setTags(tags)` passes the same reference, so the `Object.is` check sees no change and React skips the re-render.

[Full answer →](https://irbisa.com/topic/react-state-events/#q-72213)

### 15. What happens when you call a state setter with the value the state already has?

React compares the new and the current value with `Object.is`, and if they are equal it skips re-rendering the component and its children. React may still call the component function once before bailing out, but it does not commit anything.

[Full answer →](https://irbisa.com/topic/react-state-events/what-happens-when-you-call-a-state-setter-with-the-value-the-state-already-has/)

### 16. What is lazy initial state in `useState`, and when do you need it?

If you pass a function, `useState(() => compute())`, React calls it only on the first render. With `useState(compute())` the function runs on every render and its result is thrown away after the first one, which matters when it is expensive, like parsing `localStorage`.

[Full answer →](https://irbisa.com/topic/react-state-events/what-is-lazy-initial-state-in-usestate/)

### 17. How do you structure component state well: what should and should not be stored in it?

Keep the minimal state that cannot be computed: anything derivable from props or other state is calculated during render, not stored. Avoid duplicated data, contradictory flags and copies of props, because every extra copy has to be kept in sync by hand.

[Full answer →](https://irbisa.com/topic/react-state-events/how-do-you-structure-component-state-well/)

### 18. How do `preventDefault`, `stopPropagation` and capture handlers work in React, and where does React attach its event listeners?

React wraps native events in a `SyntheticEvent`, attaches one listener per event type to the root container and dispatches the event through your component tree. `e.preventDefault()` cancels the browser's default action; `e.stopPropagation()` stops the event from reaching parent handlers.

[Full answer →](https://irbisa.com/topic/react-state-events/how-do-preventdefault-stoppropagation-and-capture-handlers-work-in-react/)

### 19. How do you handle high-frequency events such as `scroll`, `resize` or `pointermove` without re-rendering on every event?

Do not put every event into state. Keep the raw value in a ref or write it straight to the DOM, and set state only when something React renders has to change: a derived value such as `isScrolled`, or at most once per animation frame.

[Full answer →](https://irbisa.com/topic/react-state-events/how-do-you-handle-high-frequency-events-such-as-scroll-resize-or-pointermove/)

### 20. How would you implement undo and redo for a piece of React state?

Keep a history instead of a single value: `past`, `present` and `future` in one `useReducer`. A change pushes `present` onto `past` and clears `future`; undo moves `present` to the front of `future` and takes the last item of `past`; redo does the reverse.

[Full answer →](https://irbisa.com/topic/react-state-events/#q-72220)
