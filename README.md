# 🎨 Design Patterns for Android Developers (Kotlin / Java)

A **detailed, beginner‑friendly** guide to object‑oriented design for Android —
from **OOP fundamentals** and **SOLID principles** through every **design pattern**
you'll meet in the SDK. Each topic is explained in **simple language**, with a **UML
diagram**, **when to use / avoid**, **pros & cons**, real **Android SDK & library
examples**, and the modern **Kotlin shortcut**.

> **New here? Start with [00 · Introduction](00-introduction.md)**, then work through
> [01 · OOP](01-oop-concepts.md) → [02 · SOLID](02-solid-principles.md) → the pattern
> chapters. The foundations make the patterns obvious.

---

## 📚 The chapters

| # | Chapter | What's inside |
|---|---------|---------------|
| 00 | [Introduction](00-introduction.md) | What patterns are, the families, UML primer, how to choose, honesty‑tag legend |
| 01 | [OOP Concepts](01-oop-concepts.md) | Class vs object · Encapsulation · Abstraction · Inheritance · Polymorphism · Composition over inheritance · Association/Aggregation/Composition · Interface vs abstract class · Coupling & cohesion · Kotlin specifics |
| 02 | [SOLID Principles](02-solid-principles.md) | Single Responsibility · Open/Closed · Liskov Substitution · Interface Segregation · Dependency Inversion · full refactor example · SOLID→patterns map |
| 03 | [Creational](03-creational-patterns.md) | Singleton · Simple/Static Factory · Factory Method · Abstract Factory · Builder · Prototype · Object Pool · Dependency Injection |
| 04 | [Structural](04-structural-patterns.md) | Adapter · Bridge · Composite · Decorator · Facade · Flyweight · Proxy |
| 05 | [Behavioral](05-behavioral-patterns.md) | Observer · Strategy · State · Command · Chain of Responsibility · Template Method · Iterator · Mediator · Memento · Visitor · Interpreter · Null Object |
| 06 | [Architectural](06-architectural-patterns.md) | MVC · MVP · MVVM · MVI · Repository · Use Case · Mapper · Clean Architecture |
| 07 | [Kotlin Idioms](07-kotlin-idioms.md) | How `object`, `by`, `lazy`, sealed classes, lambdas & DSLs *replace* classic patterns |
| 08 | [Cheatsheet](08-cheatsheet.md) | One‑line summaries, decision guide, "commonly confused" table |
| 09 | [Java Reference](09-java-reference.md) | The same patterns in Java — and what Kotlin does for you |

---

## 🧱 Foundations

### OOP concepts — *the four pillars*
| Concept | One‑liner | Star Android example |
|---------|-----------|----------------------|
| [Encapsulation](01-oop-concepts.md#1-encapsulation) | Hide data behind a safe API | `private _uiState` + public `uiState` |
| [Abstraction](01-oop-concepts.md#2-abstraction) | Hide complexity behind a contract | `interface UserRepository`, `Drawable` |
| [Inheritance](01-oop-concepts.md#3-inheritance) | Reuse via "is‑a" | `MainActivity : AppCompatActivity()` |
| [Polymorphism](01-oop-concepts.md#4-polymorphism) | One call, many behaviours | `View.onDraw()` per subclass |
| [Composition over inheritance](01-oop-concepts.md#composition-over-inheritance) | Prefer "has‑a" wiring | Compose, `by` delegation |
| [Coupling & cohesion](01-oop-concepts.md#coupling--cohesion) | Low coupling, high cohesion | Hilt‑injected interfaces |

### SOLID principles
| | Principle | Ask yourself | Star Android example |
|--|-----------|--------------|----------------------|
| **S** | [Single Responsibility](02-solid-principles.md#s--single-responsibility-principle-srp) | "How many reasons would this class change?" | ViewModel / Repository / UseCase split |
| **O** | [Open/Closed](02-solid-principles.md#o--openclosed-principle-ocp) | "Do I edit old code to add a feature?" | OkHttp `Interceptor` |
| **L** | [Liskov Substitution](02-solid-principles.md#l--liskov-substitution-principle-lsp) | "Can any subtype replace the base safely?" | `super.onCreate()` contract |
| **I** | [Interface Segregation](02-solid-principles.md#i--interface-segregation-principle-isp) | "Am I writing empty methods?" | `TextWatcher` → `doAfterTextChanged` |
| **D** | [Dependency Inversion](02-solid-principles.md#d--dependency-inversion-principle-dip) | "Am I depending on a concrete class?" | Hilt `@Binds` to an interface |

---

## 🗺️ Full pattern catalog

### Creational — *how objects are born*
| Pattern | One‑liner | Star Android example |
|---------|-----------|----------------------|
| [Singleton](03-creational-patterns.md#singleton) | Exactly one shared instance | Room DB instance, Kotlin `object` |
| [Simple/Static Factory](03-creational-patterns.md#simple-static-factory) | One method picks the concrete type | `BitmapFactory`, `Calendar.getInstance()` |
| [Factory Method](03-creational-patterns.md#factory-method) | Subclass decides what to create | `ViewModelProvider.Factory`, `onCreateViewHolder` |
| [Abstract Factory](03-creational-patterns.md#abstract-factory) | A family of matching objects | `XmlPullParserFactory`, `AppComponentFactory` |
| [Builder](03-creational-patterns.md#builder) | Step‑by‑step complex object | `AlertDialog.Builder`, `NotificationCompat.Builder` |
| [Prototype](03-creational-patterns.md#prototype) | Clone an existing object | `data class copy()`, copy constructors |
| [Object Pool](03-creational-patterns.md#object-pool) | Reuse instead of re‑create | RecyclerView recycling, `Message.obtain()` |
| [Dependency Injection](03-creational-patterns.md#dependency-injection) | Dependencies handed in from outside | Hilt / Dagger, manual DI |

### Structural — *how objects are composed*
| Pattern | One‑liner | Star Android example |
|---------|-----------|----------------------|
| [Adapter](04-structural-patterns.md#adapter) | Make incompatible interfaces fit | `InputStreamReader`, RecyclerView.Adapter (≈) |
| [Bridge](04-structural-patterns.md#bridge) | Split abstraction from implementation | JDBC‑style API vs driver |
| [Composite](04-structural-patterns.md#composite) | Treat tree & leaf uniformly | `View` / `ViewGroup` |
| [Decorator](04-structural-patterns.md#decorator) | Wrap to add behavior | `ContextWrapper`, `java.io` streams |
| [Facade](04-structural-patterns.md#facade) | One simple door to a subsystem | Retrofit, Glide, `*Compat` |
| [Flyweight](04-structural-patterns.md#flyweight) | Share immutable data to save memory | `Integer.valueOf()`, `Drawable.ConstantState` |
| [Proxy](04-structural-patterns.md#proxy) | Stand‑in that controls access | Retrofit dynamic proxy, `by lazy`, AIDL |

### Behavioral — *how objects talk*
| Pattern | One‑liner | Star Android example |
|---------|-----------|----------------------|
| [Observer](05-behavioral-patterns.md#observer) | Notify many on change | `LiveData`, `StateFlow`, listeners |
| [Strategy](05-behavioral-patterns.md#strategy) | Swap algorithms at runtime | `RecyclerView.LayoutManager`, `Interpolator` |
| [State](05-behavioral-patterns.md#state) | Behavior changes with state | sealed UI state, `WorkInfo.State` |
| [Command](05-behavioral-patterns.md#command) | Request as an object | `Runnable`, `WorkRequest` |
| [Chain of Responsibility](05-behavioral-patterns.md#chain-of-responsibility) | Pass along a handler chain | OkHttp `Interceptor`, touch dispatch |
| [Template Method](05-behavioral-patterns.md#template-method) | Fixed skeleton, custom steps | `Activity` lifecycle |
| [Iterator](05-behavioral-patterns.md#iterator) | Walk a collection safely | `Iterator`, `Cursor`, `Sequence` |
| [Mediator](05-behavioral-patterns.md#mediator) | Central hub coordinates peers | `TabLayoutMediator`, `CoordinatorLayout` |
| [Memento](05-behavioral-patterns.md#memento) | Save & restore state | `onSaveInstanceState`, `SavedStateHandle` |
| [Visitor](05-behavioral-patterns.md#visitor) | Add operations without editing types | annotation processors (KSP) |
| [Interpreter](05-behavioral-patterns.md#interpreter) | Evaluate a small language | regex, SQL, date patterns |
| [Null Object](05-behavioral-patterns.md#null-object) | Do‑nothing stand‑in for null | no‑op listeners, Timber w/o trees |

### Architectural — *how the app is organised*
| Pattern | One‑liner | Use it when |
|---------|-----------|-------------|
| [MVVM](06-architectural-patterns.md#mvvm-model-view-viewmodel) | Observable state, no View ref | **default for most apps ✅** |
| [MVI](06-architectural-patterns.md#mvi-model-view-intent) | One immutable state, one‑way flow | complex screens / Compose |
| [MVP](06-architectural-patterns.md#mvp-model-view-presenter) | Presenter drives a passive view | legacy View codebases |
| [MVC](06-architectural-patterns.md#mvc-model-view-controller) | Original UI split | learning / tiny apps |
| [Repository](06-architectural-patterns.md#repository) | Single source of truth for data | any app with network/DB |
| [Use Case](06-architectural-patterns.md#use-case-interactor) | One reusable piece of logic | shared/complex business rules |
| [Mapper](06-architectural-patterns.md#mapper-data-mapper) | Convert models between layers | multi‑layer / Clean apps |
| [Clean Architecture](06-architectural-patterns.md#clean-architecture) | Concentric layers, deps point inward | large multi‑module apps |

---

## 🚀 Suggested learning path

1. **[OOP concepts](01-oop-concepts.md)** — encapsulation, abstraction, inheritance,
   polymorphism. Everything else builds on these.
2. **[SOLID](02-solid-principles.md)** — the five rules that explain *why* patterns exist.
3. **[Builder](03-creational-patterns.md#builder) · [Singleton](03-creational-patterns.md#singleton) · [Factory](03-creational-patterns.md#factory-method)** — you use these daily.
4. **[Observer](05-behavioral-patterns.md#observer) · [Strategy](05-behavioral-patterns.md#strategy) · [Adapter](04-structural-patterns.md#adapter)** — the backbone of Android UI.
5. **[MVVM](06-architectural-patterns.md#mvvm-model-view-viewmodel) + [Repository](06-architectural-patterns.md#repository)** — how modern apps are structured.
6. **[Dependency Injection](03-creational-patterns.md#dependency-injection)** — the glue that makes it all testable.
7. **[Kotlin Idioms](07-kotlin-idioms.md)** — the shortcuts that replace half of the above.
8. Everything else, on demand, when you hit the problem it solves.

---

## 🏷️ How the Android examples are tagged (read this!)

Real framework classes rarely match a textbook pattern perfectly. To stay honest,
each "In Android / libraries" example is tagged:

- ✅ **Canonical** — a genuine, textbook implementation.
- ≈ **Pattern‑like** — resembles it in spirit; close but not strict.
- ↔ **Actually _X_** — often filed under this pattern but really pattern *X*
  (called out so you learn the difference).

This is deliberate: many popular "Android design pattern" lists mislabel things
(e.g. RecyclerView recycling is **Object Pool**, not Flyweight; OkHttp interceptors
are **Chain of Responsibility**, not Decorator). This guide flags those.

---

## ✅ Golden rules (the meta‑advice)

1. **Start simple.** Plain function/class first; add a pattern only when real pain
   (duplication, rigidity, untestability) appears.
2. **Name the pain, then match a pattern** to it — never add one "just because".
3. **One pattern, one problem.** Don't stack five on a login screen.
4. **Prefer Kotlin idioms** where they do the job — a lambda often beats a Strategy
   class; `object` beats a hand‑written Singleton. But recognise the lambda *is* the
   Strategy pattern.
5. **For app architecture:** MVVM + Repository + Hilt covers ~90% of apps.

---

## 📖 Top external references

- **Refactoring.Guru — Design Patterns**: <https://refactoring.guru/design-patterns>
- **Android — Guide to app architecture**: <https://developer.android.com/topic/architecture>
- **Android — Dependency injection**: <https://developer.android.com/training/dependency-injection>
- **Kotlin docs**: <https://kotlinlang.org/docs/home.html>
- **Now in Android (official sample app)**: <https://github.com/android/nowinandroid>

> These docs are **Kotlin‑first**, with Java notes where the language mechanics
> differ. Scope: patterns relevant to Android app development — not an exhaustive
> academic catalog.

---

## 📊 What's inside every pattern

Each of the 35 patterns follows the same layout, so you can compare them easily:

- **Real‑world analogy** — the idea without any code.
- **UML diagram** — plus a **🤔 plain‑English table** naming every box in terms you
  already know, so the abstract diagram is never a blocker.
- **🔍 How Android really does it** — a *concrete SDK implementation* with its own
  diagram and step‑by‑step runtime flow. Not "RecyclerView uses this" — an actual
  walkthrough of how `RecyclerView` recycles views, how Retrofit turns an interface
  call into HTTP, how one Room write repaints your screen.
- **When to use / avoid**, **pros & cons**, tagged Android examples, the **Kotlin
  shortcut**, and a **📚 Learn more** link.

**87 diagrams** in total — class diagrams, flowcharts, sequence diagrams and state
machines.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

➡️ **Begin: [00 · Introduction](00-introduction.md)**
