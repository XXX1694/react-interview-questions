# Загрузка данных: вопросы на собеседовании

Запросы в эффектах и их ловушки, TanStack Query, кэш и инвалидация, Suspense для данных, пагинация, оптимистичные обновления, ошибки. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-data-fetching/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Как загрузить данные из API в React-компоненте через `useEffect` и какие состояния нужно обработать?

Запустите запрос в `useEffect`, указав в массиве зависимостей входные данные запроса, сохраните результат в стейт и отрисуйте три состояния: загрузку, ошибку и данные. Флаг в cleanup (или `AbortController`) не даёт старому ответу перезаписать более новый.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-do-you-load-data-from-an-api-in-a-react-component-with-useeffect/)

### 2. Что такое TanStack Query и какие проблемы он решает по сравнению с загрузкой в `useEffect`?

TanStack Query (раньше React Query) представляет собой кэш для серверного состояния: вы описываете запрос через `queryKey` и `queryFn`, а он берёт на себя состояния загрузки и ошибки, кэширование, дедупликацию запросов, фоновый перезапрос, повторные попытки и инвалидацию после мутаций.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/what-is-tanstack-query/)

### 3. Axios или `fetch`: в чём практическая разница и почему `fetch` не отклоняет промис при ответе 404 или 500?

`fetch` отклоняет промис, только когда ответ не пришёл совсем (сбой сети, блокировка CORS, abort); 404 или 500 всё равно являются корректным HTTP-ответом, поэтому промис выполняется с `res.ok === false`. Axios отклоняет промис при любом статусе вне 2xx, сам разбирает JSON и добавляет интерсепторы и таймаут.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/axios-or-fetch-what-are-the-practical-differences-and-why-does-fetch-not-reject/)

### 4. Какие подводные камни у загрузки данных прямо в `useEffect`?

Эффекты запускаются после рендера, только на клиенте и по разу на каждый смонтированный компонент, поэтому у самописной загрузки появляются гонки, отсутствие кэша, дублирующиеся запросы и водопады запросов. Каждую проблему можно решить вручную, но это ровно тот код, который уже есть в библиотеке данных или loader фреймворка.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/what-are-the-pitfalls-of-fetching-data-directly-in-useeffect/)

### 5. Как проектировать query keys в TanStack Query и почему каждая переменная, которую использует запрос, должна быть в ключе?

Query key служит адресом в кэше: одинаковый ключ означает одни и те же закэшированные данные. Кладите в ключ все входные данные `queryFn` (id, фильтры, страницу) от общего к частному, чтобы разные входные данные попадали в разные записи кэша, а инвалидация могла задеть целую ветку.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-should-you-design-query-keys-in-tanstack-query/)

### 6. Найдите баг: по нажатию «Next page» номер страницы меняется, но список продолжает показывать первую страницу.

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

`page` используется в `queryFn`, но отсутствует в `queryKey`, поэтому запись в кэше одна для всех страниц: TanStack Query видит неизменный ключ, оставляет закэшированную первую страницу и не делает перезапрос. Добавьте `page` в ключ.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/#q-72705)

### 7. Чем отличаются `staleTime` и `gcTime` в TanStack Query и какие у них значения по умолчанию?

`staleTime` задаёт, сколько загруженные данные считаются свежими: пока они свежие, они отдаются из кэша без перезапроса. `gcTime` задаёт, сколько неиспользуемый запрос (на который не подписан ни один компонент) хранится в памяти, прежде чем его удалят. По умолчанию `staleTime` равен 0, `gcTime` равен 5 минутам.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/what-is-the-difference-between-staletime-and-gctime-in-tanstack-query/)

### 8. Чем в TanStack Query v5 отличаются флаги `isPending`, `isFetching` и `isLoading` и когда какой использовать?

`isPending` означает, что данных ещё нет (`status === 'pending'`); `isFetching` означает, что запрос выполняется прямо сейчас, включая фоновые перезапросы уже показанных данных; `isLoading` означает и то и другое сразу, то есть самую первую загрузку.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/in-tanstack-query-v5-what-is-the-difference-between-ispending-isfetching/)

### 9. Когда TanStack Query автоматически перезапрашивает данные и как этим управлять?

Устаревший запрос перезапрашивается в фоне, когда монтируется новый компонент, который его использует, когда окно снова получает фокус и когда восстанавливается сеть; с `refetchInterval` он ещё и опрашивает сервер. Перезапросы при монтировании, фокусе и переподключении срабатывают только для устаревших данных, поэтому настраивать в первую очередь нужно `staleTime`.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/when-does-tanstack-query-refetch-data-automatically/)

### 10. Как в TanStack Query заставить один запрос дождаться другого (зависимые запросы)?

Передайте результат первого запроса в ключ второго и выключите второй, пока этого значения нет: через `enabled: !!userId` или, с сохранением типов, `queryFn: userId ? () => fetchProjects(userId) : skipToken`. Когда значение появится, ключ изменится, и второй запрос стартует.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/#q-72709)

### 11. Как изменять данные через `useMutation` и как после этого держать закэшированные списки в актуальном состоянии?

`useMutation({ mutationFn })` выполняет запись и отслеживает её `isPending`, `error` и `data`; сам по себе он кэш не трогает. После успеха либо инвалидируйте затронутые запросы, чтобы они перезапросились, либо запишите ответ сервера прямо в кэш через `setQueryData`.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-do-you-update-data-with-usemutation/)

### 12. Найдите баг: после добавления новой задачи список не показывает её, пока страницу не перезагрузят.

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

Мутация инвалидирует `['projects', 42, 'todos']` с числом из ответа сервера, а список закэширован под `['projects', '42', 'todos']` со строкой из URL. Ключи запросов сравниваются по значению и типу, поэтому ничего не инвалидируется и список не перезапрашивается.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/#q-72720)

### 13. Как сделать оптимистичное обновление в TanStack Query, включая откат при ошибке?

В `onMutate` отмените текущие запросы по этому ключу, сохраните снимок кэша, запишите ожидаемый результат через `setQueryData` и верните снимок; в `onError` положите снимок обратно; в `onSettled` сделайте инвалидацию, чтобы в любом случае кэш в итоге совпал с сервером.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-do-you-implement-an-optimistic-update-with-tanstack-query-including/)

### 14. Как реализовать бесконечный скролл с TanStack Query?

Используйте `useInfiniteQuery`: задайте `initialPageParam`, `queryFn`, который читает `pageParam`, и `getNextPageParam`, который возвращает следующий курсор из последней страницы или `undefined`, если страниц больше нет. Он хранит все загруженные страницы в `data.pages` и даёт `fetchNextPage`, `hasNextPage` и `isFetchingNextPage`.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-do-you-implement-infinite-scroll-with-tanstack-query/)

### 15. Как обрабатывать ошибки при загрузке данных в React: повторные попытки, error boundaries и ошибки фонового обновления?

Для каждой ошибки решите, где ей место: неудачная первая загрузка заменяет контент (сообщение на месте или error boundary), неудачный фоновый перезапрос оставляет старые данные с небольшим уведомлением, а неудачная мутация показывается рядом с действием. TanStack Query повторяет запрос 3 раза с экспоненциальной задержкой, прежде чем сообщить об ошибке.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-do-you-handle-errors-when-fetching-data-in-react/)

### 16. Как отменить запрос, который больше не нужен, например когда пользователь ушёл со страницы или ввёл новый поисковый запрос?

Передайте `AbortSignal` в `fetch` и вызовите abort, когда результат больше не нужен. В `useEffect` создайте `AbortController` и вызывайте `abort()` в cleanup; TanStack Query сам передаёт `signal` в ваш `queryFn` и отменяет его, когда запрос размонтирован или его ключ изменился.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/#q-72714)

### 17. Как обновить истёкший access-токен, если несколько запросов одновременно получили 401?

Пропускайте каждый 401 через один общий промис обновления: первый упавший запрос запускает обновление, остальные ждут тот же промис, а затем каждый повторяется один раз с новым токеном. Если упало само обновление, разлогиньте пользователя, а не повторяйте запросы.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-do-you-refresh-an-expired-access-token-when-several-requests-fail-with-401/)

### 18. Как в React 19 работает Suspense для загрузки данных и как использовать его с TanStack Query?

Компонент, которому нужны ещё не загруженные данные, приостанавливается (suspend), и ближайший `<Suspense>` показывает свой `fallback`, пока данные не придут; сам компонент рендерит только успешный случай. Приостанавливаются через источник, который поддерживает Suspense: `use(promise)`, `useSuspenseQuery` или loader фреймворка.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/how-does-suspense-for-data-fetching-work-in-react-19/)

### 19. Найдите баг: компонент навсегда застревает на fallback от Suspense, а во вкладке Network на каждый рендер появляется новый запрос.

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

Промис создаётся во время рендера, поэтому каждый рендер передаёт в `use` совершенно новый промис: React приостанавливается, запрос завершается, React рендерит заново, стартует новый `fetch`, и компонент снова приостанавливается. Промисы для `use` должны кэшироваться вне рендера: библиотекой, фреймворком или Server Component.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/#q-72716)

### 20. Что такое водопад запросов (request waterfall) в React-приложении и как его избежать?

Водопад представляет собой цепочку запросов, где каждый начинается только после завершения предыдущего; обычно компонент загружает данные, затем рендерит дочерний, который начинает свой запрос. Три запроса по 200 мс в цепочке занимают 600 мс вместо 200. Лечится это тем, что запросы стартуют как можно раньше и параллельно.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/what-is-a-request-waterfall-in-a-react-app/)

### 21. Как предзагрузить данные на сервере и гидратировать их в TanStack Query на клиенте (SSR, Next.js App Router)?

Создайте `QueryClient` на каждый запрос на сервере, выполните `await queryClient.prefetchQuery(...)` для того, что нужно странице, и передайте `dehydrate(queryClient)` в `<HydrationBoundary>`; клиентские компоненты ниже вызывают тот же `useQuery` и находят данные уже в кэше, без состояния загрузки и без второго запроса.

[Полный ответ →](https://irbisa.com/ru/topic/react-data-fetching/#q-72718)
