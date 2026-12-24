# Эффекты и рефы: вопросы на собеседовании

useEffect и зависимости, cleanup, гонки запросов, когда эффект не нужен, useRef, useLayoutEffect, двойной запуск в StrictMode. Middle · 19 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-effects-refs/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Для чего нужен `useEffect` и когда он выполняется?

`useEffect` синхронизирует компонент с чем-то за пределами React: подпиской, таймером, браузерным API, сетевым соединением. Он выполняется после того, как React закоммитил рендер на экран: сначала после монтирования, затем после каждого рендера, в котором изменилась одна из его зависимостей.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-useeffect-for/)

### 2. Как работает массив зависимостей `useEffect`: без массива, с пустым массивом и со списком значений?

Без массива эффект выполняется после каждого рендера; с `[]` он выполняется один раз после монтирования, плюс очистка при размонтировании; с `[a, b]` он выполняется после монтирования и после каждого рендера, в котором изменились `a` или `b`. React сравнивает каждую зависимость с предыдущим значением через `Object.is`.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/how-does-the-dependency-array-of-useeffect-work/)

### 3. Что такое функция очистки (cleanup) у эффекта и когда React её вызывает?

Функция очистки возвращается из эффекта и отменяет то, что эффект настроил: отписывается, очищает таймер, отменяет запрос. React вызывает её перед повторным запуском эффекта с новыми зависимостями и один раз при размонтировании компонента.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-the-cleanup-function-of-an-effect/)

### 4. Что такое `useRef` и чем он отличается от стейта?

`useRef(initial)` возвращает изменяемый объект `{ current }`, который живёт столько же, сколько компонент, и сохраняет ту же идентичность между рендерами. Изменение `ref.current` не вызывает ререндер, поэтому в ref хранят значения, которые не выводятся на экран, а в стейте хранят те, что выводятся.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-useref-and-how-is-it-different-from-state/)

### 5. Как получить доступ к DOM-элементу через ref и как передать ref в свой компонент в React 19?

Создайте ref через `useRef<HTMLInputElement>(null)` и передайте его в проп `ref` элемента; после коммита `ref.current` содержит DOM-узел, а при размонтировании снова становится `null`. В React 19 функциональный компонент получает `ref` как обычный проп, поэтому `forwardRef` больше не нужен.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/how-do-you-access-a-dom-element-through-a-ref/)

### 6. Почему в режиме разработки эффекты срабатывают дважды и что с этим делать?

В режиме разработки `<StrictMode>` монтирует каждый компонент, размонтирует и монтирует снова, поэтому каждый эффект проходит цикл: запуск, очистка, запуск. Это намеренный стресс-тест: если второй запуск что-то ломает, у эффекта нет правильной очистки.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/why-do-effects-run-twice-in-development/)

### 7. Что такое гонка (race condition) при загрузке данных в `useEffect` и как её предотвратить?

Когда зависимость быстро меняется (ввод в поиске, переключение вкладок), в полёте оказывается несколько запросов, и более медленный старый ответ может прийти последним и перезаписать новый. Исправление: очистка, которая игнорирует или отменяет запрос предыдущего запуска.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-a-race-condition-when-fetching-data-in-useeffect/)

### 8. Когда эффект не нужен и что использовать вместо него?

Эффект не нужен, когда не задействовано ничего за пределами React: данные, которые можно вычислить из пропсов или стейта, вычисляют во время рендера, а работу, вызванную действием пользователя, кладут в обработчик события. Эффекты нужны для синхронизации с внешними системами.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/when-do-you-not-need-an-effect/)

### 9. Найдите баг: этот эффект крутится в бесконечном цикле и без остановки шлёт запросы.

```tsx
function Products({ category }: { category: string }) {
  const [products, setProducts] = useState<Product[]>([]);
  const filters = { category, inStock: true };

  useEffect(() => {
    fetchProducts(filters).then(setProducts);
  }, [filters]);

  return <ProductGrid items={products} />;
}
```

`filters` при каждом рендере оказывается новым объектом, поэтому зависимость всегда отличается по `Object.is`: эффект делает запрос, `setProducts` сохраняет новый массив, компонент перерисовывается, создаёт новый `filters`, и цикл повторяется.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/#q-72309)

### 10. Найдите баг: React пишет «useEffect must not return anything besides a function», а при смене `userId` страница становится пустой.

```jsx
function Profile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(async () => {
    const response = await fetch(`/api/users/${userId}`);
    setUser(await response.json());
  }, [userId]);

  return <h1>{user ? user.name : 'Loading...'}</h1>;
}
```

Колбэк эффекта объявлен как `async`, поэтому возвращает промис, а всё, что возвращает эффект, React считает функцией очистки. При смене `userId` React вызывает этот промис как функцию, получает `TypeError: destroy is not a function`, и без error boundary размонтируется весь корень.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/#q-72317)

### 11. Что выведет этот компонент в консоль при монтировании и после одного клика (без StrictMode)?

```tsx
function Logger() {
  const [count, setCount] = useState(0);
  console.log('render', count);

  useEffect(() => {
    console.log('effect', count);
    return () => console.log('cleanup', count);
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

При монтировании: `render 0`, `effect 0`. После клика: `render 1`, `cleanup 0`, `effect 1`. Сначала идёт рендер, затем очищается старый эффект со своими значениями, затем запускается новый эффект.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/#q-72310)

### 12. Как реализовать хук `usePrevious` и какие у него ограничения?

Классическая версия сохраняет значение в ref внутри эффекта, поэтому во время рендера ref ещё хранит значение из предыдущего коммита. Это работает, но читает `ref.current` во время рендера и возвращает значение из прошлого рендера, а не прошлое отличающееся значение.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/#q-72311)

### 13. Найдите баг: счётчик доходит от 0 до 1 и дальше не растёт.

```tsx
function Ticker() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setCount(count + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return <p>{count}</p>;
}
```

Колбэк интервала создан в первом рендере и замкнул `count = 0`, поэтому каждый тик вызывает `setCount(0 + 1)`; после первого тика стейт уже равен `1`, и ничего не меняется.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/#q-72312)

### 14. Чем `useEffect` отличается от `useLayoutEffect` и когда нужен второй?

`useLayoutEffect` выполняется синхронно после того, как React обновил DOM, но до того, как браузер отрисует кадр; `useEffect` обычно выполняется после отрисовки. Layout-версия нужна, только когда DOM надо измерить и поправить до того, как пользователь увидит кадр, например при позиционировании тултипа.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-the-difference-between-useeffect-and-uselayouteffect/)

### 15. Что такое `useImperativeHandle` и когда стоит открывать методы через ref?

`useImperativeHandle(ref, () => handle)` задаёт, что получит ref родителя от вашего компонента: небольшой объект с методами вместо сырого DOM-узла. Его используют для императивных действий, которые плохо выражаются пропсами, например `focus`, `scrollToItem` или `play`.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/#q-72314)

### 16. Как закрыть выпадающее меню, когда пользователь кликает за его пределами?

Пока меню открыто, слушайте `pointerdown` на `document` и закрывайте меню, если цель события находится вне его (`!ref.current.contains(e.target)`). Добавляйте слушатель в эффекте, который зависит от `open`, и снимайте его в функции очистки.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/how-do-you-close-a-dropdown-when-the-user-clicks-outside-it/)

### 17. Как использовать внутри React-компонента библиотеку, которая сама управляет своим DOM, например карту или график?

Отрендерите пустой контейнер с ref, создайте экземпляр библиотеки в эффекте, храните его в ref и уничтожайте в функции очистки. React владеет только контейнером; изменения пропсов доходят до экземпляра через его собственный API в отдельных эффектах, а не через пересоздание.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/how-do-you-use-a-library-that-owns-its-own-dom-such-as-a-map-or-a-chart-inside/)

### 18. Как читать актуальные пропсы или стейт внутри эффекта, не перезапуская его, и что такое `useEffectEvent`?

Вынесите нереактивную часть в событие эффекта: `const onConnected = useEffectEvent(() => showNotification(theme))`. Оно всегда видит актуальные пропсы и стейт, но не считается зависимостью, поэтому эффект перезапускается только из-за значений, на которые он действительно должен реагировать.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/how-do-you-read-the-latest-props-or-state-inside-an-effect-without-re-running/)

### 19. Что такое колбэк-рефы и что в них изменилось в React 19?

Колбэк-реф представляет собой функцию, переданную в `ref`: React вызывает её с DOM-узлом, когда узел прикрепляется, и до React 19 вызывал с `null`, когда узел открепляется. В React 19 колбэк может вернуть функцию очистки, и React вызывает её при откреплении вместо передачи `null`.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/#q-72316)
