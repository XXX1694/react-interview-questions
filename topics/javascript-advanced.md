# Advanced JavaScript interview questions

Type coercion, call, apply and bind, the new operator, Map, Set and WeakMap, iterators and generators, Proxy, garbage collection, output puzzles, writing Promise.all, curry and an event emitter. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/javascript-advanced/)** · [All React topics](../README.md#all-topics)

### 1. What is the difference between `Map` and a plain object, and between `Set` and an array?

A `Map` takes keys of any type, keeps insertion order, knows its `size` and is iterable; a plain object turns every key into a string or symbol and suits records with known fields. A `Set` holds unique values with a fast `has`; an array allows duplicates, and `includes` scans every item.

[Full answer →](https://irbisa.com/topic/javascript-advanced/what-is-the-difference-between-map-and-a-plain-object-and-between-set/)

### 2. What are `WeakMap`, `WeakSet` and `WeakRef`, and when would you use them instead of `Map` and `Set`?

`WeakMap` and `WeakSet` hold their keys weakly: an entry does not keep its key object alive and disappears once that object is collected. `WeakRef` holds one object weakly and returns it from `deref()` until it is gone. Use them to attach data to objects whose lifetime you do not control.

[Full answer →](https://irbisa.com/topic/javascript-advanced/what-are-weakmap-weakset-and-weakref/)

### 3. What does each of these expressions evaluate to, and which coercion rules explain the results?

```javascript
console.log([] + {});
console.log('5' - 2);
console.log('5' + 2);
console.log(true + 1);
console.log(null + 1);
console.log(undefined + 1);
console.log([] == ![]);
console.log('b' + 'a' + +'a' + 'a');
```

They log `[object Object]`, `3`, `52`, `2`, `1`, `NaN`, `true` and `baNaNa`. Binary `+` concatenates as soon as either operand is a string after both are converted to primitives; every other arithmetic operator converts both sides to numbers.

[Full answer →](https://irbisa.com/topic/javascript-advanced/#q-75003)

### 4. Why does `0.1 + 0.2 === 0.3` return `false` in JavaScript, and how do you handle money and large integers safely?

A JavaScript `number` is a 64-bit IEEE 754 binary float, and `0.1` and `0.2` have no exact binary form, so their sum is `0.30000000000000004`. Compare with a tolerance, keep money in integer minor units, and use `BigInt` beyond `Number.MAX_SAFE_INTEGER`.

[Full answer →](https://irbisa.com/topic/javascript-advanced/why-does-0-1-0-2-0-3-return-false-in-javascript/)

### 5. What do `call`, `apply` and `bind` do, and how would you write a polyfill for `Function.prototype.bind`?

All three set `this` for a regular function. `call(thisArg, a, b)` invokes it at once with the arguments listed one by one, `apply(thisArg, [a, b])` invokes it with an array, and `bind(thisArg, a)` returns a new function with `this` and the leading arguments fixed for every later call.

[Full answer →](https://irbisa.com/topic/javascript-advanced/what-do-call-apply-and-bind-do/)

### 6. What does this code log, and why does `this` change between the calls?

```javascript
class Counter {
  count = 0;
  inc() {
    return ++this.count;
  }
  incArrow = () => ++this.count;
}

const c = new Counter();
const other = { count: 10, inc: c.inc, incArrow: c.incArrow };
console.log(c.inc());
console.log(other.inc());
console.log(other.incArrow());
console.log(c.inc.bind(other).call(c));
const { inc } = c;
inc();
```

It logs `1`, `11`, `2` and `12`, then throws `TypeError: Cannot read properties of undefined (reading 'count')`. A regular method takes `this` from the way it is called, a bound function from `bind`, and the class-field arrow from the instance that created it.

[Full answer →](https://irbisa.com/topic/javascript-advanced/#q-75005)

### 7. What does the `new` operator do step by step, and how would you reimplement it as a plain function?

`new Fn(args)` creates an empty object whose prototype is `Fn.prototype`, runs `Fn` with `this` set to that object and returns the object, unless `Fn` itself returns an object, which then replaces it. A primitive return value is ignored.

[Full answer →](https://irbisa.com/topic/javascript-advanced/what-does-the-new-operator-do-step-by-step/)

### 8. What do `Object.freeze`, `Object.seal` and property descriptors do, and why is a frozen object not deeply immutable?

Every property has a descriptor: a `value` and a `writable` flag (or a getter and setter instead), plus `enumerable` and `configurable`. `Object.seal` forbids adding and deleting properties, `Object.freeze` also makes values read-only, and both are shallow, so nested objects stay mutable.

[Full answer →](https://irbisa.com/topic/javascript-advanced/#q-75007)

### 9. What makes an object iterable, how does `Symbol.iterator` work, and how does `for...of` differ from `for...in`?

An object is iterable when it has a `[Symbol.iterator]()` method that returns an iterator: an object whose `next()` returns `{ value, done }`. `for...of` walks the values of any iterable; `for...in` walks the enumerable string keys of an object, inherited ones included.

[Full answer →](https://irbisa.com/topic/javascript-advanced/what-makes-an-object-iterable-how-does-symbol-iterator-work/)

### 10. What are generator functions, and where are they still useful in frontend code?

A generator function (`function*`) returns an iterator instead of running its body; each `next()` runs the body up to the next `yield` and pauses there with all local state intact. That makes lazy, possibly infinite sequences and step-by-step processes easy to write.

[Full answer →](https://irbisa.com/topic/javascript-advanced/#q-75009)

### 11. What does this promise chain log, and which `then` or `catch` handles each error?

```javascript
Promise.resolve(1)
  .then((x) => {
    throw new Error(`boom ${x}`);
  })
  .then((x) => console.log('a', x))
  .catch((err) => err.message.toUpperCase())
  .then(
    (x) => {
      console.log('b', x);
      throw new Error('again');
    },
    (err) => console.log('c', err.message),
  )
  .finally(() => console.log('d'))
  .catch((err) => console.log('e', err.message));
```

It logs `b BOOM 1`, then `d`, then `e again`. A thrown error skips every fulfilment handler until a rejection handler takes it; the first `catch` returns a value, which puts the chain back on the success path, and the second error goes past `c` to the last `catch`.

[Full answer →](https://irbisa.com/topic/javascript-advanced/#q-75010)

### 12. What is currying, and how would you implement a `curry` function that supports both `sum(1)(2)(3)` and `sum(1, 2)(3)`?

Currying turns a function of several arguments into a chain of calls that collects them until there are enough. `curry` compares the collected arguments with `fn.length`: with enough of them it calls `fn`, otherwise it returns a function that waits for more.

[Full answer →](https://irbisa.com/topic/javascript-advanced/what-is-currying-and-how-would-you-implement-a-curry-function-that-supports/)

### 13. How would you write a `memoize` function, and how do you stop its cache from growing forever?

Wrap the function, build a key from its arguments, return the cached result when the key is known, and otherwise compute it and store it. A plain cache grows without bound, so cap it: a `Map` keeps insertion order, which makes a small LRU cache easy, or key by object in a `WeakMap`.

[Full answer →](https://irbisa.com/topic/javascript-advanced/how-would-you-write-a-memoize-function/)

### 14. How would you implement an `EventEmitter` with `on`, `off`, `emit` and `once`?

Keep a `Map` from event name to a list of listeners: `on` appends, `off` removes, `emit` calls every listener with the arguments, and `once` registers a wrapper that removes itself before calling the real listener. Have `on` return an unsubscribe function.

[Full answer →](https://irbisa.com/topic/javascript-advanced/how-would-you-implement-an-eventemitter-with-on-off-emit-and-once/)

### 15. How would you implement `Promise.all` from scratch, keeping the result order and rejecting on the first error?

Return a new promise, wrap each input in `Promise.resolve`, store each value at its own index and count the fulfilled ones: resolve when the counter reaches the total, reject as soon as any input rejects. An empty input resolves right away with `[]`.

[Full answer →](https://irbisa.com/topic/javascript-advanced/how-would-you-implement-promise-all-from-scratch-keeping-the-result-order/)

### 16. How would you write `retry(fn, attempts)` that retries a failing async call with exponential backoff?

Call `fn` in a loop inside `try/catch`; on an error worth retrying, wait `baseDelay * 2 ** attempt` milliseconds with random jitter and try again, and after the last attempt rethrow the error. Retry only transient failures: network errors, 429 and 5xx.

[Full answer →](https://irbisa.com/topic/javascript-advanced/how-would-you-write-retry-fn-attempts-that-retries-a-failing-async-call/)

### 17. How would you run a list of async tasks with at most N in flight at once (a promise pool) and keep the results in order?

Start N workers that share one cursor into the task list: each worker takes the next index, awaits that task, stores the result at the same index and takes the next one until the list runs out. `Promise.all` over the workers resolves when every task has finished.

[Full answer →](https://irbisa.com/topic/javascript-advanced/how-would-you-run-a-list-of-async-tasks-with-at-most-n-in-flight-at-once/)

### 18. What is a `Proxy`, how do libraries like Immer, MobX and Vue use it, and what does it cost?

A `Proxy` wraps an object and sends operations on it (reading, writing, deleting, `in`, listing keys) through trap functions you write, with `Reflect` forwarding the default behaviour. Libraries use it to see every read and write without the caller doing anything special.

[Full answer →](https://irbisa.com/topic/javascript-advanced/#q-75017)

### 19. How does garbage collection work in a JavaScript engine like V8, and how can a closure keep a large object alive by accident?

The engine frees objects that can no longer be reached from the roots (globals, the call stack, live handles), not objects that are merely unused. V8 splits the heap into a young generation, collected often and cheaply, and an old generation, collected less often by mark-compact.

[Full answer →](https://irbisa.com/topic/javascript-advanced/how-does-garbage-collection-work-in-a-javascript-engine-like-v8/)
