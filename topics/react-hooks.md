# Hooks in Depth interview questions

Rules of hooks, custom hooks, useReducer, useContext, useMemo and useCallback, useId, useSyncExternalStore, useTransition, use. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-hooks/)** · [All React topics](../README.md#all-topics)

### 1. What are the rules of hooks, and why does React need them?

Call hooks only at the top level of a React function component or a custom hook, never inside conditions, loops, nested functions or after an early `return`. React identifies each hook by the order of calls, so that order must be the same on every render.

[Full answer →](https://irbisa.com/topic/react-hooks/what-are-the-rules-of-hooks/)

### 2. What is a custom hook, and when should you extract one?

A custom hook is a function whose name starts with `use` and that calls other hooks. It shares stateful logic between components, not state: each component that calls it gets its own copy of that state.

[Full answer →](https://irbisa.com/topic/react-hooks/what-is-a-custom-hook/)

### 3. What problem does `useContext` solve, and how do you provide and read a context?

`useContext` lets any component read a value from the nearest provider above it without passing the value through every intermediate component as props (prop drilling). You create a context with `createContext(defaultValue)`, wrap a subtree in a provider and call `useContext(MyContext)` below.

[Full answer →](https://irbisa.com/topic/react-hooks/what-problem-does-usecontext-solve/)

### 4. When would you use `useReducer` instead of `useState`?

Use `useReducer` when the next state depends on the previous one through several kinds of updates, or when several fields change together: all the transitions live in one pure `reducer(state, action)` function instead of being spread across event handlers.

[Full answer →](https://irbisa.com/topic/react-hooks/when-would-you-use-usereducer-instead-of-usestate/)

### 5. What is the difference between `useMemo` and `React.memo`?

`React.memo` wraps a component and skips re-rendering it when its props equal the previous ones. `useMemo` is a hook called inside a component that caches a computed value between renders until one of its dependencies changes.

[Full answer →](https://irbisa.com/topic/react-hooks/what-is-the-difference-between-usememo-and-react-memo/)

### 6. How does React know which `useState` call returns which state if hooks have no names or keys?

By call order. Each component instance (its fiber) keeps a list of hook slots; on every render React walks that list in step with the hook calls, so the first `useState` reads slot 1, the second reads slot 2, and so on.

[Full answer →](https://irbisa.com/topic/react-hooks/how-does-react-know-which-usestate-call-returns-which-state-if-hooks-have-no/)

### 7. What is the difference between `useMemo` and `useCallback`, and when are they worth using?

`useMemo(fn, deps)` caches the result of calling `fn`; `useCallback(fn, deps)` caches the function itself, and is the same as `useMemo(() => fn, deps)`. Both return the previous value until a dependency changes by `Object.is`.

[Full answer →](https://irbisa.com/topic/react-hooks/what-is-the-difference-between-usememo-and-usecallback/)

### 8. Why does every consumer of a context re-render when its value changes, and how do you limit those re-renders?

When a provider receives a new `value` (compared with `Object.is`), React re-renders every component that reads that context, even if it uses only one field, and `memo` on the consumer does not stop it. A provider value created inline is a new object on every parent render.

[Full answer →](https://irbisa.com/topic/react-hooks/why-does-every-consumer-of-a-context-re-render-when-its-value-changes/)

### 9. Find the bug: the profile works for guests, but after signing in the page crashes with "Rendered more hooks than during the previous render".

```tsx
function Profile() {
  const user = useContext(UserContext);
  if (!user) return <SignInPrompt />;

  const [orders, setOrders] = useState<Order[]>([]);
  useEffect(() => {
    fetchOrders(user.id).then(setOrders);
  }, [user.id]);

  return <OrderList user={user} orders={orders} />;
}
```

The early `return` sits above `useState` and `useEffect`, so a guest render calls no hooks after it and a signed-in render calls two more. React matches hooks by call order and throws when the count changes between renders.

[Full answer →](https://irbisa.com/topic/react-hooks/#q-72408)

### 10. What does this log when the user clicks "+1" three times and then "Log"?

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  const log = useCallback(() => {
    console.log(count);
  }, []);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={log}>Log</button>
    </>
  );
}
```

It logs `0`. `useCallback` with an empty dependency array keeps the function from the first render, and that function closed over `count` as it was then, so it never sees later values (a stale closure).

[Full answer →](https://irbisa.com/topic/react-hooks/#q-72409)

### 11. How do you combine `useReducer` and context to manage a feature's state, and where does this pattern stop scaling?

Keep the state in a `useReducer` inside a provider component, expose `state` and `dispatch` through two contexts, and wrap the reads in small custom hooks. Any component in the subtree then reads state or dispatches actions without prop drilling.

[Full answer →](https://irbisa.com/topic/react-hooks/how-do-you-combine-usereducer-and-context-to-manage-a-features-state/)

### 12. What is `useId` for, and why not generate ids with `Math.random()` or a module counter?

`useId()` returns a unique string id that is stable for the lifetime of the component and identical on the server and the client, so it is safe for linking a `<label>` to an `<input>` or an `aria-describedby` to a hint in server-rendered HTML.

[Full answer →](https://irbisa.com/topic/react-hooks/#q-72411)

### 13. What do `useTransition` and `useDeferredValue` do, and when do you pick each?

Both mark an update as non-urgent so React can render it in the background and interrupt it for urgent input like typing. `useTransition` wraps the state update you control; `useDeferredValue` gives you a lagging copy of a value you only receive.

[Full answer →](https://irbisa.com/topic/react-hooks/what-do-usetransition-and-usedeferredvalue-do/)

### 14. What is the `use` API in React 19, and how does it differ from other hooks?

`use(resource)` reads a promise or a context during render. With a promise, the component suspends until it resolves (the nearest `<Suspense>` shows its fallback, a rejection goes to the nearest error boundary); with a context, it works like `useContext`.

[Full answer →](https://irbisa.com/topic/react-hooks/what-is-the-use-api-in-react-19/)

### 15. How would you write a `useDebounce` hook for a search input?

Restart a timer on every change and act only when it fires after a pause. The usual shape is a debounced value: `setTimeout` in `useEffect`, cleared in the effect's cleanup. For work that is not state, such as a request or an autosave, debounce a callback and keep its timer in a ref.

[Full answer →](https://irbisa.com/topic/react-hooks/how-would-you-write-a-usedebounce-hook-for-a-search-input/)

### 16. How would you write a `useLocalStorage` hook, and how do you keep it in sync across tabs and safe during server rendering?

Treat `localStorage` as an external store and read it with `useSyncExternalStore`: subscribe to the `storage` event for writes from other tabs, fire your own event for writes in this tab, and return `null` from the server snapshot so server rendering never touches `window`.

[Full answer →](https://irbisa.com/topic/react-hooks/how-would-you-write-a-uselocalstorage-hook/)

### 17. What is `useSyncExternalStore`, and why should external stores use it instead of `useState` plus `useEffect`?

`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` subscribes a component to a store that lives outside React (a browser API, a module-level store) and reads it in a way that is safe under concurrent rendering. It is what Zustand, Redux and similar libraries use internally.

[Full answer →](https://irbisa.com/topic/react-hooks/#q-72414)

### 18. Find the bug: the cart badge freezes the tab with "The result of getSnapshot should be cached to avoid an infinite loop".

```tsx
function useCartSummary() {
  return useSyncExternalStore(cartStore.subscribe, () => ({
    count: cartStore.getState().items.length,
    total: cartStore.getState().total,
  }));
}

function CartBadge() {
  const { count, total } = useCartSummary();
  return <span>{count} items, ${total}</span>;
}
```

`getSnapshot` builds a new object on every call, so React sees a different snapshot each time it checks, decides the store changed, re-renders, and checks again forever. The snapshot must be the same reference until the store really changes.

[Full answer →](https://irbisa.com/topic/react-hooks/#q-72415)

### 19. How do you design the API of a reusable custom hook so it is easy to use and does not cause extra renders?

Decide what the hook owns, return the smallest useful surface in a stable shape, and keep everything it returns referentially stable unless its meaning changed. A good hook reads like a built-in: one clear job, predictable inputs, no hidden effects.

[Full answer →](https://irbisa.com/topic/react-hooks/#q-72416)
