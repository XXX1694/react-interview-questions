# State Management interview questions

Local vs global vs server state, Context and its re-render cost, Redux Toolkit, Zustand, Jotai, URL as state, choosing a store. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-state-management/)** · [All React topics](../README.md#all-topics)

### 1. What is the difference between local, global and server state in a React app?

Local state belongs to one component or a small subtree (an open dropdown, an input value), global client state is app-wide data the client owns (theme, session, cart), and server state is a cached copy of data the backend owns, which can go stale at any moment.

[Full answer →](https://irbisa.com/topic/react-state-management/what-is-the-difference-between-local-global-and-server-state-in-a-react-app/)

### 2. Explain the one-way data flow in Redux. Why must reducers be pure?

The UI dispatches an action (a plain object that describes what happened), the store runs the reducer `(state, action) => newState`, and subscribed components re-read their part through selectors. Reducers must be pure so that the same state and action always give the same result.

[Full answer →](https://irbisa.com/topic/react-state-management/explain-the-one-way-data-flow-in-redux/)

### 3. Is React Context a replacement for Redux or another state manager?

No. Context is a dependency injection mechanism: it passes a value down the tree but does not store, update or optimize anything. Combined with `useState` or `useReducer` it covers small, rarely changing global state; a store adds selective subscriptions, middleware and devtools.

[Full answer →](https://irbisa.com/topic/react-state-management/is-react-context-a-replacement-for-redux-or-another-state-manager/)

### 4. Find the bug: typing in the search box re-renders every component that reads the current user.

```tsx
export function AppProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [query, setQuery] = useState('');

  return (
    <AppContext value={{ user, setUser, query, setQuery }}>
      {children}
    </AppContext>
  );
}

function Avatar() {
  const { user } = use(AppContext);
  return <img src={user?.avatarUrl} alt="" />;
}
```

The search query and the user share one context, and the value is a new object on every render, so each keystroke changes the context value and every consumer, including `Avatar`, re-renders although `user` did not change.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72804)

### 5. What does Redux Toolkit solve compared with hand-written Redux?

Redux Toolkit is the official way to write Redux: `configureStore` sets up DevTools, thunks and development checks in one call, and `createSlice` generates the action creators and the reducer from one object, with Immer allowing mutating syntax.

[Full answer →](https://irbisa.com/topic/react-state-management/what-does-redux-toolkit-solve-compared-with-hand-written-redux/)

### 6. Find the bug: dispatching `todosCleared` runs the reducer, but the list stays on screen.

```tsx
const todosSlice = createSlice({
  name: 'todos',
  initialState: { items: [] as Todo[], filter: 'all' as Filter },
  reducers: {
    todoAdded(state, action: PayloadAction<Todo>) {
      state.items.push(action.payload);
    },
    todosCleared(state) {
      state = { items: [], filter: state.filter };
    },
  },
});
```

The reducer reassigns the `state` parameter instead of changing the draft or returning a new value. Reassignment only rebinds a local variable; Immer sees neither a mutation nor a return value and keeps the old state.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72806)

### 7. How do `useSelector` subscriptions work, and why can a selector cause extra re-renders?

`useSelector` runs the selector after every dispatched action and re-renders the component only if the result changed by reference (`===`). A selector that builds a new array or object each time, such as `state.todos.filter(...)`, therefore re-renders the component on every action in the app.

[Full answer →](https://irbisa.com/topic/react-state-management/how-do-useselector-subscriptions-work/)

### 8. Where do async logic and side effects live in Redux Toolkit?

Not in reducers. Thunks made with `createAsyncThunk` run requests and dispatch `pending`, `fulfilled` and `rejected` actions that slices handle in `extraReducers`; the listener middleware reacts to actions; and for plain data fetching RTK Query replaces both with a cache.

[Full answer →](https://irbisa.com/topic/react-state-management/where-do-async-logic-and-side-effects-live-in-redux-toolkit/)

### 9. What is Redux middleware, and how does `redux-thunk` work under the hood?

A Redux middleware is a function `store => next => action` that wraps `dispatch`: every dispatched action passes through the chain before it reaches the reducers, so a middleware can log it, change or stop it, dispatch other actions or run side effects.

[Full answer →](https://irbisa.com/topic/react-state-management/what-is-redux-middleware/)

### 10. What is RTK Query, and when would you pick it over TanStack Query?

RTK Query is the data-fetching and caching layer built into Redux Toolkit: you describe endpoints in `createApi`, it generates hooks, and the cache lives in the Redux store. Pick it when the app already uses Redux; without Redux, TanStack Query is the usual default.

[Full answer →](https://irbisa.com/topic/react-state-management/what-is-rtk-query/)

### 11. How do you store relational or list data in Redux, and what does `createEntityAdapter` give you?

Store collections normalized: each entity exactly once in an `entities` map keyed by id, an `ids` array for order, and references to other entities by id. `createEntityAdapter` generates that shape, ready reducers such as `addOne`, `upsertMany` and `updateOne`, and memoized selectors.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72810)

### 12. What is Zustand, and how does it differ from Redux Toolkit?

Zustand is a small hook-based store: `create` returns a hook, state and actions live in one object, and components subscribe with a selector. It needs no provider, no actions or reducers and much less code than Redux Toolkit, at the cost of fewer conventions.

[Full answer →](https://irbisa.com/topic/react-state-management/what-is-zustand-and-how-does-it-differ-from-redux-toolkit/)

### 13. Find the bug: after upgrading to Zustand 5, this component crashes with "Maximum update depth exceeded".

```tsx
function CartSummary() {
  const { items, clear } = useCart((s) => ({ items: s.items, clear: s.clear }));
  return (
    <div>
      {items.length} items
      <button onClick={clear}>Clear</button>
    </div>
  );
}
```

The selector returns a new object on every call. Zustand 5 passes selector results to `useSyncExternalStore`, which compares them with `Object.is`, so React sees a changed snapshot on every check and loops until it throws. Zustand 4 only re-rendered too often.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72812)

### 14. What is the atomic approach to state (Jotai), and when does it fit better than one store?

In Jotai, state is many small atoms instead of one tree: a component subscribes to exactly the atoms it reads, and derived atoms compute from other atoms like spreadsheet cells. It fits fine-grained, interdependent state such as editors, complex forms and canvases.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72813)

### 15. What is MobX, and how does its observable model differ from Redux?

MobX makes state observable, records which observables each component reads during render, and re-renders exactly those components when the values change. Redux keeps one immutable state tree that only dispatched actions change through pure reducers, and components subscribe through selectors.

[Full answer →](https://irbisa.com/topic/react-state-management/what-is-mobx-and-how-does-its-observable-model-differ-from-redux/)

### 16. How do you persist store state across page reloads, and what can go wrong?

Use the store's persistence middleware, such as Zustand's `persist` or `redux-persist`: it saves selected state to `localStorage` (or IndexedDB) and restores it on start. The hard parts are choosing what to save, migrating old saved data and the timing of rehydration.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72814)

### 17. When should state live in the URL instead of in React state or a store?

Put state in the URL when a user would expect to share it, bookmark it or go back to it: search queries, filters, sorting, pagination, the selected tab or the open item. The URL then becomes the source of truth, and components read it instead of copying it.

[Full answer →](https://irbisa.com/topic/react-state-management/when-should-state-live-in-the-url-instead-of-in-react-state-or-a-store/)

### 18. Why is copying API responses into Redux or Context usually an anti-pattern, and what do you use instead?

Server data is a cache of something the backend owns, so it needs loading and error states, deduplication, refetching, invalidation and garbage collection. Putting it into a global store means writing that cache by hand; TanStack Query or RTK Query already implements it.

[Full answer →](https://irbisa.com/topic/react-state-management/why-is-copying-api-responses-into-redux-or-context-usually-an-anti-pattern/)

### 19. How do you keep a store maintainable in a large app with many features and teams?

Split it by feature: each feature owns its slice, selectors and actions in its own folder, other features use only its public selectors, and slices are added when the feature's code loads (`combineSlices` with lazy slices in Redux Toolkit 2, or separate small stores in Zustand).

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72817)

### 20. How would you migrate a large app from legacy Redux (`connect`, sagas, hand-written reducers) to Redux Toolkit or TanStack Query step by step?

Incrementally, never as a big-bang rewrite: first swap `createStore` for `configureStore`, so all old code runs unchanged in the new store, then move server data to RTK Query or TanStack Query, convert reducers to `createSlice` as features are touched, and retire `connect` and sagas last.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72821)

### 21. When does a state machine (XState) model UI state better than booleans in a store, and what does it cost?

When a flow has several steps and events that are valid only in some of them: a checkout, an upload with retry and cancel, a connection that reconnects. A machine is in exactly one state at a time and lists the events each state accepts, so impossible states and impossible transitions cannot happen.

[Full answer →](https://irbisa.com/topic/react-state-management/#q-72820)

### 22. How would you choose a state management approach for a new React app?

Classify the state first, then pick the lightest tool per category: local state in components, server state in a query cache, shareable view state in the URL, and a store only for the client-owned global state that remains. Many apps end up with a small store or none at all.

[Full answer →](https://irbisa.com/topic/react-state-management/how-would-you-choose-a-state-management-approach-for-a-new-react-app/)
