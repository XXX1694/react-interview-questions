# TypeScript в React: вопросы на собеседовании

Типизация props, children и событий, дженерик-компоненты, discriminated unions, утилитные типы, типизация хуков и контекста, strict. Middle · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/typescript-react/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Как типизировать пропсы компонента и нужен ли для этого `React.FC`?

Пропсы описывают через `interface` или псевдоним `type` и аннотируют ими параметр функции; дальше TypeScript проверяет каждое место, где используется компонент. `React.FC` не нужен: обычная функция с типизированными пропсами считается общепринятой практикой.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-a-components-props/)

### 2. Как типизировать `children` и чем отличаются `ReactNode`, `ReactElement` и `JSX.Element`?

`children` типизируют как `React.ReactNode`, когда компонент принимает всё, что React умеет отрисовать: строки, числа, элементы, массивы, фрагменты, `null`, `undefined` и булевы значения. `ReactElement` и `JSX.Element` принимают только элемент, но не текст и не `null`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-children/)

### 3. Как типизировать проп, который получает компонент, например иконку: `ReactNode`, `ComponentType` или `ElementType`?

`React.ReactNode` подходит, когда вызывающий передаёт уже отрендеренный JSX (`icon={<StarIcon />}`), а `React.ComponentType<P>`, когда он передаёт сам компонент и ваш компонент рендерит его со своими пропсами. `React.ElementType<P>` принимает ещё и имена тегов вроде `'a'`, а это нужно пропсу `as`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/#q-72522)

### 4. Как типизировать обработчики событий вроде `onChange`, `onSubmit` и `onClick`?

Инлайн-обработчикам аннотация не нужна: TypeScript выводит тип события из JSX-атрибута. Для обработчика, объявленного отдельно, используют типы событий React с элементом в параметре, например `React.ChangeEvent<HTMLInputElement>` или `React.SubmitEvent<HTMLFormElement>`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-event-handlers-such-as-onchange-onsubmit-and-onclick/)

### 5. Как типизировать `useState`, если начальное значение не описывает всех возможных состояний?

Тип передают явно через дженерик: `useState<User | null>(null)`, `useState<string[]>([])`. Без него TypeScript выводит тип из начального значения, поэтому `null` разрешит только `null`, а `[]` превратится в `never[]`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-usestate-when-the-initial-value-does-not-describe-every/)

### 6. Как типизировать ref на DOM-элемент и как компонент принимает `ref` в React 19?

Ref на DOM типизируют элементом и начальным `null`: у `useRef<HTMLInputElement>(null)` поле `.current` имеет тип `HTMLInputElement | null`, и TypeScript заставляет его проверить. В React 19 `ref` стал обычным пропсом: компонент объявляет его в пропсах, `forwardRef` не нужен.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-a-dom-ref/)

### 7. Как типизировать компонент-обёртку, который принимает все пропсы нативного элемента, например `Button` поверх `<button>`?

Пропсы строят из `React.ComponentProps<'button'>` и пересекают со своими: тогда обёртка принимает каждый атрибут, событие и `ref`, которые принимает `<button>`, а остальное раскладывается на элемент. `Omit` нужен, когда ваш пропс заменяет нативный с другим типом.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-a-wrapper-component-that-accepts-all-the-props-of-a-native/)

### 8. Что такое размеченное объединение (discriminated union) и как оно помогает типизировать состояние и пропсы компонента?

Размеченное объединение состоит из объектных типов с общим литеральным полем (дискриминантом, например `status`), поэтому проверка этого поля сужает значение до одного варианта. Так невозможные состояния становятся непредставимыми: `data` существует, только когда `status` равен `'success'`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/what-is-a-discriminated-union/)

### 9. Скомпилируется ли этот компонент? Если нет, что сообщит TypeScript и как это исправить?

```tsx
type ActionProps =
  | { kind: 'link'; href: string }
  | { kind: 'button'; onClick: () => void };

function Action(props: ActionProps) {
  const { kind, href } = props;
  if (kind === 'link') {
    return <a href={href}>Open</a>;
  }
  return <button onClick={props.onClick}>Run</button>;
}
```

Не скомпилируется: `const { kind, href } = props` выдаст "Property 'href' does not exist on type 'ActionProps'". Деструктуризация читает `href` из всего объединения ещё до сужения, а у варианта `button` поля `href` нет.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/#q-72508)

### 10. Как написать дженерик-компонент, например список или select, который работает с любым типом элементов?

Компонент объявляют как дженерик-функцию, `function List<T>(props: ListProps<T>)`, и используют `T` в пропсах. TypeScript выводит `T` из того, что вызывающий передал в `items`, поэтому колбэки вроде `renderItem` получают настоящий тип элемента без аннотаций.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-write-a-generic-component-for-example-a-list-or-a-select-that-works/)

### 11. Как типизировать компонент высшего порядка (HOC), чтобы вызывающему не нужно было передавать пропсы, которые он внедряет?

Сделайте HOC дженериком по пропсам оборачиваемого компонента, `P extends InjectedProps`, а возвращаемому компоненту дайте тип `Omit<P, keyof InjectedProps>`. Тогда вызывающий передаёт только свои пропсы, а внутри HOC одно приведение типа возвращает внедрённые на место.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-a-higher-order-component-so-that-callers-do-not-have-to-pass/)

### 12. Как типизировать контекст React, чтобы потребителям не приходилось каждый раз проверять его на null?

Контекст создают как `createContext<Value | null>(null)` и отдают только через кастомный хук, который бросает ошибку, если провайдера нет. Тогда хук возвращает тип `Value`, каждый потребитель получает значение без null, а если провайдер забыли, видит понятную ошибку.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-a-react-context-so-that-consumers-do-not-need-a-null-check/)

### 13. Как типизировать экшены `useReducer` и как заставить компилятор поймать необработанный экшен?

Экшены типизируют размеченным объединением по полю `type`, у редьюсера аннотируют `state`, `action` и тип результата, остальное `useReducer` выводит сам. Ветка `default`, которая присваивает `action` переменной типа `never`, не скомпилируется, если у нового экшена нет своего `case`.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-usereducer-actions/)

### 14. Как один раз типизировать `useSelector` и `useDispatch` из Redux Toolkit для всего приложения и откуда берутся `RootState` и `AppDispatch`?

Выводите оба типа из стора, `RootState = ReturnType<typeof store.getState>` и `AppDispatch = typeof store.dispatch`, затем один раз создайте типизированные хуки через `useSelector.withTypes<RootState>()` и `useDispatch.withTypes<AppDispatch>()` и используйте в компонентах только их.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-redux-toolkits-useselector-and-usedispatch-once-for-the-whole/)

### 15. Какие утилитарные типы TypeScript вы чаще всего используете в React-коде и для чего?

Повседневный набор: `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, `Parameters`, `Awaited` и `NonNullable`, плюс собственный `ComponentProps` из React. Они выводят новые типы из одного исходного, поэтому изменение модели обновляет все зависящие от неё типы форм, патчей и пропсов.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/which-typescript-utility-types-do-you-use-most-in-react-code/)

### 16. Что делает оператор `satisfies` и чем он отличается от аннотации типа и от `as`?

`value satisfies T` проверяет, что значение соответствует `T`, но сохраняет собственный, более узкий выведенный тип значения. Аннотация `: T` расширяет значение до `T` и забывает детали; `as T` пропускает проверку и просто утверждает тип.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/what-does-the-satisfies-operator-do/)

### 17. Как типизировать результат кастомного хука, который, как `useState`, возвращает кортеж?

Массив возвращают с `as const` или явно объявляют тип кортежа. Без этого TypeScript выводит массив объединения, `(boolean | (() => void))[]`, поэтому после деструктуризации ни у одного элемента нет пригодного типа, а вызов `toggle()` даёт ошибку компиляции.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/how-do-you-type-the-return-value-of-a-custom-hook-that-returns-a-tuple-like/)

### 18. Найдите баг: страница профиля падает с `Cannot read properties of undefined (reading 'city')`, хотя TypeScript не сообщает ни об одной ошибке.

```tsx
interface User {
  id: string;
  name: string;
  address: { city: string };
}

async function loadUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  return (await res.json()) as User;
}

function City({ user }: { user: User }) {
  return <p>{user.address.city}</p>;
}
```

`as User` лишь сообщает компилятору, как выглядит JSON; в рантайме это никто не проверяет, а API возвращает пользователей без `address`. При выполнении кода типы стираются, поэтому данные из сети нужно валидировать на границе, а не утверждать их тип.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/#q-72515)

### 19. Что включает `strict` в `tsconfig.json` и какие дополнительные флаги стоит включить в React-проекте?

`"strict": true` включает семейство проверок, главные из них `strictNullChecks` (`null` и `undefined` становятся отдельными типами, которые нужно обработать) и `noImplicitAny` (параметр без типа даёт ошибку, а не молчаливый `any`). Без них TypeScript пропускает самые частые баги React-кода.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/what-does-strict-in-tsconfig-json-turn-on/)

### 20. Как типизировать полиморфный компонент с пропсом `as`, чтобы `<Text as="a">` принимал `href`, а `<Text as="span">` нет?

Компонент делают дженериком по типу элемента, `E extends React.ElementType`, а его пропсы собирают из своих пропсов плюс `React.ComponentProps<E>` без ключей, которые вы определяете сами. TypeScript выводит `E` из значения `as`, поэтому набор допустимых атрибутов меняется вместе с ним.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/#q-72517)

### 21. Как типизировать пропсы, которые либо контролируемые (`value` с `onChange`), либо неконтролируемые (`defaultValue`), чтобы смешивание не компилировалось?

Режимы описывают объединением, а пропсы чужого режима запрещают необязательными полями `never`: контролируемый вариант требует `value` и `onChange` и содержит `defaultValue?: never`, неконтролируемый содержит `value?: never`. Смешивание или `value` без `onChange` не скомпилируется.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/#q-72518)

### 22. Найдите баг: после того как пропсы обернули в `Omit<ButtonProps, 'className'>`, `props.href` перестал существовать даже внутри ветки `variant === 'link'`.

```tsx
type ButtonProps =
  | { variant: 'link'; href: string; className?: string }
  | { variant: 'action'; onClick: () => void; className?: string };

// the primary button sets its own className
type PrimaryButtonProps = Omit<ButtonProps, 'className'>;

function PrimaryButton(props: PrimaryButtonProps) {
  if (props.variant === 'link') {
    return <a className="btn-primary" href={props.href}>Open</a>;
  }
  return <button className="btn-primary" onClick={props.onClick}>Run</button>;
}
```

`Omit` не дистрибутивен: он оставляет только ключи, общие для всех вариантов объединения, поэтому `Omit<ButtonProps, 'className'>` схлопывает объединение в `{ variant: 'link' | 'action' }`, и `href` с `onClick` исчезают. Применяйте `Omit` к каждому варианту отдельно через дистрибутивный условный тип.

[Полный ответ →](https://irbisa.com/ru/topic/typescript-react/#q-72521)
