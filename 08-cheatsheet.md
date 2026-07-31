# 08 · Cheatsheet & Decision Guide

> A one‑page memory aid. Skim it to jog your memory or to pick a pattern fast.
> Follow a link for the full explanation, UML, and examples.

---

## ⚡ One‑line summaries

### Foundations — *OOP & SOLID*
| Concept | Remember it as… |
|---------|-----------------|
| [Encapsulation](01-oop-concepts.md#1-encapsulation) | "Hide the data, expose a safe door." |
| [Abstraction](01-oop-concepts.md#2-abstraction) | "Show what, hide how." |
| [Inheritance](01-oop-concepts.md#3-inheritance) | "Is‑a." |
| [Polymorphism](01-oop-concepts.md#4-polymorphism) | "One call, many behaviours." |
| [Composition](01-oop-concepts.md#composition-over-inheritance) | "Has‑a beats is‑a." |
| [**S**RP](02-solid-principles.md#s--single-responsibility-principle-srp) | "One reason to change." |
| [**O**CP](02-solid-principles.md#o--openclosed-principle-ocp) | "Add code, don't edit code." |
| [**L**SP](02-solid-principles.md#l--liskov-substitution-principle-lsp) | "Subtypes must not surprise you." |
| [**I**SP](02-solid-principles.md#i--interface-segregation-principle-isp) | "No empty methods." |
| [**D**IP](02-solid-principles.md#d--dependency-inversion-principle-dip) | "Depend on abstractions." |

### Creational — *how objects are born*
| Pattern | Remember it as… |
|---------|-----------------|
| [Singleton](03-creational-patterns.md#singleton) | "There is only one." |
| [Simple/Static Factory](03-creational-patterns.md#simple-static-factory) | "One method builds it for me." |
| [Factory Method](03-creational-patterns.md#factory-method) | "Subclass decides what to build." |
| [Abstract Factory](03-creational-patterns.md#abstract-factory) | "A matching set of things." |
| [Builder](03-creational-patterns.md#builder) | "Add parts, then `build()`." |
| [Prototype](03-creational-patterns.md#prototype) | "Copy and tweak." |
| [Object Pool](03-creational-patterns.md#object-pool) | "Borrow, use, return." |
| [Dependency Injection](03-creational-patterns.md#dependency-injection) | "Don't `new` it — get it handed to you." |

### Structural — *how objects are composed*
| Pattern | Remember it as… |
|---------|-----------------|
| [Adapter](04-structural-patterns.md#adapter) | "Plug converter." |
| [Bridge](04-structural-patterns.md#bridge) | "Split into two hierarchies." |
| [Composite](04-structural-patterns.md#composite) | "Tree of parts and wholes." |
| [Decorator](04-structural-patterns.md#decorator) | "Wrap to add features." |
| [Facade](04-structural-patterns.md#facade) | "One simple front door." |
| [Flyweight](04-structural-patterns.md#flyweight) | "Share one copy to save memory." |
| [Proxy](04-structural-patterns.md#proxy) | "Stand‑in that guards access." |

### Behavioral — *how objects talk*
| Pattern | Remember it as… |
|---------|-----------------|
| [Observer](05-behavioral-patterns.md#observer) | "Subscribe & get notified." |
| [Strategy](05-behavioral-patterns.md#strategy) | "Swappable algorithm." |
| [State](05-behavioral-patterns.md#state) | "Behavior changes with state." |
| [Command](05-behavioral-patterns.md#command) | "Action as an object (undo!)." |
| [Chain of Responsibility](05-behavioral-patterns.md#chain-of-responsibility) | "Pass it down the line." |
| [Template Method](05-behavioral-patterns.md#template-method) | "Fixed steps, fill the blanks." |
| [Iterator](05-behavioral-patterns.md#iterator) | "Give me the next one." |
| [Mediator](05-behavioral-patterns.md#mediator) | "Talk through the hub." |
| [Memento](05-behavioral-patterns.md#memento) | "Save & restore." |
| [Visitor](05-behavioral-patterns.md#visitor) | "Add ops without editing types." |
| [Interpreter](05-behavioral-patterns.md#interpreter) | "Evaluate a mini‑language." |
| [Null Object](05-behavioral-patterns.md#null-object) | "Do‑nothing instead of null." |

### Architectural — *how the app is organised*
| Pattern | Remember it as… |
|---------|-----------------|
| [MVVM](06-architectural-patterns.md#mvvm-model-view-viewmodel) | "View observes ViewModel state." |
| [MVI](06-architectural-patterns.md#mvi-model-view-intent) | "One state, one‑way flow." |
| [MVP](06-architectural-patterns.md#mvp-model-view-presenter) | "Presenter drives a dumb View." |
| [Repository](06-architectural-patterns.md#repository) | "Single source of truth for data." |
| [Use Case](06-architectural-patterns.md#use-case-interactor) | "One reusable action." |
| [Mapper](06-architectural-patterns.md#mapper-data-mapper) | "Convert model between layers." |
| [Clean Architecture](06-architectural-patterns.md#clean-architecture) | "Layers; dependencies point inward." |

---

## 🧭 "I have a problem…" → pattern

| Your problem | Try |
|--------------|-----|
| "This class does too many things." | [SRP](02-solid-principles.md#s--single-responsibility-principle-srp) — split by reason to change |
| "I edit the same `when` for every new type." | [OCP](02-solid-principles.md#o--openclosed-principle-ocp) + [Strategy](05-behavioral-patterns.md#strategy) |
| "This override throws / is empty." | [LSP](02-solid-principles.md#l--liskov-substitution-principle-lsp) / [ISP](02-solid-principles.md#i--interface-segregation-principle-isp) |
| "I can't unit‑test this class." | [DIP](02-solid-principles.md#d--dependency-inversion-principle-dip) + [DI](03-creational-patterns.md#dependency-injection) |
| "Anyone can corrupt this object's state." | [Encapsulation](01-oop-concepts.md#1-encapsulation) — `private set` |
| "My class hierarchy is exploding." | [Composition over inheritance](01-oop-concepts.md#composition-over-inheritance) |
| "I need exactly one shared instance." | Singleton / DI `@Singleton` |
| "This constructor has 8 optional params." | Builder / Kotlin named args |
| "I keep writing `when(type) { new X() }`." | Simple/Factory Method |
| "Creating this object is expensive & repeated." | Object Pool / Prototype |
| "My class `new`s up its own network/DB." | Dependency Injection |
| "A third‑party API doesn't match mine." | Adapter |
| "Subclasses are exploding combinatorially." | Bridge / Decorator |
| "I need a tree of UI/menu/files." | Composite |
| "I want to add behavior at runtime, stackable." | Decorator |
| "This subsystem is painful to use." | Facade |
| "Millions of near‑identical objects eat RAM." | Flyweight |
| "Lazy‑load / cache / gate access to an object." | Proxy |
| "UI must react to data changes." | Observer (LiveData/StateFlow) |
| "Pick between several algorithms at runtime." | Strategy |
| "Behavior depends on Loading/Success/Error." | State (sealed class) |
| "I need undo/redo or a job queue." | Command / Memento |
| "Requests flow through processing steps." | Chain of Responsibility |
| "Same algorithm skeleton, different steps." | Template Method |
| "Widgets interact in a tangled mess." | Mediator |
| "Save/restore across rotation." | Memento (`onSaveInstanceState`) |
| "Where do UI, logic & data go?" | MVVM + Repository |
| "Complex screen, want predictable state." | MVI |
| "Big app, many devs, framework‑independent core." | Clean Architecture |

---

## 🔀 Commonly confused — tell them apart

| These look alike… | …but the difference is |
|-------------------|------------------------|
| **Adapter vs Decorator vs Proxy vs Facade** | All wrap an object. Adapter **changes** the interface; Decorator **adds** behavior (same interface); Proxy **controls access** (same interface); Facade gives a **new, simpler** interface over many classes. |
| **Factory Method vs Abstract Factory** | Factory Method varies **one** product via subclassing. Abstract Factory produces a **family** of related products (and is often built *from* several factory methods). |
| **Simple Factory vs Factory Method** | Simple Factory = a `when`/`if` in **one method**. Factory Method = a **subclass overrides** a creation hook. |
| **Strategy vs State** | Same UML. Strategy = client **picks** an algorithm; it doesn't change itself. State = the object **transitions** its own behavior as internal state changes. |
| **Strategy vs Bridge** | Strategy is *behavioral* (swap an algorithm). Bridge is *structural* (split an abstraction from its implementation, wired once). |
| **Flyweight vs Object Pool** | Flyweight **shares one immutable** instance among many at once. Object Pool **lends a mutable** instance to one user who returns it. |
| **Decorator vs Chain of Responsibility** | Both chain wrappers. Decorator **always** adds to the result; CoR lets a handler **stop** or **pass** the request along. |
| **Observer vs Mediator** | Observer = one‑way broadcast (subject → observers). Mediator = multi‑directional coordination among peers via a hub. |
| **Proxy vs Adapter** | Proxy keeps the **same** interface (controls access); Adapter **changes** the interface. |
| **MVVM vs MVI** | MVVM often has several observable fields & direct VM calls. MVI has **one** immutable state + modeled **Intents** + strict one‑way flow. |

---

## 🟣 Kotlin idiom → pattern it replaces

| Kotlin feature | Replaces |
|----------------|----------|
| `object Foo` | Singleton |
| `companion object { fun create() }` | Simple/Static Factory |
| `class B(a: A) : A by a` | Decorator / Proxy (wrapper) |
| `by lazy { }` | Virtual Proxy / lazy Singleton |
| `Delegates.observable` | Observer (single property) |
| `(T) -> R` lambda param | Strategy / Command / Template step |
| `sealed interface` + `when` | State / Visitor / Result |
| `apply { }` / DSL builder | Builder |
| named + default args | Builder (telescoping‑constructor fix) |
| `data class` + `copy()` | Prototype / value object / MVI state |
| extension function | Decorator/Adapter (stateless) |
| `StateFlow` / `Flow` | Observer / reactive streams |

➡️ Full detail: **[07 · Kotlin Idioms](07-kotlin-idioms.md)**.

---

## 🎯 Architecture quick pick

| App | Recommended |
|-----|-------------|
| Learning / tiny demo | MVVM (keep it minimal) |
| Typical production app | **MVVM + Repository + Hilt** ✅ |
| Complex screens / Compose‑heavy | MVI + Repository + Use Cases |
| Large, multi‑module, big team | Clean Architecture + MVVM/MVI |
| Legacy `View` codebase | MVP (then migrate to MVVM) |

---

## ⚠️ Anti‑patterns to avoid

- **Pattern for its own sake.** Indirection you don't need is complexity you'll pay
  for. YAGNI.
- **God Object / God Activity** — everything in one class. Split responsibilities.
- **Singleton as a global mutable bag** — hidden coupling, untestable. Prefer
  DI‑scoped instances.
- **Leaking `Context`/`Activity`/`View`** in a process‑lifetime singleton.
- **Deep decorator/proxy stacks** nobody can debug.
- **A Use Case that just forwards one call** — needless ceremony.
- **Three identical models + mappers** in a tiny app — over‑engineering.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [07 · Kotlin Idioms](07-kotlin-idioms.md) | [README](README.md) | [09 · Java Reference](09-java-reference.md) |
