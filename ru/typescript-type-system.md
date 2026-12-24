# Система типов TypeScript: вопросы на собеседовании

type и interface, any, unknown и never, сужение типов и type guards, структурная типизация, enum и литеральные union, дженерики и ограничения, keyof и typeof, mapped и conditional types, infer, .d.ts. Middle · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/typescript-type-system/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. В чём разница между `type` и `interface` в TypeScript и что вы используете по умолчанию?

Оба описывают форму объекта и для большинства моделей и пропсов взаимозаменяемы. `interface` описывает только объекты и может быть открыт повторно, чтобы добавить поля (слияние объявлений, declaration merging); псевдоним `type` может назвать любой тип. Частый выбор по умолчанию: `interface` для объектов, `type` для всего остального.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-is-the-difference-between-type-and-interface-in-typescript/)

### 2. В чём разница между `any`, `unknown` и `never`?

`any` отключает проверку типов: ему можно присвоить что угодно и делать с ним что угодно. `unknown` тоже принимает любое значение, но перед использованием его нужно сузить, поэтому он служит безопасным типом для непроверенных данных. `never` означает пустой тип: значений у него нет.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-is-the-difference-between-any-unknown-and-never/)

### 3. Что происходит с типами TypeScript во время выполнения кода и почему нельзя написать `value instanceof User`, если `User` объявлен как интерфейс?

Они исчезают: компилятор стирает все аннотации, интерфейсы и псевдонимы типов, и в исполняемом JavaScript от них не остаётся следа. `instanceof` проверяет значение во время выполнения по функции-конструктору, а у интерфейса нет значения в рантайме, поэтому TypeScript сообщает «'User' only refers to a type».

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-happens-to-typescript-types-when-the-code-runs/)

### 4. Что такое сужение типов (narrowing) и по каким проверкам TypeScript сужает тип?

Сужение означает, что TypeScript следует за вашими проверками во время выполнения по ходу кода: после `if (typeof x === 'string')` внутри ветки `x` имеет тип `string`, а после раннего `return` остаётся остаток объединения. Сужение работает по `typeof`, `instanceof`, `in`, сравнениям, проверке на истинность, `Array.isArray` и type guard.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-is-type-narrowing/)

### 5. Что такое объединения (union) и пересечения (intersection) типов и что получится из `A & B`, если оба объявляют одно свойство с разными типами?

Объединение `A | B` описывает значение одного из типов, поэтому до сужения можно использовать только то, что есть у обоих. Пересечение `A & B` описывает значение, которое одновременно относится к обоим типам и имеет все свойства каждого. Свойство, объявленное в обоих, получает пересечение своих типов, поэтому `string & number` превращает его в `never`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-are-union-and-intersection-types/)

### 6. TypeScript типизирован структурно: почему он принимает объект с лишним `label` в первом вызове и отклоняет во втором?

```typescript
interface Point {
  x: number;
  y: number;
}

function draw(p: Point) {
  console.log(p.x, p.y);
}

const p = { x: 1, y: 2, label: 'A' };
draw(p);                          // ok
draw({ x: 1, y: 2, label: 'A' }); // error
```

Структурная типизация означает, что значение подходит под тип, если у него есть нужные свойства, что бы ещё в нём ни было, поэтому `p` проходит. Объектный литерал, написанный прямо в вызове, считается «свежим», и TypeScript дополнительно проверяет его на лишние свойства, потому что неизвестный ключ там почти всегда оказывается опечаткой.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/#q-75206)

### 7. Что такое type guard (`value is T`) и функция-утверждение (`asserts value is T`) и чем рискованно их писать?

Type guard возвращает `value is T`: когда он возвращает `true`, TypeScript сужает аргумент до `T` в этой ветке. Функция-утверждение, `asserts value is T`, бросает исключение, если проверка не прошла, поэтому код после вызова уже сужен. Риск в том, что компилятор доверяет сигнатуре и никогда не проверяет тело.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-are-a-type-guard-value-is-t-and-an-assertion-function-asserts-value-is-t/)

### 8. Почему многие команды избегают `enum` в TypeScript и что используют вместо него?

`enum` относится к немногим возможностям TypeScript, которые генерируют код для рантайма, и ведёт себя не так, как остальная система типов: числовые enum отображают значения обратно в имена, строковые не принимают обычные литералы. Большинство команд используют объединение строковых литералов и объект `as const` для значений в рантайме.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/why-do-many-teams-avoid-enum-in-typescript/)

### 9. Во что разворачивается каждый из этих псевдонимов типов и что здесь делают `keyof`, `typeof` и индексный доступ `T[K]`?

```typescript
const config = {
  api: 'https://example.com',
  retries: 3,
  features: ['search', 'chat'],
};
const roles = ['admin', 'editor'] as const;

type Config = typeof config;
type ConfigKey = keyof Config;
type Retries = Config['retries'];
type Feature = Config['features'][number];
type Role = (typeof roles)[number];
type Dict = keyof { [key: string]: boolean };
```

`Config` равен `{ api: string; retries: number; features: string[] }`, `ConfigKey` равен `'api' | 'retries' | 'features'`, `Retries` равен `number`, `Feature` даёт просто `string`, `Role` равен `'admin' | 'editor'`, а `Dict` равен `string | number`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/#q-75209)

### 10. Как написать дженерик `getProperty(obj, key)`, тип результата которого следует за ключом, и что означает `K extends keyof T`?

Дайте функции два параметра типа, `T` для объекта и `K extends keyof T` для ключа, и верните `T[K]`. Ограничение говорит, что `K` должен быть одним из ключей `T`, поэтому неверный ключ даёт ошибку компиляции, а результат имеет тип именно этого свойства.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/how-do-you-write-a-generic-getproperty-obj-key-whose-return-type-follows/)

### 11. Что такое перегрузки функций в TypeScript и когда они лучше одной сигнатуры с параметром-объединением?

Перегрузки представляют собой несколько сигнатур вызова над одной реализацией: вызывающий видит только перегрузки, а реализация должна обработать их все. Они окупаются, когда тип результата зависит от переданных аргументов; если не зависит, одна сигнатура с параметром-объединением проще.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/#q-75211)

### 12. Что такое файл `.d.ts` и как добавить типы для нетипизированного пакета или своё свойство в `Window`?

Файл `.d.ts` содержит только объявления типов и никакого кода: он описывает JavaScript, который существует в другом месте. Для нетипизированного пакета установите `@types/<name>` или напишите `declare module '<name>'`; чтобы добавить глобальное свойство вроде `window.analytics`, расширьте интерфейс `Window` внутри `declare global`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-is-a-d-ts-file/)

### 13. Что такое mapped type и как самому реализовать `Pick`, `Omit` и `DeepPartial`?

Mapped type строит объектный тип, проходя циклом по объединению ключей: `{ [K in Keys]: T[K] }`. `Pick` проходит по выбранным ключам, `Omit` по всем ключам, переназначая ненужные в `never`, а `DeepPartial` делает каждое свойство необязательным и рекурсивно спускается во вложенные объекты.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-is-a-mapped-type/)

### 14. Что такое условные типы и как `infer` позволяет написать свой `ReturnType` или развернуть `Promise`?

Условный тип `T extends U ? X : Y` выбирает тип в зависимости от того, присваивается ли `T` типу `U`, как тернарный оператор для типов. Внутри `extends` конструкция `infer R` объявляет переменную типа, которую TypeScript заполняет сопоставлением, поэтому `T extends (...args: any[]) => infer R ? R : never` достаёт тип результата.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/what-are-conditional-types/)

### 15. Что такое template literal types и как получить имена обработчиков вроде `onClick` из имени события вроде `click`?

Template literal types строят строковые литеральные типы с синтаксисом обратных кавычек: `` `on${Capitalize<E>}` `` превращает `'click'` в `'onClick'`, а объединение разворачивается во все комбинации. Вместе с переназначением ключей в mapped type они генерируют целый объект пропсов-обработчиков из таблицы событий.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/#q-75215)

### 16. Во что разворачиваются эти четыре псевдонима и почему квадратные скобки вокруг обеих сторон `extends` меняют результат?

```typescript
type ToArray<T> = T extends unknown ? T[] : never;
type ToArrayWhole<T> = [T] extends [unknown] ? T[] : never;

type A = ToArray<string | number>;
type B = ToArrayWhole<string | number>;
type C = ToArray<never>;
type D = ToArrayWhole<never>;
```

`A` равен `string[] | number[]`, `B` равен `(string | number)[]`, `C` равен `never`, а `D` равен `never[]`. Условный тип над голым параметром типа дистрибутивен: он выполняется для каждого варианта объединения отдельно и объединяет результаты. `[T]` уже не голый параметр, поэтому объединение проверяется целиком.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/#q-75216)

### 17. Как сделать два строковых id, например `UserId` и `OrderId`, несовместимыми в TypeScript (branded types)?

Пересеките базовый тип со свойством-меткой, которого нет ни у одного настоящего значения: `type UserId = string & { readonly [brand]: 'UserId' }`. У обычной `string` или у `OrderId` такой метки нет, поэтому передать их туда, где ждут `UserId`, не получится, а значения с меткой создаёт только одна функция, которая проверяет и делает каст.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/#q-75217)

### 18. Что такое ковариантность и контравариантность и почему TypeScript проверяет параметры методов мягче, чем свойства с типом функции?

Ковариантность сохраняет направление подтипов: `Dog[]` можно использовать как `Animal[]`. Контравариантность его разворачивает: обработчик любого `Animal` может заменить обработчик `Dog`. С `strictFunctionTypes` параметры функций контравариантны, а параметры методов остаются бивариантными, чтобы массивы оставались ковариантными.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-type-system/#q-75218)
