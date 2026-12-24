# Формы и actions: вопросы на собеседовании

Контролируемые и неконтролируемые поля, React Hook Form, валидация через Zod, actions в React 19, useActionState, useFormStatus, useOptimistic. Middle · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-forms/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Чем controlled-инпут отличается от uncontrolled в React?

Controlled-инпут берёт `value` из стейта React и сообщает о каждом изменении через `onChange`, поэтому единственным источником правды остаётся стейт. Uncontrolled-инпут хранит значение сам, в DOM: вы задаёте `defaultValue` и читаете значение, когда оно нужно, через ref или `FormData`.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/what-is-the-difference-between-a-controlled-and-an-uncontrolled-input-in-react/)

### 2. Как прочитать все значения формы при сабмите, не храня каждое поле в стейте?

Дайте каждому полю `name`, обработайте `onSubmit`, вызовите `e.preventDefault()` и создайте `new FormData(e.currentTarget)`. Значения уже лежат в браузере, а `FormData` собирает их, включая чекбоксы, селекты и файлы.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/how-do-you-read-all-form-values-on-submit-without-keeping-each-field-in-state/)

### 3. Как сделать controlled чекбокс, группу радиокнопок и `<select>` в React?

У каждого контрола свой проп для значения: чекбокс использует `checked` и читает `e.target.checked`, радиокнопка получает `checked={value === option}`, а `<select>` принимает `value` на самом `<select>`, а не `selected` на `<option>`.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72603)

### 4. Найдите баг: при вводе в поле в консоли появляется «A component is changing an uncontrolled input to be controlled».

```tsx
function NameField() {
  const [name, setName] = useState<string>();

  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="Your name"
    />
  );
}
```

Стейт начинается с `undefined`, поэтому на первом рендере у инпута нет `value` и React считает его uncontrolled; после первого символа `value` становится строкой, и инпут переключается в controlled. Инициализируйте стейт пустой строкой.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72604)

### 5. Почему `<input type="file">` в React всегда неконтролируемый и как показать превью выбранного файла и загрузить его?

Из соображений безопасности выбрать файл может только пользователь: скрипт не может задать `value` у поля выбора файла (разве что очистить его), поэтому React нечего контролировать. Выбор читают из `e.target.files` в `onChange`, превью показывают через `URL.createObjectURL`, а загружают файл внутри `FormData`.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/why-is-input-type-file-always-uncontrolled-in-react/)

### 6. Как валидировать форму в React и когда запускать валидацию: при изменении, при потере фокуса или при сабмите?

Валидируйте на клиенте ради быстрого фидбэка и всегда повторно на сервере, потому что клиентские проверки можно обойти. Хороший вариант по умолчанию: сначала проверять при сабмите, а поле, которое уже показало ошибку, перепроверять при каждом изменении, чтобы не ругать пользователя, пока он ещё печатает.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/how-do-you-validate-a-form-in-react/)

### 7. Зачем нужен React Hook Form вместо `useState` на каждое поле и как он сокращает ререндеры?

React Hook Form регистрирует инпуты как uncontrolled и читает их значения из DOM через ref, поэтому ввод текста не ререндерит компонент формы. Сверху он даёт то, что в самописных формах изобретают заново: валидацию, ошибки, отслеживание dirty и touched, состояние сабмита и массивы полей.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/why-use-react-hook-form-instead-of-usestate-for-every-field/)

### 8. Как валидировать форму схемой Zod в React Hook Form и что это даёт?

Опишите форму схемой Zod, передайте `zodResolver(schema)` в `useForm` и выведите тип TypeScript через `z.infer`. Тогда правила, тексты ошибок и тип живут в одном месте, а та же схема может проверять запрос на сервере.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/how-do-you-validate-a-form-with-a-zod-schema-in-react-hook-form/)

### 9. Что такое `Controller` в React Hook Form и когда он нужен вместо `register`?

`Controller` оборачивает controlled-компонент без нативного инпута, например date picker, react-select или компонент MUI, и связывает его `value` и `onChange` с формой. `register` работает только там, где можно повесить ref и DOM-события на настоящий инпут.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/what-is-controller-in-react-hook-form-and-when-do-you-need-it-instead/)

### 10. Как сделать в React Hook Form форму с динамическим списком полей (добавление и удаление строк)?

Используйте `useFieldArray({ control, name })`: он возвращает `fields` для рендера и `append`, `remove`, `insert`, `move` для изменения списка, а значения, ошибки и фокус остаются привязаны к нужной строке. Рендерьте каждую строку с `key={field.id}`, никогда не с индексом.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72609)

### 11. Найдите баг: форма редактирования показывает пустые поля, хотя данные пользователя уже загрузились.

```tsx
function EditProfile({ userId }: { userId: string }) {
  const { data: user } = useQuery({ queryKey: ['user', userId], queryFn: () => fetchUser(userId) });
  const { register, handleSubmit } = useForm<ProfileValues>({
    defaultValues: { name: user?.name ?? '', email: user?.email ?? '' },
  });

  return (
    <form onSubmit={handleSubmit(saveProfile)}>
      <input {...register('name')} />
      <input {...register('email')} />
      <button>Save</button>
    </form>
  );
}
```

`useForm` читает `defaultValues` один раз, на первом рендере, когда `user` ещё `undefined`, поэтому форма остаётся с пустыми строками и после того, как запрос завершился. Рендерите форму только тогда, когда данные есть, или передавайте их через опцию `values` или `reset`.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72619)

### 12. Как сделать многошаговую форму (мастер, wizard) и где хранить её состояние и валидацию между шагами?

Держите одно состояние формы для всех шагов выше компонентов шагов, чтобы значения переживали размонтирование шага, и перед переходом дальше проверяйте только поля текущего шага. При финальной отправке проверяйте всю схему целиком, а затем ещё раз на сервере.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/how-do-you-build-a-multi-step-form-a-wizard/)

### 13. Как сделать ошибки формы доступными для пользователей скринридеров и клавиатуры?

Свяжите каждую ошибку с её полем: поставьте инпуту `aria-invalid`, направьте `aria-describedby` на элемент с текстом ошибки, дайте каждому полю настоящий `<label>`, а после неудачного сабмита переведите фокус на первое невалидное поле.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72610)

### 14. Какие атрибуты инпутов помогают быстро заполнить форму на телефоне и почему `type="number"` плохо подходит для номера карты или кода из SMS?

Сообщите браузеру, что лежит в каждом поле: `type` и `inputMode` выбирают экранную клавиатуру, токены `autoComplete` позволяют браузеру и менеджерам паролей заполнить поле, а `enterKeyHint` задаёт подпись клавиши Enter. В JSX это camelCase-пропсы.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72622)

### 15. Что такое Actions в React 19 и что происходит, если передать функцию в `<form action>`?

Action представляет собой асинхронную функцию, которую React выполняет внутри транзишена и сам отслеживает её pending-состояние, ошибки и оптимистичные обновления. Если передать её в `<form action={fn}>`, при сабмите она вызывается с `FormData` формы, без `onSubmit` и `preventDefault`.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/what-are-actions-in-react-19/)

### 16. Что возвращает `useActionState` и как с его помощью показывать ошибки валидации из form action?

`useActionState(action, initialState)` возвращает `[state, formAction, isPending]`. Ваш action получает предыдущий стейт и `FormData` и возвращает следующий стейт, поэтому ошибки валидации или сообщение об успехе становятся обычным стейтом, который форма рендерит.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/what-does-useactionstate-return/)

### 17. Найдите баг: кнопка сабмита никогда не переключается на «Saving...», пока выполняется form action.

```tsx
import { useFormStatus } from 'react-dom';

function CommentForm({ post }: { post: (fd: FormData) => Promise<void> }) {
  const { pending } = useFormStatus();

  return (
    <form action={post}>
      <textarea name="text" />
      <button disabled={pending}>{pending ? 'Saving...' : 'Post'}</button>
    </form>
  );
}
```

`useFormStatus` вызывается в том же компоненте, который рендерит `<form>`, а он сообщает статус только родительской формы, поэтому здесь `pending` всегда `false`. Вынесите кнопку в отдельный компонент, который рендерится внутри формы.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72613)

### 18. Что увидит пользователь в каждом поле после успешного завершения этого form action?

```tsx
function PostForm({ save }: { save: (fd: FormData) => Promise<void> }) {
  const [tag, setTag] = useState('');

  return (
    <form action={save}>
      <input name="title" defaultValue="Draft" />
      <input name="tag" value={tag} onChange={(e) => setTag(e.target.value)} />
      <button>Save</button>
    </form>
  );
}
// The user types "Hooks" into title and "react" into tag, then clicks Save.
```

Поле title вернётся к «Draft», а поле tag сохранит «react». После успешного action React сбрасывает форму, и каждое uncontrolled-поле возвращается к своему `defaultValue`, а controlled-поле показывает то, что лежит в его стейте, а стейт никто не трогал.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72614)

### 19. Как работает `useOptimistic` и что происходит с оптимистичным значением, если action упал?

`useOptimistic(state, updateFn)` возвращает значение, равное `state`, пока вы не вызовете сеттер внутри action; после этого он сразу показывает ваше предполагаемое значение, пока этот action выполняется. Когда action заканчивается, значение возвращается к настоящему `state`, поэтому при ошибке догадка просто исчезает.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/how-does-useoptimistic-work/)

### 20. Как защитить форму, работающую с API, от двойного сабмита и ответов, пришедших не в том порядке?

Блокируйте второй сабмит, пока первый в процессе, и сделайте сервер устойчивым к дублям, которые всё равно прорвутся: отключайте кнопку по `isPending` или `isSubmitting` и отправляйте ключ идемпотентности, чтобы повторный запрос не создал второй заказ.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/how-do-you-prevent-double-submits-and-out-of-order-responses-in-a-form-that/)

### 21. Большая форма тормозит на каждое нажатие клавиши. Как найти причину и исправить?

Обычно на каждое нажатие ререндерится вся форма, потому что значения всех полей лежат в одном объекте стейта наверху. Снимите профиль в React DevTools Profiler, а затем сузьте то, что ререндерится от одного символа: сделайте поля uncontrolled или опустите стейт и подписки к тому полю, которое меняется.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/a-large-form-lags-on-every-keystroke/)

### 22. Когда достаточно form Actions из React 19, а когда всё же стоит взять React Hook Form?

Actions с `useActionState` закрывают формы, правила которых проверяются при сабмите, особенно вместе с server functions, где форма работает даже до загрузки JavaScript. React Hook Form по-прежнему выигрывает в насыщенных клиентских формах: валидация отдельных полей по ходу ввода, отслеживание dirty, массивы полей и много controlled-виджетов.

[Полный ответ →](https://irbisa.com/ru/topic/react-forms/#q-72618)
