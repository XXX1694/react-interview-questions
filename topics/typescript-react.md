# TypeScript with React interview questions

Typing props, children and events, generic components, discriminated unions, utility types, typing hooks and context, strict mode. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/typescript-react/)** · [All React topics](../README.md#all-topics)

### 1. How do you type a component's props, and do you need `React.FC` for it?

Describe the props with an `interface` or a `type` alias and annotate the function's props parameter; TypeScript then checks every place the component is used. `React.FC` is not needed: a plain function with typed props is the common convention.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-a-components-props/)

### 2. How do you type `children`, and what is the difference between `ReactNode`, `ReactElement` and `JSX.Element`?

Type `children` as `React.ReactNode` when the component accepts anything React can render: strings, numbers, elements, arrays, fragments, `null`, `undefined` and booleans. `ReactElement` and `JSX.Element` accept only an element, not text or `null`.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-children/)

### 3. How do you type a prop that receives a component, such as an icon: `ReactNode`, `ComponentType` or `ElementType`?

Use `React.ReactNode` when the caller passes rendered JSX (`icon={<StarIcon />}`), and `React.ComponentType<P>` when the caller passes the component itself and your component renders it with props it chooses. `React.ElementType<P>` also accepts tag names such as `'a'`, which an `as` prop needs.

[Full answer →](https://irbisa.com/topic/typescript-react/#q-72522)

### 4. How do you type event handlers such as `onChange`, `onSubmit` and `onClick`?

Inline handlers need no annotation: TypeScript infers the event type from the JSX attribute. For a handler declared separately, use React's event types with the element as the parameter, such as `React.ChangeEvent<HTMLInputElement>` or `React.SubmitEvent<HTMLFormElement>`.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-event-handlers-such-as-onchange-onsubmit-and-onclick/)

### 5. How do you type `useState` when the initial value does not describe every possible state?

Pass the type explicitly as a generic: `useState<User | null>(null)`, `useState<string[]>([])`. Without it TypeScript infers the type from the initial value, so `null` would allow only `null` and `[]` would become `never[]`.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-usestate-when-the-initial-value-does-not-describe-every/)

### 6. How do you type a DOM ref, and how does a component accept a `ref` in React 19?

Type a DOM ref with the element and an initial `null`: `useRef<HTMLInputElement>(null)`, whose `.current` is `HTMLInputElement | null`, so TypeScript makes you check it. In React 19 `ref` is an ordinary prop, so a component declares it in its props and no longer needs `forwardRef`.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-a-dom-ref/)

### 7. How do you type a wrapper component that accepts all the props of a native element, such as a `Button` over `<button>`?

Build the props from `React.ComponentProps<'button'>` and intersect your own: the wrapper then accepts every attribute, event and `ref` that `<button>` does, and you spread the rest onto the element. Use `Omit` when your prop must replace a native one with a different type.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-a-wrapper-component-that-accepts-all-the-props-of-a-native/)

### 8. What is a discriminated union, and how does it help type component state and props?

A discriminated union is a union of object types that share a literal field (the discriminant, such as `status`), so checking that field narrows the value to one member. It makes impossible states unrepresentable: `data` exists only when `status` is `'success'`.

[Full answer →](https://irbisa.com/topic/typescript-react/what-is-a-discriminated-union/)

### 9. Does this component compile? If not, what does TypeScript report and how do you fix it?

```tsx
type ActionProps =
  | { kind: 'link'; href: string }
  | { kind: 'button'; onClick: () => void };

function Action(props: ActionProps) {
  const { kind, href } = props;
  if (kind === 'link') {
    return <a href={href}>Open</a>;
  }
  return <button onClick={props.onClick}>Run</button>;
}
```

It does not compile: `const { kind, href } = props` reports "Property 'href' does not exist on type 'ActionProps'". Destructuring reads `href` from the whole union before any narrowing, and the `button` member has no `href`.

[Full answer →](https://irbisa.com/topic/typescript-react/#q-72508)

### 10. How do you write a generic component, for example a list or a select that works with any item type?

Declare the component as a generic function, `function List<T>(props: ListProps<T>)`, and use `T` in the props. TypeScript infers `T` from what the caller passes in `items`, so callbacks such as `renderItem` receive the real item type with no annotations.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-write-a-generic-component-for-example-a-list-or-a-select-that-works/)

### 11. How do you type a higher-order component so that callers do not have to pass the props it injects?

Make the HOC generic over the wrapped component's props, `P extends InjectedProps`, and give the returned component `Omit<P, keyof InjectedProps>`. Callers then pass only their own props, and inside the HOC a single cast puts the injected ones back.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-a-higher-order-component-so-that-callers-do-not-have-to-pass/)

### 12. How do you type a React context so that consumers do not need a null check every time?

Create the context as `createContext<Value | null>(null)` and expose it only through a custom hook that throws when the provider is missing. The hook's return type is then `Value`, so every consumer gets a non-null value and a clear error if the provider was forgotten.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-a-react-context-so-that-consumers-do-not-need-a-null-check/)

### 13. How do you type `useReducer` actions, and how do you make the compiler catch an unhandled action?

Type the actions as a discriminated union on `type`, annotate the reducer's `state`, `action` and return type, and let `useReducer` infer the rest from the reducer. A `default` branch that assigns `action` to a `never` variable fails to compile when a new action type has no case.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-usereducer-actions/)

### 14. How do you type Redux Toolkit's `useSelector` and `useDispatch` once for the whole app, and where do `RootState` and `AppDispatch` come from?

Infer both from the store, `RootState = ReturnType<typeof store.getState>` and `AppDispatch = typeof store.dispatch`, then create pre-typed hooks once with `useSelector.withTypes<RootState>()` and `useDispatch.withTypes<AppDispatch>()` and use only those in components.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-redux-toolkits-useselector-and-usedispatch-once-for-the-whole/)

### 15. Which TypeScript utility types do you use most in React code, and what for?

The everyday set is `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, `Parameters`, `Awaited` and `NonNullable`, plus React's own `ComponentProps`. They derive new types from one source type, so a change to the model updates every form, patch and prop type that depends on it.

[Full answer →](https://irbisa.com/topic/typescript-react/which-typescript-utility-types-do-you-use-most-in-react-code/)

### 16. What does the `satisfies` operator do, and how is it different from a type annotation and from `as`?

`value satisfies T` checks that the value matches `T` but keeps the value's own, narrower inferred type. An annotation `: T` widens the value to `T` and forgets the details; `as T` skips the check and simply asserts.

[Full answer →](https://irbisa.com/topic/typescript-react/what-does-the-satisfies-operator-do/)

### 17. How do you type the return value of a custom hook that returns a tuple like `useState` does?

Return the array `as const` or declare the tuple return type explicitly. Without it TypeScript infers an array of a union, `(boolean | (() => void))[]`, so after destructuring neither element has a usable type and calling `toggle()` is a compile error.

[Full answer →](https://irbisa.com/topic/typescript-react/how-do-you-type-the-return-value-of-a-custom-hook-that-returns-a-tuple-like/)

### 18. Find the bug: the profile page crashes with `Cannot read properties of undefined (reading 'city')` although TypeScript reports no errors.

```tsx
interface User {
  id: string;
  name: string;
  address: { city: string };
}

async function loadUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  return (await res.json()) as User;
}

function City({ user }: { user: User }) {
  return <p>{user.address.city}</p>;
}
```

`as User` only tells the compiler what the JSON looks like; nothing checks it at runtime, and the API returns users without an `address`. Types are erased when the code runs, so data from the network must be validated at the boundary, not asserted.

[Full answer →](https://irbisa.com/topic/typescript-react/#q-72515)

### 19. What does `strict` in `tsconfig.json` turn on, and which extra flags are worth enabling in a React project?

`"strict": true` enables a family of checks, most importantly `strictNullChecks` (`null` and `undefined` are separate types you must handle) and `noImplicitAny` (an untyped parameter is an error, not a silent `any`). Without them TypeScript misses the bugs React code hits most.

[Full answer →](https://irbisa.com/topic/typescript-react/what-does-strict-in-tsconfig-json-turn-on/)

### 20. How would you type a polymorphic component with an `as` prop, so that `<Text as="a">` accepts `href` and `<Text as="span">` does not?

Make the component generic over the element type, `E extends React.ElementType`, and build its props as your own props plus `React.ComponentProps<E>` minus the keys you define. TypeScript infers `E` from the `as` value, so the allowed attributes change with it.

[Full answer →](https://irbisa.com/topic/typescript-react/#q-72517)

### 21. How do you type props that must be either controlled (`value` with `onChange`) or uncontrolled (`defaultValue`), so that mixing them fails to compile?

Model the two modes as a union and forbid the other mode's props with optional `never` fields: the controlled member requires `value` and `onChange` and has `defaultValue?: never`, the uncontrolled one has `value?: never`. Mixing them, or `value` without `onChange`, then fails to compile.

[Full answer →](https://irbisa.com/topic/typescript-react/#q-72518)

### 22. Find the bug: after the props are wrapped in `Omit<ButtonProps, 'className'>`, `props.href` no longer exists even inside the `variant === 'link'` branch.

```tsx
type ButtonProps =
  | { variant: 'link'; href: string; className?: string }
  | { variant: 'action'; onClick: () => void; className?: string };

// the primary button sets its own className
type PrimaryButtonProps = Omit<ButtonProps, 'className'>;

function PrimaryButton(props: PrimaryButtonProps) {
  if (props.variant === 'link') {
    return <a className="btn-primary" href={props.href}>Open</a>;
  }
  return <button className="btn-primary" onClick={props.onClick}>Run</button>;
}
```

`Omit` is not distributive: it keeps only the keys that every member of the union shares, so `Omit<ButtonProps, 'className'>` collapses the union into `{ variant: 'link' | 'action' }`, and `href` and `onClick` disappear. Apply `Omit` to each member separately with a distributive conditional type.

[Full answer →](https://irbisa.com/topic/typescript-react/#q-72521)
