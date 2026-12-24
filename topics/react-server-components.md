# Server Components & Next.js interview questions

React Server Components, server functions, CSR vs SSR vs SSG vs ISR, streaming, hydration errors, the Next.js App Router, caching. Senior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-server-components/)** · [All React topics](../README.md#all-topics)

### 1. What are React Server Components, and how do they differ from Client Components?

Server Components render only on the server (at build time or per request), can be `async` and read a database or files directly, and reach the browser as serialized UI with no JavaScript. Client Components (`"use client"`) also render to HTML on the server, then hydrate and run in the browser.

[Full answer →](https://irbisa.com/topic/react-server-components/what-are-react-server-components/)

### 2. What is the difference between CSR, SSR, SSG and ISR, and when would you choose each?

They differ in where and when the HTML is produced: CSR builds it in the browser from JavaScript, SSR on the server for each request, SSG once at build time, and ISR at build time with pages regenerated in the background after a set time or on demand.

[Full answer →](https://irbisa.com/topic/react-server-components/what-is-the-difference-between-csr-ssr-ssg-and-isr/)

### 3. How do the App Router file conventions work: `page`, `layout`, `loading`, `error` and `not-found`?

In the App Router each folder under `app/` is a URL segment, and special files in it define that segment's UI: `page.tsx` makes it routable, `layout.tsx` wraps it and persists across navigation, and `loading.tsx` and `error.tsx` add a Suspense boundary and an error boundary around it.

[Full answer →](https://irbisa.com/topic/react-server-components/how-do-the-app-router-file-conventions-work/)

### 4. What does `"use client"` actually mark, and where should you put the boundary?

`"use client"` at the top of a file marks a boundary in the module graph: that module and everything it imports become client code, bundled and hydrated in the browser. It does not mean "render only in the browser": Client Components are still rendered to HTML on the server.

[Full answer →](https://irbisa.com/topic/react-server-components/what-does-use-client-actually-mark/)

### 5. What can a Server Component pass as props to a Client Component, and what fails?

Props that cross the boundary must be serializable by React: primitives, plain objects and arrays, `Date`, `Map`, `Set`, typed arrays, promises, JSX and server functions. Ordinary functions, class instances and symbols not registered with `Symbol.for` fail with an error.

[Full answer →](https://irbisa.com/topic/react-server-components/what-can-a-server-component-pass-as-props-to-a-client-component/)

### 6. Find the bug: this page fails with "Event handlers cannot be passed to Client Component props."

```tsx
// app/cart/page.tsx
export default async function CartPage() {
  const cart = await getCart();

  return (
    <div>
      <p>{cart.items.length} items</p>
      <button onClick={() => console.log('checkout', cart.id)}>
        Checkout
      </button>
    </div>
  );
}
```

`CartPage` is a Server Component, and a Server Component cannot attach event handlers: a function cannot be serialized into the RSC payload, and none of this component's code runs in the browser to call it.

[Full answer →](https://irbisa.com/topic/react-server-components/#q-73306)

### 7. How do you keep secrets and server-only code out of the client bundle in a Server Components app?

Code imported only by Server Components never ships, but one stray import from a Client Component pulls it into the bundle. Add `import 'server-only'` to modules that touch secrets or the database, so such an import fails the build instead of leaking.

[Full answer →](https://irbisa.com/topic/react-server-components/how-do-you-keep-secrets-and-server-only-code-out-of-the-client-bundle/)

### 8. What are Server Functions (Server Actions), and how do you call one from a form?

A Server Function is an `async` function marked with `"use server"` that runs on the server but can be called from the client: React sends the arguments in a POST request and returns the result. Passed to a form's `action`, it is called a Server Action and works even before the JavaScript loads.

[Full answer →](https://irbisa.com/topic/react-server-components/what-are-server-functions-server-actions/)

### 9. What are Route Handlers (`route.ts`) in the App Router, and when do you use one instead of a Server Action?

A `route.ts` file exports functions named after HTTP methods (`GET`, `POST`, `DELETE`) that take a `Request` and return a `Response`: a plain HTTP endpoint at that URL. Use one when something other than your own UI calls the server; use a Server Action for mutations from your own forms and buttons.

[Full answer →](https://irbisa.com/topic/react-server-components/what-are-route-handlers-route-ts-in-the-app-router/)

### 10. What does `proxy.ts` (formerly `middleware.ts`) do in Next.js 16, and what should you not put in it?

`proxy.ts` in the project root exports one function that runs before a request reaches its route and can redirect, rewrite, set headers and cookies, or respond itself. Next.js 16 renamed `middleware` to `proxy` and runs it on the Node.js runtime; keep it to fast decisions about the request.

[Full answer →](https://irbisa.com/topic/react-server-components/what-does-proxy-ts-formerly-middleware-ts-do-in-next-js-16/)

### 11. How do you fetch data in Server Components, and how do you avoid request waterfalls?

Make the component `async` and `await` the data directly (a database call, an ORM or `fetch`), with no `useEffect` and no client API layer. Waterfalls appear when awaits run one after another, so start independent requests together with `Promise.all` and let slow parts stream behind `Suspense`.

[Full answer →](https://irbisa.com/topic/react-server-components/how-do-you-fetch-data-in-server-components/)

### 12. How does streaming SSR work with `Suspense` and `loading.tsx`?

With streaming the server sends HTML in chunks over one response: first the shell with `Suspense` fallbacks, then each suspended part as it resolves, as HTML plus a small inline script that swaps it into place. The user sees content before the slowest query finishes.

[Full answer →](https://irbisa.com/topic/react-server-components/how-does-streaming-ssr-work-with-suspense-and-loading-tsx/)

### 13. What causes a hydration mismatch error, and how do you fix one?

Hydration attaches React to server-rendered HTML and expects the first client render to produce the same markup. A mismatch happens when render output depends on something that differs between server and browser: the time, randomness, `window`, `localStorage`, the locale or invalid HTML nesting.

[Full answer →](https://irbisa.com/topic/react-server-components/what-causes-a-hydration-mismatch-error/)

### 14. Find the bug: the theme button shows a hydration mismatch error, but only for users who chose the dark theme.

```tsx
// ThemeToggle.tsx
'use client';

export function ThemeToggle() {
  const saved = typeof window !== 'undefined' ? localStorage.getItem('theme') : null;
  const [theme, setTheme] = useState(saved ?? 'light');

  return (
    <button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>
      {theme === 'dark' ? 'Light mode' : 'Dark mode'}
    </button>
  );
}
```

The first render reads `localStorage` only in the browser, so the server renders "Dark mode" while a dark-theme user's browser renders "Light mode" during hydration, and the text differs.

[Full answer →](https://irbisa.com/topic/react-server-components/#q-73312)

### 15. When would you choose a client-side SPA (Vite and React Router) over Next.js with Server Components?

Choose a SPA when SEO and first-load speed for anonymous visitors do not matter and the app is highly interactive behind a login: an admin panel, an internal tool, an editor. It deploys as static files to any CDN, with no Node server to run.

[Full answer →](https://irbisa.com/topic/react-server-components/when-would-you-choose-a-client-side-spa-vite-and-react-router-over-next-js/)

### 16. How do you handle SEO in the Next.js App Router: `metadata`, `generateMetadata`, `sitemap.ts` and canonical URLs?

Export a static `metadata` object, or an async `generateMetadata` when the tags depend on params or data, from a `page` or `layout`; Next.js renders them as `<title>`, `<meta>` and `<link>` tags in the server HTML. Special files (`sitemap.ts`, `robots.ts`, `opengraph-image.tsx`) generate the rest.

[Full answer →](https://irbisa.com/topic/react-server-components/how-do-you-handle-seo-in-the-next-js-app-router/)

### 17. Why is every Server Action a public endpoint, and how do you secure one?

React turns each server function into an HTTP endpoint identified by an id the client sends in a POST, and anyone can call it with any arguments, not only your form. So every action must authenticate, authorize and validate its input itself, exactly like an API route.

[Full answer →](https://irbisa.com/topic/react-server-components/why-is-every-server-action-a-public-endpoint/)

### 18. How does caching work in the Next.js App Router, and what changed in Next.js 15 and 16?

Next.js caches at several layers: request memoization within one render, the Data Cache for results across requests, the Full Route Cache for prerendered pages and the client Router Cache. Since 15 data is not cached by default, and 16's Cache Components make caching explicit with `"use cache"`.

[Full answer →](https://irbisa.com/topic/react-server-components/how-does-caching-work-in-the-next-js-app-router/)

### 19. After a mutation, how do you make the App Router show fresh data: `revalidatePath`, `revalidateTag`, `updateTag` or `router.refresh`?

Invalidate the cache entries the write made stale, from the server function that did the write: `revalidateTag` for every cached read tagged with that data, `revalidatePath` for one route. In Next.js 16, `updateTag` expires a tag immediately, so users see their own write on the next render.

[Full answer →](https://irbisa.com/topic/react-server-components/after-a-mutation-how-do-you-make-the-app-router-show-fresh-data/)

### 20. What does React's `cache()` do in Server Components, and how is it different from Next.js `"use cache"`?

`cache(fn)` from React memoizes a function for one server request: components that call `getUser(id)` with the same arguments share one call and one result. `"use cache"` persists results across requests and users until they expire or are invalidated.

[Full answer →](https://irbisa.com/topic/react-server-components/#q-73317)

### 21. Find the bug: after deploying, users sometimes see another user's name in the page header.

```tsx
// lib/current-user.ts
let currentUser: User | null = null;

// the layout, the header and the page all call it: query the database only once
export async function getCurrentUser() {
  if (!currentUser) {
    const session = await auth();
    currentUser = await db.user.findUnique({ where: { id: session.userId } });
  }
  return currentUser;
}

// app/Header.tsx
export async function Header() {
  const user = await getCurrentUser();
  return <p>Signed in as {user?.name}</p>;
}
```

`currentUser` lives in module scope, and a server module is loaded once per process and shared by every request: the first visitor after a start is cached, and everyone after them on that instance gets their name. It works in development because there you are the only user.

[Full answer →](https://irbisa.com/topic/react-server-components/#q-73322)

### 22. What does the server send for Server Components (the RSC payload), and how does the client use it on navigation?

The RSC payload (the "Flight" format) is a streamed serialization of the rendered tree: elements, text, Client Component props and references to their JavaScript chunks instead of their code. On first load the client hydrates the HTML with it; on navigation it updates the tree in place.

[Full answer →](https://irbisa.com/topic/react-server-components/what-does-the-server-send-for-server-components-the-rsc-payload/)
