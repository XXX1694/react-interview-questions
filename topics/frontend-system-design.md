# Frontend System Design interview questions

Designing a feed, autocomplete or chat, rendering strategy, API and state design, caching, offline, real-time updates, micro-frontends, build tooling. Senior · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/frontend-system-design/)** · [All React topics](../README.md#all-topics)

### 1. How do you structure your answer in a frontend system design interview?

Drive the conversation in a fixed order: clarify requirements, sketch the client architecture, define the data model, agree on the API, then spend the remaining time on optimizations. This order is often called RADIO (Requirements, Architecture, Data model, Interface, Optimizations).

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-do-you-structure-your-answer-in-a-frontend-system-design-interview/)

### 2. What is the difference between offset and cursor pagination, and which would you use for an infinite feed?

Offset pagination asks for items by position ("skip 40, take 20"); cursor pagination asks for "the next 20 after this item" with an opaque token from the previous page. A feed that changes while the user scrolls needs cursors, because offsets repeat or skip items when posts are added or removed.

[Full answer →](https://irbisa.com/topic/frontend-system-design/what-is-the-difference-between-offset-and-cursor-pagination/)

### 3. How do you choose between CSR, SSR, SSG and ISR for the pages of a product?

Decide per route by two questions: how fresh the content must be, and whether it has to be indexed and paint fast on a cold visit. Rarely changing pages are SSG or ISR, personalized pages that matter for SEO are SSR with streaming, and app screens behind a login can stay CSR.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-do-you-choose-between-csr-ssr-ssg-and-isr-for-the-pages-of-a-product/)

### 4. What is a performance budget, what would you put in it, and how do you enforce it?

A performance budget is a set of hard limits that a change may not exceed, agreed before the work starts: user-facing metrics such as LCP and INP, plus the quantities that drive them, such as JavaScript size and the number of requests. It only works when CI fails the build on a breach.

[Full answer →](https://irbisa.com/topic/frontend-system-design/what-is-a-performance-budget-what-would-you-put-in-it/)

### 5. Which caching layers sit between the user and the database in a web app, and what belongs in each?

From the user outward: the in-memory query cache, persisted storage (IndexedDB), the service worker cache, the browser HTTP cache, the CDN and the server's own caches. Each layer needs its own answer to "when is this stale", or users see old data with no way to refresh it.

[Full answer →](https://irbisa.com/topic/frontend-system-design/which-caching-layers-sit-between-the-user-and-the-database-in-a-web-app/)

### 6. How would you implement infinite scroll for a long list, and what do you have to solve beyond loading the next page?

Put a sentinel element after the last item and watch it with an `IntersectionObserver`; when it comes within a margin of the viewport, fetch the next page by cursor. The real work is everything around it: virtualization, scroll restoration, errors and accessibility.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-implement-infinite-scroll-for-a-long-list/)

### 7. How would you design an image carousel component?

Build it on native horizontal scrolling with CSS scroll snap, load only the current slide and its neighbours, and treat accessibility and autoplay rules as requirements, not extras. The API takes slides as children and exposes the active index as optional controlled state.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-an-image-carousel-component/)

### 8. How would you design an autocomplete (typeahead) search input?

Debounce keystrokes, cancel stale requests so an old response never overwrites a newer one, cache results per query, and render the list as an accessible combobox. The suggestion endpoint itself must answer in tens of milliseconds, or no client trick hides the delay.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-an-autocomplete-typeahead-search-input/)

### 9. When would you use WebSocket, Server-Sent Events or long polling for real-time updates, and how does each one work?

Long polling holds an ordinary request open until the server has news; SSE is one long HTTP response streaming events from server to client; WebSocket upgrades the connection to a two-way message channel. SSE suits server-to-client streams, WebSocket frequent traffic both ways.

[Full answer →](https://irbisa.com/topic/frontend-system-design/when-would-you-use-websocket-server-sent-events-or-long-polling-for-real-time/)

### 10. How would you design the frontend of a news feed like Facebook or X?

Render the first page on the server for a fast LCP, then load more with cursor pagination into a normalized client cache, virtualize the list, and announce new posts with a banner instead of shifting the content. Likes and comments update optimistically.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-the-frontend-of-a-news-feed-like-facebook-or-x/)

### 11. How would you design a marketplace product listing page: filters, sorting, pagination, SEO and a fast first load?

Make the URL the single source of truth for filters, sort and page, render the first page on the server from it and cache that HTML per normalized URL, then fetch later changes on the client while the old results stay on screen. SEO decides which filter combinations deserve to be indexed.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-a-marketplace-product-listing-page/)

### 12. How would you design the client of a real-time chat application?

One WebSocket per client for events in both directions, messages sent optimistically with a client-generated id that the server echoes back, ordering by a server sequence number, and a resync from the last seen sequence after every reconnect. History is a bottom-anchored, virtualized list.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-the-client-of-a-real-time-chat-application/)

### 13. How would you design the API contract between a frontend and its backends: REST, GraphQL or a BFF?

Shape the API around what screens need, not around database tables. Plain REST is the default; GraphQL pays off when many clients need different slices of a rich data graph; a Backend for Frontend (BFF) aggregates several services into one screen-shaped response owned by the frontend team.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-the-api-contract-between-a-frontend-and-its-backends/)

### 14. How would you design a real-time dashboard that receives hundreds of updates per second?

Decouple the update rate from the render rate: keep incoming data in a store outside React, coalesce updates per key, and render at most once per frame (or a few times per second), only for the widgets whose data changed. Charts with many points draw on canvas, not SVG.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-a-real-time-dashboard-that-receives-hundreds-of-updates/)

### 15. How would you make a web app offline-first?

Serve the app shell from a service worker cache, make IndexedDB the store the UI reads from, and queue writes in an outbox that syncs when the network returns. The hard part is conflict resolution, which has to be decided per entity together with the backend.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-make-a-web-app-offline-first/)

### 16. How would you design a collaborative editor like Google Docs, where several people edit the same document at once?

The core problem is merging concurrent edits so all copies converge: Operational Transformation on a central server, as in Google Docs, or a CRDT such as Yjs that merges in any order and works offline. Around it: a WebSocket sync server, an update log, presence and per-user undo.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-a-collaborative-editor-like-google-docs-where-several/)

### 17. How would you design uploading large files from the browser: progress, cancel, retry and resume after a dropped connection?

Upload straight to object storage through presigned URLs, split the file into parts that upload in parallel and retry on their own, report progress per part with `XMLHttpRequest`, and remember finished parts so a dropped connection or a reload resumes instead of starting over.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-uploading-large-files-from-the-browser/)

### 18. How would you design a design system and component library used by many product teams?

Start from design tokens as the single source of colours, spacing and type, build accessible primitives on top, and ship them as a versioned package with documentation, visual tests and a clear contribution path. Adoption, not the component count, decides whether it succeeds.

[Full answer →](https://irbisa.com/topic/frontend-system-design/how-would-you-design-a-design-system-and-component-library-used-by-many-product/)

### 19. How would you handle internationalization at scale: dozens of locales, plurals, right-to-left languages and per-locale bundles?

Keep strings out of code behind stable keys in ICU MessageFormat, format numbers and dates with `Intl`, load only the active locale's messages per route, and use logical CSS properties so right-to-left works by switching `dir`. A translation pipeline, not developers, moves the text.

[Full answer →](https://irbisa.com/topic/frontend-system-design/#q-73615)

### 20. How would you add feature flags and A/B experiments to a frontend without slowing the first render or flashing the wrong variant?

Evaluate flags before the first render, on the server or at the edge, and ship the values with the HTML so the client hydrates with the same variant. Assignment is deterministic and sticky, exposure is logged when the variant is seen, and every flag has an owner and a removal date.

[Full answer →](https://irbisa.com/topic/frontend-system-design/#q-73621)

### 21. When are micro-frontends worth it, and how would you split and integrate them?

Micro-frontends pay off when many independent teams must ship parts of one product on their own release cycles; for a single team they add cost with no benefit. Split by business domain or route, integrate per route or at runtime with Module Federation, and share as little as possible.

[Full answer →](https://irbisa.com/topic/frontend-system-design/when-are-micro-frontends-worth-it/)
