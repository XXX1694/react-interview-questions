# Инструменты и сборка фронтенда: вопросы на собеседовании

Бандлеры, Vite и webpack, esbuild, SWC и Babel, tree shaking, Fast Refresh, source maps, переменные окружения, целевые браузеры и полифилы, npm, semver и lockfile, линтинг, безопасность зависимостей. Middle · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/frontend-tooling/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что делает бандлер и зачем собирать бандл для продакшена, если браузеры уже поддерживают ES-модули?

Бандлер начинает с входного файла, проходит по всем `import`, преобразует то, что браузер не может выполнить как есть (TypeScript, JSX, импорты CSS, картинки), и записывает несколько оптимизированных файлов. Нативные ES-модули работают, но приложение без сборки грузит сотни файлов медленной цепочкой запросов.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/what-does-a-bundler-do/)

### 2. Как работают переменные окружения в приложении на Vite и почему ключ из `VITE_API_KEY` виден каждому пользователю?

Vite читает файлы `.env` во время сборки и подставляет вместо каждого обращения `import.meta.env.VITE_*` его буквальное значение прямо в итоговый JavaScript. Этот JavaScript скачивает каждый посетитель, поэтому всё с префиксом `VITE_` публично, а переменные без префикса в клиентский код не попадают.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/how-do-environment-variables-work-in-a-vite-app/)

### 3. Чем отличаются зависимости `dependencies`, `devDependencies` и `peerDependencies` в файле `package.json`?

`dependencies` нужны вашему коду во время работы, `devDependencies` нужны только для сборки, тестов и линтинга, а `peerDependencies` описывают пакеты, которые библиотека ожидает получить от приложения-хоста, чтобы у приложения и библиотеки была одна общая копия.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/what-is-the-difference-between-dependencies-devdependencies/)

### 4. Что означают `^1.2.3` и `~1.2.3` в `package.json` и зачем коммитить lock-файл и запускать `npm ci` в CI?

`^1.2.3` принимает любую `1.x.x` начиная с `1.2.3` (новые минорные версии и патчи), `~1.2.3` принимает только патчи `1.2.x`. Lock-файл записывает точную версию и контрольную сумму каждого пакета в дереве, а `npm ci` ставит ровно их, поэтому на каждой машине и в каждой сборке оказывается один и тот же код.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/what-do-1-2-3-and-1-2-3-mean-in-package-json/)

### 5. Как Vite работает в разработке и при продакшен-сборке и почему его дев-сервер стартует быстрее, чем у webpack?

В разработке Vite не собирает ваш код в бандл: он один раз пре-бандлит зависимости, а исходники отдаёт как нативные ES-модули и преобразует каждый файл в момент запроса браузера. webpack собирает в бандлы весь граф зависимостей до того, как отдаст первую страницу, поэтому время его старта растёт вместе с приложением.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/how-does-vite-work-in-development-and-in-a-production-build/)

### 6. Что такое Hot Module Replacement и как React Fast Refresh сохраняет стейт компонента, когда вы сохраняете файл?

HMR подменяет изменённый модуль на работающей странице без перезагрузки: дев-сервер присылает изменение по WebSocket, а ближайший модуль, который принимает обновления, применяет его. Fast Refresh служит слоем React поверх HMR: он перерисовывает изменённые компоненты с новым кодом и сохраняет их стейт.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/what-is-hot-module-replacement/)

### 7. Найдите баг: каждая правка `ThemeProvider.tsx` перезагружает всю страницу и стирает наполовину заполненную форму вместо горячего обновления.

```tsx
// ThemeProvider.tsx (main.tsx renders <ThemeProvider><App /></ThemeProvider>)
import { createContext, useContext, type ReactNode } from 'react';

export const ThemeContext = createContext<'light' | 'dark'>('light');

export function ThemeProvider({ children }: { children: ReactNode }) {
  return <ThemeContext value="dark">{children}</ThemeContext>;
}

export function useTheme() {
  return useContext(ThemeContext);
}
```

Файл экспортирует объект `ThemeContext` и хук `useTheme` рядом с компонентом, поэтому Fast Refresh не может обновить его на месте. Vite пишет «Could not Fast Refresh ("ThemeContext" export is incompatible)» и передаёт обновление выше, в `main.tsx`, который принять его не может, и страница перезагружается.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/#q-75307)

### 8. Чем в webpack лоадер отличается от плагина?

Лоадер преобразует по одному файлу в момент, когда webpack его импортирует, например TypeScript в JavaScript или Sass в CSS. Плагин подключается к компиляции и работает со сборкой целиком: генерирует HTML-страницу, выносит CSS в файлы, задаёт константы или анализирует бандл.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/in-webpack-what-is-the-difference-between-a-loader-and-a-plugin/)

### 9. Чем транспиляция отличается от бандлинга и что делают Babel, SWC, esbuild и `tsc` в сборке React-приложения?

Транспиляция переписывает синтаксис одного файла в другую форму (TypeScript и JSX в обычный JavaScript, новый синтаксис в более старый), а бандлинг проходит по импортам между файлами и собирает результат в чанки. Babel, SWC и esbuild транспилируют, не проверяя типы; типы проверяет только `tsc`.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/what-is-the-difference-between-transpiling-and-bundling/)

### 10. Какие из этих импортов бандлер может удалить через tree shaking и что мешает удалить остальные?

```typescript
// utils.ts exports formatPrice and parseCsv
import { formatPrice } from './utils';
// lodash ships CommonJS, lodash-es ships ES modules with "sideEffects": false
import { debounce } from 'lodash';
import { throttle } from 'lodash-es';
// dates.ts exports 40 small date helpers
import * as dates from './dates';
// setupI18n.ts calls i18n.init() at the top level
import './setupI18n';

export function bind(input: HTMLInputElement, helper: keyof typeof dates) {
  const fmt = dates[helper]; // chosen at runtime
  input.oninput = debounce(() => fmt(input.value), 300);
  window.onscroll = throttle(() => console.log(formatPrice(9.99)), 100);
}
```

Удаляются только неиспользуемый `parseCsv` из `./utils` и ненужные части `lodash-es`. `lodash` попадает в бандл целиком, потому что распространяется в формате CommonJS, все хелперы из `dates` остаются, потому что `dates[helper]` может обратиться к любому из них, а `./setupI18n` остаётся, потому что его импортируют ради побочного эффекта.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/#q-75310)

### 11. Зачем продакшен-сборка добавляет хеш в имя каждого файла и когда файл кладут в `public/`, а не импортируют?

Хеш вычисляется по содержимому файла, поэтому файл сохраняет свой URL, пока содержимое не изменится, и получает новый, когда оно меняется. Тогда сервер может кэшировать `assets/*` навсегда, а `index.html`, единственный файл, который ссылается на актуальные хеши, перепроверяется при каждом визите.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/why-does-a-production-build-put-a-hash-in-every-file-name/)

### 12. Что такое source maps и нужно ли выкладывать их в продакшен?

Source map (карта исходного кода) представляет собой файл `.map`, который сопоставляет каждую позицию в минифицированном бандле с исходным файлом, строкой и именем, чтобы DevTools и трекеры ошибок показывали ваш настоящий код. В продакшене обычно поступают так: генерируют их, загружают в трекер ошибок и не отдают публично.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/what-are-source-maps/)

### 13. Как решить, какие браузеры поддерживать, и как связаны `browserslist`, транспиляция синтаксиса и полифилы?

Решайте по аналитике ваших пользователей и требованиям бизнеса, запишите решение в виде запроса `browserslist` и дайте инструментам работать от него: транспайлеры переписывают новый синтаксис под эти браузеры, а полифилы добавляют API, которых в них нет. Один транспайлер недостающую функцию не добавит.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/how-do-you-decide-which-browsers-to-support/)

### 14. Чем отличаются npm, Yarn и pnpm и что такое фантомная зависимость?

Все три ставят пакеты из реестра npm, а различаются тем, как раскладывают `node_modules`. npm и Yarn Classic поднимают (hoist) пакеты в одну плоскую папку, а pnpm подключает их ссылками из общего хранилища, поэтому коду доступно только то, что объявлено. Фантомная зависимость означает пакет, который вы импортируете, не объявив его.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/how-do-npm-yarn-and-pnpm-differ/)

### 15. Что ловит ESLint такого, чего не ловит TypeScript, и как разделить работу между ESLint, Prettier и `tsc` в CI?

TypeScript проверяет, что типы сходятся, а ESLint проверяет шаблоны, которые проходят проверку типов, но оказываются багами или плохой практикой: хук, вызванный по условию, пропущенная зависимость эффекта, промис, который никто не ждёт. Prettier только форматирует. У каждого инструмента своя задача, и CI запускает все три отдельными проверками.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/what-does-eslint-catch-that-typescript-does-not/)

### 16. Что делает поле `exports` в `package.json` и почему пакет иногда ломается при импорте из ESM или CommonJS?

`exports` задаёт публичную карту точек входа пакета: все пути, которые можно импортировать, и для каждого условия (`types`, `import`, `require`, `default`) файл, в который путь разрешается; всё, чего нет в списке, импортировать нельзя. Большинство поломок ESM и CommonJS сводится к файлу, реальный формат которого отличается от того, что ждут потребитель или его типы.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/#q-75316)

### 17. Дев-сервер стартует минуту, а продакшен-сборка идёт десять. Как найти причину и ускорить их?

Сначала измерьте, а потом меняйте: засеките каждый шаг отдельно и профилируйте бандлер. Обычно причиной оказывается медленный трансформ на каждом файле (часто Babel), проверка типов или линтинг внутри сборки, огромные barrel-импорты, устаревший тулчейн или холодный кэш в CI.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/the-dev-server-takes-a-minute-to-start-and-the-production-build-takes-ten/)

### 18. Как защитить фронтенд-проект от скомпрометированного или вредоносного npm-пакета?

Относитесь к каждой зависимости как к коду, который могут перехватить: ставьте только то, что закреплено в lock-файле, не торопитесь брать только что вышедшие версии, блокируйте install-скрипты, держите секреты вне досягаемости установки и не раздувайте список зависимостей. Одной меры недостаточно.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-tooling/how-do-you-protect-a-frontend-project-from-a-compromised-or-malicious-npm/)
