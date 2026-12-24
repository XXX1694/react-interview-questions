# Тестирование React: вопросы на собеседовании

React Testing Library, Vitest и Jest, запросы и user-event, мок сети через MSW, тесты хуков, end-to-end на Playwright. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-testing/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что такое React Testing Library и что на практике означает «тестировать поведение, а не детали реализации»?

React Testing Library (RTL) рендерит компонент в DOM (jsdom в Vitest или Jest) и даёт искать элементы и взаимодействовать с ними, как пользователь: по роли, подписи и тексту. Тестировать поведение значит проверять то, что пользователь видит и может сделать, а не стейт, хуки или внутреннюю структуру.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-is-react-testing-library/)

### 2. Чем отличаются unit-, интеграционные и end-to-end тесты в React-приложении и сколько каких вы бы писали?

Unit-тест проверяет одну функцию или хук изолированно, интеграционный рендерит дерево компонентов с настоящими детьми и стейтом и подменяет только сеть, а E2E прогоняет всё приложение в браузере. В React основная ценность в интеграционных тестах.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-is-the-difference-between-unit-integration-and-end-to-end-tests-in-a-react/)

### 3. Что такое TDD, и когда во фронтенде окупается написание теста первым?

Разработка через тестирование (test-driven development) строится на коротком цикле: пишете тест на следующий кусок поведения и видите, что он падает (red), пишете минимум кода, чтобы он прошёл (green), затем чистите код, опираясь на тест как на страховку (refactor).

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-is-tdd-and-when-does-writing-the-test-first-pay-off-in-frontend-work/)

### 4. Vitest или Jest: что вы выберете для React-проекта в 2026 году и как его настроить?

Для проекта на Vite выбирают Vitest: он переиспользует конфиг и трансформации Vite, запускает ESM и TypeScript без Babel и сохраняет совместимый с Jest API (`describe`, `it`, `expect`, `vi.fn` вместо `jest.fn`). Jest уместен там, где он уже работает, например в React Native или большом legacy-наборе тестов.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/vitest-or-jest-which-would-you-pick-for-a-react-project-in-2026-and-how-do-you/)

### 5. Чем отличаются запросы `getBy`, `queryBy` и `findBy` в React Testing Library?

`getBy` возвращает элемент или бросает ошибку, если его нет, `queryBy` возвращает `null`, если элемента нет, а `findBy` возвращает промис, который повторяет поиск, пока элемент не появится или не истечёт таймаут (по умолчанию 1000 мс).

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-is-the-difference-between-getby-queryby-and-findby-queries-in-react/)

### 6. Какой запрос RTL использовать в первую очередь и почему `getByTestId` остаётся крайним вариантом?

Начинайте с `getByRole` плюс доступное имя, затем `getByLabelText` для полей формы, затем `getByText`; `getByTestId` нужен для элементов, которые пользователь никак иначе не опознает. Запросы по роли и подписи проверяют то, что видят вспомогательные технологии, так что проходящий тест заодно доказывает доступность разметки.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/which-rtl-query-should-you-reach-for-first/)

### 7. Найдите баг: тест, проверяющий, что сообщение об ошибке исчезло, падает с «Unable to find an element».

```tsx
test('clears the error after a valid email', async () => {
  const user = userEvent.setup();
  render(<SignupForm />);

  await user.type(screen.getByLabelText('Email'), 'nope');
  await user.tab();
  expect(screen.getByText('Enter a valid email')).toBeInTheDocument();

  await user.clear(screen.getByLabelText('Email'));
  await user.type(screen.getByLabelText('Email'), 'ada@example.com');
  expect(screen.getByText('Enter a valid email')).not.toBeInTheDocument();
});
```

`getByText` бросает ошибку сразу, как только элемента нет, поэтому до проверки дело не доходит: отсутствие нужно проверять через `queryByText`, который возвращает `null` и позволяет `not.toBeInTheDocument()` пройти.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/#q-73006)

### 8. Чем отличаются `userEvent` и `fireEvent` и почему предпочитают `userEvent`?

`fireEvent` отправляет одно синтетическое DOM-событие, а `userEvent` имитирует всё взаимодействие, которое производит браузер: клик состоит из событий pointer, mouse и focus, ввод даёт keydown, input и keyup на каждый символ. Так ловятся баги, которые `fireEvent` молча пропускает.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-is-the-difference-between-userevent-and-fireevent/)

### 9. Как тестировать асинхронный UI и что значит предупреждение «An update to X inside a test was not wrapped in act(...)»?

Дожидайтесь итогового состояния, которое увидит пользователь, через `findBy*` или `await waitFor(...)`. Предупреждение про `act` значит, что обновление стейта произошло уже после того, как тест перестал ждать, обычно из-за запроса или таймера, который завершился позже, и тест проверял промежуточный UI.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/how-do-you-test-asynchronous-ui/)

### 10. Найдите баг: этот тест проходит, даже когда компонент так и не показывает «Saved».

```tsx
test('shows a confirmation after save', async () => {
  const user = userEvent.setup();
  render(<Settings />);

  await user.click(screen.getByRole('button', { name: /save/i }));

  waitFor(() => {
    expect(screen.getByText('Saved')).toBeInTheDocument();
  });
});
```

`waitFor` возвращает промис, и его никто не ждёт, поэтому тестовая функция завершается сразу после клика и считается пройденной; падающая проверка выполняется позже, когда тест уже закончился.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/#q-73009)

### 11. Как мокать сетевые запросы в тестах компонентов и почему MSW обычно лучше, чем мок `fetch` или API-модуля?

MSW (Mock Service Worker) перехватывает запросы на уровне сети и отвечает из ваших обработчиков, поэтому компонент, его библиотека данных и настоящий `fetch` работают без изменений. Мок `fetch` или API-модуля подменяет боевой код и привязывает тесты к тому, как сделан запрос.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/how-do-you-mock-network-requests-in-component-tests/)

### 12. Как тестировать компонент, которому нужны провайдеры, например клиент TanStack Query, роутер или тема?

Напишите свою функцию рендера, которая оборачивает UI в те же провайдеры, что и приложение, создавая свежие экземпляры для каждого теста, и используйте её вместо голого `render` из RTL.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/how-do-you-test-a-component-that-needs-providers-such-as-a-tanstack-query/)

### 13. Как протестировать кастомный хук?

Если хук использует один компонент, тестируйте его через этот компонент. Если хук общий, тестируйте напрямую через `renderHook` из `@testing-library/react`: он рендерит крошечный компонент-хост и отдаёт последнее возвращённое значение в `result.current`.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/how-do-you-test-a-custom-hook/)

### 14. Что делают `vi.mock`, `vi.fn` и `vi.spyOn` и когда мокать модуль плохая идея?

`vi.fn` создаёт отдельную мок-функцию, `vi.spyOn` оборачивает существующий метод, чтобы следить за ним или подменить его и потом восстановить, а `vi.mock` подменяет целый модуль для всех импортов в тестовом файле. Мокайте границы, которыми вы не владеете, а не тот код, который тестируете.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-do-vi-mock-vi-fn-and-vi-spyon-do/)

### 15. Найдите баг: тестовый файл падает с `ReferenceError` ещё до запуска первого теста.

```typescript
import { vi, test, expect } from 'vitest';
import { getUser } from './api';
import { greet } from './greet';

const fakeGetUser = vi.fn().mockResolvedValue({ name: 'Ada' });
vi.mock('./api', () => ({ getUser: fakeGetUser }));

test('greets the user', async () => {
  expect(await greet(1)).toBe('Hello, Ada');
  expect(getUser).toHaveBeenCalledWith(1);
});
```

`vi.mock` поднимается в начало файла, выше строки `const fakeGetUser`, поэтому когда фабрика выполняется при загрузке `./api` поднятыми импортами, `fakeGetUser` ещё находится во временной мёртвой зоне (TDZ). Создавайте мок внутри `vi.hoisted`, который поднимается вместе с `vi.mock`.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/#q-73014)

### 16. Как тестировать код, который зависит от таймеров, например поле поиска с debounce?

Переключитесь на фейковые таймеры через `vi.useFakeTimers()`, скажите `userEvent` продвигать их (`advanceTimers: vi.advanceTimersByTime`), а затем явно сдвигайте часы внутри `act`. Тест выполняется мгновенно и проверяет точный момент срабатывания debounce.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/how-do-you-test-code-that-depends-on-timers-such-as-a-debounced-search-input/)

### 17. Когда снапшот-тесты полезны в React-кодовой базе и почему многие команды избегают больших снапшотов компонентов?

Снапшоты подходят для небольшого стабильного вывода, где любое изменение стоит просмотреть: сериализатор, текст ошибки, лучше всего как `toMatchInlineSnapshot`. Большие снапшоты компонентов ломаются на каждой правке разметки, обновляются через `-u` не глядя и перестают что-либо защищать.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/when-are-snapshot-tests-useful-in-a-react-codebase/)

### 18. Что показывает покрытие кода (coverage), и почему 100% покрытия не стоит делать целью для React-кодовой базы?

Покрытие показывает, какие строки, ветки и функции выполнились во время тестов. Оно говорит, что не протестировано, но не говорит, что протестированный код работает правильно: тест, который рендерит компонент и ничего не проверяет, всё равно его покрывает, поэтому цель в 100% поощряет запуск кода, а не его проверку.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-does-code-coverage-tell-you/)

### 19. Что такое Playwright, какие сценарии вы бы им покрывали и как он избегает нестабильности, которой славились старые E2E-инструменты?

Playwright управляет настоящими Chromium, Firefox и WebKit из тест-раннера и проверяет собранное приложение так, как это делает пользователь. Используйте его для немногих сценариев, которые никогда не должны ломаться целиком (вход, оплата, онбординг), а варианты оставьте более дешёвым тестам на RTL.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/what-is-playwright-which-flows-would-you-cover-with-it/)

### 20. Как тестировать Server Components и Server Actions, если Testing Library не умеет рендерить async Server Component?

Разделите работу по слоям: Server Actions и функции данных тестируйте как обычные async-функции в Vitest, Client Components через RTL, передавая им пропсы и фейковый action, а собранную страницу, где работают async-компоненты и протокол RSC, покрывайте Playwright на продакшен-сборке.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/#q-73021)

### 21. Набор тестов React медленный, а часть тестов случайно падает в CI. Как вы найдёте причины и исправите их?

Случайные падения почти всегда вызваны общим состоянием, реальным временем или асинхронностью без `await`, а медленность лишним рендерингом в каждом тесте. Сначала воспроизведите (отдельно, в перемешанном порядке, в цикле), затем уберите общую зависимость, а не добавляйте повторы и таймауты.

[Полный ответ →](https://irbisa.com/ru/topic/react-testing/your-react-test-suite-is-slow-and-some-tests-fail-randomly-in-ci/)
