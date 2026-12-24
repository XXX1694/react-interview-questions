# Testing React interview questions

React Testing Library, Vitest and Jest, queries and user-event, mocking the network with MSW, testing hooks, Playwright end-to-end. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-testing/)** · [All React topics](../README.md#all-topics)

### 1. What is React Testing Library, and what does "test behaviour, not implementation details" mean in practice?

React Testing Library (RTL) renders a component into a DOM (jsdom in Vitest or Jest) and lets you query and interact with it the way a user does: by role, label and text. Testing behaviour means asserting what the user sees and can do, not the component's state, hooks or internal structure.

[Full answer →](https://irbisa.com/topic/react-testing/what-is-react-testing-library/)

### 2. What is the difference between unit, integration and end-to-end tests in a React app, and how much of each would you write?

A unit test checks one function or hook alone, an integration test renders a component tree with real children and state and fakes only the network, and an E2E test drives the whole app in a browser. In React most value sits in integration tests.

[Full answer →](https://irbisa.com/topic/react-testing/what-is-the-difference-between-unit-integration-and-end-to-end-tests-in-a-react/)

### 3. What is TDD, and when does writing the test first pay off in frontend work?

Test-driven development is a short loop: write a test for the next piece of behaviour and watch it fail (red), write the least code that makes it pass (green), then clean the code up with the test as a safety net (refactor).

[Full answer →](https://irbisa.com/topic/react-testing/what-is-tdd-and-when-does-writing-the-test-first-pay-off-in-frontend-work/)

### 4. Vitest or Jest: which would you pick for a React project in 2026, and how do you set it up?

For a Vite project, Vitest: it reuses the Vite config and transforms, runs ESM and TypeScript without Babel, and keeps a Jest-compatible API (`describe`, `it`, `expect`, `vi.fn` instead of `jest.fn`). Jest stays a fine choice where it already runs, for example React Native or a large legacy suite.

[Full answer →](https://irbisa.com/topic/react-testing/vitest-or-jest-which-would-you-pick-for-a-react-project-in-2026-and-how-do-you/)

### 5. What is the difference between `getBy`, `queryBy` and `findBy` queries in React Testing Library?

`getBy` returns the element or throws if it is missing, `queryBy` returns `null` when it is missing, and `findBy` returns a promise that retries until the element appears or the timeout (1000 ms by default) runs out.

[Full answer →](https://irbisa.com/topic/react-testing/what-is-the-difference-between-getby-queryby-and-findby-queries-in-react/)

### 6. Which RTL query should you reach for first, and why is `getByTestId` the last resort?

Start with `getByRole` plus an accessible name, then `getByLabelText` for form fields, then `getByText`; `getByTestId` is for elements a user cannot identify any other way. Role and label queries test what assistive technology sees, so a passing test also proves the markup is accessible.

[Full answer →](https://irbisa.com/topic/react-testing/which-rtl-query-should-you-reach-for-first/)

### 7. Find the bug: the test that checks an error message is gone fails with "Unable to find an element".

```tsx
test('clears the error after a valid email', async () => {
  const user = userEvent.setup();
  render(<SignupForm />);

  await user.type(screen.getByLabelText('Email'), 'nope');
  await user.tab();
  expect(screen.getByText('Enter a valid email')).toBeInTheDocument();

  await user.clear(screen.getByLabelText('Email'));
  await user.type(screen.getByLabelText('Email'), 'ada@example.com');
  expect(screen.getByText('Enter a valid email')).not.toBeInTheDocument();
});
```

`getByText` throws as soon as the element is missing, so the assertion never runs: the absence check must use `queryByText`, which returns `null` and lets `not.toBeInTheDocument()` pass.

[Full answer →](https://irbisa.com/topic/react-testing/#q-73006)

### 8. What is the difference between `userEvent` and `fireEvent`, and why is `userEvent` preferred?

`fireEvent` dispatches one synthetic DOM event, while `userEvent` simulates the whole interaction a browser produces: a click is pointer, mouse and focus events, typing is keydown, input and keyup for every character. That catches bugs `fireEvent` silently skips.

[Full answer →](https://irbisa.com/topic/react-testing/what-is-the-difference-between-userevent-and-fireevent/)

### 9. How do you test asynchronous UI, and what does the warning "An update to X inside a test was not wrapped in act(...)" mean?

Await the final state the user would see, with `findBy*` or `await waitFor(...)`. The `act` warning means a state update happened after the test stopped waiting, usually a fetch or timer that resolved later, so the test asserted on an intermediate UI.

[Full answer →](https://irbisa.com/topic/react-testing/how-do-you-test-asynchronous-ui/)

### 10. Find the bug: this test passes even when the component never shows "Saved".

```tsx
test('shows a confirmation after save', async () => {
  const user = userEvent.setup();
  render(<Settings />);

  await user.click(screen.getByRole('button', { name: /save/i }));

  waitFor(() => {
    expect(screen.getByText('Saved')).toBeInTheDocument();
  });
});
```

`waitFor` returns a promise and nothing awaits it, so the test function finishes right after the click and is reported as passed; the failing assertion runs later, after the test is over.

[Full answer →](https://irbisa.com/topic/react-testing/#q-73009)

### 11. How do you mock network requests in component tests, and why is MSW usually better than mocking `fetch` or the API module?

Mock Service Worker (MSW) intercepts requests at the network level and answers them from handlers you define, so the component, its data library and the real `fetch` code all run unchanged. Mocking `fetch` or an API module replaces code you ship and couples tests to how the request is made.

[Full answer →](https://irbisa.com/topic/react-testing/how-do-you-mock-network-requests-in-component-tests/)

### 12. How do you test a component that needs providers such as a TanStack Query client, a router or a theme?

Write a custom render helper that wraps the UI in the same providers the app uses, creating fresh instances for every test, and use it instead of RTL's bare `render`.

[Full answer →](https://irbisa.com/topic/react-testing/how-do-you-test-a-component-that-needs-providers-such-as-a-tanstack-query/)

### 13. How do you test a custom hook?

If the hook is used by one component, test it through that component. When it is shared, test it directly with `renderHook` from `@testing-library/react`, which renders a tiny host component and exposes the latest return value as `result.current`.

[Full answer →](https://irbisa.com/topic/react-testing/how-do-you-test-a-custom-hook/)

### 14. What do `vi.mock`, `vi.fn` and `vi.spyOn` do, and when is mocking a module a bad idea?

`vi.fn` creates a standalone mock function, `vi.spyOn` wraps an existing method so you can watch or replace it and restore it later, and `vi.mock` swaps a whole module for every import in the test file. Mock at the boundaries you do not own, not the code you are testing.

[Full answer →](https://irbisa.com/topic/react-testing/what-do-vi-mock-vi-fn-and-vi-spyon-do/)

### 15. Find the bug: the test file crashes with a `ReferenceError` before any test runs.

```typescript
import { vi, test, expect } from 'vitest';
import { getUser } from './api';
import { greet } from './greet';

const fakeGetUser = vi.fn().mockResolvedValue({ name: 'Ada' });
vi.mock('./api', () => ({ getUser: fakeGetUser }));

test('greets the user', async () => {
  expect(await greet(1)).toBe('Hello, Ada');
  expect(getUser).toHaveBeenCalledWith(1);
});
```

`vi.mock` is hoisted to the top of the file, above the `const fakeGetUser` line, so when the factory runs as the hoisted imports load `./api`, `fakeGetUser` is still in its temporal dead zone. Create the mock inside `vi.hoisted`, which is hoisted together with `vi.mock`.

[Full answer →](https://irbisa.com/topic/react-testing/#q-73014)

### 16. How do you test code that depends on timers, such as a debounced search input?

Switch to fake timers with `vi.useFakeTimers()`, tell `userEvent` to advance them (`advanceTimers: vi.advanceTimersByTime`), then move the clock forward explicitly inside `act`. The test runs instantly and checks the exact moment the debounce fires.

[Full answer →](https://irbisa.com/topic/react-testing/how-do-you-test-code-that-depends-on-timers-such-as-a-debounced-search-input/)

### 17. When are snapshot tests useful in a React codebase, and why do many teams avoid large component snapshots?

Snapshots suit small, stable outputs where any change deserves a look: a serializer, an error message, ideally as `toMatchInlineSnapshot`. Large component snapshots break on every markup tweak, get updated with `-u` unread, and stop protecting anything.

[Full answer →](https://irbisa.com/topic/react-testing/when-are-snapshot-tests-useful-in-a-react-codebase/)

### 18. What does code coverage tell you, and why is 100% coverage a poor target for a React codebase?

Coverage reports which lines, branches and functions ran during the tests. It shows what is untested, not that the tested code is correct: a test that renders a component and asserts nothing still covers it, so a 100% target rewards running code rather than checking it.

[Full answer →](https://irbisa.com/topic/react-testing/what-does-code-coverage-tell-you/)

### 19. What is Playwright, which flows would you cover with it, and how does it avoid the flakiness older E2E tools were known for?

Playwright drives real Chromium, Firefox and WebKit from a test runner and checks the built app the way a user does. Use it for the few flows that must never break end to end (sign-in, checkout, onboarding), and leave the variants to cheaper RTL tests.

[Full answer →](https://irbisa.com/topic/react-testing/what-is-playwright-which-flows-would-you-cover-with-it/)

### 20. How do you test Server Components and Server Actions, given that Testing Library cannot render an async Server Component?

Split the work by layer: test Server Actions and data functions as plain async functions in Vitest, test Client Components with RTL by passing them props and a fake action, and cover the assembled page, where async components and the RSC protocol run, with Playwright against a production build.

[Full answer →](https://irbisa.com/topic/react-testing/#q-73021)

### 21. Your React test suite is slow and some tests fail randomly in CI. How do you find the causes and fix them?

Random failures almost always come from shared state, real time or unawaited async work; slowness, from rendering too much per test. Reproduce first (alone, shuffled, in a loop), then remove the shared dependency instead of adding retries or longer timeouts.

[Full answer →](https://irbisa.com/topic/react-testing/your-react-test-suite-is-slow-and-some-tests-fail-randomly-in-ci/)
