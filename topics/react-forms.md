# Forms & Actions interview questions

Controlled and uncontrolled inputs, React Hook Form, schema validation with Zod, React 19 actions, useActionState, useFormStatus, useOptimistic. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-forms/)** · [All React topics](../README.md#all-topics)

### 1. What is the difference between a controlled and an uncontrolled input in React?

A controlled input gets its `value` from React state and reports every change through `onChange`, so state is the single source of truth. An uncontrolled input keeps its own value in the DOM; you give it a `defaultValue` and read it when you need it, through a ref or `FormData`.

[Full answer →](https://irbisa.com/topic/react-forms/what-is-the-difference-between-a-controlled-and-an-uncontrolled-input-in-react/)

### 2. How do you read all form values on submit without keeping each field in state?

Give every field a `name`, handle `onSubmit`, call `e.preventDefault()` and build `new FormData(e.currentTarget)`. The browser already holds the values; `FormData` collects them, including checkboxes, selects and files.

[Full answer →](https://irbisa.com/topic/react-forms/how-do-you-read-all-form-values-on-submit-without-keeping-each-field-in-state/)

### 3. How do you make a checkbox, a radio group and a `<select>` controlled in React?

Each control has its own "value" prop: a checkbox uses `checked` and reads `e.target.checked`, a radio button uses `checked={value === option}`, and a `<select>` takes `value` on the `<select>` itself, not `selected` on an `<option>`.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72603)

### 4. Find the bug: typing into the field logs "A component is changing an uncontrolled input to be controlled".

```tsx
function NameField() {
  const [name, setName] = useState<string>();

  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="Your name"
    />
  );
}
```

The state starts as `undefined`, so on the first render the input has no `value` and React treats it as uncontrolled; after the first keystroke `value` becomes a string and the input switches to controlled. Start the state with an empty string.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72604)

### 5. Why is `<input type="file">` always uncontrolled in React, and how do you preview and upload the selected file?

For security only the user can pick a file: a script cannot set a file input's `value` (except to clear it), so React has nothing to control. Read the choice from `e.target.files` in `onChange`, preview it with `URL.createObjectURL`, and upload it inside `FormData`.

[Full answer →](https://irbisa.com/topic/react-forms/why-is-input-type-file-always-uncontrolled-in-react/)

### 6. How do you validate a form in React, and when should validation run: on change, on blur or on submit?

Validate on the client for fast feedback and always again on the server, because client checks can be bypassed. A good default is to validate on submit first, then re-validate a field on change once it has shown an error, so users are not shouted at while still typing.

[Full answer →](https://irbisa.com/topic/react-forms/how-do-you-validate-a-form-in-react/)

### 7. Why use React Hook Form instead of `useState` for every field, and how does it keep re-renders low?

React Hook Form registers inputs as uncontrolled and reads their values from the DOM through refs, so typing does not re-render the form component. It adds what hand-written forms keep reinventing: validation, error state, dirty and touched tracking, submit state and field arrays.

[Full answer →](https://irbisa.com/topic/react-forms/why-use-react-hook-form-instead-of-usestate-for-every-field/)

### 8. How do you validate a form with a Zod schema in React Hook Form, and what do you gain from it?

Describe the form as a Zod schema, pass `zodResolver(schema)` to `useForm`, and derive the TypeScript type with `z.infer`. The rules, the error messages and the type then live in one place, and the same schema can validate the request on the server.

[Full answer →](https://irbisa.com/topic/react-forms/how-do-you-validate-a-form-with-a-zod-schema-in-react-hook-form/)

### 9. What is `Controller` in React Hook Form and when do you need it instead of `register`?

`Controller` wraps a controlled component that does not expose a native input, such as a date picker, react-select or an MUI component, and connects its `value` and `onChange` to the form. `register` only works where it can attach a ref and DOM events to a real input.

[Full answer →](https://irbisa.com/topic/react-forms/what-is-controller-in-react-hook-form-and-when-do-you-need-it-instead/)

### 10. How do you build a form with a dynamic list of fields (add and remove rows) in React Hook Form?

Use `useFieldArray({ control, name })`: it returns `fields` to render and `append`, `remove`, `insert`, `move` to change the list, and it keeps values, errors and focus aligned with the right row. Render each row with `key={field.id}`, never the index.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72609)

### 11. Find the bug: the edit form shows empty fields although the user data has already loaded.

```tsx
function EditProfile({ userId }: { userId: string }) {
  const { data: user } = useQuery({ queryKey: ['user', userId], queryFn: () => fetchUser(userId) });
  const { register, handleSubmit } = useForm<ProfileValues>({
    defaultValues: { name: user?.name ?? '', email: user?.email ?? '' },
  });

  return (
    <form onSubmit={handleSubmit(saveProfile)}>
      <input {...register('name')} />
      <input {...register('email')} />
      <button>Save</button>
    </form>
  );
}
```

`useForm` reads `defaultValues` once, on the first render, when `user` is still `undefined`, so the form keeps the empty strings after the query resolves. Render the form only when the data exists, or feed the data in through the `values` option or `reset`.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72619)

### 12. How do you build a multi-step form (a wizard), and where do you keep its state and validation between steps?

Keep one form state for all steps above the step components, so values survive when a step unmounts, and validate only the current step's fields before moving on. Validate the whole schema on the final submit, and again on the server.

[Full answer →](https://irbisa.com/topic/react-forms/how-do-you-build-a-multi-step-form-a-wizard/)

### 13. How do you make form errors accessible to screen reader and keyboard users?

Tie each error to its field: set `aria-invalid` on the input and point `aria-describedby` at the element holding the message, keep a real `<label>` for every field, and after a failed submit move focus to the first invalid field.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72610)

### 14. Which input attributes make a form quick to fill on a phone, and why is `type="number"` a poor fit for a card number or an SMS code?

Tell the browser what each field holds: `type` and `inputMode` pick the on-screen keyboard, `autoComplete` tokens let the browser and password managers fill the field, and `enterKeyHint` labels the Enter key. In JSX they are camelCase props.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72622)

### 15. What are Actions in React 19, and what happens when you pass a function to `<form action>`?

An Action is an async function that React runs inside a transition, tracking its pending state, errors and optimistic updates for you. Passed to `<form action={fn}>`, it is called with the form's `FormData` on submit, with no `onSubmit` or `preventDefault` needed.

[Full answer →](https://irbisa.com/topic/react-forms/what-are-actions-in-react-19/)

### 16. What does `useActionState` return, and how do you use it to show validation errors from a form action?

`useActionState(action, initialState)` returns `[state, formAction, isPending]`. Your action receives the previous state and the `FormData` and returns the next state, so validation errors or a success message become ordinary state that the form renders.

[Full answer →](https://irbisa.com/topic/react-forms/what-does-useactionstate-return/)

### 17. Find the bug: the submit button never switches to "Saving..." while the form action is running.

```tsx
import { useFormStatus } from 'react-dom';

function CommentForm({ post }: { post: (fd: FormData) => Promise<void> }) {
  const { pending } = useFormStatus();

  return (
    <form action={post}>
      <textarea name="text" />
      <button disabled={pending}>{pending ? 'Saving...' : 'Post'}</button>
    </form>
  );
}
```

`useFormStatus` is called in the same component that renders the `<form>`, and it only reports the status of a parent form, so here `pending` is always `false`. Move the button into its own component rendered inside the form.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72613)

### 18. What does the user see in each field after this form action finishes successfully?

```tsx
function PostForm({ save }: { save: (fd: FormData) => Promise<void> }) {
  const [tag, setTag] = useState('');

  return (
    <form action={save}>
      <input name="title" defaultValue="Draft" />
      <input name="tag" value={tag} onChange={(e) => setTag(e.target.value)} />
      <button>Save</button>
    </form>
  );
}
// The user types "Hooks" into title and "react" into tag, then clicks Save.
```

The title field goes back to "Draft" and the tag field keeps "react". After a successful action React resets the form, which returns every uncontrolled field to its `defaultValue`, while a controlled field shows whatever its state holds, and the state was not touched.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72614)

### 19. How does `useOptimistic` work, and what happens to the optimistic value if the action fails?

`useOptimistic(state, updateFn)` returns a value that equals `state` until you call the setter inside an action; then it shows your guessed value immediately, for as long as that action is running. When the action ends, it falls back to the real `state`, so on failure the guess simply disappears.

[Full answer →](https://irbisa.com/topic/react-forms/how-does-useoptimistic-work/)

### 20. How do you prevent double submits and out-of-order responses in a form that talks to an API?

Block a second submit while the first is pending, and make the server safe against the duplicates that still get through: disable the button by `isPending` or `isSubmitting`, and send an idempotency key so a retried request does not create a second order.

[Full answer →](https://irbisa.com/topic/react-forms/how-do-you-prevent-double-submits-and-out-of-order-responses-in-a-form-that/)

### 21. A large form lags on every keystroke. How do you find the cause and fix it?

Usually the whole form re-renders on each keystroke because every field's value lives in one state object at the top. Profile it with the React DevTools Profiler, then narrow what each keystroke re-renders: keep fields uncontrolled, or push state and subscriptions down to the field that changes.

[Full answer →](https://irbisa.com/topic/react-forms/a-large-form-lags-on-every-keystroke/)

### 22. When are React 19 form Actions enough, and when would you still pick React Hook Form?

Actions with `useActionState` cover forms whose rules are checked on submit, especially with server functions, where the form even works before JavaScript loads. React Hook Form still wins for rich client-side forms: per-field validation as you type, dirty tracking, field arrays and many controlled widgets.

[Full answer →](https://irbisa.com/topic/react-forms/#q-72618)
