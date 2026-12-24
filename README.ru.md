# Вопросы на собеседовании по React с ответами

[English version](README.md)

486 вопросов на собеседовании по React, JavaScript и TypeScript в 24 темах, от junior до senior, к каждому краткий ответ. Каждый вопрос ведёт к полному ответу и коду на **[irbisa.com](https://irbisa.com/ru/react/)**: там их можно тренировать с интервальным повторением, на mock-интервью на время и пройти пятиминутную диагностику, которая покажет слабые темы.

**По уровням:** [Junior React](https://irbisa.com/ru/react/junior/) · [Middle React](https://irbisa.com/ru/react/middle/) · [Senior React](https://irbisa.com/ru/react/senior/)

## Содержание

- [Самые частые вопросы](#самые-частые-вопросы)
- [Все темы](#все-темы)
- [Тренировка](#тренировка)

## Самые частые вопросы

Вопросы по React, которые чаще всего задают на реальных собеседованиях.

### 1. Что такое React и что значит, что React декларативный?

React представляет собой JavaScript-библиотеку для построения интерфейсов из компонентов. Он декларативный: вы описываете, как UI должен выглядеть при текущих данных, а React сам вычисляет, какие изменения DOM приведут экран к этому виду.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-react-and-what-does-it-mean-that-react-is-declarative/) · [Основы React](ru/react-fundamentals.md)

### 2. Что такое virtual DOM и делает ли он React быстрее реального DOM?

Virtual DOM представляет собой дерево обычных JavaScript-объектов (React-элементов), которое возвращают ваши компоненты. При каждом рендере React сравнивает новое дерево с предыдущим и применяет к реальному DOM только разницу.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-the-virtual-dom/) · [Основы React](ru/react-fundamentals.md)

### 3. Что такое JSX и во что он компилируется?

JSX представляет собой расширение синтаксиса, которое позволяет писать разметку прямо в JavaScript. Компилятор (Babel, SWC, esbuild или TypeScript) превращает каждый тег в вызов функции, которая создаёт React-элемент: обычный объект с описанием того, что нужно отрендерить.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-jsx-and-what-does-it-compile-to/) · [Основы React](ru/react-fundamentals.md)

### 4. Что такое пропсы и почему компонент не может менять свои пропсы?

Пропсы (props) представляют собой входные данные, которые родитель передаёт ребёнку, как аргументы функции. Они доступны только для чтения: данными владеет родитель, а при одинаковых пропсах компонент должен давать одинаковый результат, поэтому их изменение в ребёнке ломает единый источник истины.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-are-props-and-why-can-a-component-not-change-its-own-props/) · [Основы React](ru/react-fundamentals.md)

### 5. Чем пропсы отличаются от стейта?

Пропсы компонент получает от родителя и не может их менять; стейт (состояние) принадлежит самому компоненту, и он меняет его через сеттер, например тот, что возвращает `useState`. Изменение и того, и другого заставляет React снова отрендерить компонент.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/what-is-the-difference-between-props-and-state/) · [Основы React](ru/react-fundamentals.md)

### 6. Как отрендерить список в React и зачем каждому элементу нужен `key`?

Массив превращают в JSX через `map`: `items.map(item => <Row key={item.id} ... />)`. `key` подсказывает React, какой элемент каким был между рендерами, поэтому при добавлении, удалении или перестановке он двигает нужные DOM-узлы и сохраняет стейт каждого элемента вместе с ним.

[Полный ответ →](https://irbisa.com/ru/topic/react-fundamentals/how-do-you-render-a-list-in-react/) · [Основы React](ru/react-fundamentals.md)

### 7. Чем отличаются `var`, `let` и `const` и что такое temporal dead zone?

`var` имеет область видимости функции, поднимается (hoisting) со значением `undefined` и допускает повторное объявление. `let` и `const` блочные и до строки объявления находятся во временной мёртвой зоне, поэтому раннее чтение бросает `ReferenceError`; `const` к тому же нельзя переприсвоить.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-var-let-and-const/) · [JavaScript для React](ru/javascript-essentials.md)

### 8. Чем отличаются `==` и `===` в JavaScript?

`===` сравнивает без приведения типов: у значений должны совпадать и тип, и значение. `==` сначала приводит операнды к общему типу, поэтому `'1' == 1` и `0 == ''` дают `true`. Используйте `===`; единственное частое исключение `x == null`, которое совпадает и с `null`, и с `undefined`.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-and-in-javascript/) · [JavaScript для React](ru/javascript-essentials.md)

### 9. Чем примитивные типы отличаются от ссылочных в JavaScript?

Примитивы (`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`) представляют собой неизменяемые значения и копируются при присваивании. Объекты, массивы и функции ссылочные: переменная хранит ссылку, поэтому копия переменной указывает на тот же объект.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-primitive-and-reference-types-in-javascript/) · [JavaScript для React](ru/javascript-essentials.md)

### 10. Что такое замыкание и где замыкания встречаются в React?

Замыкание (closure) представляет собой функцию вместе с переменными той области видимости, где она была создана. Функция сохраняет доступ к этим переменным даже после того, как внешняя функция завершилась.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-a-closure/) · [JavaScript для React](ru/javascript-essentials.md)

### 11. Как определяется `this` в JavaScript и чем отличаются стрелочные функции?

У обычной функции `this` зависит от вызова: `obj.method()` даёт `obj`, `call`, `apply` и `bind` задают его явно, `new` даёт новый объект, а простой вызов в strict mode даёт `undefined`. У стрелочной функции нет своего `this`: она берёт его из области видимости, где была объявлена.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/how-is-this-determined-in-javascript/) · [JavaScript для React](ru/javascript-essentials.md)

### 12. Что такое Promise и как с ним связаны `async`/`await`?

Promise представляет собой объект для значения, которое появится позже: он начинается в `pending` и завершается один раз, `fulfilled` со значением или `rejected` с ошибкой. `async`/`await` служит синтаксисом над промисами: `async`-функция всегда возвращает промис, а `await` ждёт его завершения.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-a-promise/) · [JavaScript для React](ru/javascript-essentials.md)

### 13. Как работает event loop в JavaScript: что такое стек вызовов, микрозадачи и макрозадачи?

JavaScript выполняет код по одному фрагменту на стеке вызовов. Когда стек пуст, event loop выполняет все микрозадачи (колбэки промисов, продолжения после `await`, `queueMicrotask`), затем при необходимости даёт браузеру отрисовать кадр, затем берёт следующую макрозадачу (таймер, событие, сообщение).

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/how-does-the-javascript-event-loop-work/) · [JavaScript для React](ru/javascript-essentials.md)

### 14. Что такое состояние (state) в React и как работает `useState`?

Состояние хранит данные, которые компонент помнит между рендерами и которые меняются со временем. `useState(initial)` возвращает пару: текущее значение и сеттер; вызов сеттера сохраняет новое значение и планирует ререндер этого компонента.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-is-state-in-react/) · [Состояние и события](ru/react-state-events.md)

### 15. Почему стейт нужно обновлять иммутабельно, а не менять объект или массив на месте?

React решает, нужен ли ререндер, сравнивая старое и новое состояние через `Object.is`, поэтому мутированный объект остаётся той же ссылкой, и обновление может быть пропущено. Новые объекты к тому же сохраняют старые снимки нетронутыми, а на это опираются мемоизация, зависимости эффектов и конкурентный рендеринг.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/why-must-you-update-state-immutably-instead-of-changing-an-object-or-array/) · [Состояние и события](ru/react-state-events.md)

### 16. Что такое функция-апдейтер в сеттере стейта и когда её использовать?

Вместо значения передают функцию, `setCount((c) => c + 1)`, и React вызывает её с последним ожидающим значением стейта, когда обрабатывает очередь обновлений. Её используют, когда следующее состояние зависит от предыдущего и до ререндера может случиться несколько обновлений.

[Полный ответ →](https://irbisa.com/ru/topic/react-state-events/what-is-the-updater-function-form-of-a-state-setter/) · [Состояние и события](ru/react-state-events.md)

### 17. Чем отличаются `static`, `relative`, `absolute`, `fixed` и `sticky`, и относительно чего позиционируется элемент с `absolute`?

`static` означает обычный поток; `relative` остаётся в потоке и только визуально сдвигается на `top` и `left`; `absolute` выпадает из потока и позиционируется относительно ближайшего позиционированного предка; `fixed` относительно вьюпорта; `sticky` прокручивается как обычно, пока не дойдёт до отступа `top`, а потом прилипает внутри родителя.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-static-relative-absolute-fixed-and-sticky-positioning-differ/) · [HTML и CSS](ru/html-css.md)

### 18. Как отцентрировать элемент по горизонтали и вертикали, и какой способ вы бы выбрали сегодня?

Сделать родителя гридом с `place-items: center` или flex-контейнером с `justify-content: center` и `align-items: center`. Оба способа центрируют дочерний элемент любого размера по обеим осям, не зная его размеров.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-you-center-an-element-horizontally-and-vertically/) · [HTML и CSS](ru/html-css.md)

### 19. Представьтесь как фронтенд-разработчик: что вы делаете и на каком стеке?

Представьте себя через **то, что видят пользователи**: продукт, который вы делаете сейчас, и вашу часть в нём, прошлую работу, которая привела вас сюда, и почему следующей стала эта фронтенд-роль.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-behavioral-interview/introduce-yourself-as-a-frontend-developer/) · [Поведенческое интервью](ru/frontend-behavioral-interview.md)

### 20. Из-за чего вы уходите из текущей компании и чем вас привлекла наша фронтенд-команда?

Дайте одну **причину в терминах роста** и два конкретных наблюдения о продукте этой компании или её фронтенд-практиках, чтобы переход звучал продуманно.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-behavioral-interview/what-has-you-leaving-your-current-company/) · [Поведенческое интервью](ru/frontend-behavioral-interview.md)

### 21. Если бы мы открыли одну страницу, сделанную вами, какую стоило бы выбрать и какая часть в ней ваша?

Выберите проект, где **пользователи почувствовали разницу**, например страница стала быстрее или форма проще, объясните, что вы сделали сами, и подтвердите эффект A/B-тестом или метрикой.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-behavioral-interview/if-we-opened-one-page-you-built-which-one-should-it-be/) · [Поведенческое интервью](ru/frontend-behavioral-interview.md)

### 22. На какую вилку вы рассчитываете на этой фронтенд-позиции?

Ответьте **вилкой на основе исследования** для фронтенд-инженеров вашего уровня, ясно скажите, это сумма на руки или до вычетов и за месяц она или за год, и отметьте, что бенефиты и опционы могут её сдвинуть.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-behavioral-interview/what-pay-range-are-you-expecting-for-this-frontend-position/) · [Поведенческое интервью](ru/frontend-behavioral-interview.md)

### 23. Для чего нужен `useEffect` и когда он выполняется?

`useEffect` синхронизирует компонент с чем-то за пределами React: подпиской, таймером, браузерным API, сетевым соединением. Он выполняется после того, как React закоммитил рендер на экран: сначала после монтирования, затем после каждого рендера, в котором изменилась одна из его зависимостей.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-useeffect-for/) · [Эффекты и рефы](ru/react-effects-refs.md)

### 24. Как работает массив зависимостей `useEffect`: без массива, с пустым массивом и со списком значений?

Без массива эффект выполняется после каждого рендера; с `[]` он выполняется один раз после монтирования, плюс очистка при размонтировании; с `[a, b]` он выполняется после монтирования и после каждого рендера, в котором изменились `a` или `b`. React сравнивает каждую зависимость с предыдущим значением через `Object.is`.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/how-does-the-dependency-array-of-useeffect-work/) · [Эффекты и рефы](ru/react-effects-refs.md)

### 25. Что такое функция очистки (cleanup) у эффекта и когда React её вызывает?

Функция очистки возвращается из эффекта и отменяет то, что эффект настроил: отписывается, очищает таймер, отменяет запрос. React вызывает её перед повторным запуском эффекта с новыми зависимостями и один раз при размонтировании компонента.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-the-cleanup-function-of-an-effect/) · [Эффекты и рефы](ru/react-effects-refs.md)

### 26. Что такое `useRef` и чем он отличается от стейта?

`useRef(initial)` возвращает изменяемый объект `{ current }`, который живёт столько же, сколько компонент, и сохраняет ту же идентичность между рендерами. Изменение `ref.current` не вызывает ререндер, поэтому в ref хранят значения, которые не выводятся на экран, а в стейте хранят те, что выводятся.

[Полный ответ →](https://irbisa.com/ru/topic/react-effects-refs/what-is-useref-and-how-is-it-different-from-state/) · [Эффекты и рефы](ru/react-effects-refs.md)

### 27. Какие есть правила хуков и зачем они нужны React?

Хуки вызывают только на верхнем уровне функционального компонента или кастомного хука, никогда внутри условий, циклов, вложенных функций или после раннего `return`. React узнаёт каждый хук по порядку вызова, поэтому этот порядок должен совпадать на каждом рендере.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-are-the-rules-of-hooks/) · [Хуки подробно](ru/react-hooks.md)

### 28. Что такое кастомный хук и когда его стоит выносить?

Кастомный хук представляет собой функцию, имя которой начинается с `use` и которая вызывает другие хуки. Он переиспользует логику с состоянием между компонентами, а не само состояние: каждый компонент, который его вызывает, получает свою копию этого состояния.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-is-a-custom-hook/) · [Хуки подробно](ru/react-hooks.md)

### 29. Чем отличаются `useMemo` и `useCallback` и когда их стоит использовать?

`useMemo(fn, deps)` кэширует результат вызова `fn`; `useCallback(fn, deps)` кэширует саму функцию и равносилен `useMemo(() => fn, deps)`. Оба возвращают прежнее значение, пока зависимость не изменится по `Object.is`.

[Полный ответ →](https://irbisa.com/ru/topic/react-hooks/what-is-the-difference-between-usememo-and-usecallback/) · [Хуки подробно](ru/react-hooks.md)

### 30. Как типизировать пропсы компонента и нужен ли для этого `React.FC`?

Пропсы описывают через `interface` или псевдоним `type` и аннотируют ими параметр функции; дальше TypeScript проверяет каждое место, где используется компонент. `React.FC` не нужен: обычная функция с типизированными пропсами считается общепринятой практикой.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-a-components-props/) · [TypeScript в React](ru/typescript-react.md)

## Все темы

| Тема | Уровень | Вопросов |
|---|---|---:|
| [Основы React](ru/react-fundamentals.md) | Junior | 21 |
| [JavaScript для React](ru/javascript-essentials.md) | Junior | 21 |
| [Состояние и события](ru/react-state-events.md) | Junior | 20 |
| [HTML и CSS](ru/html-css.md) | Junior | 18 |
| [Git и командная работа](ru/frontend-git-workflow.md) | Junior | 18 |
| [Поведенческое интервью](ru/frontend-behavioral-interview.md) | Junior | 17 |
| [Эффекты и рефы](ru/react-effects-refs.md) | Middle | 19 |
| [Хуки подробно](ru/react-hooks.md) | Middle | 19 |
| [TypeScript в React](ru/typescript-react.md) | Middle | 22 |
| [Формы и actions](ru/react-forms.md) | Middle | 22 |
| [Загрузка данных](ru/react-data-fetching.md) | Middle | 21 |
| [Управление состоянием](ru/react-state-management.md) | Middle | 22 |
| [Роутинг](ru/react-routing.md) | Middle | 21 |
| [Тестирование React](ru/react-testing.md) | Middle | 21 |
| [Веб-платформа и безопасность](ru/web-platform.md) | Middle | 25 |
| [Продвинутый JavaScript](ru/javascript-advanced.md) | Middle | 19 |
| [Система типов TypeScript](ru/typescript-type-system.md) | Middle | 18 |
| [Инструменты и сборка фронтенда](ru/frontend-tooling.md) | Middle | 18 |
| [ООП, SOLID и паттерны проектирования](ru/frontend-design-patterns.md) | Middle | 21 |
| [Рендеринг и reconciliation](ru/react-rendering.md) | Senior | 20 |
| [Производительность](ru/react-performance.md) | Senior | 20 |
| [Server Components и Next.js](ru/react-server-components.md) | Senior | 22 |
| [Паттерны и архитектура](ru/react-architecture.md) | Senior | 20 |
| [System Design фронтенда](ru/frontend-system-design.md) | Senior | 21 |

## Тренировка

Прочитать ответ и ответить самому: не одно и то же. На [irbisa.com](https://irbisa.com/ru/react/) ты сначала отвечаешь, потом сверяешься с ответом, а вопросы, на которых споткнулся, возвращаются, пока не запомнятся.

---

Вопросы и ответы пишутся и обновляются на [irbisa.com](https://irbisa.com/ru/). Этот список собран из того же источника.
