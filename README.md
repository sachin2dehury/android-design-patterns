# 🎨 Design Patterns for Android Developers (Kotlin / Java)

A **detailed, beginner‑friendly** guide to the design patterns every Android
developer should know — each explained in **simple language**, with a **UML
diagram**, **when to use / avoid**, **pros & cons**, real **Android SDK & library
examples**, and the modern **Kotlin shortcut**.

> **New here? Start with [00 · Introduction](00-introduction.md)** — it explains
> what patterns are, how to read the UML, and how to choose one without
> over‑engineering.

---

## 📚 The chapters

| # | Chapter | What's inside |
|---|---------|---------------|
| 00 | [Introduction](00-introduction.md) | What patterns are, the families, UML primer, how to choose, honesty‑tag legend |
| 01 | [Creational](01-creational-patterns.md) | Singleton · Simple/Static Factory · Factory Method · Abstract Factory · Builder · Prototype · Object Pool · Dependency Injection |
| 02 | [Structural](02-structural-patterns.md) | Adapter · Bridge · Composite · Decorator · Facade · Flyweight · Proxy |
| 03 | [Behavioral](03-behavioral-patterns.md) | Observer · Strategy · State · Command · Chain of Responsibility · Template Method · Iterator · Mediator · Memento · Visitor · Interpreter · Null Object |
| 04 | [Architectural](04-architectural-patterns.md) | MVC · MVP · MVVM · MVI · Repository · Use Case · Mapper · Clean Architecture |
| 05 | [Kotlin Idioms](05-kotlin-idioms.md) | How `object`, `by`, `lazy`, sealed classes, lambdas & DSLs *replace* classic patterns |
| 06 | [Cheatsheet](06-cheatsheet.md) | One‑line summaries, decision guide, "commonly confused" table |

---

## 🗺️ Full pattern catalog

### Creational — *how objects are born*
| Pattern | One‑liner | Star Android example |
|---------|-----------|----------------------|
| [Singleton](01-creational-patterns.md#singleton) | Exactly one shared instance | Room DB instance, Kotlin `object` |
| [Simple/Static Factory](01-creational-patterns.md#simple-static-factory) | One method picks the concrete type | `BitmapFactory`, `Calendar.getInstance()` |
| [Factory Method](01-creational-patterns.md#factory-method) | Subclass decides what to create | `ViewModelProvider.Factory`, `onCreateViewHolder` |
| [Abstract Factory](01-creational-patterns.md#abstract-factory) | A family of matching objects | `XmlPullParserFactory`, `AppComponentFactory` |
| [Builder](01-creational-patterns.md#builder) | Step‑by‑step complex object | `AlertDialog.Builder`, `NotificationCompat.Builder` |
| [Prototype](01-creational-patterns.md#prototype) | Clone an existing object | `data class copy()`, copy constructors |
| [Object Pool](01-creational-patterns.md#object-pool) | Reuse instead of re‑create | RecyclerView recycling, `Message.obtain()` |
| [Dependency Injection](01-creational-patterns.md#dependency-injection) | Dependencies handed in from outside | Hilt / Dagger, manual DI |

### Structural — *how objects are composed*
| Pattern | One‑liner | Star Android example |
|---------|-----------|----------------------|
| [Adapter](02-structural-patterns.md#adapter) | Make incompatible interfaces fit | `InputStreamReader`, RecyclerView.Adapter (≈) |
| [Bridge](02-structural-patterns.md#bridge) | Split abstraction from implementation | JDBC‑style API vs driver |
| [Composite](02-structural-patterns.md#composite) | Treat tree & leaf uniformly | `View` / `ViewGroup` |
| [Decorator](02-structural-patterns.md#decorator) | Wrap to add behavior | `ContextWrapper`, `java.io` streams |
| [Facade](02-structural-patterns.md#facade) | One simple door to a subsystem | Retrofit, Glide, `*Compat` |
| [Flyweight](02-structural-patterns.md#flyweight) | Share immutable data to save memory | `Integer.valueOf()`, `Drawable.ConstantState` |
| [Proxy](02-structural-patterns.md#proxy) | Stand‑in that controls access | Retrofit dynamic proxy, `by lazy`, AIDL |

### Behavioral — *how objects talk*
| Pattern | One‑liner | Star Android example |
|---------|-----------|----------------------|
| [Observer](03-behavioral-patterns.md#observer) | Notify many on change | `LiveData`, `StateFlow`, listeners |
| [Strategy](03-behavioral-patterns.md#strategy) | Swap algorithms at runtime | `RecyclerView.LayoutManager`, `Interpolator` |
| [State](03-behavioral-patterns.md#state) | Behavior changes with state | sealed UI state, `WorkInfo.State` |
| [Command](03-behavioral-patterns.md#command) | Request as an object | `Runnable`, `WorkRequest` |
| [Chain of Responsibility](03-behavioral-patterns.md#chain-of-responsibility) | Pass along a handler chain | OkHttp `Interceptor`, touch dispatch |
| [Template Method](03-behavioral-patterns.md#template-method) | Fixed skeleton, custom steps | `Activity` lifecycle |
| [Iterator](03-behavioral-patterns.md#iterator) | Walk a collection safely | `Iterator`, `Cursor`, `Sequence` |
| [Mediator](03-behavioral-patterns.md#mediator) | Central hub coordinates peers | `TabLayoutMediator`, `CoordinatorLayout` |
| [Memento](03-behavioral-patterns.md#memento) | Save & restore state | `onSaveInstanceState`, `SavedStateHandle` |
| [Visitor](03-behavioral-patterns.md#visitor) | Add operations without editing types | annotation processors (KSP) |
| [Interpreter](03-behavioral-patterns.md#interpreter) | Evaluate a small language | regex, SQL, date patterns |
| [Null Object](03-behavioral-patterns.md#null-object) | Do‑nothing stand‑in for null | no‑op listeners, Timber w/o trees |

### Architectural — *how the app is organised*
| Pattern | One‑liner | Use it when |
|---------|-----------|-------------|
| [MVVM](04-architectural-patterns.md#mvvm-model-view-viewmodel) | Observable state, no View ref | **default for most apps ✅** |
| [MVI](04-architectural-patterns.md#mvi-model-view-intent) | One immutable state, one‑way flow | complex screens / Compose |
| [MVP](04-architectural-patterns.md#mvp-model-view-presenter) | Presenter drives a passive view | legacy View codebases |
| [MVC](04-architectural-patterns.md#mvc-model-view-controller) | Original UI split | learning / tiny apps |
| [Repository](04-architectural-patterns.md#repository) | Single source of truth for data | any app with network/DB |
| [Use Case](04-architectural-patterns.md#use-case-interactor) | One reusable piece of logic | shared/complex business rules |
| [Mapper](04-architectural-patterns.md#mapper-data-mapper) | Convert models between layers | multi‑layer / Clean apps |
| [Clean Architecture](04-architectural-patterns.md#clean-architecture) | Concentric layers, deps point inward | large multi‑module apps |

---

## 🚀 Suggested learning path

1. **[Builder](01-creational-patterns.md#builder) · [Singleton](01-creational-patterns.md#singleton) · [Factory](01-creational-patterns.md#factory-method)** — you use these daily.
2. **[Observer](03-behavioral-patterns.md#observer) · [Strategy](03-behavioral-patterns.md#strategy) · [Adapter](02-structural-patterns.md#adapter)** — the backbone of Android UI.
3. **[MVVM](04-architectural-patterns.md#mvvm-model-view-viewmodel) + [Repository](04-architectural-patterns.md#repository)** — how modern apps are structured.
4. **[Dependency Injection](01-creational-patterns.md#dependency-injection)** — the glue that makes it all testable.
5. **[Kotlin Idioms](05-kotlin-idioms.md)** — learn the shortcuts that replace half of the above.
6. Everything else, on demand, when you hit the problem it solves.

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

➡️ **Begin: [00 · Introduction](00-introduction.md)**
