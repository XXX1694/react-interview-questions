# JavaScript for React interview questions

Closures, scope, this, prototypes, equality, the event loop, promises and async/await, modules, immutability, array methods. Junior · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/javascript-essentials/)** · [All React topics](../README.md#all-topics)

### 1. What is the difference between `var`, `let` and `const`, and what is the temporal dead zone?

`var` is function-scoped, hoisted with the value `undefined` and can be redeclared. `let` and `const` are block-scoped and sit in a temporal dead zone until their declaration runs, so reading them earlier throws a `ReferenceError`; `const` also cannot be reassigned.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-var-let-and-const/)

### 2. What is the difference between `==` and `===` in JavaScript?

`===` compares without type conversion: the values must have the same type and value. `==` first converts the operands to a common type, so `'1' == 1` and `0 == ''` are `true`. Use `===`; the one common exception is `x == null`, which matches both `null` and `undefined`.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-and-in-javascript/)

### 3. What is the difference between primitive and reference types in JavaScript?

Primitives (`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`) are immutable values copied on assignment. Objects, arrays and functions are reference types: a variable holds a reference, so copying the variable shares the same object.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-primitive-and-reference-types-in-javascript/)

### 4. What is the difference between `null` and `undefined`?

`undefined` means no value was ever assigned: an uninitialized variable, a missing property or argument, a function without `return`. `null` is a value you assign on purpose to say "nothing here". `null == undefined` is `true`, while `null === undefined` is `false`.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-null-and-undefined/)

### 5. What is a closure, and where do closures show up in React?

A closure is a function together with the variables of the scope where it was created. The function keeps access to those variables even after the outer function has returned.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-a-closure/)

### 6. What does this code log, and how do you make it log 0, 1, 2?

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 0);
}
```

It logs `3` three times. `var` creates one `i` for the whole function, all three callbacks close over that same variable, and by the time the timers fire the loop has finished and left `i` at `3`.

[Full answer →](https://irbisa.com/topic/javascript-essentials/#q-72105)

### 7. What does this code log, and why can a function declaration be called before its line while a function expression cannot?

```javascript
console.log(greet());
console.log(typeof hello);

function greet() {
  return 'hi';
}

var hello = function () {
  return 'hello';
};

console.log(hello());
console.log(wave());

var wave = () => 'wave';
```

It logs `hi`, `undefined` and `hello`, then throws `TypeError: wave is not a function`. A function declaration is hoisted with its body; `var hello = function...` hoists only the variable, which holds `undefined` until its line runs, and an arrow stored in a `var` behaves the same way.

[Full answer →](https://irbisa.com/topic/javascript-essentials/#q-72120)

### 8. What do destructuring, spread and rest, optional chaining `?.` and nullish coalescing `??` do?

Destructuring unpacks object and array values into variables; spread `...` expands an iterable or object into another; rest `...` collects what is left; `?.` returns `undefined` instead of throwing when the left side is `null` or `undefined`; `??` gives a fallback only for `null` and `undefined`.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-do-destructuring-spread-and-rest-optional-chaining-and-nullish-coalescing/)

### 9. Which array methods do you use most in React code, and which of them mutate the array?

`map`, `filter`, `find`, `some`, `every`, `reduce` and `slice` return new values and leave the array alone, which is what React state needs. `push`, `pop`, `splice`, `sort`, `reverse` and `fill` change the array in place; ES2023 added copying versions: `toSorted`, `toReversed`, `toSpliced`, `with`.

[Full answer →](https://irbisa.com/topic/javascript-essentials/which-array-methods-do-you-use-most-in-react-code/)

### 10. What is the difference between a shallow and a deep copy, and how do you make each?

A shallow copy creates a new top-level object but shares the nested objects with the original; a deep copy duplicates every level. Spread (`{...obj}`, `[...arr]`) and `Object.assign` are shallow; `structuredClone(obj)` makes a deep copy.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-a-shallow-and-a-deep-copy/)

### 11. How is `this` determined in JavaScript, and how do arrow functions differ?

For a regular function `this` depends on the call: `obj.method()` gives `obj`, `call`, `apply` and `bind` set it explicitly, `new` gives the new object, and a plain call gives `undefined` in strict mode. An arrow function has no own `this` and takes it from the scope where it was defined.

[Full answer →](https://irbisa.com/topic/javascript-essentials/how-is-this-determined-in-javascript/)

### 12. How does prototypal inheritance work, and what does the `class` keyword add to it?

Every object has a hidden link to another object, its prototype. When a property is missing on the object, JavaScript looks it up along this prototype chain until it reaches `null`. `class` is cleaner syntax over the same mechanism: its methods live on `ClassName.prototype`.

[Full answer →](https://irbisa.com/topic/javascript-essentials/how-does-prototypal-inheritance-work/)

### 13. What is the difference between named and default exports, and how do ES modules differ from CommonJS?

A module has any number of named exports, imported by exact name in braces, and at most one default export, imported under any name. ES modules (`import`/`export`) are static and resolved before code runs; CommonJS (`require`) is Node's older format, loaded synchronously at runtime.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-named-and-default-exports/)

### 14. What is a Promise, and how does `async`/`await` relate to it?

A Promise is an object for a value that arrives later: it starts `pending` and settles once, either `fulfilled` with a value or `rejected` with an error. `async`/`await` is syntax over promises: an `async` function always returns a promise, and `await` pauses that function until a promise settles.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-a-promise/)

### 15. What is the difference between `Promise.all`, `Promise.allSettled`, `Promise.race` and `Promise.any`, and when do you use each?

All four take several promises and return one. `all` resolves with every result or rejects on the first error; `allSettled` waits for all and reports each outcome; `race` settles like the first promise to settle; `any` resolves with the first success and rejects only if all fail.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-is-the-difference-between-promise-all-promise-allsettled-promise-race/)

### 16. How do you handle errors in `async`/`await` code, and what happens to a promise rejection that nobody catches?

Wrap the `await` in `try/catch` where you can do something about the failure, and let it propagate elsewhere: a rejection travels up through every function that awaits it, like a thrown exception. A rejection nobody handles fires `unhandledrejection` in the browser and stops a Node process.

[Full answer →](https://irbisa.com/topic/javascript-essentials/how-do-you-handle-errors-in-async-await-code/)

### 17. How does the JavaScript event loop work: what are the call stack, microtasks and macrotasks?

JavaScript runs one piece of code at a time on a call stack. When the stack is empty, the event loop first runs all queued microtasks (promise callbacks, `await` continuations, `queueMicrotask`), then lets the browser render if needed, then takes the next macrotask (a timer, an event, a message).

[Full answer →](https://irbisa.com/topic/javascript-essentials/how-does-the-javascript-event-loop-work/)

### 18. In what order does this code log, and why?

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

(async () => {
  console.log('4');
  await null;
  console.log('5');
})();

console.log('6');
```

It logs `1, 4, 6, 3, 5, 2`. Synchronous code runs first, including the start of the `async` function up to `await`; then the microtasks run in the order they were queued (the `.then`, then the `await` continuation); the `setTimeout` callback is a macrotask and runs last.

[Full answer →](https://irbisa.com/topic/javascript-essentials/#q-72115)

### 19. Find the bug: `saveAll` logs "done" before any user is saved.

```javascript
async function saveAll(users) {
  users.forEach(async (user) => {
    await saveUser(user);
  });
  console.log('done');
}
```

`forEach` ignores the promises its callback returns, so `saveAll` never waits for them: it logs `done` immediately, and a failed save becomes an unhandled rejection instead of an error the caller can catch.

[Full answer →](https://irbisa.com/topic/javascript-essentials/#q-72116)

### 20. How do you implement `debounce`, and when do you use it instead of `throttle`?

`debounce` delays a call until a burst of events has been quiet for N ms, so only the last call runs, for example a search request after the user stops typing. `throttle` runs at most once per N ms during the burst, which suits scroll or resize handlers that must keep updating.

[Full answer →](https://irbisa.com/topic/javascript-essentials/how-do-you-implement-debounce/)

### 21. What causes memory leaks in a single-page React app, and how do you find them?

A leak is memory that stays reachable after you stop needing it, so the garbage collector cannot free it. In an SPA the usual causes are listeners, timers and subscriptions that outlive their component, caches that only grow, and detached DOM nodes still referenced from a long-lived object.

[Full answer →](https://irbisa.com/topic/javascript-essentials/what-causes-memory-leaks-in-a-single-page-react-app/)
