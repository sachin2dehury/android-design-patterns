# 🎨 Design Patterns for Android Developers (Kotlin / Java)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Design patterns on Android are not academic rules to memorize — they are survival mechanisms forced by three hard OS constraints: the system kills and recreates your screens on rotation, the UI thread drops frames if blocked for more than `16.6 ms` (`8.3 ms` at `120 Hz`), and by default the framework instantiates `Activity` classes via a zero-argument constructor (`AppComponentFactory` on API 28+ and `FragmentFactory` are the escape hatches).**

A **deeply detailed, beginner-friendly, internals-first** guide to object-oriented design for Android — from **OOP fundamentals** and **SOLID principles** through every **design pattern** you will meet in the Android SDK, Jetpack, and modern Kotlin libraries.

Every topic comes with **plain-English definitions**, an **everyday physical analogy**, a **UML diagram paired immediately with a plain-English translator table**, **forcing constraints & invariants**, **`🔴 Naive vs. 🟢 Idiomatic` code**, **step-by-step dry-run state traces**, **real Android SDK internals**, and the **modern Kotlin shortcut**.

> **New here? Start with [00 · Introduction](00-introduction.md)** — it teaches you how to read UML in 60 seconds, explains the 3 Android forcing constraints, and helps you pick the right pattern without over-engineering.

---

## 🧭 Choose Your Path / Start by Goal (2 minutes)

| Who you are / What you need right now | Start here | Then jump to |
|---|---|---|
| **🌱 Complete beginner** (*"OOP and patterns feel abstract or overwhelming"*) | 1. [Plain-English Jargon Translator](#plain-english-jargon-translator)<br>2. [00 · Introduction](00-introduction.md) | [01 · OOP Concepts](01-oop-concepts.md) → [02 · SOLID](02-solid-principles.md) |
| **🔨 Building or refactoring an Android screen** (*"Where do UI, state, and network calls go?"*) | [06 · Architectural Patterns](06-architectural-patterns.md) (`MVVM`, `MVI`, `Repository`) | [Dependency Injection](03-creational-patterns.md#dependency-injection) · [Observer (`StateFlow`)](05-behavioral-patterns.md#observer) |
| **🩺 Debugging a messy class or code smell** (*"My Activity is 1,500 lines / hard to test"*) | [08 · Cheatsheet — 30-Second Code Smell Triage](08-cheatsheet.md) | [02 · SOLID Principles](02-solid-principles.md#all-five-together-one-screen-refactored) |
| **🟣 Writing modern Kotlin** (*"Do I really need a 5-class GoF pattern in Kotlin?"*) | [07 · Kotlin Idioms](07-kotlin-idioms.md) (`object`, `by`, `sealed`, lambdas) | [08 · Kotlin Idiom → Pattern Table](08-cheatsheet.md#-kotlin-idiom--pattern-it-replaces) |
| **☕ Preparing for interviews or reading Java SDK source** | [08 · Commonly Confused Patterns](08-cheatsheet.md#-commonly-confused--tell-them-apart) | [09 · Java Reference](09-java-reference.md) |

---

## Plain-English Jargon Translator

Technical docs often explain one unfamiliar word using three more unfamiliar words. Pin down these 10 core terms in plain English before diving in:

| Term you'll see | Plain-English meaning | Concrete Android example |
|---|---|---|
| **Class vs. Object (Instance)** | A **class** is the paper blueprint; an **object** (or **instance**) is the actual house built in RAM at runtime. | `class User` is the blueprint; `val alice = User("Alice")` is the object living in memory. |
| **Interface (Contract)** | A menu of promises (*what* methods exist) with zero commitment to *how* the kitchen cooks them. | `interface UserRepository` promises `suspend fun getUser(id: String): User` without naming Retrofit or Room. |
| **Coupling** | How tightly two classes are glued together. **High coupling** means changing class A forces you to edit class B. | A `ViewModel` that directly calls `Retrofit.Builder()` is tightly coupled to the network layer. |
| **Cohesion** | How focused a single class is on one job. **High cohesion** means every field and method in the class belongs together. | `UserDao` only runs SQL queries for users; it does not format dates or show toasts. |
| **Invariant** | A rule that **must remain true** before and after every operation, or the program enters a broken/corrupted state. | In `Singleton`, at most one instance exists per process; in `Encapsulation`, `balanceMinor >= 0`. |
| **Configuration Change** | When the user rotates the phone, switches dark/light mode, or changes language—Android **destroys and recreates** the `Activity`, but keeps `ViewModel` instances alive in RAM. | Rotating the screen calls `onDestroy()` on the old `Activity` and `onCreate()` on a brand-new `Activity` instance. |
| **Process Death** | When your app is in the background and the OS kills the entire Linux process to free RAM. **All** in-memory objects (`Activity`, `ViewModel`, `Singleton`) are wiped. | User opens the camera app, comes back 20 minutes later, and Android recreates your app from `SavedStateHandle` + disk. |
| **Main Thread (UI Thread)** | The single thread that draws pixels and handles touch events. It must finish every frame within `16.6 ms` (`60 Hz`) or `8.3 ms` (`120 Hz`). | Running a slow database query or JSON parse on the main thread freezes frames and triggers an **ANR dialog** (*Application Not Responding*, after ~5s of blocked input dispatch); Room throws an `IllegalStateException` on the main thread by default to prevent this. |
| **Boilerplate** | Repetitive ceremony code you have to write just to satisfy the language, without adding new business logic. | Forwarding 15 unchanged interface methods by hand in Java (which Kotlin deletes with `by` delegation). |
| **Delegation** | Handing a task over to a helper object (`has-a`) instead of inheriting behavior from a parent class (`is-a`). | `class LoggingRepo(val real: Repo) : Repo by real` forwards calls to `real` and adds logging. |

---

## 🗺️ How the Guide Fits Together

```mermaid
flowchart TD
    F["🧱 Part I: Foundations<br/>00 Intro · 01 OOP · 02 SOLID"] --> C["🏭 03 Creational<br/>How objects are born<br/>(Builder, Singleton, Factory, DI)"]
    F --> S["🧩 04 Structural<br/>How objects fit together<br/>(Adapter, Decorator, Facade, Proxy)"]
    F --> B["📡 05 Behavioral<br/>How objects communicate<br/>(Observer, Strategy, State, Chain)"]
    C --> A["🏛️ 06 Architectural<br/>How screens & data layers work<br/>(MVVM, MVI, Repository, Clean)"]
    S --> A
    B --> A
    A --> K["🟣 Part III: Modern Practice<br/>07 Kotlin Idioms · 08 Cheatsheet · 09 Java Ref"]
```

---

## 📚 The Chapters (Grouped by Part)

### Part I — Foundations (*Why patterns exist*)
| # | Chapter | What's inside |
|---|---------|---------------|
| 00 | [Introduction](00-introduction.md) | The 3 Android forcing constraints · plain-English jargon translator · 60-second UML primer · pattern decision flow · honesty-tag legend |
| 01 | [OOP Concepts](01-oop-concepts.md) | Class vs. object · Encapsulation · Abstraction · Inheritance · Polymorphism · Composition over inheritance · Association/Aggregation/Composition · Interface vs. abstract class · Coupling & cohesion · step-by-step memory traces |
| 02 | [SOLID Principles](02-solid-principles.md) | Single Responsibility · Open/Closed · Liskov Substitution · Interface Segregation · Dependency Inversion · full God-Activity refactor with rotation trace · SOLID → patterns map |

### Part II — The Pattern Catalog (*How objects & apps are built*)
| # | Chapter | What's inside |
|---|---------|---------------|
| 03 | [Creational Patterns](03-creational-patterns.md) | Singleton · Simple/Static Factory · Factory Method · Abstract Factory · Builder · Prototype · Dependency Injection · Object Pool |
| 04 | [Structural Patterns](04-structural-patterns.md) | Adapter · Bridge · Composite · Decorator · Facade · Flyweight · Proxy |
| 05 | [Behavioral Patterns](05-behavioral-patterns.md) | Observer · Strategy · State · Command · Chain of Responsibility · Template Method · Iterator · Mediator · Memento · Visitor · Interpreter · Null Object |
| 06 | [Architectural Patterns](06-architectural-patterns.md) | Evolutionary arc: God Activity → MVC → MVP → MVVM → MVI · Repository · Use Case · Mapper · Clean Architecture · Rotation vs. Process Death survival trace |

### Part III — Idiomatic Kotlin, Quick Lookup & Java Interop
| # | Chapter | What's inside |
|---|---------|---------------|
| 07 | [Kotlin Idioms](07-kotlin-idioms.md) | How `object`, `by`, `lazy`, sealed interfaces, higher-order functions, scope DSLs, `data class copy()`, and extensions replace classic ceremony (plus bytecode traps) |
| 08 | [Cheatsheet & Decision Guide](08-cheatsheet.md) | 30-second code-smell triage · Lifecycle & memory survival table · one-line summaries · "I have a problem…" router · commonly confused pairs |
| 09 | [Java Reference](09-java-reference.md) | The 10 patterns where Java and Kotlin differ most — side-by-side implementations, thread-race traces, and SDK reading guide |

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
| **L** | [Liskov Substitution](02-solid-principles.md#l--liskov-substitution-principle-lsp) | "Can any subtype replace the base safely?" | `View.onMeasure()` / `InputStream` EOF contract |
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
5. **For app architecture:** MVVM + Repository + Hilt covers the vast majority of production apps.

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

Every pattern across Chapters 03–06 follows a consistent, beginner-first progression so you build intuition before reading code:

1. **In one line & 🌍 Real-world analogy** — the core idea in everyday life before a single line of code.
2. **Why it exists (Forcing constraint & invariant)** — the exact Android or engineering pain (`🔴 Naive way` vs. `🟢 Pattern way`) and the rule that must stay true.
3. **UML diagram + 🤔 Plain-English translator table** — right underneath every UML diagram is a table translating every box and arrow into plain English, so abstract notation is never a roadblock.
4. **💻 Self-documenting Kotlin example + 🔍 Step-by-step dry-run trace** — runnable, descriptive code paired with a concrete table tracing state transitions step by step.
5. **🔍 How Android really does it + 🧩 Role mapping table** — a concrete Android SDK or Jetpack walkthrough (`RecyclerView` pool mechanics, `Retrofit` dynamic proxies, `Room` invalidation trackers, `StateFlow` lifecycle collection) with its own runtime diagram.
6. **✅ When to use · 🚫 When to avoid · 👍 Pros / 👎 Cons** — the honest trade-off ledger.
7. **📱 Tagged Android examples · Kotlin shortcut · 📚 Official references** — plus a curiosity bridge connecting to the next pattern.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

➡️ **Begin: [00 · Introduction](00-introduction.md)**
