# Производительность: вопросы на собеседовании

React.memo, useMemo и useCallback, React Compiler, разбиение кода и lazy, виртуализация списков, Profiler, Core Web Vitals, размер бандла. Senior · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-performance/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Какими основными способами можно ускорить React-приложение и в каком порядке их применять?

Сначала измерить, потом сокращать работу в таком порядке: отправлять меньше JavaScript (code splitting, более лёгкие зависимости), меньше рендерить (стейт пониже в дереве, виртуализация списков, мемоизация там, где Profiler показывает лишнюю работу) и держать главный поток свободным для ввода (transitions, отложенные значения).

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-are-the-main-ways-to-make-a-react-app-faster-and-in-what-order-would-you/)

### 2. Что делает `React.memo` и когда мемоизированный компонент всё равно ререндерится?

`React.memo` оборачивает компонент так, что React пропускает его ререндер, если родитель перерисовался с пропсами, поверхностно равными прежним (`Object.is` для каждого пропса). Компонент всё равно ререндерится, когда меняется его собственный стейт или контекст, который он читает.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-does-react-memo-do/)

### 3. Найдите баг: `Chart` обёрнут в `memo`, но Profiler показывает, что он ререндерится на каждое нажатие клавиши в поиске.

```tsx
const Chart = memo(function Chart({ options, onPointClick }: ChartProps) {
  return <canvas data-type={options.type} onClick={() => onPointClick(0)} />;
});

function Dashboard({ data }: { data: number[] }) {
  const [query, setQuery] = useState('');
  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <Chart
        options={{ type: 'line', data }}
        onPointClick={(i) => console.log(data[i])}
      />
    </>
  );
}
```

`Dashboard` при каждом рендере создаёт новый объект `options` и новую стрелочную функцию `onPointClick`, поэтому поверхностное сравнение в `memo` всегда видит изменённые пропсы и никогда не пропускает рендер.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/#q-73203)

### 4. Чего стоит мемоизация и когда `React.memo`, `useMemo` или `useCallback` делают только хуже?

Мемоизация меняет процессорное время на память и сложность: при каждом рендере всё равно выполняется сравнение пропсов или зависимостей, а старое значение остаётся в памяти. Она окупается только тогда, когда пропущенная работа дороже этого, и тихо перестаёт работать, если хотя бы один вход при каждом рендере получает новую ссылку.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-does-memoization-cost/)

### 5. Как избавиться от лишних ререндеров без мемоизации: опустить стейт ниже или передать компоненты через `children`?

Обновление стейта ререндерит только компонент, которому этот стейт принадлежит, и его потомков, поэтому часто меняющийся стейт стоит держать в самом маленьком компоненте, которому он нужен. Элементы, переданные как `children`, создал родитель, поэтому они не ререндерятся, когда меняется собственный стейт обёртки.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/how-can-you-stop-needless-re-renders-without-memoization-by-moving-state-down/)

### 6. Что такое React Compiler и делает ли он ненужными `useMemo`, `useCallback` и `React.memo`?

React Compiler (стабилен с версии 1.0 в октябре 2025) представляет собой Babel-плагин времени сборки, который анализирует компоненты и хуки и автоматически расставляет точечную мемоизацию. В новом коде он заменяет большинство ручных `useMemo`, `useCallback` и `memo`; они остаются как запасной выход.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-is-the-react-compiler/)

### 7. Как с помощью React DevTools Profiler узнать, какие компоненты ререндерятся и почему?

Запишите медленное взаимодействие в React DevTools Profiler и разберите flame graph каждого коммита: серые полосы не рендерились, цветные рендерились, и для каждой видно время. Включите «Record why each component rendered while profiling», чтобы увидеть причину: пропсы, стейт, хуки, контекст или ререндер родителя.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/how-do-you-find-out-which-components-re-render-and-why-using-the-react-devtools/)

### 8. Что такое code splitting и как `React.lazy` и `Suspense` загружают компонент по требованию?

Code splitting разбивает бандл на чанки, которые загружаются по мере надобности, а не сразу. `React.lazy(() => import('./Settings'))` превращает динамический импорт в компонент: его первый рендер приостанавливается (suspend), пока чанк скачивается, а ближайший `Suspense` показывает fallback.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-is-code-splitting/)

### 9. Найдите баг: ленивый редактор показывает fallback и теряет весь введённый текст при каждом ререндере родителя.

```tsx
function NotePage({ noteId }: { noteId: string }) {
  const [saved, setSaved] = useState(false);
  const Editor = lazy(() => import('./Editor'));

  return (
    <Suspense fallback={<p>Loading editor...</p>}>
      <Editor noteId={noteId} onSave={() => setSaved(true)} />
      {saved && <p>Saved</p>}
    </Suspense>
  );
}
```

`lazy` вызывается внутри компонента, поэтому каждый рендер создаёт новый тип компонента. React видит на том же месте другой тип, размонтирует старый `Editor` вместе с его стейтом и снова приостанавливается на новом.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/#q-73209)

### 10. Найдите баг: график подгружается через `lazy`, но вся библиотека графиков всё равно лежит в основном бандле.

```tsx
// Dashboard.tsx
import { lazy, Suspense, useState } from 'react';
import { CHART_COLORS } from './RevenueChart';

const RevenueChart = lazy(() => import('./RevenueChart'));

export function Dashboard() {
  const [show, setShow] = useState(false);
  return (
    <div style={{ borderColor: CHART_COLORS.primary }}>
      <button onClick={() => setShow(true)}>Show revenue</button>
      {show && (
        <Suspense fallback={<p>Loading chart...</p>}>
          <RevenueChart />
        </Suspense>
      )}
    </div>
  );
}
```

`Dashboard` ещё и статически импортирует `CHART_COLORS` из `./RevenueChart`, поэтому этот модуль вместе с библиотекой графиков, которую он импортирует, обязан оказаться в одном чанке с `Dashboard`. Динамический `import()` не может вынести модуль, который где-то импортирован статически.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/#q-73210)

### 11. Что такое виртуализация списка (windowing), когда она нужна и как работает?

Виртуализация рендерит только строки, видимые в области прокрутки, плюс небольшой запас (overscan), и размещает их внутри распорки высотой во весь список. Тогда список на 50 000 строк обходится React и DOM в несколько десятков строк.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-is-list-virtualization-windowing-when-do-you-need-it/)

### 12. Что такое Core Web Vitals (LCP, INP, CLS) и что в React-приложении обычно ухудшает каждую из метрик?

Core Web Vitals представляют собой три полевые метрики Google, которые оценивают по 75-му перцентилю реальных визитов: LCP (показ основного контента, хорошо до 2,5 с), INP (реакция на ввод, хорошо до 200 мс, в 2024 году заменила FID) и CLS (стабильность вёрстки, хорошо до 0,1).

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-are-the-core-web-vitals-lcp-inp-cls/)

### 13. Что делают `<link rel="preload">`, `prefetch` и `preconnect`, и как их используют API `preload` и `preinit` из React 19?

Они заранее сообщают браузеру о запросах, которые он нашёл бы позже: `preload` загружает файл, нужный текущей странице, `prefetch` загружает файл, который может понадобиться при следующей навигации, с самым низким приоритетом, а `preconnect` заранее открывает соединение с origin. В React 19 для большинства из них есть функции из `react-dom`.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/what-do-link-rel-preload-prefetch-and-preconnect-do/)

### 14. Как загружать веб-шрифты без невидимого текста и сдвигов вёрстки?

Показывайте текст запасным шрифтом сразу с `font-display: swap` (или `optional`), получайте файл шрифта пораньше, размещая у себя небольшой WOFF2 и предзагружая его, и подгоняйте метрики запасного шрифта через `size-adjust`, чтобы подмена не сдвигала текст.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/#q-73219)

### 15. Когда в React-приложении стоит переносить работу в Web Worker, и как с ним общаться?

Когда чистые вычисления блокируют главный поток дольше примерно 50 мс: разбор большого CSV или JSON, сортировка или фильтрация десятков тысяч строк, построение поискового индекса, обработка изображения. Компонент отправляет входные данные через `postMessage` и обновляет состояние, когда приходит сообщение с результатом.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/when-would-you-move-work-to-a-web-worker-in-a-react-app/)

### 16. Почему клик или ввод в React-приложении ощущается медленным (плохой INP) и как разбить долгую работу рендера?

INP измеряет задержку от ввода до следующей отрисовки, и он плохой, когда главный поток блокирует длинная задача: обычно большой синхронный ререндер, тяжёлая работа в обработчике события или сторонние скрипты. Решение в том, чтобы сначала отрисовать срочную обратную связь, а остальное убрать с дороги.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/why-does-a-click-or-keystroke-feel-slow-poor-inp-in-a-react-app/)

### 17. Что делает компонент `<Activity>`, появившийся в React 19.2, и как он ускоряет навигацию?

`<Activity mode="hidden">` скрывает поддерево, не размонтируя его: React сохраняет его стейт и DOM, выполняет очистку эффектов и рендерит обновления для него с самым низким приоритетом. Переключение обратно в `visible` происходит мгновенно и сохраняет позицию скролла, введённый текст и загруженные данные.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/#q-73214)

### 18. Как измерять производительность React-приложения в продакшене, а не на своей машине?

Собирать метрики реальных пользователей (RUM): библиотека `web-vitals` сообщает LCP, INP и CLS из браузера каждого посетителя, вы отправляете их через `navigator.sendBeacon` на эндпоинт аналитики и следите за 75-м перцентилем по страницам и классам устройств.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/how-do-you-measure-a-react-apps-performance-in-production-rather-than-on-your/)

### 19. Как понять, из-за чего React-бандл получился большим, и как его уменьшить?

Сначала измерить визуализатором бандла (`rollup-plugin-visualizer` для Vite, `webpack-bundle-analyzer` или `source-map-explorer` по собранным source map), потом убрать самое крупное: тяжёлые зависимости, код, которому место в ленивых чанках, и код, который не удалил tree shaking.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/how-do-you-find-out-what-makes-a-react-bundle-large/)

### 20. Таблица на 5000 строк зависает при каждом нажатии клавиши в поле фильтра. Расскажите, как вы будете искать причину и исправлять.

Воспроизвести с замедлением CPU, записать нажатие клавиши в React Profiler и панели Performance, чтобы понять, уходит ли время на рендер React, на layout или на собственный код, и исправить самое дорогое; обычно это рендер всех 5000 строк на каждое нажатие.

[Полный ответ →](https://irbisa.com/ru/topic/react-performance/a-table-with-5-000-rows-freezes-on-every-keystroke-in-its-filter-box/)
