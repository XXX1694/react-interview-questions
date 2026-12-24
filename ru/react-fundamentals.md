# Основы React: вопросы на собеседовании

JSX, компоненты, props, children и композиция, условный рендер, списки и key, однонаправленный поток данных, основы React 19. Junior · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-fundamentals/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что такое React и что значит, что React декларативный?

React представляет собой JavaScript-библиотеку для построения интерфейсов из компонентов. Он декларативный: вы описываете, как UI должен выглядеть при текущих данных, а React сам вычисляет, какие изменения DOM приведут экран к этому виду.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-react-and-what-does-it-mean-that-react-is-declarative/)

### 2. Что такое virtual DOM и делает ли он React быстрее реального DOM?

Virtual DOM представляет собой дерево обычных JavaScript-объектов (React-элементов), которое возвращают ваши компоненты. При каждом рендере React сравнивает новое дерево с предыдущим и применяет к реальному DOM только разницу.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-the-virtual-dom/)

### 3. Что такое JSX и во что он компилируется?

JSX представляет собой расширение синтаксиса, которое позволяет писать разметку прямо в JavaScript. Компилятор (Babel, SWC, esbuild или TypeScript) превращает каждый тег в вызов функции, которая создаёт React-элемент: обычный объект с описанием того, что нужно отрендерить.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-jsx-and-what-does-it-compile-to/)

### 4. Что такое компонент в React и почему его имя должно начинаться с заглавной буквы?

Компонент представляет собой JavaScript-функцию, которая принимает пропсы и возвращает JSX. Имя пишут с заглавной буквы, потому что JSX считает тег со строчной буквы, например `<button>`, встроенным HTML-элементом, а тег с заглавной, например `<Button>`, переменной, которую нужно вызвать.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-a-react-component/)

### 5. Чем классовые компоненты отличаются от функциональных и осталось ли что-то, для чего ещё нужен класс?

Классовый компонент наследует `React.Component`, хранит стейт в `this.state` и реагирует на монтирование и обновления в методах жизненного цикла; функциональный компонент является обычной функцией с хуками. По умолчанию пишут функциональные компоненты, а класс нужен только для error boundary.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-the-difference-between-class-and-function-components/)

### 6. Что такое пропсы и почему компонент не может менять свои пропсы?

Пропсы (props) представляют собой входные данные, которые родитель передаёт ребёнку, как аргументы функции. Они доступны только для чтения: данными владеет родитель, а при одинаковых пропсах компонент должен давать одинаковый результат, поэтому их изменение в ребёнке ломает единый источник истины.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-are-props-and-why-can-a-component-not-change-its-own-props/)

### 7. Чем пропсы отличаются от стейта?

Пропсы компонент получает от родителя и не может их менять; стейт (состояние) принадлежит самому компоненту, и он меняет его через сеттер, например тот, что возвращает `useState`. Изменение и того, и другого заставляет React снова отрендерить компонент.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-the-difference-between-props-and-state/)

### 8. Что такое проп `children` и почему React предпочитает композицию наследованию?

`children` содержит JSX, вложенный между открывающим и закрывающим тегами компонента, и приходит в компонент как проп. Компоненты переиспользуют друг друга через обёртывание и передачу JSX (композицию), а не через наследование классов, поэтому каждая часть остаётся независимой и легко заменяется.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-the-children-prop/)

### 9. Какими способами можно рендерить что-то по условию в JSX?

Обычным JavaScript: `if` с ранним `return` до JSX, тернарный оператор `cond ? <A /> : <B />` внутри JSX и `cond && <A />`, чтобы отрендерить что-то или ничего. Возврат `null` ничего не рендерит.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-are-the-ways-to-render-something-conditionally-in-jsx/)

### 10. Как отрендерить список в React и зачем каждому элементу нужен `key`?

Массив превращают в JSX через `map`: `items.map(item => <Row key={item.id} ... />)`. `key` подсказывает React, какой элемент каким был между рендерами, поэтому при добавлении, удалении или перестановке он двигает нужные DOM-узлы и сохраняет стейт каждого элемента вместе с ним.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/how-do-you-render-a-list-in-react/)

### 11. Что такое Fragment и когда он нужен?

Fragment, который пишут как `<>...</>` или `<Fragment>`, группирует несколько элементов, не добавляя DOM-узел. Он нужен, когда компонент должен вернуть несколько соседних элементов, ведь компонент возвращает один корень.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-a-fragment/)

### 12. Как начать новый React-проект в 2026 году и почему `create-react-app` объявлен устаревшим?

Берут фреймворк вроде Next.js или React Router, когда нужны роутинг, загрузка данных и SSR, или Vite для чисто клиентского приложения. `create-react-app` объявили устаревшим в феврале 2025 года: он не поддерживался, работал медленно и не решал роутинг, загрузку данных и code splitting.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/how-do-you-start-a-new-react-project-in-2026/)

### 13. Что отрендерит этот компонент при пустой корзине и как это исправить?

```tsx
interface CartProps {
  items: string[];
}

export function Cart({ items }: CartProps) {
  return (
    <div>
      <h2>Cart</h2>
      {items.length && <p>{items.length} items in your cart</p>}
    </div>
  );
}
```

При пустой корзине под заголовком появится лишний `0`. Выражение `items.length && ...` даёт число `0`, а React рендерит числа как текст; он пропускает только `false`, `true`, `null` и `undefined`.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/#q-72012)

### 14. Найдите баг: после удаления первой строки заметка, набранная в ней, оказывается в следующей строке.

```tsx
import { useState } from 'react';

function Row({ title }: { title: string }) {
  const [note, setNote] = useState('');
  return (
    <li>
      {title} <input value={note} onChange={(e) => setNote(e.target.value)} />
    </li>
  );
}

export function List({ items }: { items: { id: string; title: string }[] }) {
  return <ul>{items.map((item, index) => <Row key={index} title={item.title} />)}</ul>;
}
```

Список использует индекс массива как `key`. После удаления первого элемента второй получает индекс `0`, поэтому React считает его старой первой строкой и сохраняет этот экземпляр `Row` вместе со стейтом `note`.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/#q-72013)

### 15. Что такое однонаправленный поток данных в React и как дочерний компонент передаёт данные родителю?

Данные текут сверху вниз: родитель передаёт значения детям через пропсы, и дети не могут их менять. Чтобы сообщить что-то наверх, дочерний компонент вызывает колбэк, который родитель передал пропсом, а родитель обновляет свой стейт, и новые данные снова текут вниз.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-does-one-way-data-flow-mean-in-react/)

### 16. Почему React-компонент должен быть чистым и что считается побочным эффектом во время рендера?

React может вызвать компонент много раз, в любом порядке или выбросить рендер (StrictMode, конкурентный рендеринг), поэтому рендер только вычисляет JSX из пропсов, стейта и контекста. Изменение всего, что существовало до рендера, считается побочным эффектом: ему место в обработчике или эффекте.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/why-must-a-react-component-be-pure/)

### 17. Найдите баг: поле поиска теряет фокус после каждого нажатия клавиши.

```tsx
import { useState } from 'react';

export function SearchPage() {
  const [query, setQuery] = useState('');

  function SearchBox() {
    return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
  }

  return (
    <main>
      <SearchBox />
      <p>Results for {query}</p>
    </main>
  );
}
```

`SearchBox` объявлен внутри `SearchPage`, поэтому каждый рендер создаёт новую функцию, и React видит в ней новый тип компонента. Он размонтирует старый input и монтирует новый, а у нового input нет фокуса.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/#q-72016)

### 18. Что ломается, если вызвать компонент как функцию, `{Row({ item })}`, вместо того чтобы отрендерить его как `<Row item={item} />`?

```tsx
import { useState } from 'react';

type Item = { id: string; title: string; details: string };

function Row({ item }: { item: Item }) {
  const [open, setOpen] = useState(false);
  return (
    <li onClick={() => setOpen(!open)}>
      {item.title} {open && item.details}
    </li>
  );
}

export function List({ items }: { items: Item[] }) {
  return <ul>{items.map((item) => Row({ item }))}</ul>;
}
```

`Row` перестаёт быть компонентом: React его не видит, поэтому его `useState` становится хуком `List`, по одному на каждый элемент. Как только в список добавляется элемент, React бросает «Rendered more hooks than during the previous render», и страница становится пустой.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/#q-72020)

### 19. Каким хукам соответствуют методы жизненного цикла классов и у каких из них нет прямого аналога среди хуков?

`componentDidMount`, `componentDidUpdate` и `componentWillUnmount` сливаются в один `useEffect` с функцией очистки, `shouldComponentUpdate` превращается в `memo`, а стейт из конструктора переходит в `useState`. У `getSnapshotBeforeUpdate`, `getDerivedStateFromError` и `componentDidCatch` хука нет.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/which-class-lifecycle-methods-map-to-which-hooks/)

### 20. Что изменилось в React 19 из того, что заметно в повседневном коде компонентов?

React 19 (декабрь 2024) сделал `ref` обычным пропсом, поэтому `forwardRef` больше не нужен, и добавил Actions с `useActionState`, `useFormStatus` и `useOptimistic`, API `use`, `<Context>` в роли провайдера и поддержку `<title>` и `<meta>` внутри компонентов.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-changed-in-react-19-that-you-notice-in-everyday-component-code/)

### 21. Когда React сохраняет стейт компонента, когда сбрасывает его и как с помощью `key` принудительно его сбросить?

React привязывает стейт к позиции компонента в дереве. Стейт сохраняется, пока на той же позиции рендерится тот же тип компонента с тем же `key`, и сбрасывается, когда меняется тип на этой позиции, компонент удаляется или меняется его `key`.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/when-does-react-keep-a-components-state-and-when-does-it-reset-it/)
