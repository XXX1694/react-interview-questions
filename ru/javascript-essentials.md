# JavaScript для React: вопросы на собеседовании

Замыкания, области видимости, this, прототипы, сравнение, event loop, промисы и async/await, модули, иммутабельность, методы массивов. Junior · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/javascript-essentials/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Чем отличаются `var`, `let` и `const` и что такое temporal dead zone?

`var` имеет область видимости функции, поднимается (hoisting) со значением `undefined` и допускает повторное объявление. `let` и `const` блочные и до строки объявления находятся во временной мёртвой зоне, поэтому раннее чтение бросает `ReferenceError`; `const` к тому же нельзя переприсвоить.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-var-let-and-const/)

### 2. Чем отличаются `==` и `===` в JavaScript?

`===` сравнивает без приведения типов: у значений должны совпадать и тип, и значение. `==` сначала приводит операнды к общему типу, поэтому `'1' == 1` и `0 == ''` дают `true`. Используйте `===`; единственное частое исключение `x == null`, которое совпадает и с `null`, и с `undefined`.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-and-in-javascript/)

### 3. Чем примитивные типы отличаются от ссылочных в JavaScript?

Примитивы (`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`) представляют собой неизменяемые значения и копируются при присваивании. Объекты, массивы и функции ссылочные: переменная хранит ссылку, поэтому копия переменной указывает на тот же объект.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-primitive-and-reference-types-in-javascript/)

### 4. Чем `null` отличается от `undefined`?

`undefined` означает, что значение никогда не присваивалось: неинициализированная переменная, отсутствующее свойство или аргумент, функция без `return`. `null` присваивают намеренно, чтобы сказать «здесь ничего нет». `null == undefined` равно `true`, а `null === undefined` равно `false`.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-null-and-undefined/)

### 5. Что такое замыкание и где замыкания встречаются в React?

Замыкание (closure) представляет собой функцию вместе с переменными той области видимости, где она была создана. Функция сохраняет доступ к этим переменным даже после того, как внешняя функция завершилась.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-a-closure/)

### 6. Что выведет этот код и как сделать, чтобы он вывел 0, 1, 2?

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 0);
}
```

Он трижды выведет `3`. `var` создаёт одну переменную `i` на всю функцию, все три колбэка замыкаются на неё, а к моменту срабатывания таймеров цикл уже закончился и оставил в `i` значение `3`.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/#q-72105)

### 7. Что выведет этот код и почему объявление функции можно вызвать до его строки, а функциональное выражение нельзя?

```javascript
console.log(greet());
console.log(typeof hello);

function greet() {
  return 'hi';
}

var hello = function () {
  return 'hello';
};

console.log(hello());
console.log(wave());

var wave = () => 'wave';
```

Код выведет `hi`, `undefined` и `hello`, затем бросит `TypeError: wave is not a function`. Объявление функции поднимается (hoisting) вместе с телом; `var hello = function...` поднимает только переменную со значением `undefined` до своей строки, и стрелочная функция в `var` ведёт себя так же.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/#q-72120)

### 8. Что делают деструктуризация, spread и rest, optional chaining `?.` и nullish coalescing `??`?

Деструктуризация распаковывает объект или массив в переменные; spread `...` разворачивает массив или объект в другой; rest `...` собирает остаток; `?.` даёт `undefined` вместо ошибки, если слева `null` или `undefined`; `??` подставляет запасное значение только для `null` и `undefined`.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-do-destructuring-spread-and-rest-optional-chaining-and-nullish-coalescing/)

### 9. Какие методы массивов чаще всего используются в React-коде и какие из них мутируют массив?

`map`, `filter`, `find`, `some`, `every`, `reduce` и `slice` возвращают новые значения и не трогают массив, что и нужно стейту в React. `push`, `pop`, `splice`, `sort`, `reverse` и `fill` меняют массив на месте; в ES2023 появились копирующие `toSorted`, `toReversed`, `toSpliced`, `with`.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/which-array-methods-do-you-use-most-in-react-code/)

### 10. Чем поверхностная копия отличается от глубокой и как сделать каждую?

Поверхностная копия создаёт новый объект верхнего уровня, но вложенные объекты делит с оригиналом; глубокая копия дублирует все уровни. Spread (`{...obj}`, `[...arr]`) и `Object.assign` делают поверхностную копию; `structuredClone(obj)` делает глубокую.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-a-shallow-and-a-deep-copy/)

### 11. Как определяется `this` в JavaScript и чем отличаются стрелочные функции?

У обычной функции `this` зависит от вызова: `obj.method()` даёт `obj`, `call`, `apply` и `bind` задают его явно, `new` даёт новый объект, а простой вызов в strict mode даёт `undefined`. У стрелочной функции нет своего `this`: она берёт его из области видимости, где была объявлена.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/how-is-this-determined-in-javascript/)

### 12. Как работает прототипное наследование и что к нему добавляет ключевое слово `class`?

У каждого объекта есть скрытая ссылка на другой объект, его прототип. Если свойства нет у самого объекта, JavaScript ищет его по этой цепочке прототипов, пока не дойдёт до `null`. `class` представляет собой более удобный синтаксис над тем же механизмом: его методы лежат в `ClassName.prototype`.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/how-does-prototypal-inheritance-work/)

### 13. Чем именованный экспорт отличается от экспорта по умолчанию и чем ES-модули отличаются от CommonJS?

Именованных экспортов может быть сколько угодно, их импортируют по точному имени в фигурных скобках; экспорт по умолчанию один, и его импортируют под любым именем. ES-модули (`import`/`export`) статические и разрешаются до запуска кода; CommonJS (`require`) представляет собой старый формат Node с синхронной загрузкой.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-named-and-default-exports/)

### 14. Что такое Promise и как с ним связаны `async`/`await`?

Promise представляет собой объект для значения, которое появится позже: он начинается в `pending` и завершается один раз, `fulfilled` со значением или `rejected` с ошибкой. `async`/`await` служит синтаксисом над промисами: `async`-функция всегда возвращает промис, а `await` ждёт его завершения.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-a-promise/)

### 15. В чём разница между `Promise.all`, `Promise.allSettled`, `Promise.race` и `Promise.any` и когда какой из них использовать?

Все четыре принимают несколько промисов и возвращают один. `all` даёт все результаты или отклоняется на первой ошибке; `allSettled` ждёт все и сообщает исход каждого; `race` повторяет первый завершившийся промис; `any` даёт первый успех и отклоняется, только если упали все.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-is-the-difference-between-promise-all-promise-allsettled-promise-race/)

### 16. Как обрабатывать ошибки в коде с `async`/`await` и что происходит с отклонённым промисом, который никто не поймал?

Оборачивайте `await` в `try/catch` там, где с ошибкой можно что-то сделать, а в остальных местах пропускайте её выше: отказ поднимается через каждую функцию, которая ждёт промис, как брошенное исключение. Необработанный отказ вызывает `unhandledrejection` в браузере и останавливает процесс Node.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/how-do-you-handle-errors-in-async-await-code/)

### 17. Как работает event loop в JavaScript: что такое стек вызовов, микрозадачи и макрозадачи?

JavaScript выполняет код по одному фрагменту на стеке вызовов. Когда стек пуст, event loop выполняет все микрозадачи (колбэки промисов, продолжения после `await`, `queueMicrotask`), затем при необходимости даёт браузеру отрисовать кадр, затем берёт следующую макрозадачу (таймер, событие, сообщение).

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/how-does-the-javascript-event-loop-work/)

### 18. В каком порядке этот код выведет значения и почему?

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

(async () => {
  console.log('4');
  await null;
  console.log('5');
})();

console.log('6');
```

Он выведет `1, 4, 6, 3, 5, 2`. Сначала выполняется синхронный код, в том числе начало `async`-функции до `await`; затем микрозадачи в порядке постановки в очередь (`.then`, потом продолжение после `await`); колбэк `setTimeout` относится к макрозадачам и выполняется последним.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/#q-72115)

### 19. Найдите баг: `saveAll` выводит «done» раньше, чем сохранён хоть один пользователь.

```javascript
async function saveAll(users) {
  users.forEach(async (user) => {
    await saveUser(user);
  });
  console.log('done');
}
```

`forEach` игнорирует промисы, которые возвращает его колбэк, поэтому `saveAll` их не ждёт: сразу выводит `done`, а неудачное сохранение превращается в необработанный отказ (unhandled rejection) вместо ошибки, которую мог бы поймать вызывающий код.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/#q-72116)

### 20. Как реализовать `debounce` и когда использовать его вместо `throttle`?

`debounce` откладывает вызов, пока серия событий не затихнет на N мс, и выполняется только последний вызов, например поиск, когда пользователь перестал печатать. `throttle` вызывает функцию не чаще раза в N мс во время серии; он подходит для скролла и ресайза, где обновления нужны постоянно.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/how-do-you-implement-debounce/)

### 21. Что вызывает утечки памяти в одностраничном React-приложении и как их найти?

Утечка означает память, которая остаётся достижимой, когда уже не нужна, и сборщик мусора не может её освободить. Типичные причины в SPA: слушатели, таймеры и подписки, пережившие свой компонент, кэши, которые только растут, и оторванные DOM-узлы, на которые ссылается долгоживущий объект.

[Полный ответ →](https://irbisa.com/ru/topic/javascript-essentials/what-causes-memory-leaks-in-a-single-page-react-app/)
