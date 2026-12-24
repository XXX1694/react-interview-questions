# HTML & CSS interview questions

Semantic HTML, the box model, display and positioning, units, Flexbox and Grid, margin collapse, responsive design and container queries, custom properties and theming, CSS Modules, Tailwind and CSS-in-JS. Junior · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/html-css/)** · [All React topics](../README.md#all-topics)

### 1. What is semantic HTML, and why use `<nav>`, `<main>`, `<article>` or `<button>` instead of a `<div>`?

Semantic HTML means choosing the element that says what the content is, not how it looks. Browsers turn that meaning into the accessibility tree, so screen readers can jump between landmarks and headings, search engines read the structure, and native elements bring behaviour for free.

[Full answer →](https://irbisa.com/topic/html-css/what-is-semantic-html/)

### 2. What is the CSS box model, and how wide is `.card` on screen with and without `box-sizing: border-box`?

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

Every element is a box of content, padding, border and margin. With the default `content-box`, `width` sets only the content, so `.card` is 344 px wide (300 + 2 × 20 + 2 × 2); with `border-box`, `width` includes padding and border, so it is 300 px and the content shrinks to 256 px.

[Full answer →](https://irbisa.com/topic/html-css/#q-75102)

### 3. What is the difference between block, inline and inline-block elements?

A block element starts on a new line, fills the width of its parent and accepts `width`, `height` and all margins. An inline element flows inside a line of text, is as wide as its content and ignores `width`, `height` and vertical margins. `inline-block` flows inline but sizes like a block.

[Full answer →](https://irbisa.com/topic/html-css/what-is-the-difference-between-block-inline-and-inline-block-elements/)

### 4. What is the difference between `display: none`, `visibility: hidden` and `opacity: 0`?

`display: none` removes the element from layout and from the accessibility tree. `visibility: hidden` keeps its space but hides it from sight, clicks and screen readers. `opacity: 0` only makes it transparent: it keeps its space, still takes clicks and focus, and is still read out.

[Full answer →](https://irbisa.com/topic/html-css/what-is-the-difference-between-display-none-visibility-hidden-and-opacity-0/)

### 5. How do `static`, `relative`, `absolute`, `fixed` and `sticky` positioning differ, and what is an absolute element positioned against?

`static` is normal flow; `relative` stays in the flow and shifts visually by `top` and `left`; `absolute` leaves the flow and is placed against its nearest positioned ancestor; `fixed` against the viewport; `sticky` scrolls normally until it reaches its `top` offset, then sticks inside its parent.

[Full answer →](https://irbisa.com/topic/html-css/how-do-static-relative-absolute-fixed-and-sticky-positioning-differ/)

### 6. What is the difference between `px`, `em`, `rem`, `%`, `vh` and `dvh`, and which do you use for font sizes?

`px` is fixed, `em` is relative to the element's font size (the parent's, inside `font-size`), `rem` to the root font size, `%` to a size of the parent, and `vh` and `dvh` to the viewport height. Use `rem` for font sizes, so text follows the font size the user chose in the browser.

[Full answer →](https://irbisa.com/topic/html-css/what-is-the-difference-between-px-em-rem-vh-and-dvh/)

### 7. How do you center an element horizontally and vertically, and which way would you pick today?

Make the parent a grid with `place-items: center`, or a flex container with `justify-content: center` and `align-items: center`. Both center a child of any size on both axes without knowing its dimensions.

[Full answer →](https://irbisa.com/topic/html-css/how-do-you-center-an-element-horizontally-and-vertically/)

### 8. What is the difference between pseudo-classes and pseudo-elements, and what does `:has()` make possible?

A pseudo-class (`:hover`, `:focus-visible`, `:nth-child()`) selects an existing element in a state or position; a pseudo-element (`::before`, `::after`, `::placeholder`) styles a part that is not a DOM element. `:has()` matches an element by its contents, so CSS can style a parent by its children.

[Full answer →](https://irbisa.com/topic/html-css/what-is-the-difference-between-pseudo-classes-and-pseudo-elements/)

### 9. What is margin collapsing, and what is a block formatting context?

Vertical margins of adjacent blocks merge into one, the larger of the two, instead of adding up, and a first child's top margin can escape through its parent. A block formatting context (BFC) is an isolated layout region: margins do not collapse across its edge and it contains its floats.

[Full answer →](https://irbisa.com/topic/html-css/what-is-margin-collapsing/)

### 10. What do `flex-grow`, `flex-shrink` and `flex-basis` do, and what does `flex: 1` actually mean?

`flex-basis` is an item's starting size along the main axis, `flex-grow` its share of the free space left over, and `flex-shrink` how much it gives up when the items do not fit. `flex: 1` means `1 1 0%`: every item starts from zero and the whole row is split equally.

[Full answer →](https://irbisa.com/topic/html-css/what-do-flex-grow-flex-shrink-and-flex-basis-do/)

### 11. Find the bug: the long file name in a flex row does not truncate with an ellipsis and pushes the buttons off screen.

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

`.info` is a flex item with the default `min-width: auto`, so it cannot shrink below its content, and with `nowrap` the content is the whole file name. `.name` is never narrower than its text, the ellipsis has nothing to cut, and the row overflows instead. `min-width: 0` on `.info` fixes it.

[Full answer →](https://irbisa.com/topic/html-css/#q-75110)

### 12. How do `fr`, `minmax()` and `repeat()` size CSS Grid tracks, and what is the difference between `auto-fill` and `auto-fit`?

`fr` is a share of the space left after fixed tracks, `minmax(min, max)` lets a track flex between two sizes, and `repeat()` writes a track list once. With `auto-fill` or `auto-fit` it creates as many columns as fit; `auto-fit` then collapses the empty ones, so a few items stretch across the row.

[Full answer →](https://irbisa.com/topic/html-css/how-do-fr-minmax-and-repeat-size-css-grid-tracks/)

### 13. What are CSS custom properties, how do they differ from Sass variables, and how do you build light and dark themes with them?

Custom properties (`--accent: #2563eb`, read with `var(--accent)`) are real CSS values in the browser: they inherit down the DOM, can be redefined per element or media query and changed at runtime. Sass variables are replaced with fixed values at build time and do not exist in the shipped CSS.

[Full answer →](https://irbisa.com/topic/html-css/what-are-css-custom-properties-how-do-they-differ-from-sass-variables/)

### 14. How do you build a responsive layout with mobile-first media queries, and when do container queries fit better?

Mobile-first means the base styles are for the narrowest screen and `@media (min-width: 768px)` blocks add columns as space grows. Media queries ask about the viewport; container queries ask about the width of a component's container, so a card adapts wherever it is placed.

[Full answer →](https://irbisa.com/topic/html-css/how-do-you-build-a-responsive-layout-with-mobile-first-media-queries/)

### 15. How do `srcset`, `sizes` and `<picture>` serve the right image, and how do you stop images from shifting the layout?

`srcset` lists the same image in several widths and `sizes` tells the browser how wide it will be shown, so it picks the smallest file that is sharp on that screen. `<picture>` switches the file or format by condition. The `width` and `height` attributes reserve the space before the image loads.

[Full answer →](https://irbisa.com/topic/html-css/how-do-srcset-sizes-and-picture-serve-the-right-image/)

### 16. What is the difference between a CSS `transition` and a `@keyframes` animation, and which properties can you animate smoothly?

A `transition` animates a property from its old value to the new one when it changes, for example on `:hover` or a class toggle. A `@keyframes` animation plays a defined sequence by itself, can loop and needs no change of state. Animate `transform` and `opacity`, which skip layout and paint.

[Full answer →](https://irbisa.com/topic/html-css/what-is-the-difference-between-a-css-transition-and-a-keyframes-animation/)

### 17. How do you scope styles in a React app: BEM, CSS Modules, Tailwind or CSS-in-JS, and what does each cost?

Plain CSS is global, so each approach avoids clashes differently: BEM by naming, CSS Modules by renaming classes per file at build time, Tailwind with utility classes instead of names, CSS-in-JS by generating styles in the component. Only runtime CSS-in-JS costs JavaScript in the browser.

[Full answer →](https://irbisa.com/topic/html-css/how-do-you-scope-styles-in-a-react-app/)

### 18. What does runtime CSS-in-JS such as styled-components or Emotion cost, and why do Server Components push teams toward zero-runtime styling?

Runtime CSS-in-JS turns styles written in JavaScript into CSS while components render: the library ships to the browser, injects rules during rendering and must flush them next to streamed HTML. Server Components have no context and aim to ship no JavaScript, and these libraries rely on both.

[Full answer →](https://irbisa.com/topic/html-css/what-does-runtime-css-in-js-such-as-styled-components-or-emotion-cost/)
