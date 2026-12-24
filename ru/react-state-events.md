# Состояние и события: вопросы на собеседовании

useState, состояние как снимок, батчинг, функция-апдейтер, иммутабельные обновления объектов и массивов, подъём состояния, события. Junior · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-state-events/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что такое состояние (state) в React и как работает `useState`?

Состояние хранит данные, которые компонент помнит между рендерами и которые меняются со временем. `useState(initial)` возвращает пару: текущее значение и сеттер; вызов сеттера сохраняет новое значение и планирует ререндер этого компонента.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-is-state-in-react/)

### 2. Почему изменение обычной локальной переменной не обновляет экран, а `useState` обновляет?

Локальная переменная создаётся заново при каждом рендере, а её изменение ничего не сообщает React, поэтому ререндера нет, и следующий рендер снова начинается с начального значения. Сеттер стейта и сохраняет значение между рендерами, и запускает ререндер.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/why-does-changing-a-regular-local-variable-not-update-the-screen-while-usestate/)

### 3. Как обрабатывать события в React и как передать аргумент в обработчик?

В проп в camelCase, например `onClick` или `onChange`, передают функцию, и React вызывает её с объектом события, когда событие происходит. Чтобы передать аргумент, вызов оборачивают в стрелочную функцию: `onClick={() => remove(item.id)}`.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/how-do-you-handle-events-in-react/)

### 4. Найдите баг: этот компонент падает с ошибкой «Too many re-renders» при первом же рендере.

```tsx
function Greeting({ name }: { name: string }) {
  const [upper, setUpper] = useState('');

  setUpper(name.toUpperCase());

  return <h1>{upper}</h1>;
}
```

Компонент вызывает `setUpper` во время рендера: каждый вызов планирует новый рендер, который снова его вызывает, и React обрывает цикл ошибкой «Too many re-renders. React limits the number of renders to prevent an infinite loop.»

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/#q-72204)

### 5. Почему стейт нужно обновлять иммутабельно, а не менять объект или массив на месте?

React решает, нужен ли ререндер, сравнивая старое и новое состояние через `Object.is`, поэтому мутированный объект остаётся той же ссылкой, и обновление может быть пропущено. Новые объекты к тому же сохраняют старые снимки нетронутыми, а на это опираются мемоизация, зависимости эффектов и конкурентный рендеринг.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/why-must-you-update-state-immutably-instead-of-changing-an-object-or-array/)

### 6. Как обновить объект в стейте, в том числе вложенный?

Нужно создать новый объект через spread с изменённым полем и передать его в сеттер. Для вложенного поля копируют каждый уровень на пути к нему: и внешний объект, и внутренний.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/how-do-you-update-an-object-including-a-nested-one-stored-in-state/)

### 7. Найдите баг: при вводе в поле поиска фильтр категории сбрасывается на вариант All.

```tsx
type Filters = { query?: string; category?: string };

function ProductFilters() {
  const [filters, setFilters] = useState<Filters>({ category: 'books' });

  return (
    <>
      <input value={filters.query ?? ''} onChange={(e) => setFilters({ query: e.target.value })} />
      <select value={filters.category ?? ''} onChange={(e) => setFilters({ category: e.target.value })}>
        <option value="">All</option>
        <option value="books">Books</option>
      </select>
    </>
  );
}
```

Сеттер `useState` заменяет стейт ровно тем, что вы передали, и ничего не сливает. `setFilters({ query })` сохраняет объект только с `query`, поэтому `category` становится `undefined`, и select переключается на пустой вариант All.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/#q-72218)

### 8. Как добавлять, удалять и обновлять элементы массива в стейте?

Используйте методы, которые возвращают новый массив: spread для добавления, `filter` для удаления, `map` для обновления, и передавайте результат в сеттер. Не вызывайте `push`, `splice`, `sort` и не присваивайте по индексу на самом массиве из стейта, потому что они его мутируют.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/how-do-you-add-remove-and-update-items-in-an-array-stored-in-state/)

### 9. Что значит «поднять состояние» (lifting state up) и когда это делают?

Поднять состояние значит перенести стейт из двух компонентов в их ближайшего общего родителя и передавать его вниз через пропсы вместе с колбэками, которые его меняют. Так делают, когда два компонента должны всегда показывать или менять одни и те же данные.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-does-lifting-state-up-mean/)

### 10. Что значит «состояние является снимком» (state as a snapshot) в React?

Каждый рендер видит фиксированное значение стейта на всё время своего существования: вызов сеттера не меняет уже имеющуюся у вас переменную, он просит React отрендерить компонент снова с новым значением. Код после `setCount(count + 1)` в том же обработчике всё ещё читает старый `count`.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-does-state-is-a-snapshot-mean-in-react/)

### 11. Что такое функция-апдейтер в сеттере стейта и когда её использовать?

Вместо значения передают функцию, `setCount((c) => c + 1)`, и React вызывает её с последним ожидающим значением стейта, когда обрабатывает очередь обновлений. Её используют, когда следующее состояние зависит от предыдущего и до ререндера может случиться несколько обновлений.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-is-the-updater-function-form-of-a-state-setter/)

### 12. Что покажет alert и что покажет кнопка после одного клика и почему?

```tsx
function Counter() {
  const [number, setNumber] = useState(0);

  function handleClick() {
    setNumber(number + 5);
    setNumber((n) => n + 1);
    setNumber(number + 1);
    alert(number);
  }

  return <button onClick={handleClick}>{number}</button>;
}
```

Alert покажет `0`, а кнопка затем покажет `1`. Сеттеры не меняют `number` в уже выполняющемся обработчике; они ставят обновления в очередь, и React применяет их по порядку в следующем рендере: заменить на `5`, затем `5 + 1 = 6`, затем заменить на `0 + 1 = 1`.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/#q-72211)

### 13. Что такое батчинг в React и что изменил автоматический батчинг в React 18?

Батчинг означает, что React объединяет несколько обновлений стейта в один ререндер, а не перерисовывает компонент после каждого вызова сеттера. Начиная с React 18 (`createRoot`) батчинг работает везде: в промисах, `setTimeout` и нативных обработчиках событий, а не только в обработчиках React.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-is-batching-in-react/)

### 14. Найдите баг: после клика по «Add» новый тег не появляется, пока не начнёшь печатать в поле.

```tsx
function Tags() {
  const [tags, setTags] = useState<string[]>(['react']);
  const [text, setText] = useState('');

  function handleAdd() {
    tags.push(text);
    setTags(tags);
  }

  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button onClick={handleAdd}>Add</button>
      <p>{tags.join(', ')}</p>
    </>
  );
}
```

`push` мутирует существующий массив, а `setTags(tags)` передаёт ту же ссылку, поэтому проверка `Object.is` не видит изменений, и React пропускает ререндер.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/#q-72213)

### 15. Что происходит, если вызвать сеттер стейта с тем же значением, которое уже лежит в стейте?

React сравнивает новое и текущее значение через `Object.is`, и если они равны, пропускает ререндер компонента и его детей. React может один раз вызвать функцию компонента перед тем, как отказаться от обновления, но ничего не закоммитит.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-happens-when-you-call-a-state-setter-with-the-value-the-state-already-has/)

### 16. Что такое ленивая инициализация стейта в `useState` и когда она нужна?

Если передать функцию, `useState(() => compute())`, React вызовет её только в первом рендере. С `useState(compute())` функция выполняется при каждом рендере, а её результат после первого выбрасывается; это важно, когда вычисление дорогое, например парсинг `localStorage`.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-is-lazy-initial-state-in-usestate/)

### 17. Как правильно спроектировать стейт компонента: что в нём хранить, а что нет?

Храните минимальный стейт, который нельзя вычислить: всё, что выводится из пропсов или другого стейта, вычисляется во время рендера, а не хранится. Избегайте дублирования данных, противоречивых флагов и копий пропсов, потому что каждую лишнюю копию приходится синхронизировать вручную.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/how-do-you-structure-component-state-well/)

### 18. Как работают `preventDefault`, `stopPropagation` и обработчики фазы перехвата в React и куда React вешает слушатели событий?

React оборачивает нативные события в `SyntheticEvent`, вешает по одному слушателю на каждый тип события на корневой контейнер и сам проводит событие по дереву компонентов. `e.preventDefault()` отменяет действие браузера по умолчанию, а `e.stopPropagation()` не даёт событию дойти до обработчиков родителей.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/how-do-preventdefault-stoppropagation-and-capture-handlers-work-in-react/)

### 19. Как обрабатывать частые события вроде `scroll`, `resize` или `pointermove`, не перерисовывая компонент на каждое из них?

Не кладите каждое событие в стейт. Держите сырое значение в ref или пишите его прямо в DOM, а стейт меняйте, только когда должно измениться то, что рендерит React: производное значение вроде `isScrolled` или не чаще одного раза за кадр анимации.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/how-do-you-handle-high-frequency-events-such-as-scroll-resize-or-pointermove/)

### 20. Как реализовать undo и redo для части стейта в React?

Храните историю вместо одного значения: `past`, `present` и `future` в одном `useReducer`. Изменение кладёт `present` в конец `past` и очищает `future`; undo переносит `present` в начало `future` и берёт последний элемент `past`; redo делает обратное.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/#q-72220)
