# Роутинг: вопросы на собеседовании

React Router v7, вложенные маршруты и layout, params и search params, loaders и actions, защищённые маршруты, разбиение кода по маршрутам. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-routing/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что такое клиентский роутинг и чем он отличается от обычной серверной навигации?

При клиентском роутинге приложение перехватывает клики по ссылкам, меняет URL через History API (`history.pushState`) и рендерит подходящие компоненты без полной перезагрузки страницы. При серверной навигации для каждого URL запрашивается новый HTML-документ.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/what-is-client-side-routing/)

### 2. Как настроить роутинг в React Router v7 и какие у него есть три режима?

React Router v7 работает в декларативном режиме (`<BrowserRouter>` с `<Routes>`), в data-режиме (`createBrowserRouter` и `RouterProvider`, которые добавляют лоадеры, экшены и состояния ожидания) или во фреймворк-режиме (бывший Remix: Vite-плагин, роуты из файлов, SSR и сгенерированные типы).

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-you-set-up-routing-in-react-router-v7/)

### 3. Чем отличаются `<Link>`, `<NavLink>` и `useNavigate` и почему не стоит использовать обычный `<a href>`?

`<Link>` рендерит `<a>`, который выполняет навигацию на клиенте, `<NavLink>` представляет собой `<Link>`, знающий, активен ли он (для меню и вкладок), а `useNavigate` переходит из кода, например после сабмита. Обычный `<a href>` перезагружает всю страницу и теряет состояние приложения.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/what-is-the-difference-between-link-navlink-and-usenavigate/)

### 4. Как в React Router работают вложенные роуты и лейауты и что делает `<Outlet>`?

Дочерние роуты вкладываются в родительский, а родитель рендерит `<Outlet />` там, где должен появиться совпавший потомок. Сегменты URL складываются, родительский лейаут остаётся смонтированным при переходах между потомками, а `index`-роут заполняет outlet на собственном пути родителя.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-nested-routes-and-layouts-work-in-react-router/)

### 5. Как в React Router объявить и прочитать динамические параметры URL?

Отметьте сегмент двоеточием в пути (`users/:userId`) и читайте его через `useParams()` в компоненте или из `params` в лоадере. Параметры всегда приходят строками или `undefined`, поэтому перед использованием их нужно распарсить и проверить.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-you-define-and-read-dynamic-url-params-in-react-router/)

### 6. Чем отличаются browser-, hash- и memory-роутеры и почему обновлённая глубокая ссылка на статическом хостинге отдаёт 404?

`createBrowserRouter` использует настоящие пути через History API, `createHashRouter` держит маршрут после `#`, и сервер его не видит, а `createMemoryRouter` хранит историю в памяти для тестов и виджетов. Обновлённая глубокая ссылка отдаёт 404, потому что сервер ищет файл по этому пути.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/what-is-the-difference-between-browser-hash-and-memory-routers/)

### 7. Как читать и обновлять search params через `useSearchParams`?

`useSearchParams()` возвращает `URLSearchParams` для текущей строки запроса и сеттер, который выполняет навигацию на новую строку. Читайте значения через `get` на каждом рендере и пишите через сеттер: так URL остаётся единственным источником правды для фильтров, сортировки и пагинации.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-you-read-and-update-search-params-with-usesearchparams/)

### 8. Найдите баг: выбор сортировки стирает из URL поисковый запрос и номер страницы.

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

`setParams({ sort })` заменяет всю строку запроса этим объектом, поэтому `q` и `page` пропадают. Сеттер работает как переход на новый `?...`, а не как слияние с текущим.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/#q-72908)

### 9. Что такое лоадеры в React Router и чем они лучше загрузки данных в `useEffect`?

Лоадер представляет собой функцию роута, которую роутер вызывает с `params` и `request` до рендера этого роута; компонент читает результат через `useLoaderData()`. Данные для всех совпавших роутов начинают грузиться параллельно в момент навигации, а не после монтирования каждого компонента.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/what-are-loaders-in-react-router/)

### 10. Что такое экшены и `<Form>` в React Router и что происходит после отправки формы?

Экшен представляет собой функцию роута, которая обрабатывает не-GET отправку: `<Form method="post">` сериализует поля, роутер вызывает `action` роута с `request`, а когда он завершится, все лоадеры на странице ревалидируются, и UI показывает свежие данные без ручного перезапроса.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/what-are-actions-and-form-in-react-router/)

### 11. Найдите баг: при переходе с `/users/1/edit` на `/users/2/edit` URL меняется, но форма по-прежнему показывает имя и email пользователя 1.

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

Оба URL совпадают с одним и тем же маршрутом, поэтому React Router оставляет `EditUser` смонтированным и лишь передаёт ему новые данные лоадера. `useState` читает свой аргумент только при первом рендере, поэтому `name` и `email` сохраняют значения пользователя 1.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/#q-72919)

### 12. Как реализовать защищённые роуты в React Router?

Оберните приватные роуты в layout-роут, который проверяет сессию и либо рендерит `<Outlet />`, либо перенаправляет на страницу входа, запомнив, куда шёл пользователь. В data-режиме проверяйте в лоадере или middleware и делайте `throw redirect('/login')`, тогда приватная страница не отрендерится.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-you-implement-protected-routes-in-react-router/)

### 13. Найдите баг: страница аккаунта на мгновение появляется на экране, прежде чем разлогиненного пользователя перенаправит на страницу входа.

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

Guard всегда рендерит `<Outlet />` и делает редирект только в эффекте, который выполняется уже после того, как приватная страница закоммичена и отрисована. Потомок к тому же монтируется и может начать собственные запросы за приватными данными.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/#q-72912)

### 14. Как предупредить пользователя перед уходом со страницы с несохранёнными изменениями в React Router?

Нужны два механизма для двух видов ухода: `useBlocker` останавливает навигацию внутри приложения (ссылки, `navigate`, «Назад» и «Вперёд») и позволяет показать собственный диалог; обработчик `beforeunload` покрывает перезагрузку, закрытие вкладки и ввод другого адреса, где браузер показывает свой диалог подтверждения.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-you-warn-the-user-before-leaving-a-page-with-unsaved-changes-in-react/)

### 15. Как разделить код по роутам в React Router?

Загружайте код роута, только когда его посещают: в data-режиме используйте свойство роута `lazy`, которое импортирует компонент, лоадер и экшен при навигации; в декларативном режиме оборачивайте компоненты `React.lazy` в `<Suspense>`. Фреймворк-режим разделяет каждый роут автоматически.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-you-code-split-by-route-in-react-router/)

### 16. Как обрабатывать ошибки и страницы 404 в React Router?

Задайте роутам `ErrorBoundary` (или `errorElement`): всё, что бросили в лоадере, экшене или рендере роута, покажет его вместо роута внутри родительского лейаута. Для ожидаемых ошибок бросайте `Response` или `data()` со статусом, а для неизвестных URL добавьте catch-all роут `*`.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/how-do-you-handle-errors-and-404-pages-in-react-router/)

### 17. Как показать состояние ожидания при навигации и не дать медленному лоадеру заблокировать страницу?

`useNavigation()` отдаёт глобальное состояние (`idle`, `loading`, `submitting`) для прогресс-бара. Медленные некритичные данные возвращайте из лоадера промисом без `await` и рендерьте через `<Suspense>` и `<Await>`, тогда страница появится, как только придут критичные данные.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/#q-72915)

### 18. Почему после клиентской навигации новая страница иногда открывается прокрученной до середины, и как это исправляет `<ScrollRestoration>`?

При клиентском роутинге документ не меняется, поэтому окно сохраняет позицию прокрутки предыдущей страницы, а при «Назад» браузер восстанавливает старое смещение раньше, чем отрендерились данные. `<ScrollRestoration />` берёт это на себя: новые страницы начинаются сверху, «Назад» и «Вперёд» возвращают к сохранённой позиции.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/#q-72921)

### 19. Что изменилось в React Router v7 по сравнению с v6 и как мигрировать?

Для приложений, включивших все future-флаги v6, переход на v7 не ломает код: пакеты объединены в `react-router`, Remix стал его фреймворк-режимом, а лоадеры возвращают обычные объекты вместо `json()`. Мигрируют так: включают в v6 все флаги `v7_`, исправляют предупреждения, затем меняют импорты.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/what-changed-in-react-router-v7-compared-with-v6/)

### 20. Что происходит с выполняющимися лоадерами, когда пользователь снова переходит на другую страницу, и как React Router решает, что ревалидировать?

React Router оставляет только последнюю навигацию: новый клик прерывает лоадеры предыдущей через `request.signal`, и устаревшие ответы не попадают в UI. После экшена все активные лоадеры по умолчанию ревалидируются, а `shouldRevalidate` позволяет роуту отказаться, если данные не могли измениться.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/#q-72917)

### 21. Что добавляет фреймворк-режим React Router и когда выбирать его вместо data-режима или Next.js?

Фреймворк-режим объединяет React Router и бывший Remix: Vite-плагин с `routes.ts`, серверные `loader` и `action`, SSR, пререндер или сборку SPA, разделение кода и сгенерированные типы роутов. Его выбирают для фулстек- или SEO-критичного приложения на веб-стандартных `Request` и `Response`.

[Полный ответ →](https://irbisa.com/ru/topic/react-routing/what-does-react-router-framework-mode-add/)
