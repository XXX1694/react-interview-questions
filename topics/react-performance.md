# Performance interview questions

React.memo, useMemo and useCallback, React Compiler, code splitting and lazy, list virtualization, the Profiler, Core Web Vitals, bundle size. Senior · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/react-performance/)** · [All React topics](../README.md#all-topics)

### 1. What are the main ways to make a React app faster, and in what order would you apply them?

Measure first, then cut work in this order: ship less JavaScript (code splitting, lighter dependencies), render less (state kept low, virtualized lists, memoization where the Profiler shows waste) and keep the main thread free for input (transitions, deferred values).

[Full answer →](https://irbisa.com/topic/react-performance/what-are-the-main-ways-to-make-a-react-app-faster-and-in-what-order-would-you/)

### 2. What does `React.memo` do, and when does a memoized component still re-render?

`React.memo` wraps a component so React skips re-rendering it when the parent re-renders with props that are shallowly equal (`Object.is` per prop) to the previous ones. It still re-renders when its own state changes or a context it reads changes.

[Full answer →](https://irbisa.com/topic/react-performance/what-does-react-memo-do/)

### 3. Find the bug: `Chart` is wrapped in `memo`, yet the Profiler shows it re-rendering on every keystroke in the search box.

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

`Dashboard` creates a new `options` object and a new `onPointClick` arrow function on every render, so the shallow comparison in `memo` always sees changed props and never skips.

[Full answer →](https://irbisa.com/topic/react-performance/#q-73203)

### 4. What does memoization cost, and when do `React.memo`, `useMemo` or `useCallback` make things worse?

Memoization trades CPU for memory and complexity: every render still runs the prop or dependency comparison and keeps the old value alive. It pays off only when the skipped work is bigger than that, and it silently stops working when one input is a new reference on every render.

[Full answer →](https://irbisa.com/topic/react-performance/what-does-memoization-cost/)

### 5. How can you stop needless re-renders without memoization, by moving state down or passing components as `children`?

A state update re-renders only the component that owns the state and its descendants, so keep fast-changing state in the smallest component that needs it. Elements passed in as `children` are created by the parent, so they are not re-rendered when the wrapper's own state changes.

[Full answer →](https://irbisa.com/topic/react-performance/how-can-you-stop-needless-re-renders-without-memoization-by-moving-state-down/)

### 6. What is the React Compiler, and does it make `useMemo`, `useCallback` and `React.memo` unnecessary?

The React Compiler (stable since 1.0 in October 2025) is a build-time Babel plugin that analyses components and hooks and inserts fine-grained memoization automatically. For new code it replaces most manual `useMemo`, `useCallback` and `memo`; they stay as escape hatches.

[Full answer →](https://irbisa.com/topic/react-performance/what-is-the-react-compiler/)

### 7. How do you find out which components re-render and why, using the React DevTools Profiler?

Record the slow interaction in the React DevTools Profiler, then read each commit's flame graph: grey bars did not render, coloured ones did, with the time each took. Turn on "Record why each component rendered while profiling" to see the cause: props, state, hooks, context or a parent render.

[Full answer →](https://irbisa.com/topic/react-performance/how-do-you-find-out-which-components-re-render-and-why-using-the-react-devtools/)

### 8. What is code splitting, and how do `React.lazy` and `Suspense` load a component on demand?

Code splitting breaks the bundle into chunks that load when needed instead of up front. `React.lazy(() => import('./Settings'))` turns a dynamic import into a component: its first render suspends while the chunk downloads, and the nearest `Suspense` shows its fallback.

[Full answer →](https://irbisa.com/topic/react-performance/what-is-code-splitting/)

### 9. Find the bug: the lazy editor flashes its fallback and loses everything typed each time the parent re-renders.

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

`lazy` is called inside the component, so every render creates a new component type. React sees a different type at the same position, unmounts the old `Editor` together with its state and suspends again on the new one.

[Full answer →](https://irbisa.com/topic/react-performance/#q-73209)

### 10. Find the bug: the chart is loaded with `lazy`, yet the whole chart library is still in the main bundle.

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

`Dashboard` also imports `CHART_COLORS` statically from `./RevenueChart`, so that module, with the chart library it imports, has to be in the same chunk as `Dashboard`. A dynamic `import()` cannot move a module that is statically imported elsewhere.

[Full answer →](https://irbisa.com/topic/react-performance/#q-73210)

### 11. What is list virtualization (windowing), when do you need it, and how does it work?

Virtualization renders only the rows visible in the scroll viewport plus a small overscan, positioned inside a spacer as tall as the full list. A list of 50,000 rows then costs React and the DOM a few dozen rows.

[Full answer →](https://irbisa.com/topic/react-performance/what-is-list-virtualization-windowing-when-do-you-need-it/)

### 12. What are the Core Web Vitals (LCP, INP, CLS), and what in a React app usually hurts each one?

Core Web Vitals are Google's three field metrics, judged at the 75th percentile of real visits: LCP (main content shown, good under 2.5 s), INP (response to input, good under 200 ms, replaced FID in 2024) and CLS (layout stability, good under 0.1).

[Full answer →](https://irbisa.com/topic/react-performance/what-are-the-core-web-vitals-lcp-inp-cls/)

### 13. What do `<link rel="preload">`, `prefetch` and `preconnect` do, and how do React 19's `preload` and `preinit` APIs use them?

They announce requests before the browser would find them: `preload` fetches a file the current page needs, `prefetch` fetches one the next navigation may need at idle priority, and `preconnect` opens a connection to an origin early. React 19 adds `react-dom` functions for most of them.

[Full answer →](https://irbisa.com/topic/react-performance/what-do-link-rel-preload-prefetch-and-preconnect-do/)

### 14. How do you load web fonts without invisible text or layout shift?

Show text in a fallback font at once with `font-display: swap` (or `optional`), get the font file early by self-hosting a small WOFF2 and preloading it, and adjust the fallback's metrics with `size-adjust` so the swap does not move the text.

[Full answer →](https://irbisa.com/topic/react-performance/#q-73219)

### 15. When would you move work to a Web Worker in a React app, and how do you talk to it?

When pure computation blocks the main thread for more than about 50 ms: parsing a large CSV or JSON, sorting or filtering tens of thousands of rows, building a search index, processing an image. The component sends the input with `postMessage` and sets state when the result message arrives.

[Full answer →](https://irbisa.com/topic/react-performance/when-would-you-move-work-to-a-web-worker-in-a-react-app/)

### 16. Why does a click or keystroke feel slow (poor INP) in a React app, and how do you break up long rendering work?

INP measures the delay from an input to the next paint, and it is poor when a long task blocks the main thread: usually a large synchronous re-render, heavy work in the event handler or third-party scripts. The fix is to paint the urgent feedback first and move the rest out of the way.

[Full answer →](https://irbisa.com/topic/react-performance/why-does-a-click-or-keystroke-feel-slow-poor-inp-in-a-react-app/)

### 17. What does the `<Activity>` component added in React 19.2 do, and how can it make navigation feel faster?

`<Activity mode="hidden">` hides a subtree without unmounting it: React keeps its state and DOM, cleans up its effects and renders updates to it at the lowest priority. Switching back to `visible` is instant and keeps scroll position, typed input and loaded data.

[Full answer →](https://irbisa.com/topic/react-performance/#q-73214)

### 18. How do you measure a React app's performance in production rather than on your own machine?

Collect real-user metrics (RUM): the `web-vitals` library reports LCP, INP and CLS from each visitor's browser, you send them with `navigator.sendBeacon` to an analytics endpoint and watch the 75th percentile per page and device class.

[Full answer →](https://irbisa.com/topic/react-performance/how-do-you-measure-a-react-apps-performance-in-production-rather-than-on-your/)

### 19. How do you find out what makes a React bundle large, and how do you shrink it?

Measure with a bundle visualizer first (`rollup-plugin-visualizer` for Vite, `webpack-bundle-analyzer`, or `source-map-explorer` on the built source maps), then cut the biggest items: heavy dependencies, code that belongs in lazy chunks and code that tree shaking failed to remove.

[Full answer →](https://irbisa.com/topic/react-performance/how-do-you-find-out-what-makes-a-react-bundle-large/)

### 20. A table with 5,000 rows freezes on every keystroke in its filter box. Walk through how you would diagnose and fix it.

Reproduce it with CPU throttling, record the keystroke in the React Profiler and the Performance panel to see whether the time goes to React rendering, layout or your own code, then fix the biggest cost, which is usually rendering all 5,000 rows on every key press.

[Full answer →](https://irbisa.com/topic/react-performance/a-table-with-5-000-rows-freezes-on-every-keystroke-in-its-filter-box/)
