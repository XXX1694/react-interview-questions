# Web Platform & Security interview questions

How the browser renders a page, the DOM and events, CSS layout, accessibility, HTTP and caching, XSS, CSP and CORS, cookies, tokens and OAuth, storage. Middle · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/web-platform/)** · [All React topics](../README.md#all-topics)

### 1. How does event propagation work in the DOM, and what is event delegation?

A DOM event travels in three phases: capture (from `window` down to the target), target, and bubble (back up to `window`). Event delegation puts one listener on a common ancestor and uses `event.target` to find which child was hit, instead of a listener on every child.

[Full answer →](https://irbisa.com/topic/web-platform/how-does-event-propagation-work-in-the-dom/)

### 2. What is the difference between `<script>`, `<script async>` and `<script defer>`?

A plain `<script>` stops HTML parsing until it downloads and runs. `async` downloads in parallel and runs as soon as it arrives, in any order; `defer` downloads in parallel and runs in document order after parsing finishes, just before `DOMContentLoaded`.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-the-difference-between-script-script-async-and-script-defer/)

### 3. How does the browser decide which CSS rule wins when several rules match an element?

The cascade compares, in order: origin and `!important`, cascade layers (`@layer`), specificity, and finally source order, where the later rule wins. Specificity counts ids first, then classes, attributes and pseudo-classes, then element names and pseudo-elements.

[Full answer →](https://irbisa.com/topic/web-platform/how-does-the-browser-decide-which-css-rule-wins-when-several-rules-match/)

### 4. When do you use Flexbox and when CSS Grid?

Flexbox lays items out in one dimension (a row or a column) and lets the content size drive the layout; Grid lays out rows and columns at once, with the tracks defined by the container. Toolbars and chip lists are Flexbox; page layouts and card galleries are Grid.

[Full answer →](https://irbisa.com/topic/web-platform/when-do-you-use-flexbox-and-when-css-grid/)

### 5. What is the difference between `localStorage`, `sessionStorage`, cookies and IndexedDB?

`localStorage` and `sessionStorage` are small synchronous string stores per origin (about 5 MB); `localStorage` persists, `sessionStorage` lives with the tab. Cookies are tiny (about 4 KB) and go to the server with every matching request; IndexedDB is an async database for large structured data.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-the-difference-between-localstorage-sessionstorage-cookies/)

### 6. What is the difference between `GET`, `POST`, `PUT`, `PATCH` and `DELETE`, and which of them are safe and idempotent?

`GET` reads, `POST` creates or triggers an action, `PUT` replaces a resource with the body, `PATCH` changes part of it and `DELETE` removes it. Safe methods (`GET`, `HEAD`, `OPTIONS`) change nothing; idempotent ones (the safe ones plus `PUT` and `DELETE`) leave the same state when repeated.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-the-difference-between-get-post-put-patch-and-delete/)

### 7. Which HTTP status codes does a frontend developer meet most, and what is the difference between 401 and 403, or 301, 302 and 304?

The first digit is the class: 2xx success, 3xx redirect, 4xx a problem with the request, 5xx a failure on the server. 401 means the server does not know who you are and 403 that it knows and says no; 301 is a permanent redirect, 302 a temporary one, and 304 says your cached copy is still valid.

[Full answer →](https://irbisa.com/topic/web-platform/which-http-status-codes-does-a-frontend-developer-meet-most/)

### 8. What changed from HTTP/1.1 to HTTP/2 and HTTP/3, and how does it affect bundling and domain sharding?

HTTP/2 sends many requests in parallel over one TCP connection with compressed headers, and HTTP/3 moves the same model to QUIC over UDP, so one lost packet no longer stalls every stream. Domain sharding now hurts, and file count is no longer a reason for one big bundle.

[Full answer →](https://irbisa.com/topic/web-platform/what-changed-from-http-1-1-to-http-2-and-http-3/)

### 9. Given these response headers, which responses does the browser reuse without a request, which does it revalidate, and which does it never store?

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

The script is reused for a year without any request; `index.html` is stored but revalidated before every use, which costs only a `304`; `/api/me` is never stored; the product list is reused for 60 s, then served stale for up to 300 s more while a background request refreshes it.

[Full answer →](https://irbisa.com/topic/web-platform/#q-73521)

### 10. What is a service worker, and how do its install, waiting and activate phases affect shipping a new version of a web app?

A service worker is a script the browser runs apart from the page, between the page and the network: it receives a `fetch` event for every request in its scope and can answer from Cache Storage, even offline. A new version installs in the background but waits until no tab runs the old one.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-a-service-worker/)

### 11. What happens when you type a URL into the browser and press Enter?

The browser resolves the domain through DNS, opens a TCP or QUIC connection, negotiates TLS, sends an HTTP request and receives HTML. It then parses the HTML, fetches CSS, scripts and images, builds the DOM and CSSOM, and runs layout, paint and compositing to show pixels.

[Full answer →](https://irbisa.com/topic/web-platform/what-happens-when-you-type-a-url-into-the-browser-and-press-enter/)

### 12. How does the browser turn HTML and CSS into pixels (the critical rendering path)?

The browser parses HTML into the DOM and CSS into the CSSOM, combines them into a render tree of visible nodes, computes each box's size and position (layout), draws the pixels of each layer (paint) and lets the GPU combine the layers into the final frame (composite).

[Full answer →](https://irbisa.com/topic/web-platform/how-does-the-browser-turn-html-and-css-into-pixels-the-critical-rendering-path/)

### 13. What is the difference between reflow and repaint, and what is layout thrashing?

Reflow (layout) recalculates the size and position of elements and is the expensive one; repaint redraws pixels without changing geometry. Layout thrashing is code that alternates DOM writes and layout reads in a loop, forcing a synchronous reflow on every read.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-the-difference-between-reflow-and-repaint/)

### 14. In what order does this code log when the user clicks the button?

```typescript
const outer = document.querySelector('#outer')!;
const button = document.querySelector('#outer button')!;

outer.addEventListener('click', () => console.log('outer bubble'));
outer.addEventListener('click', () => console.log('outer capture'), { capture: true });
button.addEventListener('click', () => console.log('button'));
document.addEventListener('click', () => console.log('document'));
```

`outer capture`, `button`, `outer bubble`, `document`: capture listeners run on the way down from `window` to the target, then the target's own listeners, then bubble listeners on the way back up.

[Full answer →](https://irbisa.com/topic/web-platform/#q-73509)

### 15. Why does `z-index: 9999` sometimes fail to put an element on top?

`z-index` only orders elements inside the same stacking context. If an ancestor creates its own context (`transform`, `opacity` below 1, `filter`, `position` with `z-index`, `isolation`), its children can never rise above that ancestor's siblings, whatever their own `z-index`.

[Full answer →](https://irbisa.com/topic/web-platform/why-does-z-index-9999-sometimes-fail-to-put-an-element-on-top/)

### 16. What does it take to make a React app accessible?

Semantic HTML first (`button`, `a`, `label`, headings, landmarks), everything usable from the keyboard with a visible focus, text alternatives for images and icon buttons, enough colour contrast, and focus management whenever the UI changes without a page load.

[Full answer →](https://irbisa.com/topic/web-platform/what-does-it-take-to-make-a-react-app-accessible/)

### 17. Find the bug: keyboard and screen reader users cannot open the menu.

```tsx
function MenuTrigger({ onOpen }: { onOpen: () => void }) {
  return (
    <div className="menu-trigger" onClick={onOpen}>
      <img src="/icons/menu.svg" />
    </div>
  );
}
```

A `<div>` with `onClick` is not focusable, ignores `Enter` and `Space` and has no role, and the icon has no text alternative, so keyboard users cannot reach it and a screen reader announces nothing useful. Use a `<button>` with an accessible name.

[Full answer →](https://irbisa.com/topic/web-platform/#q-73512)

### 18. What is ARIA, and when should you not use it?

ARIA is a set of HTML attributes (`role`, `aria-*`) that tell assistive technology what an element is, its state and its relations when HTML alone cannot. The first rule of ARIA: if a native element with that meaning exists, use the element instead.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-aria-and-when-should-you-not-use-it/)

### 19. What are Web Components, what does the Shadow DOM isolate, and how does React 19 work with custom elements?

Web Components are custom HTML elements built on browser APIs: `customElements.define()` ties a tag to a class, the Shadow DOM gives the element a private DOM tree whose styles do not leak in or out, and `<slot>` shows the element's children inside that tree.

[Full answer →](https://irbisa.com/topic/web-platform/#q-73525)

### 20. What is XSS, how does React protect you from it, and where does that protection end?

Cross-site scripting (XSS) is attacker-controlled content running as script on your page, with the user's session. React escapes every string rendered in JSX, so `{comment}` shows as text; the protection ends where you bypass JSX: `dangerouslySetInnerHTML`, URLs and direct DOM access.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-xss-how-does-react-protect-you-from-it/)

### 21. What is CORS, what is a preflight request, and how do you fix a CORS error?

CORS is how a server tells the browser that JavaScript from another origin may read its responses: the browser enforces the same-origin policy and exposes the response only if it has a matching `Access-Control-Allow-Origin`. The fix is on the server or a same-origin proxy, never in frontend code.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-cors-what-is-a-preflight-request/)

### 22. What is a Content Security Policy, and how would you roll one out on an existing React app without breaking it?

CSP is a response header that tells the browser which scripts, styles, frames and connections a page may use, so injected markup cannot run even if it reaches the DOM. Roll it out in report-only mode first, move inline scripts behind nonces or hashes, and only then enforce it.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-a-content-security-policy/)

### 23. What is CSRF, and how do `SameSite` cookies and CSRF tokens protect against it?

Cross-site request forgery makes the user's browser send a request to your site from another site, with the user's cookies attached. `SameSite` cookies stop the browser from attaching them to cross-site requests; a CSRF token proves the request came from your own page.

[Full answer →](https://irbisa.com/topic/web-platform/what-is-csrf-and-how-do-samesite-cookies-and-csrf-tokens-protect-against-it/)

### 24. Where should a single-page app store its auth token: `localStorage`, a cookie or memory?

The safest common setup is a short-lived access token in memory plus a refresh token in an `HttpOnly`, `Secure`, `SameSite` cookie, or only a session cookie with a backend-for-frontend holding the tokens. `localStorage` is the easiest to steal: any XSS payload can read it and send it away.

[Full answer →](https://irbisa.com/topic/web-platform/where-should-a-single-page-app-store-its-auth-token/)

### 25. How does signing in with an external provider work in a single-page app (the OAuth 2.0 authorization code flow with PKCE)?

The app sends the user to the provider with the hash of a one-time secret, the provider sends the user back with a short-lived code, and the app exchanges the code plus the original secret for tokens. That secret (PKCE) replaces the client secret, which a browser app cannot keep.

[Full answer →](https://irbisa.com/topic/web-platform/how-does-signing-in-with-an-external-provider-work-in-a-single-page-app/)
