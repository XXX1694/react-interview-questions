# Server Components и Next.js: вопросы на собеседовании

React Server Components, серверные функции, CSR, SSR, SSG и ISR, стриминг, ошибки гидратации, App Router в Next.js, кэширование. Senior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-server-components/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что такое React Server Components и чем они отличаются от клиентских компонентов?

Серверные компоненты рендерятся только на сервере (при сборке или на каждый запрос), могут быть `async` и напрямую читать базу данных или файлы, а в браузер попадают как сериализованный UI без JavaScript. Клиентские компоненты (`"use client"`) тоже рендерятся в HTML на сервере, а затем гидрируются и работают в браузере.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-are-react-server-components/)

### 2. Чем отличаются CSR, SSR, SSG и ISR и когда выбирать каждый вариант?

Они отличаются тем, где и когда получается HTML: CSR собирает его в браузере из JavaScript, SSR на сервере для каждого запроса, SSG один раз при сборке, а ISR при сборке с фоновой перегенерацией страниц по таймеру или по запросу.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-is-the-difference-between-csr-ssr-ssg-and-isr/)

### 3. Как устроены файловые соглашения App Router: `page`, `layout`, `loading`, `error` и `not-found`?

В App Router каждая папка внутри `app/` соответствует сегменту URL, а специальные файлы в ней задают UI этого сегмента: `page.tsx` делает его доступным по адресу, `layout.tsx` оборачивает его и сохраняется между переходами, а `loading.tsx` и `error.tsx` добавляют вокруг него границу Suspense и error boundary.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/how-do-the-app-router-file-conventions-work/)

### 4. Что на самом деле помечает `"use client"` и где ставить эту границу?

`"use client"` в начале файла помечает границу в графе модулей: этот модуль и всё, что он импортирует, становятся клиентским кодом, который попадает в бандл и гидрируется в браузере. Это не значит «рендерить только в браузере»: клиентские компоненты всё равно рендерятся в HTML на сервере.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-does-use-client-actually-mark/)

### 5. Что серверный компонент может передать клиентскому в пропсах, а что вызовет ошибку?

Пропсы, которые пересекают границу, должны сериализоваться средствами React: примитивы, обычные объекты и массивы, `Date`, `Map`, `Set`, типизированные массивы, промисы, JSX и серверные функции. Обычные функции, экземпляры классов и символы, не зарегистрированные через `Symbol.for`, вызывают ошибку.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-can-a-server-component-pass-as-props-to-a-client-component/)

### 6. Найдите баг: страница падает с ошибкой «Event handlers cannot be passed to Client Component props.»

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

`CartPage` является серверным компонентом, а серверный компонент не может навешивать обработчики событий: функцию нельзя сериализовать в RSC payload, и ни строчки кода этого компонента не выполняется в браузере, чтобы её вызвать.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/#q-73306)

### 7. Как в приложении на Server Components не допустить попадания секретов и серверного кода в клиентский бандл?

Код, который импортируют только серверные компоненты, на клиент не попадает, но один случайный импорт из клиентского компонента затянет его в бандл. Добавьте `import 'server-only'` в модули, которые работают с секретами или базой данных, и такой импорт сломает сборку вместо утечки.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/how-do-you-keep-secrets-and-server-only-code-out-of-the-client-bundle/)

### 8. Что такое Server Functions (Server Actions) и как вызвать такую функцию из формы?

Server Function представляет собой `async`-функцию с директивой `"use server"`, которая выполняется на сервере, но вызывается с клиента: React отправляет аргументы POST-запросом и возвращает результат. Переданная в `action` формы, она называется Server Action и работает даже до загрузки JavaScript.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-are-server-functions-server-actions/)

### 9. Что такое Route Handlers (`route.ts`) в App Router, и когда использовать их вместо Server Action?

Файл `route.ts` экспортирует функции с именами HTTP-методов (`GET`, `POST`, `DELETE`), которые принимают `Request` и возвращают `Response`, то есть описывает обычный HTTP-эндпоинт по этому URL. Используйте его, когда к серверу обращается что-то кроме вашего собственного UI; для мутаций из своих форм и кнопок берите Server Action.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-are-route-handlers-route-ts-in-the-app-router/)

### 10. Что делает `proxy.ts` (бывший `middleware.ts`) в Next.js 16, и что в него не стоит класть?

`proxy.ts` в корне проекта экспортирует одну функцию, которая выполняется до того, как запрос дойдёт до маршрута, и может сделать редирект или rewrite, выставить заголовки и cookie или ответить сама. Next.js 16 переименовал `middleware` в `proxy` и запускает его на рантайме Node.js; держите в нём только быстрые решения о запросе.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-does-proxy-ts-formerly-middleware-ts-do-in-next-js-16/)

### 11. Как загружать данные в серверных компонентах и как избежать водопада запросов?

Сделать компонент `async` и напрямую делать `await` данных (запрос к базе, ORM или `fetch`), без `useEffect` и без клиентского API-слоя. Водопад появляется, когда `await` идут один за другим, поэтому независимые запросы запускайте вместе через `Promise.all`, а медленные части отдавайте потоком за `Suspense`.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/how-do-you-fetch-data-in-server-components/)

### 12. Как работает потоковый SSR (streaming) с `Suspense` и `loading.tsx`?

При стриминге сервер отправляет HTML частями в одном ответе: сначала оболочку с fallback-ами `Suspense`, затем каждую приостановленную часть по мере готовности, в виде HTML и маленького встроенного скрипта, который ставит её на место. Пользователь видит контент раньше, чем закончится самый медленный запрос.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/how-does-streaming-ssr-work-with-suspense-and-loading-tsx/)

### 13. Что вызывает ошибку несовпадения при гидратации (hydration mismatch) и как её исправить?

Гидратация подключает React к HTML, отрендеренному на сервере, и ожидает, что первый клиентский рендер даст ту же разметку. Несовпадение возникает, когда результат рендера зависит от того, что на сервере и в браузере разное: время, случайность, `window`, `localStorage`, локаль или невалидная вложенность HTML.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-causes-a-hydration-mismatch-error/)

### 14. Найдите баг: кнопка темы выдаёт ошибку гидратации, но только у пользователей, выбравших тёмную тему.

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

Первый рендер читает `localStorage` только в браузере, поэтому сервер рендерит «Dark mode», а браузер пользователя с тёмной темой при гидратации рендерит «Light mode», и текст не совпадает.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/#q-73312)

### 15. Когда вы выберете клиентское SPA (Vite и React Router), а не Next.js с серверными компонентами?

SPA стоит выбрать, когда SEO и скорость первой загрузки для анонимных посетителей не важны, а приложение очень интерактивное и живёт за логином: админка, внутренний инструмент, редактор. Оно деплоится статическими файлами на любой CDN, без Node-сервера.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/when-would-you-choose-a-client-side-spa-vite-and-react-router-over-next-js/)

### 16. Как настроить SEO в App Router из Next.js: `metadata`, `generateMetadata`, `sitemap.ts` и канонические адреса страниц?

Экспортируйте из `page` или `layout` статический объект `metadata` или асинхронную `generateMetadata`, если теги зависят от параметров или данных; Next.js превращает их в теги `<title>`, `<meta>` и `<link>` в серверном HTML. Специальные файлы (`sitemap.ts`, `robots.ts`, `opengraph-image.tsx`) генерируют остальное.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/how-do-you-handle-seo-in-the-next-js-app-router/)

### 17. Почему каждый Server Action по сути публичный эндпоинт и как его защитить?

React превращает каждую серверную функцию в HTTP-эндпоинт с id, который клиент отправляет в POST-запросе, и вызвать его может кто угодно с любыми аргументами, а не только ваша форма. Поэтому каждый action сам обязан проверять аутентификацию, права и входные данные, ровно как API-роут.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/why-is-every-server-action-a-public-endpoint/)

### 18. Как устроено кэширование в Next.js App Router и что изменилось в Next.js 15 и 16?

Next.js кэширует на нескольких уровнях: мемоизация запросов в пределах одного рендера, Data Cache для результатов между запросами, Full Route Cache для пререндеренных страниц и клиентский Router Cache. С версии 15 данные по умолчанию не кэшируются, а Cache Components в 16 делают кэширование явным через `"use cache"`.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/how-does-caching-work-in-the-next-js-app-router/)

### 19. Как после мутации заставить App Router показать свежие данные: `revalidatePath`, `revalidateTag`, `updateTag` или `router.refresh`?

Инвалидировать записи кэша, которые запись в базу сделала устаревшими, прямо из серверной функции, которая её выполнила: `revalidateTag` для всех закэшированных чтений с этим тегом, `revalidatePath` для одного роута. В Next.js 16 `updateTag` сразу сбрасывает тег, и пользователь видит свою запись при следующем рендере.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/after-a-mutation-how-do-you-make-the-app-router-show-fresh-data/)

### 20. Что делает `cache()` из React в серверных компонентах и чем он отличается от `"use cache"` в Next.js?

`cache(fn)` из React мемоизирует функцию на время одного серверного запроса: компоненты, которые вызывают `getUser(id)` с одинаковыми аргументами, делят один вызов и один результат. `"use cache"` сохраняет результаты между запросами и пользователями, пока они не истекут или не будут инвалидированы.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/#q-73317)

### 21. Найдите баг: после деплоя пользователи иногда видят в шапке страницы имя другого пользователя.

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

`currentUser` живёт в области видимости модуля, а серверный модуль загружается один раз на процесс и используется всеми запросами: первый посетитель после старта кэшируется, и все последующие на этом инстансе получают его имя. В разработке всё работает, потому что там вы единственный пользователь.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/#q-73322)

### 22. Что сервер отправляет для серверных компонентов (RSC payload) и как клиент использует это при навигации?

RSC payload (формат «Flight») представляет собой потоковую сериализацию отрендеренного дерева: элементы, текст, пропсы клиентских компонентов и ссылки на их JavaScript-чанки вместо самого кода. При первой загрузке клиент гидрирует с ним HTML, а при навигации обновляет дерево на месте.

[Полный ответ →](https://irbisa.com/ru/topic/react-server-components/what-does-the-server-send-for-server-components-the-rsc-payload/)
