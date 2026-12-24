# Веб-платформа и безопасность: вопросы на собеседовании

Как браузер рисует страницу, DOM и события, CSS-раскладка, доступность, HTTP и кэширование, XSS, CSP и CORS, cookies, токены и OAuth, хранилища. Middle · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/web-platform/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Как работает распространение событий в DOM и что такое делегирование событий?

Событие DOM проходит три фазы: погружение (capture, от `window` вниз к цели), цель (target) и всплытие (bubble, обратно вверх к `window`). Делегирование вешает один обработчик на общего предка и через `event.target` определяет, по какому потомку кликнули, вместо обработчика на каждом потомке.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/how-does-event-propagation-work-in-the-dom/)

### 2. Чем отличаются `<script>`, `<script async>` и `<script defer>`?

Обычный `<script>` останавливает разбор HTML, пока не загрузится и не выполнится. `async` загружается параллельно и выполняется сразу по прибытии, в любом порядке; `defer` загружается параллельно и выполняется в порядке документа после окончания разбора, прямо перед `DOMContentLoaded`.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-the-difference-between-script-script-async-and-script-defer/)

### 3. Как браузер решает, какое CSS-правило победит, если элементу подходят несколько правил?

Каскад сравнивает по очереди: источник стилей и `!important`, каскадные слои (`@layer`), специфичность и в конце порядок в коде, где побеждает более позднее правило. Специфичность считает сначала id, потом классы, атрибуты и псевдоклассы, потом имена элементов и псевдоэлементы.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/how-does-the-browser-decide-which-css-rule-wins-when-several-rules-match/)

### 4. Когда использовать Flexbox, а когда CSS Grid?

Flexbox раскладывает элементы в одном измерении (строка или колонка), и раскладку определяет размер контента; Grid раскладывает строки и колонки сразу, а дорожки задаёт контейнер. Тулбары и списки чипов делают на Flexbox, раскладку страницы и галереи карточек на Grid.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/when-do-you-use-flexbox-and-when-css-grid/)

### 5. Чем отличаются хранилища `localStorage`, `sessionStorage`, cookies и база данных IndexedDB?

`localStorage` и `sessionStorage` синхронно хранят строки, около 5 МБ на origin; первый живёт постоянно, второй пока открыта вкладка. Cookies крошечные (около 4 КБ) и уходят на сервер с каждым подходящим запросом; IndexedDB служит асинхронной базой для больших структурированных данных.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-the-difference-between-localstorage-sessionstorage-cookies/)

### 6. Чем отличаются `GET`, `POST`, `PUT`, `PATCH` и `DELETE` и какие из них безопасные и идемпотентные?

`GET` читает, `POST` создаёт ресурс или запускает действие, `PUT` заменяет ресурс телом запроса, `PATCH` меняет его часть, `DELETE` удаляет. Безопасные методы (`GET`, `HEAD`, `OPTIONS`) ничего не меняют; идемпотентные (безопасные плюс `PUT` и `DELETE`) при повторе оставляют то же состояние.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-the-difference-between-get-post-put-patch-and-delete/)

### 7. С какими HTTP-кодами ответа фронтенд-разработчик сталкивается чаще всего и чем отличаются 401 и 403, а также 301, 302 и 304?

Первая цифра задаёт класс: 2xx успех, 3xx редирект, 4xx проблема с запросом, 5xx сбой на сервере. 401 означает, что сервер не знает, кто вы, а 403 означает, что знает, но отказывает; 301 означает постоянный редирект, 302 временный, а 304 сообщает, что ваша копия в кеше ещё актуальна.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/which-http-status-codes-does-a-frontend-developer-meet-most/)

### 8. Что изменилось при переходе с HTTP/1.1 на HTTP/2 и HTTP/3 и как это влияет на бандлинг и шардирование доменов?

HTTP/2 передаёт много запросов параллельно по одному TCP-соединению со сжатыми заголовками, а HTTP/3 переносит ту же модель на QUIC поверх UDP, поэтому один потерянный пакет больше не тормозит все потоки. Шардирование доменов теперь вредит, а число файлов больше не повод для одного большого бандла.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-changed-from-http-1-1-to-http-2-and-http-3/)

### 9. По этим заголовкам ответов: какие ответы браузер переиспользует без запроса, какие перепроверяет, а какие никогда не сохраняет?

```plaintext
GET /assets/index-3f9c1a.js
Cache-Control: public, max-age=31536000, immutable

GET /index.html
Cache-Control: no-cache
ETag: "v42"

GET /api/me
Cache-Control: no-store

GET /api/products?page=1
Cache-Control: max-age=60, stale-while-revalidate=300
```

Скрипт переиспользуется год без запросов; `index.html` сохраняется, но перепроверяется перед каждым использованием ценой ответа `304`; `/api/me` не сохраняется никогда; список товаров берётся из кеша 60 секунд, потом ещё до 300 секунд отдаётся устаревшим, пока фоновый запрос его обновляет.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/#q-73521)

### 10. Что такое service worker и как фазы install, waiting и activate влияют на выкладку новой версии веб-приложения?

Service worker представляет собой скрипт, который браузер запускает отдельно от страницы, между ней и сетью: он получает событие `fetch` на каждый запрос в своём scope и может ответить из Cache Storage даже офлайн. Новая версия ставится в фоне, но ждёт, пока не закроются все вкладки со старой.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-a-service-worker/)

### 11. Что происходит, когда вы вводите URL в браузере и нажимаете Enter?

Браузер находит IP домена через DNS, открывает соединение TCP или QUIC, согласует TLS, отправляет HTTP-запрос и получает HTML. Затем он разбирает HTML, загружает CSS, скрипты и картинки, строит DOM и CSSOM и выполняет layout, paint и композитинг, чтобы показать пиксели.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-happens-when-you-type-a-url-into-the-browser-and-press-enter/)

### 12. Как браузер превращает HTML и CSS в пиксели (critical rendering path)?

Браузер разбирает HTML в DOM, а CSS в CSSOM, объединяет их в render tree из видимых узлов, вычисляет размер и положение каждого блока (layout), рисует пиксели каждого слоя (paint) и отдаёт GPU собрать слои в итоговый кадр (composite).

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/how-does-the-browser-turn-html-and-css-into-pixels-the-critical-rendering-path/)

### 13. Чем reflow отличается от repaint и что такое layout thrashing?

Reflow (layout) пересчитывает размер и положение элементов и стоит дорого; repaint перерисовывает пиксели без изменения геометрии. Layout thrashing возникает, когда код в цикле чередует запись в DOM и чтение layout, и каждое чтение вызывает синхронный reflow.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-the-difference-between-reflow-and-repaint/)

### 14. В каком порядке этот код выведет сообщения, когда пользователь нажмёт на кнопку?

```typescript
const outer = document.querySelector('#outer')!;
const button = document.querySelector('#outer button')!;

outer.addEventListener('click', () => console.log('outer bubble'));
outer.addEventListener('click', () => console.log('outer capture'), { capture: true });
button.addEventListener('click', () => console.log('button'));
document.addEventListener('click', () => console.log('document'));
```

`outer capture`, `button`, `outer bubble`, `document`: обработчики погружения срабатывают по пути вниз от `window` к цели, затем обработчики самой цели, затем обработчики всплытия по пути обратно вверх.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/#q-73509)

### 15. Почему `z-index: 9999` иногда не поднимает элемент наверх?

`z-index` упорядочивает элементы только внутри одного контекста наложения (stacking context). Если предок создаёт свой контекст (`transform`, `opacity` меньше 1, `filter`, `position` с `z-index`, `isolation`), его потомки не поднимутся выше соседей этого предка при любом своём `z-index`.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/why-does-z-index-9999-sometimes-fail-to-put-an-element-on-top/)

### 16. Что нужно, чтобы React-приложение было доступным (accessibility)?

Сначала семантический HTML (`button`, `a`, `label`, заголовки, landmarks), всё должно работать с клавиатуры с видимым фокусом, у картинок и кнопок-иконок нужен текстовый эквивалент, нужен достаточный контраст цветов и управление фокусом, когда UI меняется без перезагрузки страницы.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-does-it-take-to-make-a-react-app-accessible/)

### 17. Найдите баг: пользователи клавиатуры и скринридеров не могут открыть меню.

```tsx
function MenuTrigger({ onOpen }: { onOpen: () => void }) {
  return (
    <div className="menu-trigger" onClick={onOpen}>
      <img src="/icons/menu.svg" />
    </div>
  );
}
```

`<div>` с `onClick` не получает фокус, не реагирует на `Enter` и `Space` и не имеет роли, а у иконки нет текстового эквивалента, поэтому с клавиатуры до элемента не добраться, а скринридер не сообщает ничего полезного. Нужен `<button>` с доступным именем.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/#q-73512)

### 18. Что такое ARIA и когда её не стоит использовать?

ARIA представляет собой набор HTML-атрибутов (`role`, `aria-*`), которые сообщают вспомогательным технологиям, что это за элемент, в каком он состоянии и с чем связан, когда одного HTML не хватает. Первое правило ARIA: если есть нативный элемент с нужным смыслом, используйте его.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-aria-and-when-should-you-not-use-it/)

### 19. Что такое Web Components, что изолирует Shadow DOM и как React 19 работает с custom elements?

Web Components представляют собой собственные HTML-элементы на API браузера: `customElements.define()` связывает тег с классом, Shadow DOM даёт элементу приватное DOM-дерево, стили которого не протекают ни внутрь, ни наружу, а `<slot>` показывает дочерние элементы внутри этого дерева.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/#q-73525)

### 20. Что такое XSS, как React от него защищает и где эта защита заканчивается?

При XSS (межсайтовом скриптинге) контент атакующего выполняется как скрипт на вашей странице с сессией пользователя. React экранирует каждую строку в JSX, поэтому `{comment}` показывается как текст; защита кончается там, где JSX обходят: `dangerouslySetInnerHTML`, URL и прямой доступ к DOM.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-xss-how-does-react-protect-you-from-it/)

### 21. Что такое CORS, что такое preflight-запрос и как исправить ошибку CORS?

CORS определяет, как сервер сообщает браузеру, что JavaScript с другого origin может читать его ответы: браузер соблюдает same-origin policy и отдаёт ответ, только если в нём есть подходящий `Access-Control-Allow-Origin`. Чинят это на сервере или прокси на том же origin, не во фронтенде.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-cors-what-is-a-preflight-request/)

### 22. Что такое Content Security Policy и как внедрить её в существующее React-приложение, ничего не сломав?

CSP задаётся заголовком ответа и сообщает браузеру, какие скрипты, стили, фреймы и соединения разрешены странице, поэтому внедрённая разметка не выполнится, даже попав в DOM. Сначала включите режим report-only, переведите инлайн-скрипты на nonce или хеши и только потом включайте блокировку.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-a-content-security-policy/)

### 23. Что такое CSRF и как от него защищают cookies с `SameSite` и CSRF-токены?

Подделка межсайтового запроса (CSRF) заставляет браузер пользователя отправить запрос на ваш сайт с другого сайта, приложив cookies пользователя. Cookies с `SameSite` не дают браузеру прикладывать их к межсайтовым запросам; CSRF-токен доказывает, что запрос пришёл с вашей собственной страницы.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/what-is-csrf-and-how-do-samesite-cookies-and-csrf-tokens-protect-against-it/)

### 24. Где одностраничному приложению хранить токен авторизации: в `localStorage`, в cookie или в памяти?

Самая надёжная типовая схема: короткоживущий access-токен в памяти плюс refresh-токен в cookie с `HttpOnly`, `Secure` и `SameSite`, или только сессионная cookie, а токены хранит backend-for-frontend. Украсть проще всего из `localStorage`: любая XSS-нагрузка может его прочитать и отправить наружу.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/where-should-a-single-page-app-store-its-auth-token/)

### 25. Как работает вход через внешнего провайдера в одностраничном приложении (OAuth 2.0 authorization code flow с PKCE)?

Приложение отправляет пользователя к провайдеру с хешем одноразового секрета, провайдер возвращает пользователя с короткоживущим кодом, а приложение обменивает код и исходный секрет на токены. Этот секрет (PKCE) заменяет client secret, который браузерное приложение не может хранить.

[Полный ответ →](https://irbisa.com/ru/topic/web-platform/how-does-signing-in-with-an-external-provider-work-in-a-single-page-app/)
