# Data Fetching interview questions

Fetching in effects and its pitfalls, TanStack Query, caching and invalidation, Suspense for data, pagination, optimistic updates, errors. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-data-fetching/)** · [All React topics](../README.md#all-topics)

### 1. How do you load data from an API in a React component with `useEffect`, and which states do you have to handle?

Start the request in `useEffect` with the request inputs in the dependency array, store the result in state, and render three states: loading, error and data. The cleanup flag (or `AbortController`) keeps an old response from overwriting a newer one.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-do-you-load-data-from-an-api-in-a-react-component-with-useeffect/)

### 2. What is TanStack Query, and what problems does it solve compared to fetching in `useEffect`?

TanStack Query (formerly React Query) is a cache for server state: you describe a request with a `queryKey` and a `queryFn`, and it handles loading and error state, caching, request deduplication, background refetching, retries and invalidation after mutations.

[Full answer →](https://irbisa.com/topic/react-data-fetching/what-is-tanstack-query/)

### 3. Axios or `fetch`: what are the practical differences, and why does `fetch` not reject on a 404 or 500 response?

`fetch` rejects only when no response arrives (a network failure, a CORS block, an abort); a 404 or 500 is still a valid HTTP response, so the promise resolves with `res.ok === false`. Axios rejects for any status outside 2xx, parses JSON for you and adds interceptors and a timeout.

[Full answer →](https://irbisa.com/topic/react-data-fetching/axios-or-fetch-what-are-the-practical-differences-and-why-does-fetch-not-reject/)

### 4. What are the pitfalls of fetching data directly in `useEffect`?

Effects run after render, on the client only, once per mounted component, so hand-written fetching gets race conditions, no cache, duplicate requests and request waterfalls. Each is fixable by hand, which is exactly the code a data library or a framework loader already contains.

[Full answer →](https://irbisa.com/topic/react-data-fetching/what-are-the-pitfalls-of-fetching-data-directly-in-useeffect/)

### 5. How should you design query keys in TanStack Query, and why must every variable the query uses be in the key?

The query key is the cache address: the same key means the same cached data. Put every input of `queryFn` (ids, filters, page) into the key, ordered from general to specific, so different inputs get different cache entries and invalidation can target a whole branch.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-should-you-design-query-keys-in-tanstack-query/)

### 6. Find the bug: clicking "Next page" changes the page number, but the list keeps showing page 1.

```tsx
function Orders() {
  const [page, setPage] = useState(1);
  const { data } = useQuery({
    queryKey: ['orders'],
    queryFn: () => fetchOrders(page),
  });

  return (
    <>
      <OrderList orders={data?.items ?? []} />
      <button onClick={() => setPage((p) => p + 1)}>Next page ({page})</button>
    </>
  );
}
```

`page` is used in `queryFn` but is missing from `queryKey`, so the cache entry is the same for every page: TanStack Query sees an unchanged key, keeps the cached page 1 and does not refetch. Add `page` to the key.

[Full answer →](https://irbisa.com/topic/react-data-fetching/#q-72705)

### 7. What is the difference between `staleTime` and `gcTime` in TanStack Query, and what are their defaults?

`staleTime` is how long fetched data counts as fresh: while fresh, it is served from cache with no refetch. `gcTime` is how long an unused query (no component observing it) stays in memory before it is removed. Defaults: `staleTime` 0, `gcTime` 5 minutes.

[Full answer →](https://irbisa.com/topic/react-data-fetching/what-is-the-difference-between-staletime-and-gctime-in-tanstack-query/)

### 8. In TanStack Query v5, what is the difference between `isPending`, `isFetching` and `isLoading`, and when do you use each?

`isPending` means there is no data yet (`status === 'pending'`); `isFetching` means a request is running right now, including background refetches of data you already show; `isLoading` is both at once, the very first load.

[Full answer →](https://irbisa.com/topic/react-data-fetching/in-tanstack-query-v5-what-is-the-difference-between-ispending-isfetching/)

### 9. When does TanStack Query refetch data automatically, and how do you control it?

A stale query refetches in the background when a new component using it mounts, when the window regains focus and when the network reconnects; with `refetchInterval` it also polls. The mount, focus and reconnect refetches only fire for stale data, so `staleTime` is the first thing to tune.

[Full answer →](https://irbisa.com/topic/react-data-fetching/when-does-tanstack-query-refetch-data-automatically/)

### 10. How do you make one query wait for another (dependent queries) in TanStack Query?

Pass the first query's result into the second one's key and turn the second off until that value exists, with `enabled: !!userId` or, type-safely, `queryFn: userId ? () => fetchProjects(userId) : skipToken`. When the value arrives, the key changes and the second query starts.

[Full answer →](https://irbisa.com/topic/react-data-fetching/#q-72709)

### 11. How do you update data with `useMutation`, and how do you keep the cached lists in sync after it?

`useMutation({ mutationFn })` runs a write and tracks its `isPending`, `error` and `data`; it does not touch the cache on its own. After success, either invalidate the affected queries so they refetch, or write the server's response straight into the cache with `setQueryData`.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-do-you-update-data-with-usemutation/)

### 12. Find the bug: after a new todo is added, the list does not show it until the page is reloaded.

```tsx
function ProjectTodos() {
  const { projectId = '' } = useParams(); // "42", a string from the URL
  const queryClient = useQueryClient();
  const { data: todos = [] } = useQuery({
    queryKey: ['projects', projectId, 'todos'],
    queryFn: () => api.getTodos(projectId),
    staleTime: 5 * 60_000,
  });
  const addTodo = useMutation({
    mutationFn: api.createTodo, // resolves with the saved todo, projectId: 42
    onSuccess: (todo) =>
      queryClient.invalidateQueries({ queryKey: ['projects', todo.projectId, 'todos'] }),
  });
  return <TodoList todos={todos} onAdd={(title) => addTodo.mutate({ projectId, title })} />;
}
```

The mutation invalidates `['projects', 42, 'todos']` with the number from the server's response, but the list is cached under `['projects', '42', 'todos']` with the string from the URL. Query keys match by value and type, so nothing is invalidated and the list is never refetched.

[Full answer →](https://irbisa.com/topic/react-data-fetching/#q-72720)

### 13. How do you implement an optimistic update with TanStack Query, including rollback on error?

In `onMutate`, cancel in-flight queries for that key, snapshot the current cache, write the expected result with `setQueryData` and return the snapshot; in `onError` put the snapshot back; in `onSettled` invalidate so the cache ends up matching the server either way.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-do-you-implement-an-optimistic-update-with-tanstack-query-including/)

### 14. How do you implement infinite scroll with TanStack Query?

Use `useInfiniteQuery`: give it `initialPageParam`, a `queryFn` that reads `pageParam`, and `getNextPageParam` that returns the next cursor from the last page, or `undefined` when there is none. It stores all loaded pages in `data.pages` and gives you `fetchNextPage`, `hasNextPage` and `isFetchingNextPage`.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-do-you-implement-infinite-scroll-with-tanstack-query/)

### 15. How do you handle errors when fetching data in React: retries, error boundaries and errors in the background?

Decide per error where it belongs: a failed first load replaces the content (inline message or an error boundary), a failed background refetch keeps the old data with a small notice, and a failed mutation shows next to the action. TanStack Query retries queries 3 times with exponential backoff before reporting an error.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-do-you-handle-errors-when-fetching-data-in-react/)

### 16. How do you cancel a request that is no longer needed, for example when the user leaves the page or types a new search?

Pass an `AbortSignal` to `fetch` and abort it when the result is no longer wanted. In `useEffect` create an `AbortController` and call `abort()` in the cleanup; TanStack Query hands a `signal` to your `queryFn` and aborts it when the query is unmounted or its key changes.

[Full answer →](https://irbisa.com/topic/react-data-fetching/#q-72714)

### 17. How do you refresh an expired access token when several requests fail with 401 at the same time?

Funnel every 401 through one shared refresh promise: the first failing request starts the refresh, the others await the same promise, and then each retries once with the new token. If the refresh itself fails, sign the user out instead of retrying.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-do-you-refresh-an-expired-access-token-when-several-requests-fail-with-401/)

### 18. How does Suspense for data fetching work in React 19, and how do you use it with TanStack Query?

A component that needs data it does not have yet suspends, and the nearest `<Suspense>` boundary shows its `fallback` until the data resolves; the component itself only ever renders the success case. You suspend through a Suspense-aware source: `use(promise)`, `useSuspenseQuery` or a framework loader.

[Full answer →](https://irbisa.com/topic/react-data-fetching/how-does-suspense-for-data-fetching-work-in-react-19/)

### 19. Find the bug: this component stays on the Suspense fallback forever and the network tab shows a new request on every render.

```tsx
import { Suspense, use } from 'react';

function UserCard({ id }: { id: number }) {
  const user = use(fetch(`/api/users/${id}`).then((r) => r.json()));
  return <p>{user.name}</p>;
}

export function Page({ id }: { id: number }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <UserCard id={id} />
    </Suspense>
  );
}
```

The promise is created during render, so every render passes `use` a brand new promise: React suspends, the request resolves, React re-renders, a new `fetch` starts and it suspends again. Promises given to `use` must be cached outside the render, by a library, a framework or a Server Component.

[Full answer →](https://irbisa.com/topic/react-data-fetching/#q-72716)

### 20. What is a request waterfall in a React app, and how do you avoid it?

A waterfall is a chain of requests where each one starts only after the previous one finished, usually because a component fetches, then renders a child that starts its own fetch. Three 200 ms requests in a chain cost 600 ms instead of 200. The fix is to start requests as early as possible and in parallel.

[Full answer →](https://irbisa.com/topic/react-data-fetching/what-is-a-request-waterfall-in-a-react-app/)

### 21. How do you prefetch data on the server and hydrate it into TanStack Query on the client (SSR, Next.js App Router)?

Create a `QueryClient` per request on the server, `await queryClient.prefetchQuery(...)` for what the page needs, and pass `dehydrate(queryClient)` to a `<HydrationBoundary>`; client components below it call the same `useQuery` and find the data already in the cache, with no loading state and no second request.

[Full answer →](https://irbisa.com/topic/react-data-fetching/#q-72718)
