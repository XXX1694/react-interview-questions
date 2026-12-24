# Frontend Tooling & Build interview questions

Bundlers, Vite and webpack, esbuild, SWC and Babel, tree shaking, Fast Refresh, source maps, environment variables, browser targets and polyfills, npm, semver and lockfiles, linting, supply-chain safety. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/frontend-tooling/)** · [All React topics](../README.md#all-topics)

### 1. What does a bundler do, and why do we still bundle for production when browsers support ES modules natively?

A bundler starts from an entry file, follows every `import`, transforms what the browser cannot run as is (TypeScript, JSX, CSS imports, images) and writes a few optimized files. Native ES modules work, but an unbundled app loads hundreds of files in a slow chain of requests.

[Full answer →](https://irbisa.com/topic/frontend-tooling/what-does-a-bundler-do/)

### 2. How do environment variables work in a Vite app, and why is a key in `VITE_API_KEY` visible to every user?

Vite reads `.env` files at build time and replaces every `import.meta.env.VITE_*` reference with its literal value in the JavaScript it outputs. Every visitor downloads that JavaScript, so anything with the `VITE_` prefix is public; variables without the prefix never reach client code.

[Full answer →](https://irbisa.com/topic/frontend-tooling/how-do-environment-variables-work-in-a-vite-app/)

### 3. What is the difference between `dependencies`, `devDependencies` and `peerDependencies` in `package.json`?

`dependencies` are packages your code needs when it runs, `devDependencies` are needed only to build, test and lint it, and `peerDependencies` are packages a library expects the host app to provide, so that the app and the library share one copy.

[Full answer →](https://irbisa.com/topic/frontend-tooling/what-is-the-difference-between-dependencies-devdependencies/)

### 4. What do `^1.2.3` and `~1.2.3` mean in `package.json`, and why do you commit the lockfile and run `npm ci` in CI?

`^1.2.3` accepts any `1.x.x` from `1.2.3` up (new minor and patch versions), `~1.2.3` only `1.2.x` patches. The lockfile records the exact version and checksum of every package in the tree, and `npm ci` installs exactly that, so every machine and every build gets the same code.

[Full answer →](https://irbisa.com/topic/frontend-tooling/what-do-1-2-3-and-1-2-3-mean-in-package-json/)

### 5. How does Vite work in development and in a production build, and why does its dev server start faster than webpack's?

In development Vite does not bundle your code: it pre-bundles dependencies once and serves your source as native ES modules, transforming each file when the browser requests it. webpack bundles the whole dependency graph before it serves the first page, so its start time grows with the app.

[Full answer →](https://irbisa.com/topic/frontend-tooling/how-does-vite-work-in-development-and-in-a-production-build/)

### 6. What is Hot Module Replacement, and how does React Fast Refresh keep component state when you save a file?

HMR swaps an edited module into the running page without a reload: the dev server pushes the change over a WebSocket, and the nearest module that accepts updates applies it. Fast Refresh is React's layer on top: it re-renders the edited components with the new code and keeps their state.

[Full answer →](https://irbisa.com/topic/frontend-tooling/what-is-hot-module-replacement/)

### 7. Find the bug: every edit to `ThemeProvider.tsx` reloads the whole page and clears the half-filled form instead of hot-updating.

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

The file exports the `ThemeContext` object and the `useTheme` hook next to the component, so Fast Refresh cannot update it in place. Vite logs "Could not Fast Refresh ("ThemeContext" export is incompatible)" and passes the update up to `main.tsx`, which cannot accept it, so the page reloads.

[Full answer →](https://irbisa.com/topic/frontend-tooling/#q-75307)

### 8. In webpack, what is the difference between a loader and a plugin?

A loader transforms one file at a time as webpack imports it, for example TypeScript to JavaScript or Sass to CSS. A plugin hooks into the compilation and works on the build as a whole: it generates the HTML page, extracts CSS into files, defines constants or analyses the bundle.

[Full answer →](https://irbisa.com/topic/frontend-tooling/in-webpack-what-is-the-difference-between-a-loader-and-a-plugin/)

### 9. What is the difference between transpiling and bundling, and what do Babel, SWC, esbuild and `tsc` each do in a React build?

Transpiling rewrites one file's syntax into another form (TypeScript and JSX to plain JavaScript, new syntax to older); bundling follows imports across files and combines the results into chunks. Babel, SWC and esbuild transpile without checking types; only `tsc` type-checks.

[Full answer →](https://irbisa.com/topic/frontend-tooling/what-is-the-difference-between-transpiling-and-bundling/)

### 10. Which of these imports can the bundler tree-shake, and what keeps the others from being removed?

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

Only the unused `parseCsv` from `./utils` and the unused parts of `lodash-es` are removed. `lodash` ships whole because it is CommonJS, every helper in `dates` stays because `dates[helper]` can reach any of them, and `./setupI18n` stays because it is imported for its side effect.

[Full answer →](https://irbisa.com/topic/frontend-tooling/#q-75310)

### 11. Why does a production build put a hash in every file name, and when do you put a file in `public/` instead of importing it?

The hash is computed from the file's content, so a file keeps its URL until its content changes and gets a new one when it does. Servers can then cache `assets/*` forever, while `index.html`, the one file that points at the current hashes, is revalidated on every visit.

[Full answer →](https://irbisa.com/topic/frontend-tooling/why-does-a-production-build-put-a-hash-in-every-file-name/)

### 12. What are source maps, and should you ship them to production?

A source map is a `.map` file that maps each position in the minified bundle back to the original file, line and name, so DevTools and error trackers can show your real code. In production the usual choice is to generate them, upload them to the error tracker and not serve them publicly.

[Full answer →](https://irbisa.com/topic/frontend-tooling/what-are-source-maps/)

### 13. How do you decide which browsers to support, and how do `browserslist`, syntax transpiling and polyfills relate?

Decide from your users' analytics and the business, write the decision down as a `browserslist` query, and let the tools work from it: transpilers rewrite newer syntax for those browsers, and polyfills add the APIs they lack. A transpiler alone cannot add a missing function.

[Full answer →](https://irbisa.com/topic/frontend-tooling/how-do-you-decide-which-browsers-to-support/)

### 14. How do npm, Yarn and pnpm differ, and what is a phantom dependency?

All three install from the npm registry; they differ in how they lay out `node_modules`. npm and Yarn Classic hoist packages into one flat folder, while pnpm links them from a shared store, so code reaches only what it declares. A phantom dependency is a package you import without declaring it.

[Full answer →](https://irbisa.com/topic/frontend-tooling/how-do-npm-yarn-and-pnpm-differ/)

### 15. What does ESLint catch that TypeScript does not, and how do you split the work between ESLint, Prettier and `tsc` in CI?

TypeScript checks that types fit; ESLint checks patterns that type-check fine but are bugs or bad practice, such as a hook called conditionally, a missing effect dependency or a promise nobody awaits. Prettier only formats. Each tool has one job, and CI runs all three as separate checks.

[Full answer →](https://irbisa.com/topic/frontend-tooling/what-does-eslint-catch-that-typescript-does-not/)

### 16. What does the `exports` field in `package.json` do, and why does a package sometimes break when imported from ESM or CommonJS?

`exports` is a package's public entry map: every importable path and, per condition (`types`, `import`, `require`, `default`), the file it resolves to; anything unlisted cannot be imported. Most ESM and CommonJS breakage is a file whose real format differs from what the consumer or its types expect.

[Full answer →](https://irbisa.com/topic/frontend-tooling/#q-75316)

### 17. The dev server takes a minute to start and the production build takes ten. How do you find the cause and speed them up?

Measure before changing anything: time each step on its own and profile the bundler. The cause is usually a slow transform on every file (often Babel), type checking or linting inside the build, huge barrel imports, an old toolchain or a cold cache in CI.

[Full answer →](https://irbisa.com/topic/frontend-tooling/the-dev-server-takes-a-minute-to-start-and-the-production-build-takes-ten/)

### 18. How do you protect a frontend project from a compromised or malicious npm package?

Treat every dependency as code that can be hijacked: install only what the lockfile pins, wait before adopting brand-new versions, block install scripts, keep secrets out of reach of the install, and keep the dependency list short. No single measure is enough.

[Full answer →](https://irbisa.com/topic/frontend-tooling/how-do-you-protect-a-frontend-project-from-a-compromised-or-malicious-npm/)
