# Rendering & Reconciliation interview questions

What triggers a render, render vs commit, reconciliation and keys, Fiber, concurrent rendering, transitions, Suspense, hydration. Senior · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-rendering/)** · [All React topics](../README.md#all-topics)

### 1. What causes a React component to re-render?

A component renders when its own state changes, when its parent renders, or when a context it reads changes. A change of props is not a trigger by itself: props only change because the parent rendered.

[Full answer →](https://irbisa.com/topic/react-rendering/what-causes-a-react-component-to-re-render/)

### 2. What is the difference between a React element, a component and a component instance?

A component is the function you write; an element is the plain, immutable object (`type`, `props`, `key`) that JSX creates to describe what to render; an instance is what React keeps for an element mounted at a position in the tree, a fiber that holds its state, hooks and effects.

[Full answer →](https://irbisa.com/topic/react-rendering/what-is-the-difference-between-a-react-element-a-component-and-a-component/)

### 3. What is the difference between the render phase and the commit phase in React?

In the render phase React calls your components and works out what changed; in the commit phase it applies those changes to the DOM and runs refs and effects. Render must be pure because it can be paused, repeated or thrown away; commit is synchronous and always runs to completion.

[Full answer →](https://irbisa.com/topic/react-rendering/what-is-the-difference-between-the-render-phase-and-the-commit-phase-in-react/)

### 4. In what order do these logs appear on mount (without `StrictMode`), and why?

```tsx
function Child() {
  console.log('Child render');
  useLayoutEffect(() => console.log('Child layout effect'), []);
  useEffect(() => console.log('Child effect'), []);
  return <p>child</p>;
}

function Parent() {
  console.log('Parent render');
  useLayoutEffect(() => console.log('Parent layout effect'), []);
  useEffect(() => console.log('Parent effect'), []);
  return <Child />;
}
```

`Parent render`, `Child render`, `Child layout effect`, `Parent layout effect`, `Child effect`, `Parent effect`. Rendering goes top-down because a parent must run to produce its children; effects run bottom-up during and after the commit, so a parent's effect sees its children already mounted.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73104)

### 5. What is reconciliation, and which heuristics does React use to diff two element trees?

Reconciliation compares the element tree of a new render with the previous one to decide which DOM nodes to keep, update or replace. React makes it O(n) with two heuristics: an element of a different type means a different subtree, and `key` identifies children across renders.

[Full answer →](https://irbisa.com/topic/react-rendering/what-is-reconciliation-and-which-heuristics-does-react-use-to-diff-two-element/)

### 6. How many times does `Expensive` log after the button is clicked three times, and why?

```tsx
function Expensive() {
  console.log('Expensive render');
  return <p>Heavy chart</p>;
}

function Counter({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Clicked {count}</button>
      {children}
    </div>
  );
}

export default function App() {
  return <Counter><Expensive /></Counter>;
}
```

Once, on mount: `Expensive` is created by `App` and reaches `Counter` as `children`, so when `Counter` re-renders, `children` is the same element object and React skips it. Under `StrictMode` in development the mount log appears twice, as render is double-invoked.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73106)

### 7. What happens if you call a state setter during render, and when is that a legitimate pattern?

React discards the output the component just returned and re-runs it at once with the new state, before rendering its children or committing. It is legitimate only under a condition that stops it, to adjust state when a prop changes; an unconditional call loops into "Too many re-renders".

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73107)

### 8. What is concurrent rendering, and what changed with React 18?

Concurrent rendering lets React prepare a new UI in the background, pause it to handle something more urgent, and throw it away if it is no longer needed. React 18 turned it on for every app using `createRoot`, but it only applies to updates you mark as non-urgent.

[Full answer →](https://irbisa.com/topic/react-rendering/what-is-concurrent-rendering/)

### 9. How does an update inside `startTransition` render differently from an urgent update, and what happens if the user types while it is rendering?

An urgent update renders synchronously and commits before the next frame; a transition renders in the background, can be interrupted, and keeps the current UI until it is ready. If the user types mid-transition, React drops that render, commits the keystroke, and restarts the transition.

[Full answer →](https://irbisa.com/topic/react-rendering/how-does-an-update-inside-starttransition-render-differently-from-an-urgent/)

### 10. What does `useDeferredValue` do, and when would you use it instead of debouncing?

`useDeferredValue(value)` returns the previous value during an urgent render and then re-renders in the background with the new one, so a slow part of the UI lags behind fast input without blocking it. Use it for expensive rendering; use debouncing when the cost is a network request.

[Full answer →](https://irbisa.com/topic/react-rendering/what-does-usedeferredvalue-do/)

### 11. What happens inside React when a component suspends, and what did React 19 change about it?

A component suspends when it reads something still loading: React stops rendering that subtree, shows the closest `Suspense` boundary's fallback, and retries the render when the awaited promise resolves. React 19 commits that fallback right away and pre-renders the suspended siblings afterwards.

[Full answer →](https://irbisa.com/topic/react-rendering/what-happens-inside-react-when-a-component-suspends/)

### 12. What is hydration, and what does selective hydration add in React 18 and later?

Hydration is when React on the client takes server-rendered HTML, builds its component tree over the existing DOM and attaches event handlers instead of recreating the DOM. Selective hydration hydrates each `Suspense` boundary on its own, starting with the one the user interacts with.

[Full answer →](https://irbisa.com/topic/react-rendering/what-is-hydration-and-what-does-selective-hydration-add-in-react-18-and-later/)

### 13. What is React Fiber, and what problem did it solve?

Fiber is React's reconciler since version 16: each element instance becomes a fiber node, a unit of work React can pause, resume or discard. The old stack reconciler recursed through the whole tree in one synchronous call, so a big update blocked input until it finished.

[Full answer →](https://irbisa.com/topic/react-rendering/what-is-react-fiber/)

### 14. How does React reconcile a reordered keyed list, and which reorder is the most expensive for it?

React walks the new children left to right, reuses the fiber with the same key, and moves a DOM node only when its item now comes after one that used to follow it. Moving the last item to the front is the worst case: React keeps that item in place and moves every other node after it.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73114)

### 15. How does React schedule and prioritise updates internally: what are lanes and time slicing?

Every update is assigned a lane, a bit in a bitmask that encodes its priority, and React always renders the most urgent pending lanes first. Non-urgent lanes are rendered in slices of about 5 ms, after which React yields to the browser and checks whether something more urgent arrived.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73115)

### 16. What are signals in Solid, Preact or Angular, and why does React re-render components instead of using fine-grained updates?

A signal is a reactive value that records who reads it: when it changes, only the effects and DOM bindings that read it update, and the component function does not run again. React instead re-runs the component with a new state snapshot and diffs the output, trading extra work for a simpler model.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73119)

### 17. Why does a navigation wrapped in a transition keep the old page on screen instead of showing a `Suspense` fallback, and how do you control which fallbacks appear?

During a transition React refuses to hide content that is already visible: if the new screen suspends inside a boundary that is already showing content, React keeps the old UI (with `isPending` true) until the data arrives. Boundaries that are mounting for the first time still show their fallbacks.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73116)

### 18. Find the bug: the tab switch is wrapped in `startTransition`, yet after the `await` the old tab disappears and a Suspense fallback flashes.

```tsx
function Tabs() {
  const [tab, setTab] = useState<'about' | 'posts'>('about');
  const [isPending, startTransition] = useTransition();

  function selectTab(next: 'about' | 'posts') {
    startTransition(async () => {
      await saveLastTab(next);
      setTab(next);
    });
  }

  return (
    <>
      <TabBar active={tab} pending={isPending} onSelect={selectTab} />
      <Suspense fallback={<Spinner />}>{tab === 'about' ? <About /> : <Posts />}</Suspense>
    </>
  );
}
```

`setTab` runs after the `await`, outside the synchronous scope of `startTransition`, so React treats it as an ordinary urgent update. An urgent update that makes `Posts` suspend hides the tab already on screen and shows the fallback; wrap the update after the `await` in its own `startTransition`.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73120)

### 19. What does `flushSync` do, and when is it actually needed?

`flushSync(fn)` from `react-dom` renders and commits the updates made inside `fn` synchronously, so the DOM is updated when it returns. You need it only when imperative code right after the update must see the new DOM: scrolling to a new item, measuring it, or passing it to a non-React library.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73117)

### 20. What happens when a component throws during render, and what are `onCaughtError`, `onUncaughtError` and `onRecoverableError` in React 19?

React unwinds to the nearest error boundary and renders its fallback; with no boundary it unmounts the whole root and the page goes blank. React 19 reports every such error once through root options: `onCaughtError` when a boundary handled it, `onUncaughtError` when none did.

[Full answer →](https://irbisa.com/topic/react-rendering/#q-73118)
