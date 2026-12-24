# Patterns & Architecture interview questions

Composition patterns, compound components, render props and HOCs, error boundaries, portals, folder structure, design systems, monorepos. Senior · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-architecture/)** · [All React topics](../README.md#all-topics)

### 1. Is the container/presentational component split still useful now that we have hooks?

The idea still holds (keep rendering apart from data and side effects), but the split now usually sits between a custom hook and a component that renders, not between two component layers. Dan Abramov, who popularised the pattern, stopped recommending it as a rule in 2019.

[Full answer →](https://irbisa.com/topic/react-architecture/is-the-container-presentational-component-split-still-useful-now-that-we-have/)

### 2. How do the SOLID principles apply to React components and hooks?

SOLID was written for classes, but each rule has a React form: one reason to change per component or hook, extension through composition instead of new flags, wrappers that keep the contract of what they wrap, narrow props, and dependencies passed in rather than imported.

[Full answer →](https://irbisa.com/topic/react-architecture/how-do-the-solid-principles-apply-to-react-components-and-hooks/)

### 3. How do you do dependency injection in React, for example to swap the API client in tests or Storybook?

React has no DI container: the injection points are props, context and the module system. For a service such as an API client, define an interface, provide the real implementation through a context at the root and a fake one in tests and stories, and let components read it with a `useApi()` hook.

[Full answer →](https://irbisa.com/topic/react-architecture/#q-73419)

### 4. How do you avoid prop drilling without moving everything into global state?

First restructure: pass ready-made elements through `children` or slot props, so intermediate components stop forwarding props they never use. Use context for values many distant components read, and a store only for app-wide state that changes often.

[Full answer →](https://irbisa.com/topic/react-architecture/how-do-you-avoid-prop-drilling-without-moving-everything-into-global-state/)

### 5. What are compound components and how do you build one with context?

Compound components are a set of components that only work together and share implicit state through a context the parent provides, like `<Tabs>`, `<Tabs.Tab>` and `<Tabs.Panel>`. The caller arranges the markup freely while the parent owns the state.

[Full answer →](https://irbisa.com/topic/react-architecture/what-are-compound-components-and-how-do-you-build-one-with-context/)

### 6. What is a render prop, and when would you still choose one over a custom hook?

A render prop is a function prop that a component calls to find out what to render, passing its internal state as arguments, like `renderItem={(item) => ...}`. Custom hooks replaced it for sharing logic, but it is still right when the component owns the markup and the caller customises one part.

[Full answer →](https://irbisa.com/topic/react-architecture/what-is-a-render-prop/)

### 7. What is a higher-order component, what problems does it have, and what replaced it?

A higher-order component (HOC) is a function that takes a component and returns a new one with extra props or behaviour, like `withAuth(Page)` or the old Redux `connect`. Hooks replaced most HOCs because HOCs hide where props come from and stack into deep wrapper trees.

[Full answer →](https://irbisa.com/topic/react-architecture/what-is-a-higher-order-component-what-problems-does-it-have/)

### 8. What is a headless component or headless UI library (Radix, React Aria, TanStack Table), and why would you build on one?

A headless component or library ships behaviour without markup or styles: state, keyboard handling, focus management and ARIA wiring, while you render and style every element. You get accessibility that is hard to get right yourself and keep full control of the design.

[Full answer →](https://irbisa.com/topic/react-architecture/#q-73420)

### 9. What is an error boundary, and which errors does it not catch?

An error boundary catches errors thrown while rendering its subtree (and in lifecycle methods) and shows a fallback instead of unmounting the whole app. It does not catch errors in event handlers, in async code, during server rendering or in the boundary itself.

[Full answer →](https://irbisa.com/topic/react-architecture/what-is-an-error-boundary/)

### 10. Find the bug: when `api.save()` fails, the error boundary fallback never appears and the console shows an unhandled rejection.

```tsx
function SaveButton() {
  async function handleClick() {
    await api.save(); // rejects when the server is down
  }
  return <button onClick={handleClick}>Save</button>;
}

function Editor() {
  return (
    <ErrorBoundary fallback={<p>Something went wrong</p>}>
      <SaveButton />
    </ErrorBoundary>
  );
}
```

Error boundaries catch errors thrown during rendering, and an event handler (let alone a promise that rejects later) runs outside rendering, so the rejection goes to `unhandledrejection` and the UI carries on as if nothing happened.

[Full answer →](https://irbisa.com/topic/react-architecture/#q-73409)

### 11. What is a portal, and when do you need one?

`createPortal(children, domNode)` renders children into a different DOM node (usually at the end of `document.body`) while they keep their place in the React tree. You need it for modals, tooltips, popovers and toasts that must escape a parent's `overflow: hidden` or stacking context.

[Full answer →](https://irbisa.com/topic/react-architecture/what-is-a-portal/)

### 12. What does this log when the user clicks the button rendered through a portal?

```tsx
import { createPortal } from 'react-dom';

function App() {
  return (
    <div onClick={() => console.log('App div')}>
      <Popup />
    </div>
  );
}

function Popup() {
  return createPortal(
    <button onClick={() => console.log('button')}>Open</button>,
    document.body,
  );
}
```

It logs `button`, then `App div`: React propagates its events along the React tree, and there the portal content is a child of the `div`, even though in the DOM the button sits directly in `document.body`.

[Full answer →](https://irbisa.com/topic/react-architecture/#q-73411)

### 13. How would you structure folders in a large React app?

Group code by feature, not by file type: `features/checkout` holds its components, hooks, API calls and tests together, while `shared/` holds generic UI and utilities that know nothing about any feature. A change then touches one folder, and deleting a feature means deleting one folder.

[Full answer →](https://irbisa.com/topic/react-architecture/how-would-you-structure-folders-in-a-large-react-app/)

### 14. Review this component as you would in a code review: what problems do you see, and in what order would you raise them?

```tsx
function TeamMembers({ teamId, onSelect }: { teamId: string; onSelect: (user: User) => void }) {
  const [users, setUsers] = useState<User[]>([]);
  const [query, setQuery] = useState('');
  const [visible, setVisible] = useState<User[]>([]);

  useEffect(() => {
    fetch(`/api/teams/${teamId}/users`).then((res) => res.json()).then(setUsers);
  }, []);
  useEffect(() => setVisible(users.filter((u) => u.name.includes(query))), [users, query]);
  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      {visible.map((u) => <div key={u.id} onClick={() => onSelect(u)}>{u.name}</div>)}
    </div>
  );
}
```

Raise the problems in order of impact: first the bugs (the effect ignores `teamId`, has no cleanup and trusts any response), then the derived state kept in an effect, then accessibility, and only then naming and style. Mark each comment as blocking or a nit, and suggest the fix.

[Full answer →](https://irbisa.com/topic/react-architecture/#q-73421)

### 15. How do you design a reusable component that works both controlled and uncontrolled?

Follow the native input contract: accept `value` with `onChange` for controlled use and `defaultValue` for uncontrolled use, keep internal state only while `value` is `undefined`, and call `onChange` in both modes. A small `useControllableState` hook keeps that logic in one place.

[Full answer →](https://irbisa.com/topic/react-architecture/#q-73413)

### 16. Where do you place error boundaries in an app, and how do they work with Suspense and retry?

One at the root as the last resort, one per route so a broken page keeps the navigation alive, and one around each widget that can fail on its own (a chart, a comments block). Pair each with a Suspense boundary at the same level and give it a way to reset.

[Full answer →](https://irbisa.com/topic/react-architecture/where-do-you-place-error-boundaries-in-an-app/)

### 17. How do you set up error monitoring for a production React app so that the reports are readable and actionable?

Capture every source of errors, make each report point at your code and your release, filter the noise, and alert on what is new or growing instead of on every event. A tool such as Sentry does the plumbing; the setup decides whether anyone reads the reports.

[Full answer →](https://irbisa.com/topic/react-architecture/how-do-you-set-up-error-monitoring-for-a-production-react-app-so-that/)

### 18. How do you stop features from importing each other's internals, and what are the pitfalls of barrel files?

Give each feature one public entry (`features/cart/index.ts`) and enforce it with a lint rule that rejects deep imports like `features/cart/ui/CartRow`. The folder structure then becomes a contract that CI checks rather than a convention people forget.

[Full answer →](https://irbisa.com/topic/react-architecture/#q-73415)

### 19. When does a monorepo make sense for React projects, and how do you set one up?

A monorepo pays off when several apps share code (a design system, an API client, configs) and you want one PR to change a library and all its consumers together. The usual setup is pnpm workspaces plus Turborepo or Nx for cached builds of only what changed.

[Full answer →](https://irbisa.com/topic/react-architecture/when-does-a-monorepo-make-sense-for-react-projects/)

### 20. How would you upgrade a large app from React 18 to React 19, and what tends to break?

Go through React 18.3 first, which warns about every API React 19 removes, fix those warnings, run the official codemods, then upgrade the libraries whose peer range stops at 18. What breaks is old code: legacy root APIs, class-era features, libraries built on `findDOMNode`, and types.

[Full answer →](https://irbisa.com/topic/react-architecture/how-would-you-upgrade-a-large-app-from-react-18-to-react-19/)
