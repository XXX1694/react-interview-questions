# TypeScript Type System interview questions

type vs interface, any, unknown and never, narrowing and type guards, structural typing, enums and literal unions, generics and constraints, keyof and typeof, mapped and conditional types, infer, declaration files. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/typescript-type-system/)** · [All React topics](../README.md#all-topics)

### 1. What is the difference between `type` and `interface` in TypeScript, and which do you use by default?

Both describe object shapes and are interchangeable for most models and props. An `interface` describes only objects and can be reopened to add fields (declaration merging); a `type` alias can name any type. A common default: `interface` for objects, `type` for the rest.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-is-the-difference-between-type-and-interface-in-typescript/)

### 2. What is the difference between `any`, `unknown` and `never`?

`any` switches type checking off: anything can be assigned to it and you can do anything with it. `unknown` also accepts any value, but you must narrow it before use, which makes it the safe type for unchecked data. `never` is the empty type: no value has it.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-is-the-difference-between-any-unknown-and-never/)

### 3. What happens to TypeScript types when the code runs, and why can you not write `value instanceof User` when `User` is an interface?

They disappear: the compiler erases every annotation, interface and type alias, and the JavaScript that runs has no trace of them. `instanceof` is a runtime check against a constructor function, and an interface has no runtime value, so TypeScript reports "'User' only refers to a type".

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-happens-to-typescript-types-when-the-code-runs/)

### 4. What is type narrowing, and which checks does TypeScript narrow on?

Narrowing is TypeScript following your runtime checks through the code: after `if (typeof x === 'string')`, `x` is a `string` inside the branch and the rest of the union after an early `return`. It narrows on `typeof`, `instanceof`, `in`, equality, truthiness, `Array.isArray` and type guards.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-is-type-narrowing/)

### 5. What are union and intersection types, and what do you get from `A & B` when both declare the same property with different types?

A union `A | B` is a value of either type, so until you narrow you can use only what both have. An intersection `A & B` is both at once and has every property of each. A property declared in both gets the intersection of its types, so `string & number` makes it `never`.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-are-union-and-intersection-types/)

### 6. TypeScript is structurally typed: why does it accept the object with an extra `label` in the first call and reject it in the second?

```typescript
interface Point {
  x: number;
  y: number;
}

function draw(p: Point) {
  console.log(p.x, p.y);
}

const p = { x: 1, y: 2, label: 'A' };
draw(p);                          // ok
draw({ x: 1, y: 2, label: 'A' }); // error
```

Structural typing means a value fits a type if it has the required properties, whatever else it carries, so `p` passes. An object literal written right at the call is "fresh", and TypeScript adds an excess property check to it, because an unknown key there is almost always a typo.

[Full answer →](https://irbisa.com/topic/typescript-type-system/#q-75206)

### 7. What are a type guard (`value is T`) and an assertion function (`asserts value is T`), and what is the risk of writing one?

A type guard returns `value is T`: when it returns `true`, TypeScript narrows the argument to `T` in that branch. An assertion function, `asserts value is T`, throws when the check fails, so the code after the call is narrowed. The risk: the compiler trusts the signature and never checks the body.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-are-a-type-guard-value-is-t-and-an-assertion-function-asserts-value-is-t/)

### 8. Why do many teams avoid `enum` in TypeScript, and what do they use instead?

An `enum` is one of the few TypeScript features that emits runtime code, and it behaves unlike the rest of the type system: numeric enums map values back to names, string enums reject plain literals. Most teams use a string literal union, plus an `as const` object for runtime values.

[Full answer →](https://irbisa.com/topic/typescript-type-system/why-do-many-teams-avoid-enum-in-typescript/)

### 9. What does each of these type aliases resolve to, and what do `keyof`, `typeof` and indexed access `T[K]` do here?

```typescript
const config = {
  api: 'https://example.com',
  retries: 3,
  features: ['search', 'chat'],
};
const roles = ['admin', 'editor'] as const;

type Config = typeof config;
type ConfigKey = keyof Config;
type Retries = Config['retries'];
type Feature = Config['features'][number];
type Role = (typeof roles)[number];
type Dict = keyof { [key: string]: boolean };
```

`Config` is `{ api: string; retries: number; features: string[] }`, `ConfigKey` is `'api' | 'retries' | 'features'`, `Retries` is `number`, `Feature` is just `string`, `Role` is `'admin' | 'editor'`, and `Dict` is `string | number`.

[Full answer →](https://irbisa.com/topic/typescript-type-system/#q-75209)

### 10. How do you write a generic `getProperty(obj, key)` whose return type follows the key, and what does `K extends keyof T` mean?

Give the function two type parameters, `T` for the object and `K extends keyof T` for the key, and return `T[K]`. The constraint says `K` must be one of `T`'s keys, so a wrong key is a compile error, and the result has the type of exactly that property.

[Full answer →](https://irbisa.com/topic/typescript-type-system/how-do-you-write-a-generic-getproperty-obj-key-whose-return-type-follows/)

### 11. What are function overloads in TypeScript, and when are they better than a single signature with a union parameter?

Overloads are several call signatures written above one implementation: callers see only the overloads, and the implementation must handle all of them. They pay off when the return type depends on which arguments are passed; when it does not, one signature with a union parameter is simpler.

[Full answer →](https://irbisa.com/topic/typescript-type-system/#q-75211)

### 12. What is a `.d.ts` file, and how do you add types for an untyped package or add your own property to `Window`?

A `.d.ts` file holds only type declarations and no code: it describes JavaScript that exists elsewhere. For an untyped package, install `@types/<name>` or write `declare module '<name>'`; to add a global such as `window.analytics`, augment the `Window` interface inside `declare global`.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-is-a-d-ts-file/)

### 13. What is a mapped type, and how would you implement `Pick`, `Omit` and a `DeepPartial` yourself?

A mapped type builds an object type by looping over a union of keys: `{ [K in Keys]: T[K] }`. `Pick` loops over the chosen keys, `Omit` over all keys with the unwanted ones remapped to `never`, and `DeepPartial` makes every property optional and recurses into nested objects.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-is-a-mapped-type/)

### 14. What are conditional types, and how does `infer` let you write your own `ReturnType` or unwrap a `Promise`?

A conditional type `T extends U ? X : Y` picks a type by whether `T` is assignable to `U`, a ternary for types. Inside `extends`, `infer R` declares a type variable that TypeScript fills in by matching, so `T extends (...args: any[]) => infer R ? R : never` extracts the return type.

[Full answer →](https://irbisa.com/topic/typescript-type-system/what-are-conditional-types/)

### 15. What are template literal types, and how would you derive handler names like `onClick` from an event name like `click`?

Template literal types build string literal types with backtick syntax: `` `on${Capitalize<E>}` `` turns `'click'` into `'onClick'`, and a union expands into every combination. With key remapping in a mapped type, they generate a whole object of handler props from a map of events.

[Full answer →](https://irbisa.com/topic/typescript-type-system/#q-75215)

### 16. What do these four aliases resolve to, and why does wrapping both sides of `extends` in square brackets change the result?

```typescript
type ToArray<T> = T extends unknown ? T[] : never;
type ToArrayWhole<T> = [T] extends [unknown] ? T[] : never;

type A = ToArray<string | number>;
type B = ToArrayWhole<string | number>;
type C = ToArray<never>;
type D = ToArrayWhole<never>;
```

`A` is `string[] | number[]`, `B` is `(string | number)[]`, `C` is `never` and `D` is `never[]`. A conditional type over a bare type parameter is distributive: it runs once per union member and joins the results. `[T]` is not a bare parameter, so the union is checked as a whole.

[Full answer →](https://irbisa.com/topic/typescript-type-system/#q-75216)

### 17. How do you make two string ids such as `UserId` and `OrderId` incompatible in TypeScript (branded types)?

Intersect the base type with a marker property no real value has: `type UserId = string & { readonly [brand]: 'UserId' }`. A plain `string` or an `OrderId` lacks that marker, so passing one where a `UserId` is expected fails, and branded values come only from one function that validates and casts.

[Full answer →](https://irbisa.com/topic/typescript-type-system/#q-75217)

### 18. What are covariance and contravariance, and why does TypeScript check method parameters more loosely than function-typed properties?

Covariance keeps the direction of subtyping: a `Dog[]` works as an `Animal[]`. Contravariance reverses it: a handler of any `Animal` can replace a handler of `Dog`. Under `strictFunctionTypes` function parameters are contravariant; method parameters stay bivariant to keep arrays covariant.

[Full answer →](https://irbisa.com/topic/typescript-type-system/#q-75218)
