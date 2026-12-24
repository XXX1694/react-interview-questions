# Хуки подробно: вопросы на собеседовании

Правила хуков, кастомные хуки, useReducer, useContext, useMemo и useCallback, useId, useSyncExternalStore, useTransition, use. Middle · 19 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-hooks/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Какие есть правила хуков и зачем они нужны React?

Хуки вызывают только на верхнем уровне функционального компонента или кастомного хука, никогда внутри условий, циклов, вложенных функций или после раннего `return`. React узнаёт каждый хук по порядку вызова, поэтому этот порядок должен совпадать на каждом рендере.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-are-the-rules-of-hooks/)

### 2. Что такое кастомный хук и когда его стоит выносить?

Кастомный хук представляет собой функцию, имя которой начинается с `use` и которая вызывает другие хуки. Он переиспользует логику с состоянием между компонентами, а не само состояние: каждый компонент, который его вызывает, получает свою копию этого состояния.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-is-a-custom-hook/)

### 3. Какую проблему решает `useContext` и как предоставить и прочитать контекст?

`useContext` позволяет любому компоненту прочитать значение ближайшего провайдера выше по дереву без передачи пропсов через каждый промежуточный компонент (prop drilling). Контекст создают через `createContext(defaultValue)`, оборачивают поддерево провайдером и ниже вызывают `useContext(MyContext)`.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-problem-does-usecontext-solve/)

### 4. Когда стоит использовать `useReducer` вместо `useState`?

`useReducer` нужен, когда следующее состояние зависит от предыдущего через несколько видов обновлений или когда несколько полей меняются вместе: все переходы живут в одной чистой функции `reducer(state, action)`, а не разбросаны по обработчикам событий.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/when-would-you-use-usereducer-instead-of-usestate/)

### 5. Чем отличаются `useMemo` и `React.memo`?

`React.memo` оборачивает компонент и пропускает его ререндер, если пропсы равны предыдущим. `useMemo` вызывают как хук внутри компонента: он кэширует вычисленное значение между рендерами, пока не изменится одна из зависимостей.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-is-the-difference-between-usememo-and-react-memo/)

### 6. Как React понимает, какой вызов `useState` возвращает какое состояние, если у хуков нет имён и ключей?

По порядку вызовов. Каждый экземпляр компонента (его fiber) хранит список ячеек хуков; на каждом рендере React идёт по этому списку синхронно с вызовами хуков, поэтому первый `useState` читает ячейку 1, второй читает ячейку 2 и так далее.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/how-does-react-know-which-usestate-call-returns-which-state-if-hooks-have-no/)

### 7. Чем отличаются `useMemo` и `useCallback` и когда их стоит использовать?

`useMemo(fn, deps)` кэширует результат вызова `fn`; `useCallback(fn, deps)` кэширует саму функцию и равносилен `useMemo(() => fn, deps)`. Оба возвращают прежнее значение, пока зависимость не изменится по `Object.is`.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-is-the-difference-between-usememo-and-usecallback/)

### 8. Почему при изменении значения контекста ререндерятся все его потребители и как ограничить эти ререндеры?

Когда провайдер получает новое `value` (сравнение через `Object.is`), React ререндерит каждый компонент, который читает этот контекст, даже если он использует одно поле, и `memo` на потребителе это не останавливает. Инлайн-значение провайдера на каждом рендере родителя будет новым объектом.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/why-does-every-consumer-of-a-context-re-render-when-its-value-changes/)

### 9. Найдите баг: профиль работает для гостей, но после входа страница падает с ошибкой "Rendered more hooks than during the previous render".

```tsx
function Profile() {
  const user = useContext(UserContext);
  if (!user) return <SignInPrompt />;

  const [orders, setOrders] = useState<Order[]>([]);
  useEffect(() => {
    fetchOrders(user.id).then(setOrders);
  }, [user.id]);

  return <OrderList user={user} orders={orders} />;
}
```

Ранний `return` стоит выше `useState` и `useEffect`, поэтому рендер для гостя не вызывает после него ни одного хука, а рендер для вошедшего пользователя вызывает ещё два. React сопоставляет хуки по порядку вызовов и бросает ошибку, когда их число между рендерами меняется.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/#q-72408)

### 10. Что выведется в консоль, если пользователь трижды нажмёт «+1», а потом «Log»?

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  const log = useCallback(() => {
    console.log(count);
  }, []);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={log}>Log</button>
    </>
  );
}
```

Выведется `0`. `useCallback` с пустым массивом зависимостей хранит функцию из первого рендера, а та замкнула `count` таким, каким он был тогда, поэтому более поздних значений она не видит (устаревшее замыкание, stale closure).

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/#q-72409)

### 11. Как объединить `useReducer` и контекст для управления состоянием фичи и где этот паттерн перестаёт масштабироваться?

Состояние держат в `useReducer` внутри компонента-провайдера, `state` и `dispatch` отдают через два контекста, а чтение оборачивают в небольшие кастомные хуки. Любой компонент в поддереве тогда читает состояние или диспатчит экшены без prop drilling.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/how-do-you-combine-usereducer-and-context-to-manage-a-features-state/)

### 12. Для чего нужен `useId` и почему не генерировать id через `Math.random()` или счётчик в модуле?

`useId()` возвращает уникальную строку-идентификатор, которая стабильна всё время жизни компонента и совпадает на сервере и на клиенте, поэтому ею безопасно связывать `<label>` с `<input>` или `aria-describedby` с подсказкой в HTML, отрендеренном на сервере.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/#q-72411)

### 13. Что делают `useTransition` и `useDeferredValue` и когда выбирать каждый?

Оба помечают обновление как несрочное, чтобы React отрендерил его в фоне и прервал ради срочного ввода вроде набора текста. `useTransition` оборачивает обновление состояния, которым вы управляете; `useDeferredValue` даёт отстающую копию значения, которое вы только получаете.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-do-usetransition-and-usedeferredvalue-do/)

### 14. Что такое API `use` в React 19 и чем он отличается от других хуков?

`use(resource)` читает промис или контекст во время рендера. С промисом компонент приостанавливается (suspend), пока тот не выполнится (ближайший `<Suspense>` показывает fallback, а отклонённый промис уходит в ближайший error boundary); с контекстом он работает как `useContext`.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-is-the-use-api-in-react-19/)

### 15. Как написать хук `useDebounce` для поля поиска?

Перезапускайте таймер на каждое изменение и действуйте, только когда он сработал после паузы. Чаще всего такой хук возвращает отложенное значение: `setTimeout` в `useEffect`, который очищается в cleanup эффекта. Для работы, которая не является состоянием, например запроса или автосохранения, откладывают колбэк и хранят его таймер в ref.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/how-would-you-write-a-usedebounce-hook-for-a-search-input/)

### 16. Как написать хук `useLocalStorage` и как синхронизировать его между вкладками и сделать безопасным при серверном рендеринге?

Считайте `localStorage` внешним хранилищем и читайте его через `useSyncExternalStore`: подпишитесь на событие `storage`, чтобы получать записи из других вкладок, отправляйте своё событие для записей в этой вкладке и возвращайте `null` из серверного снимка, чтобы серверный рендеринг никогда не обращался к `window`.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/how-would-you-write-a-uselocalstorage-hook/)

### 17. Что такое `useSyncExternalStore` и почему внешние сторы должны использовать его, а не `useState` плюс `useEffect`?

`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` подписывает компонент на стор, который живёт вне React (API браузера, стор на уровне модуля), и читает его так, что это безопасно при конкурентном рендеринге. Именно его внутри используют Zustand, Redux и похожие библиотеки.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/#q-72414)

### 18. Найдите баг: бейдж корзины подвешивает вкладку с ошибкой "The result of getSnapshot should be cached to avoid an infinite loop".

```tsx
function useCartSummary() {
  return useSyncExternalStore(cartStore.subscribe, () => ({
    count: cartStore.getState().items.length,
    total: cartStore.getState().total,
  }));
}

function CartBadge() {
  const { count, total } = useCartSummary();
  return <span>{count} items, ${total}</span>;
}
```

`getSnapshot` создаёт новый объект на каждый вызов, поэтому React при каждой проверке видит другой снимок, решает, что стор изменился, ререндерит и снова проверяет, и так бесконечно. Снимок должен оставаться той же ссылкой, пока стор на самом деле не изменится.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/#q-72415)

### 19. Как спроектировать API переиспользуемого кастомного хука, чтобы им было удобно пользоваться и он не вызывал лишних ререндеров?

Решите, за что отвечает хук, возвращайте минимально полезный набор в стабильной форме и держите всё, что он возвращает, стабильным по ссылке, пока не изменился смысл. Хороший хук читается как встроенный: одна понятная задача, предсказуемые входы, никаких скрытых эффектов.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/#q-72416)
