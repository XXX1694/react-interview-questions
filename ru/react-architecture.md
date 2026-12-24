# Паттерны и архитектура: вопросы на собеседовании

Паттерны композиции, compound components, render props и HOC, error boundaries, порталы, структура папок, дизайн-системы, монорепозитории. Senior · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-architecture/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Полезно ли ещё разделение на контейнерные и презентационные компоненты, когда есть хуки?

Сама идея (держать рендер отдельно от данных и сайд-эффектов) по-прежнему верна, но теперь граница обычно проходит между кастомным хуком и компонентом, который рендерит, а не между двумя слоями компонентов. Дэн Абрамов, популяризовавший паттерн, перестал советовать его как правило в 2019 году.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/is-the-container-presentational-component-split-still-useful-now-that-we-have/)

### 2. Как принципы SOLID применяются к React-компонентам и хукам?

SOLID придумали для классов, но у каждого правила есть React-версия: одна причина для изменения у компонента или хука, расширение через композицию вместо новых флагов, обёртки, которые сохраняют контракт того, что оборачивают, узкие пропсы и зависимости, переданные снаружи, а не импортированные.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/how-do-the-solid-principles-apply-to-react-components-and-hooks/)

### 3. Как сделать внедрение зависимостей (DI) в React, например чтобы подменить API-клиент в тестах или Storybook?

В React нет DI-контейнера: зависимости внедряют через пропсы, контекст и систему модулей. Для сервиса вроде API-клиента опишите интерфейс, отдайте настоящую реализацию через контекст в корне приложения, а фейковую в тестах и сторис, и пусть компоненты читают её хуком `useApi()`.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/#q-73419)

### 4. Как избавиться от prop drilling, не перенося всё в глобальное состояние?

Сначала перестроить дерево: передавать готовые элементы через `children` или слоты, чтобы промежуточные компоненты не прокидывали ненужные им пропсы. Контекст нужен для значений, которые читают многие далёкие компоненты, а стор только для часто меняющегося состояния всего приложения.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/how-do-you-avoid-prop-drilling-without-moving-everything-into-global-state/)

### 5. Что такое compound components и как построить такой компонент на контексте?

Compound components представляют собой набор компонентов, которые работают только вместе и делят неявное состояние через контекст родителя, например `<Tabs>`, `<Tabs.Tab>` и `<Tabs.Panel>`. Вызывающий код свободно собирает разметку, а состоянием владеет родитель.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/what-are-compound-components-and-how-do-you-build-one-with-context/)

### 6. Что такое render prop и когда его всё ещё стоит выбрать вместо кастомного хука?

Render prop: проп-функция, которую компонент вызывает со своим внутренним состоянием, чтобы узнать, что рендерить, например `renderItem={(item) => ...}`. Логику теперь переиспользуют через кастомные хуки, но render prop уместен, когда разметкой владеет компонент, а снаружи настраивают одну её часть.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/what-is-a-render-prop/)

### 7. Что такое higher-order component (HOC), какие у него проблемы и что его заменило?

HOC (higher-order component): функция, которая принимает компонент и возвращает новый с дополнительными пропсами или поведением, например `withAuth(Page)` или старый `connect` из Redux. Большинство HOC заменили хуки, потому что HOC прячут источник пропсов и складываются в глубокие деревья обёрток.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/what-is-a-higher-order-component-what-problems-does-it-have/)

### 8. Что такое headless-компонент или headless UI-библиотека (Radix, React Aria, TanStack Table) и зачем строить на ней интерфейс?

Headless-компонент или библиотека даёт поведение без разметки и стилей: состояние, работу с клавиатурой, управление фокусом и ARIA-связи, а каждый элемент рендерите и стилизуете вы. Вы получаете доступность, которую трудно сделать правильно самому, и полностью контролируете дизайн.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/#q-73420)

### 9. Что такое error boundary и какие ошибки он не ловит?

Error boundary ловит ошибки, брошенные при рендере его поддерева (и в методах жизненного цикла), и показывает fallback вместо размонтирования всего приложения. Он не ловит ошибки в обработчиках событий, в асинхронном коде, при серверном рендере и в самом себе.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/what-is-an-error-boundary/)

### 10. Найдите баг: когда `api.save()` падает, fallback error boundary так и не появляется, а в консоли видно необработанный reject промиса.

```tsx
function SaveButton() {
  async function handleClick() {
    await api.save(); // rejects when the server is down
  }
  return <button onClick={handleClick}>Save</button>;
}

function Editor() {
  return (
    <ErrorBoundary fallback={<p>Something went wrong</p>}>
      <SaveButton />
    </ErrorBoundary>
  );
}
```

Error boundary ловит ошибки, брошенные во время рендера, а обработчик события (тем более промис, который отклоняется позже) выполняется вне рендера, поэтому reject уходит в `unhandledrejection`, а UI продолжает работать как ни в чём не бывало.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/#q-73409)

### 11. Что такое портал и когда он нужен?

`createPortal(children, domNode)` рендерит дочерние элементы в другой DOM-узел (обычно в конец `document.body`), при этом в дереве React они остаются на своём месте. Портал нужен для модалок, тултипов, поповеров и тостов, которым надо вырваться из `overflow: hidden` или контекста наложения родителя.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/what-is-a-portal/)

### 12. Что выведется в консоль, когда пользователь нажмёт на кнопку, отрендеренную через портал?

```tsx
import { createPortal } from 'react-dom';

function App() {
  return (
    <div onClick={() => console.log('App div')}>
      <Popup />
    </div>
  );
}

function Popup() {
  return createPortal(
    <button onClick={() => console.log('button')}>Open</button>,
    document.body,
  );
}
```

Выведется `button`, затем `App div`: React распространяет свои события по дереву React, а там содержимое портала является потомком `div`, хотя в DOM кнопка лежит прямо в `document.body`.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/#q-73411)

### 13. Как бы вы организовали папки в большом React-приложении?

Группировать код по фичам, а не по типу файлов: `features/checkout` держит вместе свои компоненты, хуки, запросы к API и тесты, а `shared/` хранит общий UI и утилиты, которые ничего не знают о фичах. Тогда изменение затрагивает одну папку, а удаление фичи сводится к удалению одной папки.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/how-would-you-structure-folders-in-a-large-react-app/)

### 14. Проведите код-ревью этого компонента: какие проблемы вы видите и в каком порядке о них скажете?

```tsx
function TeamMembers({ teamId, onSelect }: { teamId: string; onSelect: (user: User) => void }) {
  const [users, setUsers] = useState<User[]>([]);
  const [query, setQuery] = useState('');
  const [visible, setVisible] = useState<User[]>([]);

  useEffect(() => {
    fetch(`/api/teams/${teamId}/users`).then((res) => res.json()).then(setUsers);
  }, []);
  useEffect(() => setVisible(users.filter((u) => u.name.includes(query))), [users, query]);
  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      {visible.map((u) => <div key={u.id} onClick={() => onSelect(u)}>{u.name}</div>)}
    </div>
  );
}
```

Называйте проблемы по степени влияния: сначала баги (эффект игнорирует `teamId`, не делает cleanup и доверяет любому ответу), потом производное состояние в эффекте, потом доступность и только затем нейминг и стиль. Помечайте каждый комментарий как блокирующий или nit и предлагайте исправление.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/#q-73421)

### 15. Как спроектировать переиспользуемый компонент, который работает и как контролируемый, и как неконтролируемый?

Следовать контракту нативного инпута: принимать `value` с `onChange` для контролируемого режима и `defaultValue` для неконтролируемого, держать внутренний стейт только пока `value` равен `undefined` и вызывать `onChange` в обоих режимах. Хук `useControllableState` держит эту логику в одном месте.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/#q-73413)

### 16. Где ставить error boundary в приложении и как они работают вместе с Suspense и повтором?

Одну в корне как последний рубеж, по одной на роут, чтобы сломанная страница не убивала навигацию, и вокруг каждого виджета, который может упасть сам по себе (график, блок комментариев). Каждую стоит ставить в паре с Suspense на том же уровне и давать ей способ сброса.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/where-do-you-place-error-boundaries-in-an-app/)

### 17. Как настроить мониторинг ошибок в продакшен-приложении на React, чтобы отчёты были читаемыми и по ним можно было действовать?

Ловите ошибки из всех источников, привязывайте каждый отчёт к вашему коду и релизу, отсекайте шум и шлите алерты о новом и растущем, а не о каждом событии. Инструмент вроде Sentry берёт на себя доставку; будет ли кто-то читать отчёты, решает настройка.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/how-do-you-set-up-error-monitoring-for-a-production-react-app-so-that/)

### 18. Как не дать фичам импортировать внутренности друг друга и в чём подвохи barrel-файлов?

Дать каждой фиче одну публичную точку входа (`features/cart/index.ts`) и закрепить это правилом линтера, которое запрещает глубокие импорты вроде `features/cart/ui/CartRow`. Тогда структура папок становится контрактом, который проверяет CI, а не договорённостью, о которой забывают.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/#q-73415)

### 19. Когда монорепозиторий оправдан для React-проектов и как его настроить?

Монорепозиторий окупается, когда несколько приложений делят код (дизайн-систему, API-клиент, конфиги) и нужно одним PR поменять библиотеку и всех её потребителей сразу. Обычная связка: pnpm workspaces плюс Turborepo или Nx для кешируемой сборки только того, что изменилось.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/when-does-a-monorepo-make-sense-for-react-projects/)

### 20. Как бы вы перевели большое приложение с React 18 на React 19 и что при этом обычно ломается?

Сначала перейдите на React 18.3: он предупреждает о каждом API, удалённом в React 19. Исправьте предупреждения, прогоните официальные codemod-скрипты и обновите библиотеки с peer-диапазоном до 18. Ломается старый код: legacy API корня, возможности эпохи классов, библиотеки на `findDOMNode` и типы.

[Полный ответ →](https://irbisa.com/ru/topic/react-architecture/how-would-you-upgrade-a-large-app-from-react-18-to-react-19/)
