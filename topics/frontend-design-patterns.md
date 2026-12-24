# OOP, SOLID & Design Patterns interview questions

Classes and OOP in TypeScript, SOLID, DRY, KISS and YAGNI, coupling and cohesion, GoF patterns in frontend code: observer, module, factory, strategy, adapter, facade, proxy, anti-patterns. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/frontend-design-patterns/)** · [All React topics](../README.md#all-topics)

### 1. What are the four principles of OOP, and how does each one look in TypeScript?

Encapsulation hides an object's state behind its methods, abstraction shows what an object does and not how, inheritance lets a subclass reuse a class's code, and polymorphism lets one call work with any object of the right type. In TypeScript all four sit on top of JavaScript's prototypes.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-are-the-four-principles-of-oop/)

### 2. What is the difference between `private` and `#private` in a TypeScript class, and what do `protected` and `readonly` add?

`private` is a TypeScript check that disappears after compilation, so at runtime the field is an ordinary property. `#private` is a JavaScript private field that the engine enforces. `protected` also opens a member to subclasses, and `readonly` forbids assigning it after the constructor.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-is-the-difference-between-private-and-private-in-a-typescript-class/)

### 3. When do you use an abstract class and when an interface in TypeScript?

An interface is only a contract: a shape with no code that disappears after compilation. An abstract class is a real class you cannot instantiate: it can hold fields and implemented methods for its subclasses. Use an interface by default and an abstract class when subclasses share real code.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/when-do-you-use-an-abstract-class-and-when-an-interface-in-typescript/)

### 4. What do DRY, KISS and YAGNI mean, and when does removing duplication make frontend code worse?

DRY (don't repeat yourself) says each piece of knowledge lives in one place, KISS (keep it simple) says pick the simplest design that works, and YAGNI (you aren't gonna need it) says do not build for needs you only imagine. Merging duplicates hurts when the copies only look alike.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-do-dry-kiss-and-yagni-mean/)

### 5. What do low coupling and high cohesion mean in a frontend codebase, and how do you spot code that has neither?

Coupling is how much a module depends on the details of other modules; cohesion is how closely the code inside one module belongs together. Aim for low coupling and high cohesion: a change then stays in one place, and each module has one clear job.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-do-low-coupling-and-high-cohesion-mean-in-a-frontend-codebase/)

### 6. Why is composition usually preferred over inheritance in TypeScript code, and when is extending a class still the right choice?

Inheritance ties a subclass to its parent's internals, so a change in the base class can break subclasses it has never seen, and a hierarchy allows one axis of variation. Composition holds parts and uses their public API. Extend when the platform expects it: `Error`, `HTMLElement`.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/why-is-composition-usually-preferred-over-inheritance-in-typescript-code/)

### 7. What are the five SOLID principles, and what does each look like in plain TypeScript: services, API clients and validators?

SOLID is five design rules: single responsibility, open/closed, Liskov substitution, interface segregation and dependency inversion. In TypeScript they apply to modules and functions as much as to classes.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-are-the-five-solid-principles/)

### 8. `GuestCart` extends `Cart` and throws from `checkout()`. Which SOLID principle does it break, and how would you fix the design?

```typescript
class Cart {
  protected items: CartItem[] = [];
  add(item: CartItem) { this.items.push(item); }
  checkout(api: OrdersApi): Promise<string> { return api.createOrder(this.items); }
}

// guests can fill a cart but must sign in to pay
class GuestCart extends Cart {
  override async checkout(): Promise<string> { throw new Error('Sign in to check out'); }
}

async function buyNow(cart: Cart, item: CartItem, api: OrdersApi) {
  cart.add(item);
  return cart.checkout(api);
}
```

It breaks the Liskov substitution principle: `buyNow` is written for any `Cart` and expects `checkout()` to create an order, while a `GuestCart` compiles and then throws. Fix the model, not the subclass: make checkout require a signed-in user, so a guest cannot even write the call.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/#q-75708)

### 9. What are the Module and Singleton patterns, and why is an ES module already a singleton?

The Module pattern keeps state private in a closure and exposes a public API; Singleton ensures one instance with one global access point. An ES module does both: its top-level scope is private and it is evaluated once, so every file that imports it shares the same exported object.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-are-the-module-and-singleton-patterns/)

### 10. What is the Factory pattern, and how would you use a factory to create the right API client for each environment?

A factory is a function or method that creates objects and returns them as an interface, so the caller never names a concrete class. `createApiClient(env)` returns the production client, a staging one or an in-memory fake for tests, and only the factory knows which.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-is-the-factory-pattern/)

### 11. What is the difference between the Adapter and Facade patterns, and where do you use each in a frontend app?

An adapter converts one interface into the one your code expects, such as a backend DTO or an SDK into your own types. A facade puts one simple interface in front of several parts, such as `users.search()` over the URL, auth, JSON and errors. One changes a shape; the other hides complexity.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-is-the-difference-between-the-adapter-and-facade-patterns/)

### 12. What is the Proxy pattern, and how is it different from the JavaScript `Proxy` object?

A proxy is a stand-in with the same interface as the real object that controls access to it: it creates the object lazily, caches results, checks permissions or forwards calls. The pattern is usually a small wrapper class; the JavaScript `Proxy` is one generic way to build one.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/#q-75712)

### 13. What is the Decorator pattern, and how do wrapper functions and TypeScript decorators such as `@logged` implement it?

A decorator wraps an object or function in another with the same interface and adds behaviour around the call: logging, timing, caching, retries. In TypeScript it is usually a higher-order function; the `@decorator` syntax (TypeScript 5.0+, from the TC39 proposal) does the same for class members.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-is-the-decorator-pattern/)

### 14. What is the difference between the Observer pattern and publish/subscribe, and where do you meet each in frontend code?

With Observer, the subject keeps its own list of observers and calls them, so each observer subscribes to a specific object. With publish/subscribe, a broker or channel sits in between: publishers and subscribers know only a topic or channel name, never each other.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-is-the-difference-between-the-observer-pattern-and-publish-subscribe/)

### 15. Find the bug: `destroy()` calls `off`, yet every closed search panel keeps re-rendering on each store change.

```typescript
class SearchPanel {
  constructor(readonly store: SearchStore, readonly el: HTMLElement) {
    store.on('change', this.render.bind(this));
  }
  render() {
    this.el.textContent = `${this.store.results.length} results`;
  }
  destroy() {
    this.store.off('change', this.render.bind(this));
    this.el.remove();
  }
}
```

`bind` creates a new function on every call, so `off` receives a function that was never registered and removes nothing. The store keeps calling the `render` of every panel ever opened, and its listener list keeps those panels and their removed elements in memory.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/#q-75715)

### 16. What is the Mediator pattern, and how is it different from Observer?

A mediator coordinates a group of objects that would otherwise call each other: each one reports its changes to the mediator, and the mediator decides who else must change. Observer only broadcasts that something happened; a mediator holds the rules of how the parts interact.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/#q-75716)

### 17. What are the Strategy and Command patterns, and why are both often just functions or plain objects in TypeScript?

Strategy makes an algorithm interchangeable: the caller passes in how to price, sort or validate. Command turns a request into a value, so it can be queued, logged, retried or undone. With first-class functions, a strategy is a function, and a command a function or a plain object.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-are-the-strategy-and-command-patterns/)

### 18. Which classic design patterns does JavaScript make trivial with first-class functions, closures and modules, and which ones still need design?

Many patterns shrink to a language feature: Strategy and Command become functions, Singleton and Module an ES module, Iterator the iteration protocol. Adapter, Facade, Proxy and Mediator still need design, because they decide how parts connect.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/which-classic-design-patterns-does-javascript-make-trivial-with-first-class/)

### 19. What are MVC and MVVM, and how do their roles map onto a React app?

MVC splits an app into a model (data and rules), a view and a controller that turns input into model changes; MVVM swaps the controller for a view model that holds display-ready state and commands. In React, components are the view and a custom hook often plays the view model.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/what-are-mvc-and-mvvm/)

### 20. How do you apply dependency inversion to a frontend's API layer (ports and adapters), and when is it not worth it?

Let the business code own the interface it needs (a port such as `OrdersGateway`, in its own types), and write the HTTP, GraphQL or in-memory code as adapters that implement it. The domain then never imports `fetch`, axios or the backend's DTOs, and the entry point picks the adapter.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/how-do-you-apply-dependency-inversion-to-a-frontends-api-layer-ports/)

### 21. Which anti-patterns do you meet most in frontend codebases (a god store, a `utils` dumping ground, the wrong abstraction), and how do you refactor out of them?

The usual three: a god object every feature reads and writes, a `utils` folder with no single purpose, and a shared component bent by flags to fit cases it was not made for. Refactor in small, tested steps, one responsibility at a time, keeping the old entry point until callers move.

[Full answer →](https://irbisa.com/topic/frontend-design-patterns/which-anti-patterns-do-you-meet-most-in-frontend-codebases-a-god-store-a-utils/)
