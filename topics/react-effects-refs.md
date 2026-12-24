# Effects & Refs interview questions

useEffect and its dependencies, cleanup, race conditions, when you do not need an effect, useRef, useLayoutEffect, StrictMode double run. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-effects-refs/)** · [All React topics](../README.md#all-topics)

### 1. What is `useEffect` for, and when does it run?

`useEffect` synchronizes a component with something outside React: a subscription, a timer, a browser API, a network connection. It runs after React commits a render to the screen, first after mount and then after every render in which one of its dependencies changed.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-useeffect-for/)

### 2. How does the dependency array of `useEffect` work: no array, an empty array, and a list of values?

With no array the effect runs after every render; with `[]` it runs once after mount, plus cleanup on unmount; with `[a, b]` it runs after mount and after every render in which `a` or `b` changed. React compares each dependency with its previous value using `Object.is`.

[Full answer →](https://irbisa.com/topic/react-effects-refs/how-does-the-dependency-array-of-useeffect-work/)

### 3. What is the cleanup function of an effect, and when does React call it?

The cleanup is the function you return from the effect; it undoes what the effect set up: unsubscribes, clears a timer, aborts a request. React calls it before running the effect again with new dependencies and once when the component unmounts.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-the-cleanup-function-of-an-effect/)

### 4. What is `useRef`, and how is it different from state?

`useRef(initial)` returns a mutable object `{ current }` that lives as long as the component and keeps the same identity across renders. Changing `ref.current` does not cause a re-render, so a ref holds values the screen does not show, while state holds the values it does.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-useref-and-how-is-it-different-from-state/)

### 5. How do you access a DOM element through a ref, and how do you pass a ref to your own component in React 19?

Create a ref with `useRef<HTMLInputElement>(null)` and pass it to the element's `ref` prop; after commit `ref.current` holds the DOM node, and on unmount it goes back to `null`. In React 19 a function component receives `ref` as an ordinary prop, so `forwardRef` is no longer needed.

[Full answer →](https://irbisa.com/topic/react-effects-refs/how-do-you-access-a-dom-element-through-a-ref/)

### 6. Why do effects run twice in development, and how should you deal with it?

In development `<StrictMode>` mounts every component, unmounts it and mounts it again, so each effect runs setup, cleanup, setup. It is a deliberate stress test: if the second run breaks something, the effect is missing a correct cleanup.

[Full answer →](https://irbisa.com/topic/react-effects-refs/why-do-effects-run-twice-in-development/)

### 7. What is a race condition when fetching data in `useEffect`, and how do you prevent it?

When a dependency changes quickly (typing in a search box, switching tabs), several requests are in flight, and a slower old response can arrive last and overwrite the new one. The fix is a cleanup that ignores or aborts the request from the previous run.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-a-race-condition-when-fetching-data-in-useeffect/)

### 8. When do you not need an effect, and what do you use instead?

You do not need an effect when nothing outside React is involved: data you can compute from props or state is calculated during render, and work caused by a user action goes into the event handler. Effects are for synchronizing with external systems.

[Full answer →](https://irbisa.com/topic/react-effects-refs/when-do-you-not-need-an-effect/)

### 9. Find the bug: this effect runs in an endless loop and keeps sending requests.

```tsx
function Products({ category }: { category: string }) {
  const [products, setProducts] = useState<Product[]>([]);
  const filters = { category, inStock: true };

  useEffect(() => {
    fetchProducts(filters).then(setProducts);
  }, [filters]);

  return <ProductGrid items={products} />;
}
```

`filters` is a new object on every render, so the dependency always differs by `Object.is`: the effect fetches, `setProducts` stores a new array, the component re-renders, creates another `filters`, and the cycle repeats.

[Full answer →](https://irbisa.com/topic/react-effects-refs/#q-72309)

### 10. Find the bug: React logs "useEffect must not return anything besides a function", and the page goes blank when `userId` changes.

```jsx
function Profile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(async () => {
    const response = await fetch(`/api/users/${userId}`);
    setUser(await response.json());
  }, [userId]);

  return <h1>{user ? user.name : 'Loading...'}</h1>;
}
```

The effect callback is `async`, so it returns a promise, and React treats whatever an effect returns as its cleanup. When `userId` changes, React calls that promise as a function, gets `TypeError: destroy is not a function`, and without an error boundary the whole root unmounts.

[Full answer →](https://irbisa.com/topic/react-effects-refs/#q-72317)

### 11. What does this component log on mount and after one click (without StrictMode)?

```tsx
function Logger() {
  const [count, setCount] = useState(0);
  console.log('render', count);

  useEffect(() => {
    console.log('effect', count);
    return () => console.log('cleanup', count);
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

On mount: `render 0`, `effect 0`. After the click: `render 1`, `cleanup 0`, `effect 1`. The render comes first, then the old effect is cleaned up with its own values, then the new effect runs.

[Full answer →](https://irbisa.com/topic/react-effects-refs/#q-72310)

### 12. How do you implement a `usePrevious` hook, and what are its limits?

The classic version stores the value in a ref inside an effect, so during a render the ref still holds the value from the previous commit. It works, but it reads `ref.current` during render, and it returns the value from the last render, not the last different value.

[Full answer →](https://irbisa.com/topic/react-effects-refs/#q-72311)

### 13. Find the bug: the counter goes from 0 to 1 and then stops increasing.

```tsx
function Ticker() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setCount(count + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return <p>{count}</p>;
}
```

The interval callback was created in the first render and closes over `count = 0`, so every tick calls `setCount(0 + 1)`; after the first tick the state is already `1` and nothing changes.

[Full answer →](https://irbisa.com/topic/react-effects-refs/#q-72312)

### 14. What is the difference between `useEffect` and `useLayoutEffect`, and when do you need the latter?

`useLayoutEffect` runs synchronously after React updates the DOM but before the browser paints; `useEffect` usually runs after paint. Use the layout version only when you must measure the DOM and change it before the user sees a frame, such as positioning a tooltip.

[Full answer →](https://irbisa.com/topic/react-effects-refs/what-is-the-difference-between-useeffect-and-uselayouteffect/)

### 15. What is `useImperativeHandle`, and when would you expose methods through a ref?

`useImperativeHandle(ref, () => handle)` sets what a parent's ref receives from your component: a small object of methods instead of the raw DOM node. Use it for imperative actions that props express badly, such as `focus`, `scrollToItem` or `play`.

[Full answer →](https://irbisa.com/topic/react-effects-refs/#q-72314)

### 16. How do you close a dropdown when the user clicks outside it?

While the dropdown is open, listen for `pointerdown` on `document` and close it when the event target is not inside the dropdown (`!ref.current.contains(e.target)`). Add the listener in an effect that depends on `open`, and remove it in the cleanup.

[Full answer →](https://irbisa.com/topic/react-effects-refs/how-do-you-close-a-dropdown-when-the-user-clicks-outside-it/)

### 17. How do you use a library that owns its own DOM, such as a map or a chart, inside a React component?

Render an empty container with a ref, create the library instance in an effect, keep it in a ref and destroy it in the cleanup. React owns only the container; prop changes reach the instance through its own API in separate effects instead of recreating it.

[Full answer →](https://irbisa.com/topic/react-effects-refs/how-do-you-use-a-library-that-owns-its-own-dom-such-as-a-map-or-a-chart-inside/)

### 18. How do you read the latest props or state inside an effect without re-running it, and what is `useEffectEvent`?

Move the non-reactive part into an effect event: `const onConnected = useEffectEvent(() => showNotification(theme))`. It always sees the latest props and state but is not a dependency, so the effect re-runs only for the values it truly reacts to.

[Full answer →](https://irbisa.com/topic/react-effects-refs/how-do-you-read-the-latest-props-or-state-inside-an-effect-without-re-running/)

### 19. What are callback refs, and what changed about them in React 19?

A callback ref is a function passed to `ref`: React calls it with the DOM node when the node is attached and, before React 19, with `null` when it is detached. In React 19 the callback can return a cleanup function, which React calls on detach instead of passing `null`.

[Full answer →](https://irbisa.com/topic/react-effects-refs/#q-72316)
