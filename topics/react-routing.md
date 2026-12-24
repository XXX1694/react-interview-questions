# Routing interview questions

React Router v7, nested routes and layouts, params and search params, loaders and actions, protected routes, code splitting by route. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-routing/)** · [All React topics](../README.md#all-topics)

### 1. What is client-side routing, and how does it differ from traditional server navigation?

With client-side routing the app intercepts link clicks, changes the URL through the History API (`history.pushState`) and renders the matching components without a full page reload. Server navigation requests a new HTML document for every URL.

[Full answer →](https://irbisa.com/topic/react-routing/what-is-client-side-routing/)

### 2. How do you set up routing in React Router v7, and what are its three modes?

React Router v7 runs in declarative mode (`<BrowserRouter>` with `<Routes>`), data mode (`createBrowserRouter` plus `RouterProvider`, which adds loaders, actions and pending states) or framework mode (the former Remix: a Vite plugin, file-based routes, SSR and generated types).

[Full answer →](https://irbisa.com/topic/react-routing/how-do-you-set-up-routing-in-react-router-v7/)

### 3. What is the difference between `<Link>`, `<NavLink>` and `useNavigate`, and why not use a plain `<a href>`?

`<Link>` renders an `<a>` that navigates on the client, `<NavLink>` is a `<Link>` that knows whether it is active (for menus and tabs), and `useNavigate` navigates from code, for example after a submit. A plain `<a href>` reloads the whole page and drops the app's state.

[Full answer →](https://irbisa.com/topic/react-routing/what-is-the-difference-between-link-navlink-and-usenavigate/)

### 4. How do nested routes and layouts work in React Router, and what does `<Outlet>` do?

Child routes are nested inside a parent route, and the parent renders `<Outlet />` where the matched child should appear. The URL segments add up, the parent layout stays mounted while you move between children, and an `index` route fills the outlet at the parent's own path.

[Full answer →](https://irbisa.com/topic/react-routing/how-do-nested-routes-and-layouts-work-in-react-router/)

### 5. How do you define and read dynamic URL params in React Router?

Mark a segment with a colon in the path (`users/:userId`) and read it with `useParams()` in the component or from `params` in the loader. Params are always strings or `undefined`, so parse and validate them before use.

[Full answer →](https://irbisa.com/topic/react-routing/how-do-you-define-and-read-dynamic-url-params-in-react-router/)

### 6. What is the difference between browser, hash and memory routers, and why does a refreshed deep link return 404 on static hosting?

`createBrowserRouter` uses real paths through the History API, `createHashRouter` keeps the route after `#` so the server never sees it, and `createMemoryRouter` keeps history in memory for tests and embedded widgets. A refreshed deep link 404s because the server looks for a file at that path.

[Full answer →](https://irbisa.com/topic/react-routing/what-is-the-difference-between-browser-hash-and-memory-routers/)

### 7. How do you read and update search params with `useSearchParams`?

`useSearchParams()` returns a `URLSearchParams` for the current query string and a setter that navigates to a new query. Read values with `get` on every render and write through the setter, so the URL stays the single source of truth for filters, sorting and pagination.

[Full answer →](https://irbisa.com/topic/react-routing/how-do-you-read-and-update-search-params-with-usesearchparams/)

### 8. Find the bug: choosing a sort order wipes the search query and the page number from the URL.

```tsx
function SortSelect() {
  const [params, setParams] = useSearchParams();
  return (
    <select
      value={params.get('sort') ?? 'new'}
      onChange={(e) => setParams({ sort: e.target.value })}
    >
      <option value="new">Newest</option>
      <option value="price">Price</option>
    </select>
  );
}
```

`setParams({ sort })` replaces the entire query string with that object, so `q` and `page` are dropped. The setter works like navigating to a new `?...`, not like merging into the current one.

[Full answer →](https://irbisa.com/topic/react-routing/#q-72908)

### 9. What are loaders in React Router, and how are they better than fetching data in `useEffect`?

A loader is a function on a route that the router calls with `params` and the `request` before rendering that route; the component reads the result with `useLoaderData()`. Data for all matched routes starts loading in parallel at navigation time, instead of after each component mounts.

[Full answer →](https://irbisa.com/topic/react-routing/what-are-loaders-in-react-router/)

### 10. What are actions and `<Form>` in React Router, and what happens after a submission?

An action is a route function that handles a non-GET submission: `<Form method="post">` serializes the fields, the router calls the route's `action` with the `request`, and when it finishes, all loaders on the page revalidate, so the UI shows fresh data without manual refetching.

[Full answer →](https://irbisa.com/topic/react-routing/what-are-actions-and-form-in-react-router/)

### 11. Find the bug: going from `/users/1/edit` to `/users/2/edit` updates the URL, but the form still shows user 1's name and email.

```tsx
// route: { path: 'users/:userId/edit', loader: userLoader, Component: EditUser }
export function EditUser() {
  const user = useLoaderData<typeof userLoader>();
  const [name, setName] = useState(user.name);
  const [email, setEmail] = useState(user.email);

  return (
    <form>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
    </form>
  );
}
```

Both URLs match the same route, so React Router keeps `EditUser` mounted and only hands it new loader data. `useState` reads its argument on the first render only, so `name` and `email` keep user 1's values.

[Full answer →](https://irbisa.com/topic/react-routing/#q-72919)

### 12. How do you implement protected routes in React Router?

Wrap private routes in a layout route that checks the session and either renders `<Outlet />` or redirects to the login page, remembering where the user was going. In data mode, check in a loader or middleware and `throw redirect('/login')`, so the private page never renders.

[Full answer →](https://irbisa.com/topic/react-routing/how-do-you-implement-protected-routes-in-react-router/)

### 13. Find the bug: the account page flashes on screen for a moment before a signed-out user is redirected to login.

```tsx
export function RequireAuth() {
  const { user } = useSession();
  const navigate = useNavigate();

  useEffect(() => {
    if (!user) navigate('/login');
  }, [user, navigate]);

  return <Outlet />;
}
```

The guard always renders `<Outlet />` and redirects only in an effect, which runs after the private page has been committed and painted. The child also mounts and may start its own requests for private data.

[Full answer →](https://irbisa.com/topic/react-routing/#q-72912)

### 14. How do you warn the user before leaving a page with unsaved changes in React Router?

Use two mechanisms for two kinds of exit: `useBlocker` stops navigations inside the app (links, `navigate`, Back and Forward) and lets you show your own dialog; a `beforeunload` listener covers reloading, closing the tab and typing another address, where the browser shows its own prompt.

[Full answer →](https://irbisa.com/topic/react-routing/how-do-you-warn-the-user-before-leaving-a-page-with-unsaved-changes-in-react/)

### 15. How do you code-split by route in React Router?

Load each route's code only when it is visited: in data mode use the route's `lazy` property, which imports the component, loader and action on navigation; in declarative mode wrap `React.lazy` components in `<Suspense>`. Framework mode splits every route automatically.

[Full answer →](https://irbisa.com/topic/react-routing/how-do-you-code-split-by-route-in-react-router/)

### 16. How do you handle errors and 404 pages in React Router?

Give routes an `ErrorBoundary` (or `errorElement`): anything thrown in that route's loader, action or render shows it in place of the route, inside the parent layout. Throw a `Response` or `data()` with a status for expected errors, and add a catch-all `*` route for unknown URLs.

[Full answer →](https://irbisa.com/topic/react-routing/how-do-you-handle-errors-and-404-pages-in-react-router/)

### 17. How do you show pending UI during navigation, and how do you keep a slow loader from blocking the page?

`useNavigation()` exposes the global state (`idle`, `loading`, `submitting`) for a progress bar. For slow, non-critical data, return the promise from the loader without awaiting it and render it with `<Suspense>` and `<Await>`, so the page appears as soon as the critical data arrives.

[Full answer →](https://irbisa.com/topic/react-routing/#q-72915)

### 18. Why does a new page sometimes open scrolled halfway down after a client-side navigation, and how does `<ScrollRestoration>` fix it?

With client-side routing the document never changes, so the window keeps the previous page's scroll position, and on Back the browser restores the old offset before the data has rendered. `<ScrollRestoration />` takes over: new pages start at the top, Back and Forward return to the saved position.

[Full answer →](https://irbisa.com/topic/react-routing/#q-72921)

### 19. What changed in React Router v7 compared with v6, and how do you migrate?

v7 is a non-breaking upgrade for apps that enabled all v6 future flags: the packages merge into `react-router`, Remix becomes its framework mode, and loaders return plain objects instead of `json()`. Migrate by turning on every `v7_` flag in v6, fixing the warnings, then switching the imports.

[Full answer →](https://irbisa.com/topic/react-routing/what-changed-in-react-router-v7-compared-with-v6/)

### 20. What happens to in-flight loaders when the user navigates again, and how does React Router decide what to revalidate?

React Router keeps only the latest navigation: a new click aborts the pending one's loaders through `request.signal`, so stale responses never reach the UI. After every action all active loaders revalidate by default, and a route's `shouldRevalidate` can opt out when its data cannot have changed.

[Full answer →](https://irbisa.com/topic/react-routing/#q-72917)

### 21. What does React Router framework mode add, and when would you choose it over data mode or Next.js?

Framework mode is React Router plus the former Remix: a Vite plugin with `routes.ts`, server `loader` and `action`, SSR, prerendering or SPA output, automatic code splitting and generated route types. Choose it for a full-stack or SEO-sensitive app built on web-standard `Request` and `Response`.

[Full answer →](https://irbisa.com/topic/react-routing/what-does-react-router-framework-mode-add/)
