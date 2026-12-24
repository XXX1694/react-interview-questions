# HTML и CSS: вопросы на собеседовании

Семантический HTML, блочная модель, display и позиционирование, единицы, Flexbox и Grid, схлопывание отступов, адаптивность и container queries, CSS-переменные и темы, CSS Modules, Tailwind и CSS-in-JS. Junior · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/html-css/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. Что такое семантическая вёрстка (semantic HTML) и зачем использовать `<nav>`, `<main>`, `<article>` или `<button>` вместо `<div>`?

Семантическая вёрстка означает, что элемент выбирают по смыслу содержимого, а не по внешнему виду. Браузер переносит этот смысл в дерево доступности, поэтому скринридер может переходить между ориентирами и заголовками, поисковики понимают структуру, а нативные элементы дают нужное поведение бесплатно.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-is-semantic-html/)

### 2. Что такое блочная модель CSS (box model) и какой ширины будет `.card` на экране с `box-sizing: border-box` и без него?

```css
.card {
  width: 300px;
  padding: 20px;
  border: 2px solid #ccc;
  margin: 16px;
}

.card.border-box {
  box-sizing: border-box;
}
```

Каждый элемент состоит из четырёх слоёв: содержимое, padding, рамка (border) и margin. При значении по умолчанию `content-box` свойство `width` задаёт только содержимое, поэтому `.card` занимает 344 px (300 + 2 × 20 + 2 × 2); при `border-box` в `width` входят padding и рамка, карточка получается шириной 300 px, а содержимое сжимается до 256 px.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/#q-75102)

### 3. Чем отличаются блочные, строчные и строчно-блочные элементы (block, inline и inline-block)?

Блочный элемент начинается с новой строки, занимает всю ширину родителя и принимает `width`, `height` и все margin. Строчный элемент располагается внутри строки текста, по ширине равен содержимому и игнорирует `width`, `height` и вертикальные margin. `inline-block` стоит в строке, но размеры принимает как блок.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-is-the-difference-between-block-inline-and-inline-block-elements/)

### 4. Чем отличаются три способа скрыть элемент: `display: none`, `visibility: hidden` и `opacity: 0`?

`display: none` убирает элемент из раскладки и из дерева доступности. `visibility: hidden` сохраняет его место, но прячет от глаз, кликов и скринридеров. `opacity: 0` только делает элемент прозрачным: место остаётся, клики и фокус он по-прежнему получает, и скринридер его читает.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-is-the-difference-between-display-none-visibility-hidden-and-opacity-0/)

### 5. Чем отличаются `static`, `relative`, `absolute`, `fixed` и `sticky`, и относительно чего позиционируется элемент с `absolute`?

`static` означает обычный поток; `relative` остаётся в потоке и только визуально сдвигается на `top` и `left`; `absolute` выпадает из потока и позиционируется относительно ближайшего позиционированного предка; `fixed` относительно вьюпорта; `sticky` прокручивается как обычно, пока не дойдёт до отступа `top`, а потом прилипает внутри родителя.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-static-relative-absolute-fixed-and-sticky-positioning-differ/)

### 6. Чем отличаются `px`, `em`, `rem`, `%`, `vh` и `dvh`, и что использовать для размера шрифта?

`px` фиксирован, `em` считается от размера шрифта элемента (внутри `font-size` от родительского), `rem` от размера шрифта корня, `%` от размера родителя, а `vh` и `dvh` от высоты вьюпорта. Для шрифтов используйте `rem`: тогда текст следует размеру шрифта, который пользователь выбрал в браузере.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-is-the-difference-between-px-em-rem-vh-and-dvh/)

### 7. Как отцентрировать элемент по горизонтали и вертикали, и какой способ вы бы выбрали сегодня?

Сделать родителя гридом с `place-items: center` или flex-контейнером с `justify-content: center` и `align-items: center`. Оба способа центрируют дочерний элемент любого размера по обеим осям, не зная его размеров.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-you-center-an-element-horizontally-and-vertically/)

### 8. Чем псевдоклассы отличаются от псевдоэлементов, и что даёт `:has()`?

Псевдокласс (`:hover`, `:focus-visible`, `:nth-child()`) выбирает существующий элемент в определённом состоянии или позиции; псевдоэлемент (`::before`, `::after`, `::placeholder`) стилизует часть, которая не является DOM-элементом. `:has()` выбирает элемент по его содержимому, так что CSS может стилизовать родителя по его детям.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-is-the-difference-between-pseudo-classes-and-pseudo-elements/)

### 9. Что такое схлопывание margin (margin collapsing) и что такое блочный контекст форматирования (BFC)?

Вертикальные margin соседних блоков не складываются, а сливаются в один, равный большему из них, а верхний margin первого ребёнка может «вытечь» сквозь родителя. Блочный контекст форматирования (BFC) означает изолированную область раскладки: margin не схлопываются через её границу, а плавающие элементы остаются внутри.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-is-margin-collapsing/)

### 10. Что делают `flex-grow`, `flex-shrink` и `flex-basis`, и что на самом деле означает `flex: 1`?

`flex-basis` задаёт исходный размер элемента вдоль главной оси, `flex-grow` его долю оставшегося свободного места, а `flex-shrink` то, сколько он уступит, если элементы не помещаются. `flex: 1` означает `1 1 0%`: каждый элемент стартует с нуля, и вся строка делится поровну.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-do-flex-grow-flex-shrink-and-flex-basis-do/)

### 11. Найдите баг: длинное имя файла во flex-строке не обрезается многоточием и выталкивает кнопки за край экрана.

```css
/* <li class="file-row">
     <div class="info"><p class="name">quarterly-report-final-v2.pdf</p><p>2.4 MB</p></div>
     <button>Rename</button> <button>Delete</button>
   </li> */
.file-row {
  display: flex;
  gap: 8px;
}
.info {
  flex: 1;
}
.name {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

`.info` является flex-элементом со значением по умолчанию `min-width: auto`, поэтому не может сжаться меньше своего содержимого, а при `nowrap` содержимое равно полному имени файла. `.name` никогда не бывает уже текста, многоточию нечего обрезать, и вместо этого переполняется вся строка. Исправление: `min-width: 0` на `.info`.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/#q-75110)

### 12. Как `fr`, `minmax()` и `repeat()` задают размеры треков в CSS Grid, и чем `auto-fill` отличается от `auto-fit`?

`fr` означает долю места, оставшегося после фиксированных треков, `minmax(min, max)` позволяет треку меняться между двумя размерами, а `repeat()` записывает список треков один раз. С `auto-fill` или `auto-fit` он создаёт столько колонок, сколько помещается; `auto-fit` затем схлопывает пустые, и немногие элементы растягиваются на всю строку.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-fr-minmax-and-repeat-size-css-grid-tracks/)

### 13. Что такое CSS custom properties (CSS-переменные), чем они отличаются от переменных Sass, и как сделать на них светлую и тёмную темы?

Custom properties (`--accent: #2563eb`, чтение через `var(--accent)`) являются настоящими значениями CSS в браузере: они наследуются вниз по DOM, переопределяются для элемента или медиазапроса и меняются во время работы. Переменные Sass заменяются фиксированными значениями при сборке, и в итоговом CSS их нет.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-are-css-custom-properties-how-do-they-differ-from-sass-variables/)

### 14. Как построить адаптивную раскладку на медиазапросах по принципу mobile-first, и когда лучше подходят container queries?

Mobile-first означает, что базовые стили написаны для самого узкого экрана, а блоки `@media (min-width: 768px)` добавляют колонки по мере роста ширины. Медиазапросы проверяют вьюпорт, а container queries ширину контейнера компонента, поэтому карточка подстраивается, куда бы её ни поставили.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-you-build-a-responsive-layout-with-mobile-first-media-queries/)

### 15. Как `srcset`, `sizes` и `<picture>` отдают подходящую картинку, и как не дать картинкам сдвигать раскладку?

`srcset` перечисляет одно изображение в нескольких ширинах, а `sizes` сообщает, какой ширины оно будет на странице, и браузер выбирает самый маленький файл, который выглядит чётко на этом экране. `<picture>` меняет файл или формат по условию. Атрибуты `width` и `height` резервируют место до загрузки.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-srcset-sizes-and-picture-serve-the-right-image/)

### 16. Чем CSS `transition` отличается от анимации на `@keyframes`, и какие свойства можно анимировать плавно?

`transition` анимирует свойство от старого значения к новому, когда оно меняется, например на `:hover` или при переключении класса. Анимация на `@keyframes` сама проигрывает заданную последовательность, может повторяться и не требует смены состояния. Анимируйте `transform` и `opacity`: они обходятся без layout и paint.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-is-the-difference-between-a-css-transition-and-a-keyframes-animation/)

### 17. Как изолировать стили в React-приложении: BEM, CSS Modules, Tailwind или CSS-in-JS, и чем приходится платить за каждый подход?

Обычный CSS глобален, поэтому каждый подход по-своему избегает конфликтов: BEM через именование, CSS Modules через переименование классов каждого файла при сборке, Tailwind через утилитарные классы вместо имён, CSS-in-JS через генерацию стилей в компоненте. Платить JavaScript-кодом в браузере приходится только за runtime CSS-in-JS.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/how-do-you-scope-styles-in-a-react-app/)

### 18. Чем приходится платить за runtime CSS-in-JS вроде styled-components или Emotion, и почему Server Components подталкивают команды к стилям без рантайма?

Runtime CSS-in-JS превращает стили, написанные на JavaScript, в CSS во время рендера компонентов: библиотека едет в браузер, вставляет правила во время рендера и должна отправлять их вместе со стримящимся HTML. У Server Components нет контекста, и они стремятся не отправлять JavaScript, а эти библиотеки опираются и на то, и на другое.

[Полный ответ →](https://irbisa.com/ru/topic/html-css/what-does-runtime-css-in-js-such-as-styled-components-or-emotion-cost/)
