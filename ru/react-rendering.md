# Рендеринг и reconciliation: вопросы на собеседовании

Что вызывает рендер, фазы render и commit, reconciliation и key, Fiber, конкурентный рендеринг, transitions, Suspense, гидратация. Senior · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/react-rendering/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что заставляет React-компонент перерендериться?

Компонент рендерится, когда меняется его собственный стейт, когда рендерится его родитель или когда меняется контекст, который он читает. Изменение пропсов само по себе не является триггером: пропсы меняются только потому, что отрендерился родитель.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-causes-a-react-component-to-re-render/)

### 2. Чем отличаются React-элемент, компонент и экземпляр компонента?

Компонент представляет собой функцию, которую вы пишете; элемент является простым неизменяемым объектом (`type`, `props`, `key`), который создаёт JSX, чтобы описать, что рендерить; экземпляр означает то, что React хранит для элемента, смонтированного на позиции в дереве: fiber с его стейтом, хуками и эффектами.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-is-the-difference-between-a-react-element-a-component-and-a-component/)

### 3. Чем отличаются фаза рендера и фаза коммита в React?

В фазе рендера React вызывает ваши компоненты и вычисляет, что изменилось; в фазе коммита он применяет эти изменения к DOM и запускает refs и эффекты. Рендер обязан быть чистым, потому что его можно приостановить, повторить или выбросить; коммит синхронный и всегда выполняется до конца.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-is-the-difference-between-the-render-phase-and-the-commit-phase-in-react/)

### 4. В каком порядке появятся эти логи при монтировании (без `StrictMode`) и почему?

```tsx
function Child() {
  console.log('Child render');
  useLayoutEffect(() => console.log('Child layout effect'), []);
  useEffect(() => console.log('Child effect'), []);
  return <p>child</p>;
}

function Parent() {
  console.log('Parent render');
  useLayoutEffect(() => console.log('Parent layout effect'), []);
  useEffect(() => console.log('Parent effect'), []);
  return <Child />;
}
```

`Parent render`, `Child render`, `Child layout effect`, `Parent layout effect`, `Child effect`, `Parent effect`. Рендер идёт сверху вниз, потому что родитель должен выполниться, чтобы получить своих детей; эффекты выполняются снизу вверх во время и после коммита, поэтому эффект родителя видит уже смонтированных детей.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73104)

### 5. Что такое reconciliation и какие эвристики использует React при сравнении двух деревьев элементов?

Reconciliation (согласование) сравнивает дерево элементов нового рендера с предыдущим и решает, какие DOM-узлы сохранить, обновить или заменить. React делает это за O(n) с помощью двух эвристик: элемент другого типа означает другое поддерево, а `key` идентифицирует детей между рендерами.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-is-reconciliation-and-which-heuristics-does-react-use-to-diff-two-element/)

### 6. Сколько раз `Expensive` напишет в лог после трёх кликов по кнопке и почему?

```tsx
function Expensive() {
  console.log('Expensive render');
  return <p>Heavy chart</p>;
}

function Counter({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Clicked {count}</button>
      {children}
    </div>
  );
}

export default function App() {
  return <Counter><Expensive /></Counter>;
}
```

Один раз, при монтировании: `Expensive` создаётся в `App` и попадает в `Counter` как `children`, поэтому при ререндере `Counter` проп `children` остаётся тем же объектом, и React его пропускает. В разработке под `StrictMode` лог при монтировании появится дважды из-за двойного вызова рендера.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73106)

### 7. Что произойдёт, если вызвать сеттер стейта во время рендера, и когда это допустимый приём?

React выбрасывает результат, который компонент только что вернул, и сразу вызывает его снова с новым стейтом, до рендера детей и до коммита. Это допустимо только под условием, которое останавливает повтор, чтобы скорректировать стейт при смене пропса; безусловный вызов зацикливается до ошибки «Too many re-renders».

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73107)

### 8. Что такое конкурентный рендеринг и что изменилось в React 18?

Конкурентный рендеринг позволяет React готовить новый UI в фоне, приостанавливать его ради чего-то более срочного и выбрасывать, если он больше не нужен. React 18 включил его для всех приложений на `createRoot`, но действует он только на обновления, которые вы пометили как несрочные.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-is-concurrent-rendering/)

### 9. Чем рендер обновления внутри `startTransition` отличается от срочного обновления и что произойдёт, если пользователь печатает во время этого рендера?

Срочное обновление рендерится синхронно и коммитится до следующего кадра; transition рендерится в фоне, может быть прерван и держит текущий UI, пока новый не готов. Если пользователь печатает посреди transition, React бросает этот рендер, коммитит нажатие и запускает transition заново.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/how-does-an-update-inside-starttransition-render-differently-from-an-urgent/)

### 10. Что делает `useDeferredValue` и когда его стоит использовать вместо debounce?

`useDeferredValue(value)` во время срочного рендера возвращает предыдущее значение, а затем в фоне ререндерит с новым, поэтому медленная часть UI отстаёт от быстрого ввода, не блокируя его. Используйте его для дорогого рендеринга, а debounce для случаев, когда дорогим является сетевой запрос.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-does-usedeferredvalue-do/)

### 11. Что происходит внутри React, когда компонент приостанавливается (suspend), и что изменилось в React 19?

Компонент приостанавливается, когда читает что-то ещё загружающееся: React прекращает рендерить это поддерево, показывает fallback ближайшей границы `Suspense` и повторяет рендер, когда ожидаемый промис завершится. React 19 сразу коммитит этот fallback, а приостановленных соседей пре-рендерит уже потом.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-happens-inside-react-when-a-component-suspends/)

### 12. Что такое гидратация и что добавляет выборочная гидратация (selective hydration) в React 18 и новее?

Гидратация означает, что React на клиенте берёт HTML, отрендеренный на сервере, строит своё дерево поверх существующего DOM и навешивает обработчики, а не создаёт DOM заново. Выборочная гидратация гидратирует каждую границу `Suspense` отдельно, начиная с той, с которой взаимодействует пользователь.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-is-hydration-and-what-does-selective-hydration-add-in-react-18-and-later/)

### 13. Что такое React Fiber и какую проблему он решил?

Fiber представляет собой reconciler React начиная с 16-й версии: каждый экземпляр элемента становится fiber-узлом, единицей работы, которую React может приостановить, продолжить или выбросить. Старый stack reconciler обходил всё дерево одним синхронным рекурсивным вызовом, и большое обновление блокировало ввод до своего конца.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/what-is-react-fiber/)

### 14. Как React согласует (reconcile) переупорядоченный список с ключами и какая перестановка для него самая дорогая?

React проходит новых детей слева направо, переиспользует fiber с тем же ключом и перемещает DOM-узел, только когда его элемент теперь стоит после того, который раньше шёл за ним. Худший случай: перенос последнего элемента в начало. React оставляет этот элемент на месте и перемещает все остальные узлы после него.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73114)

### 15. Как React внутри планирует обновления и расставляет приоритеты: что такое lanes и time slicing?

Каждому обновлению назначается lane, бит в битовой маске, который кодирует его приоритет, и React всегда сначала рендерит самые срочные ожидающие lanes. Несрочные lanes рендерятся порциями примерно по 5 мс, после чего React уступает поток браузеру и проверяет, не пришло ли что-то срочнее.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73115)

### 16. Что такое сигналы в Solid, Preact или Angular, и почему React перерендеривает компоненты вместо точечных (fine-grained) обновлений?

Сигнал представляет собой реактивное значение, которое запоминает, кто его читает: при изменении обновляются только эффекты и DOM-привязки, которые его читали, а функция компонента заново не запускается. React вместо этого перезапускает компонент с новым снимком состояния и сравнивает результат, обменивая лишнюю работу на более простую модель.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73119)

### 17. Почему навигация, обёрнутая в transition, оставляет на экране старую страницу вместо fallback у `Suspense` и как управлять тем, какие fallback-и появляются?

Во время transition React отказывается прятать уже видимый контент: если новый экран приостанавливается внутри границы, которая уже показывает контент, React держит старый UI (с `isPending` равным `true`), пока не придут данные. Границы, которые монтируются впервые, по-прежнему показывают свои fallback-и.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73116)

### 18. Найдите баг: переключение вкладки обёрнуто в `startTransition`, но после `await` старая вкладка исчезает и мелькает fallback от Suspense.

```tsx
function Tabs() {
  const [tab, setTab] = useState<'about' | 'posts'>('about');
  const [isPending, startTransition] = useTransition();

  function selectTab(next: 'about' | 'posts') {
    startTransition(async () => {
      await saveLastTab(next);
      setTab(next);
    });
  }

  return (
    <>
      <TabBar active={tab} pending={isPending} onSelect={selectTab} />
      <Suspense fallback={<Spinner />}>{tab === 'about' ? <About /> : <Posts />}</Suspense>
    </>
  );
}
```

`setTab` выполняется после `await`, вне синхронной области `startTransition`, поэтому React считает его обычным срочным обновлением. Срочное обновление, из-за которого `Posts` приостанавливается, скрывает уже показанную вкладку и выводит fallback; оберните обновление после `await` в отдельный `startTransition`.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73120)

### 19. Что делает `flushSync` и когда он действительно нужен?

`flushSync(fn)` из `react-dom` синхронно рендерит и коммитит обновления, сделанные внутри `fn`, поэтому после возврата DOM уже обновлён. Он нужен только тогда, когда императивный код сразу после обновления должен увидеть новый DOM: прокрутить к новому элементу, измерить его или передать в библиотеку не на React.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73117)

### 20. Что происходит, когда компонент бросает ошибку во время рендера, и что такое `onCaughtError`, `onUncaughtError` и `onRecoverableError` в React 19?

React поднимается до ближайшего error boundary и рендерит его fallback; если границы нет, он размонтирует весь корень, и страница становится пустой. React 19 сообщает о каждой такой ошибке один раз через опции корня: `onCaughtError`, если её обработала граница, и `onUncaughtError`, если нет.

[Полный ответ →](https://irbisa.com/ru/topic/react-rendering/#q-73118)
