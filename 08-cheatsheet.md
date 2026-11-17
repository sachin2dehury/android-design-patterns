# 08 · Cheatsheet & Decision Guide

> **A fast lookup and triage playbook for daily Android code reviews, architecture decisions, and interview prep.**
> Scan the symptom or code smell you see in front of you, jump to the exact pattern that resolves it, and check the survival matrix before picking a state holder.

**In this chapter:**
[30-Second Code Smell Triage](#-30-second-code-smell--pattern-triage) ·
[One-line summaries](#-oneline-summaries) ·
["I have a problem…"](#-i-have-a-problem--pattern) ·
[Commonly confused](#-commonly-confused--tell-them-apart) ·
[Kotlin idiom replacements](#-kotlin-idiom--pattern-it-replaces) ·
[Lifecycle & Memory Survival](#-lifecycle--memory-survival-cheatsheet) ·
[Architecture quick pick](#-architecture-quick-pick) ·
[Anti-patterns to avoid](#-antipatterns-to-avoid)

---

## 🩺 30-Second Code Smell → Pattern Triage

Spot one of these smells in a pull request? Follow the arrow to the lightest fix:

```mermaid
flowchart TD
    A["Spot a Code Smell in PR"] --> B{"Where is the pain?"}
    B -->|"Giant constructor / 8 booleans"| C["Named + default args or Builder"]
    B -->|"Growing when/if over type tags"| D["Sealed interface + when or Strategy"]
    B -->|"Class news up Retrofit / Room directly"| E["Constructor DI + Repository"]
    B -->|"Activity holds 1,500 lines of UI + net"| F["MVVM ViewModel + StateFlow"]
    B -->|"Wrapper forwards 15 methods untouched"| G["Kotlin class delegation (by)"]
```

| Code Smell in Review | Root Cause Violation | First-Choice Fix (Kotlin / Android) |
|---|---|---|
| `User("Sam", null, true, false, 0, null)` | Telescoping parameters | Kotlin **named + default args** (or [Builder](03-creational-patterns.md#builder) for Java interop) |
| `if (type == "PDF") ... else if (type == "CSV") ...` | [OCP](02-solid-principles.md#o--openclosed-principle-ocp) violation | [Strategy](05-behavioral-patterns.md#strategy) lambda `(Doc) -> ByteArray` or [Factory Method](03-creational-patterns.md#factory-method) |
| `var isLoading = true; var error: String? = "Timeout"` | Impossible state combination | [State](05-behavioral-patterns.md#state) via `sealed interface UiState` ([MVI](06-architectural-patterns.md#mvi-model-view-intent)) |
| `val api = Retrofit.Builder()...` inside a `ViewModel` | [DIP](02-solid-principles.md#d--dependency-inversion-principle-dip) / untestable hard dependency | [Dependency Injection](03-creational-patterns.md#dependency-injection) (pass interface into constructor) |
| `override fun onScroll() {}` (4 empty interface methods) | [ISP](02-solid-principles.md#i--interface-segregation-principle-isp) fat listener interface | Split into single-method `fun interface` callbacks or Kotlin extension helpers |
| `data class State(val items: MutableList<Item>)` | Shared mutable reference across copies | Immutable `List<Item>` + `state.copy(items = state.items + newItem)` ([Prototype](03-creational-patterns.md#prototype)) |
| `object SessionCache { var currentActivity: Activity? }` | Process-lifetime reference to short-lived UI | Remove UI ref; inject `applicationContext` or scope to `@ActivityScoped` |

---

## ⚡ One‑line summaries

### Foundations — *OOP & SOLID*
| Concept | Remember it as… | Android / Kotlin Anchor |
|---------|-----------------|-------------------------|
| [Encapsulation](01-oop-concepts.md#1-encapsulation) | "Hide the data, expose a safe door." | `private val _state` + public read-only `val state: StateFlow` |
| [Abstraction](01-oop-concepts.md#2-abstraction) | "Show what, hide how." | `interface AuthRepository` hiding Retrofit + EncryptedSharedPreferences |
| [Inheritance](01-oop-concepts.md#3-inheritance) | "Is‑a." | `class MainActivity : ComponentActivity()` |
| [Polymorphism](01-oop-concepts.md#4-polymorphism) | "One call, many behaviours." | Calling `drawable.draw(canvas)` on `VectorDrawable` or `BitmapDrawable` |
| [Composition](01-oop-concepts.md#composition-over-inheritance) | "Has‑a beats is‑a." | `RecyclerView` plugging in `LayoutManager` + `Adapter` + `ItemAnimator` |
| [**S**RP](02-solid-principles.md#s--single-responsibility-principle-srp) | "One reason to change." | Splitting HTTP parsing, SQL caching, and UI formatting into separate classes |
| [**O**CP](02-solid-principles.md#o--openclosed-principle-ocp) | "Add code, don't edit code." | Adding a new `Interceptor` to OkHttp without editing `OkHttpClient` |
| [**L**SP](02-solid-principles.md#l--liskov-substitution-principle-lsp) | "Subtypes must not surprise you." | Any `InputStream` subtype works inside `BufferedInputStream` without throwing `UnsupportedOperationException` |
| [**I**SP](02-solid-principles.md#i--interface-segregation-principle-isp) | "No empty methods." | `DefaultLifecycleObserver` or focused single-action lambdas |
| [**D**IP](02-solid-principles.md#d--dependency-inversion-principle-dip) | "Depend on abstractions." | `ViewModel` depends on `UserRepository` interface, not `RoomUserDao` |

### Creational — *how objects are born*
| Pattern | Remember it as… | Android / Kotlin Anchor |
|---------|-----------------|-------------------------|
| [Singleton](03-creational-patterns.md#singleton) | "There is only one." | `object Analytics`, `@Singleton` Room `AppDatabase` |
| [Simple/Static Factory](03-creational-patterns.md#simple-static-factory) | "One method builds it for me." | `Intent.createChooser()`, `BitmapFactory.decodeResource()` |
| [Factory Method](03-creational-patterns.md#factory-method) | "Subclass decides what to build." | `ViewModelProvider.Factory.create()`, `RecyclerView.Adapter.onCreateViewHolder()` |
| [Abstract Factory](03-creational-patterns.md#abstract-factory) | "A matching set of things." | Material theme / design-system component factory (Light vs. Dark widget family) |
| [Builder](03-creational-patterns.md#builder) | "Add parts, then `build()`." | `AlertDialog.Builder`, `NotificationCompat.Builder`, `OkHttpClient.Builder` |
| [Prototype](03-creational-patterns.md#prototype) | "Copy and tweak." | Kotlin `data class.copy()`, `OkHttpClient.newBuilder()` |
| [Object Pool](03-creational-patterns.md#object-pool) | "Borrow, use, return." | `RecyclerView.RecycledViewPool`, `Message.obtain()` |
| [Dependency Injection](03-creational-patterns.md#dependency-injection) | "Don't `new` it — get it handed to you." | Constructor injection with `@HiltViewModel` and `@Inject` |

### Structural — *how objects are composed*
| Pattern | Remember it as… | Android / Kotlin Anchor |
|---------|-----------------|-------------------------|
| [Adapter](04-structural-patterns.md#adapter) | "Plug converter." | `RecyclerView.Adapter`, Retrofit `CallAdapter.Factory` |
| [Bridge](04-structural-patterns.md#bridge) | "Split into two hierarchies." | Compose `Modifier` / `Canvas` separating UI declarations from Skia/RenderNode drawing |
| [Composite](04-structural-patterns.md#composite) | "Tree of parts and wholes." | `View` (leaf) and `ViewGroup` (composite) hierarchy |
| [Decorator](04-structural-patterns.md#decorator) | "Wrap to add features." | `ContextWrapper` (`Activity` wrapping `ContextImpl`), `BufferedInputStream`, Kotlin `by` |
| [Facade](04-structural-patterns.md#facade) | "One simple front door." | Retrofit interface hiding OkHttp/sockets/threads, Media3 `ExoPlayer` |
| [Flyweight](04-structural-patterns.md#flyweight) | "Share one copy to save memory." | `Integer.valueOf()`, `Drawable.ConstantState`, shared `Typeface` / vector asset caches |
| [Proxy](04-structural-patterns.md#proxy) | "Stand‑in that guards access." | AIDL/Binder IPC stub, Retrofit `Proxy.newProxyInstance()`, `by lazy` |

### Behavioral — *how objects talk*
| Pattern | Remember it as… | Android / Kotlin Anchor |
|---------|-----------------|-------------------------|
| [Observer](05-behavioral-patterns.md#observer) | "Subscribe & get notified." | `StateFlow`, `LiveData`, `BroadcastReceiver`, `OnClickListener` |
| [Strategy](05-behavioral-patterns.md#strategy) | "Swappable algorithm." | `RecyclerView.LayoutManager`, animation `TimeInterpolator`, `DiffUtil.ItemCallback` |
| [State](05-behavioral-patterns.md#state) | "Behavior changes with state." | `MediaPlayer` state machine, `sealed interface UiState` |
| [Command](05-behavioral-patterns.md#command) | "Action as an object (undo!)." | `Handler.post(Runnable)`, `WorkRequest` in `WorkManager`, MVI `Intent` |
| [Chain of Responsibility](05-behavioral-patterns.md#chain-of-responsibility) | "Pass it down the line." | OkHttp `Interceptor.Chain`, Android touch dispatch (`dispatchTouchEvent`) |
| [Template Method](05-behavioral-patterns.md#template-method) | "Fixed steps, fill the blanks." | `Activity.onCreate()`/`onStart()` lifecycle hooks, `View.onDraw()` |
| [Iterator](05-behavioral-patterns.md#iterator) | "Give me the next one." | Kotlin `Sequence`, `Cursor.moveToNext()`, `ViewGroup.children` |
| [Mediator](05-behavioral-patterns.md#mediator) | "Talk through the hub." | `ConstraintLayout` solver, `NavController`, shared `ViewModel` |
| [Memento](05-behavioral-patterns.md#memento) | "Save & restore." | `onSaveInstanceState(Bundle)`, `SavedStateHandle`, `rememberSaveable` |
| [Visitor](05-behavioral-patterns.md#visitor) | "Add ops without editing types." | Lint AST `UElementHandler`, exhaustive `when` over a `sealed` hierarchy |
| [Interpreter](05-behavioral-patterns.md#interpreter) | "Evaluate a mini‑language." | Room SQL query compiler, `Pattern` regex engine, deep-link URI matcher |
| [Null Object](05-behavioral-patterns.md#null-object) | "Do‑nothing instead of null." | `EmptyList` (`emptyList()`), `NoOpAnalytics : Analytics` in tests |

### Architectural — *how the app is organised*
| Pattern | Remember it as… | Android / Kotlin Anchor |
|---------|-----------------|-------------------------|
| [MVVM](06-architectural-patterns.md#mvvm-model-view-viewmodel) | "View observes ViewModel state." | Compose UI / `Activity` collecting `StateFlow` from a Jetpack `ViewModel` |
| [MVI](06-architectural-patterns.md#mvi-model-view-intent) | "One state, one‑way flow." | `fun onIntent(intent: UiIntent)` (a modeled user action sealed type, not `android.content.Intent`) reducing into a single `StateFlow<UiState>` |
| [MVP](06-architectural-patterns.md#mvp-model-view-presenter) | "Presenter drives a dumb View." | Legacy `Contract.View` interface + `Presenter` holding a view reference |
| [Repository](06-architectural-patterns.md#repository) | "Single source of truth for data." | `OfflineFirstNewsRepository` coordinating Room DAO + Retrofit API |
| [Use Case](06-architectural-patterns.md#use-case-interactor) | "One reusable action." | `FormatUserReceiptUseCase` combining `OrderRepository` + `TaxCalculator` |
| [Mapper](06-architectural-patterns.md#mapper-data-mapper) | "Convert model between layers." | `fun UserDto.toEntity()` and `fun UserEntity.toDomain()` |
| [Clean Architecture](06-architectural-patterns.md#clean-architecture) | "Layers; dependencies point inward." | `:ui` → `:domain` (pure Kotlin) ← `:data` |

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
| "I need exactly one shared instance." | [Singleton](03-creational-patterns.md#singleton) / DI `@Singleton` |
| "This constructor has 8 optional params." | [Builder](03-creational-patterns.md#builder) / Kotlin named args |
| "I keep writing `when(type) { new X() }`." | [Simple/Static Factory](03-creational-patterns.md#simple-static-factory) / [Factory Method](03-creational-patterns.md#factory-method) |
| "Creating this object is expensive & repeated." | [Object Pool](03-creational-patterns.md#object-pool) / [Prototype](03-creational-patterns.md#prototype) |
| "My class `new`s up its own network/DB." | [Dependency Injection](03-creational-patterns.md#dependency-injection) |
| "A third‑party API doesn't match mine." | [Adapter](04-structural-patterns.md#adapter) |
| "Subclasses are exploding combinatorially." | [Bridge](04-structural-patterns.md#bridge) / [Decorator](04-structural-patterns.md#decorator) |
| "I need a tree of UI/menu/files." | [Composite](04-structural-patterns.md#composite) |
| "I want to add behavior at runtime, stackable." | [Decorator](04-structural-patterns.md#decorator) |
| "This subsystem is painful to use." | [Facade](04-structural-patterns.md#facade) |
| "Millions of near‑identical objects eat RAM." | [Flyweight](04-structural-patterns.md#flyweight) |
| "Lazy‑load / cache / gate access to an object." | [Proxy](04-structural-patterns.md#proxy) |
| "UI must react to data changes." | [Observer](05-behavioral-patterns.md#observer) (`LiveData`/`StateFlow`) |
| "Pick between several algorithms at runtime." | [Strategy](05-behavioral-patterns.md#strategy) |
| "Behavior depends on Loading/Success/Error." | [State](05-behavioral-patterns.md#state) (`sealed interface`) |
| "I need undo/redo or a job queue." | [Command](05-behavioral-patterns.md#command) / [Memento](05-behavioral-patterns.md#memento) |
| "Requests flow through processing steps." | [Chain of Responsibility](05-behavioral-patterns.md#chain-of-responsibility) |
| "Same algorithm skeleton, different steps." | [Template Method](05-behavioral-patterns.md#template-method) |
| "Widgets interact in a tangled mess." | [Mediator](05-behavioral-patterns.md#mediator) |
| "Save/restore across rotation." | [Memento](05-behavioral-patterns.md#memento) (`onSaveInstanceState` / `SavedStateHandle`) |
| "Where do UI, logic & data go?" | [MVVM](06-architectural-patterns.md#mvvm-model-view-viewmodel) + [Repository](06-architectural-patterns.md#repository) |
| "Complex screen, want predictable state." | [MVI](06-architectural-patterns.md#mvi-model-view-intent) |
| "Big app, many devs, framework‑independent core." | [Clean Architecture](06-architectural-patterns.md#clean-architecture) |

---

## 🔀 Commonly confused — tell them apart

| These look alike… | …but the decisive difference is |
|-------------------|------------------------|
| **Adapter vs Decorator vs Proxy vs Facade** | All four wrap an object. **Adapter** *changes* the interface to match what a caller expects; **Decorator** *adds* behavior while keeping the *same* interface; **Proxy** *controls access* (lazy, auth, IPC) while keeping the *same* interface; **Facade** invents a *new, simpler* interface over an entire subsystem of classes. |
| **Factory Method vs Abstract Factory** | **Factory Method** uses inheritance to vary **one** product via an overridden hook method. **Abstract Factory** uses composition to produce a **family of related products** that must match (`createButton()` + `createTextField()`). |
| **Simple Factory vs Factory Method** | **Simple Factory** is a single concrete function/method with a `when`/`if` inside it. **Factory Method** defines an `abstract fun create()` that subclasses override. |
| **Strategy vs State** | Identical UML diagram, opposite intent. **Strategy** = caller injects an algorithm from the outside; the strategy rarely swaps itself. **State** = the context transitions between states automatically as lifecycle/events occur. |
| **Strategy vs Bridge** | **Strategy** is *behavioral* (swapping how an action is computed at runtime). **Bridge** is *structural* (splitting an abstraction hierarchy from an implementation platform hierarchy so they evolve independently). |
| **Flyweight vs Object Pool** | **Flyweight** shares **one immutable** object simultaneously across thousands of callers. **Object Pool** lends a **mutable** object to **one** caller at a time, who resets and returns it when done. |
| **Decorator vs Chain of Responsibility** | Both link wrappers in a chain. **Decorator** wraps to augment behavior across layers; **CoR** lets any handler **short-circuit** or pass along (`chain.proceed()`). |
| **Observer vs Mediator** | **Observer** broadcasts one-way updates from a subject to any number of listeners. **Mediator** centralizes multi-directional coordination rules that would otherwise tangle `N` peers together. |
| **MVVM vs MVI** | **MVVM** allows multiple observable properties and multiple method entry points on the `ViewModel`. **MVI** enforces **one** immutable `UiState` data class, **one** `onIntent(intent)` entry point (a modeled user action sealed type, not `android.content.Intent`), and strict unidirectional reduction. |

---

## 🟣 Kotlin idiom → pattern it replaces

| Kotlin feature | Replaces |
|----------------|----------|
| `object Analytics` | [Singleton](03-creational-patterns.md#singleton) |
| `companion object { fun create() }` | [Simple/Static Factory](03-creational-patterns.md#simple-static-factory) |
| `class Wrapper(d: Api) : Api by d` | [Decorator](04-structural-patterns.md#decorator) / [Proxy](04-structural-patterns.md#proxy) (wrapper) |
| `by lazy { }` | [Virtual Proxy](04-structural-patterns.md#proxy) / lazy Singleton |
| `Delegates.observable` | [Observer](05-behavioral-patterns.md#observer) (single property) |
| `(T) -> R` lambda param | [Strategy](05-behavioral-patterns.md#strategy) / [Command](05-behavioral-patterns.md#command) / [Template Method](05-behavioral-patterns.md#template-method) step |
| `sealed interface` + `when` | [State](05-behavioral-patterns.md#state) / [Visitor](05-behavioral-patterns.md#visitor) / Result |
| `apply { }` / DSL builder | [Builder](03-creational-patterns.md#builder) |
| Named + default args | [Builder](03-creational-patterns.md#builder) (telescoping‑constructor fix) |
| `data class` + `copy()` | [Prototype](03-creational-patterns.md#prototype) / value object / [MVI](06-architectural-patterns.md#mvi-model-view-intent) state |
| Extension function | [Decorator](04-structural-patterns.md#decorator) / [Adapter](04-structural-patterns.md#adapter) (stateless) |
| `StateFlow` / `Flow` | [Observer](05-behavioral-patterns.md#observer) / reactive streams |

➡️ Full detail and bytecode mechanics: **[07 · Kotlin Idioms](07-kotlin-idioms.md)**.

---

## 🛟 Lifecycle & Memory Survival Cheatsheet

On Android, picking the wrong state holder causes either **data loss** (when the user rotates the screen or the OS reclaims background RAM) or **memory leaks**. Use this matrix to choose where state lives:

| State Holder / Mechanism | Pattern Role | Survives Compose Recomposition? | Survives Config Change (Rotation)? | Survives OS Process Death?* | Max Size / Storage Limit |
|---|---|:---:|:---:|:---:|---|
| Local variable inside `@Composable` | Ephemeral scratch | ❌ No | ❌ No | ❌ No | Stack / heap frame |
| `remember { mutableStateOf(...) }` | Compose memoization ([Observer](05-behavioral-patterns.md#observer)) | ✅ Yes | ❌ No | ❌ No | Heap RAM |
| `rememberSaveable { ... }` | Compose [Memento](05-behavioral-patterns.md#memento) | ✅ Yes | ✅ Yes | ✅ Yes | Small Binder-limited `Bundle` (1 MB shared process buffer; keep saved state < 50 KB) |
| Jetpack `ViewModel` (`StateFlow`) | [MVVM](06-architectural-patterns.md#mvvm-model-view-viewmodel) / [MVI](06-architectural-patterns.md#mvi-model-view-intent) holder | ✅ Yes | ✅ Yes (`ViewModelStore`) | ❌ No | Heap RAM (re-fetches after process death) |
| `ViewModel` + `SavedStateHandle` | ViewModel [Memento](05-behavioral-patterns.md#memento) | ✅ Yes | ✅ Yes | ✅ Yes | Small Binder-limited `Bundle` (1 MB shared process buffer; keep saved state < 50 KB) |
| `Room` / `DataStore` ([Repository](06-architectural-patterns.md#repository)) | Persistent source of truth | ✅ Yes | ✅ Yes | ✅ Yes *(and app restarts)* | Disk storage (MBs / GBs) |

*\*Note: System process death restoration (`rememberSaveable` / `SavedStateHandle`) applies when the OS kills a backgrounded process while the task remains in Recents — not when the user explicitly swipes the app away from Recents or force-stops it.*

> 💡 **Golden rule for Android state:** Store **small user-input keys** (current tab, search query, selected item ID) in `SavedStateHandle` / `rememberSaveable`, store **screen-level cached objects** in `ViewModel` (`StateFlow`), and store **durable domain data** in a `Repository` backed by `Room` or `DataStore`.

---

## 🎯 Architecture quick pick

| App Profile | Recommended Architecture Stack | Why This Fits |
|-----|-------------|---------------|
| **Learning / weekend prototype** | **MVVM** (single module: `Screen` + `ViewModel` + data class) | Zero boilerplate; easy to refactor later as features grow |
| **Typical production app** | **MVVM + Repository + Hilt** ✅ *(Google's official default)* | Clean test seam between UI and data without unnecessary layer ceremony |
| **Complex interactive screens** (checkout, media player, rich filters) | **MVI + Repository (+ focused Use Cases)** | Single `sealed interface UiState` prevents conflicting boolean flags and race bugs |
| **Large multi-module, multi-team app** | **Clean Architecture + MVVM/MVI** (`:ui` → `:domain` ← `:data`) | Parallel Gradle builds, pure-Kotlin domain tests, strict boundary enforcement |
| **Legacy XML `View` codebase** | **MVP** (for existing screens) → migrate incrementally to **MVVM** | Keeps `View` interfaces testable while new screens adopt `ViewModel` + `StateFlow` |

---

## 🚫 Anti‑patterns to avoid

- **Pattern for its own sake (Patternitis).** Every extra interface or layer is indirection you must read and maintain. Apply a pattern only when you can name the specific change or test seam it unlocks (YAGNI).
- **God Object / God `Activity`.** Stuffing networking, JSON parsing, SQL queries, and click listeners into a 2,000-line `MainActivity` makes unit testing impossible and guarantees rotation bugs.
- **Singleton as a global mutable bag.** Using `object GlobalState { var currentUser: User? = null }` couples every screen together covertly and breaks parallel unit tests. Inject scoped dependencies instead.
- **Leaking `Context`, `Activity`, or `View` inside a long-lived Singleton.** Any object that lives longer than a screen (`object`, `@Singleton`, background coroutine tied to `GlobalScope`) must never hold a reference to a UI component.
- **Deep Decorator / Proxy stacks nobody can trace.** Six nested wrappers that each mutate arguments subtly make debugging a nightmare; prefer a flat pipeline or explicit composition when order matters.
- **Pass-through Use Cases that only forward 1 line.** If `GetUsersUseCase` literally only returns `userRepository.getUsers()`, let the `ViewModel` call `userRepository.getUsers()` directly until real business rules appear.
- **Three identical models + two mappers in a tiny app.** Separate `UserDto`, `UserEntity`, and `UserDomain` when network and database schemas diverge — don't copy-paste identical classes in a 3-screen app.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [07 · Kotlin Idioms](07-kotlin-idioms.md) | [README](README.md) | [09 · Java Reference](09-java-reference.md) |
