# 03 · Creational Patterns

> **Creational patterns** are about **how objects are born.** They give you control
> over *what* gets created, *when*, and *how* — instead of scattering `new`/
> constructor calls everywhere.

**In this chapter:**
[Singleton](#singleton) ·
[Factory Method](#factory-method) ·
[Abstract Factory](#abstract-factory) ·
[Builder](#builder) ·
[Prototype](#prototype) ·
[Dependency Injection](#dependency-injection)

---

## Singleton

### In one line
Guarantee a class has **exactly one instance** and give everyone a **global way**
to reach it.

### Real‑world analogy
A country has **one** government. No matter which office you walk into, you're
dealing with the same single government — not a fresh copy each time.

### UML

```mermaid
classDiagram
    class Singleton {
        -instance$ Singleton
        -Singleton()
        +getInstance()$ Singleton
        +doWork() void
    }
    Singleton --> Singleton : holds the one instance
```

*(`$` marks static members.)* The constructor is **private** so no one can call
`new`; the only way in is `getInstance()`.

### Kotlin example

Kotlin has a first‑class keyword for this — `object`:

```kotlin
object AnalyticsTracker {
    private val eventCount = java.util.concurrent.atomic.AtomicInteger(0)
    fun track(event: String) {
        val n = eventCount.incrementAndGet()   // atomic: safe from many threads
        Log.d("Analytics", "$event ($n)")
    }
}

// Usage anywhere:
AnalyticsTracker.track("screen_view")
```

Kotlin guarantees the `object` **itself** is created lazily and thread‑safely.
⚠️ **But that guarantee does not extend to its mutable state.** A plain
`private var eventCount = 0; eventCount++` would be a data race under concurrent
access — hence the `AtomicInteger` above (or guard mutable state with a lock).

For a singleton that needs a parameter (e.g. `Context`), use the **double‑checked
locking** idiom:

```kotlin
class AppDatabase private constructor(context: Context) {
    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun getInstance(context: Context): AppDatabase =
            INSTANCE ?: synchronized(this) {
                INSTANCE ?: AppDatabase(context.applicationContext).also { INSTANCE = it }
            }
    }
}
```

> ⚠️ Note the `context.applicationContext` — storing an `Activity`/`View` context in
> a process‑lifetime singleton **leaks** it. See the warnings below.

### Java example

```java
public final class AnalyticsTracker {
    private static volatile AnalyticsTracker instance;
    private AnalyticsTracker() {}

    public static AnalyticsTracker getInstance() {
        if (instance == null) {
            synchronized (AnalyticsTracker.class) {
                if (instance == null) instance = new AnalyticsTracker();
            }
        }
        return instance;
    }
}
```

### ⚠️ Android‑specific gotchas (read before using)
- **"One instance" means one per _process/classloader_ — not one per app.** If your
  app runs components in multiple processes (`android:process=...`), each process
  gets its own copy.
- **Process death wipes it.** The OS can kill your process anytime; all singleton
  state resets. Never treat a singleton as durable storage — persist to
  DataStore/DB.
- **Never retain an `Activity`, `Fragment`, `View`, or themed `Context`** in a
  process singleton → guaranteed memory leak. Use `applicationContext`… but note
  the app context is **not** suitable for UI/theme work (inflating themed views,
  dialogs) — use an Activity context *locally* for that.
- **`object` init is thread‑safe; its mutable fields are not** (see `AtomicInteger`
  above).

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Singleton** | The class that guards its own single instance. |
| `-instance` | A **static** field holding the one object (the `$` marks static). |
| `-Singleton()` | A **private** constructor — this is the locked front door. |
| `+getInstance()` | The **only** way in, and it hands everyone the same object. |

**Read it as one sentence:** *because the constructor is private, nobody can call
`new`; the class builds one instance itself, stores it, and returns that same one
forever.*

### 🔍 How Android really does it — the Room database instance

Creating a `RoomDatabase` is expensive (opens a file, builds a schema), so every
Android app keeps exactly one:

```mermaid
classDiagram
    class AppDatabase {
        <<abstract>>
        -INSTANCE$ AppDatabase
        -AppDatabase()
        +getInstance(Context)$ AppDatabase
        +userDao() UserDao
    }
    class UserDao {
        <<interface>>
    }
    class Repository
    class ViewModel

    AppDatabase --> AppDatabase : holds the one INSTANCE
    AppDatabase --> UserDao : hands out DAOs
    Repository ..> AppDatabase : getInstance(ctx)
    ViewModel ..> Repository
```

**The flow, step by step:**
1. Screen A calls `AppDatabase.getInstance(context)`.
2. `INSTANCE` is `null` → enter the `synchronized` block, build the database, store it.
3. Screen B (maybe on another thread) calls `getInstance()` a second later.
4. `INSTANCE` is **not** null → return immediately, **no second database**.

```kotlin
// Both screens share ONE database, ONE connection pool, ONE write-ahead log:
val db = AppDatabase.getInstance(context)
```

> 💡 **Why it matters:** SQLite itself coordinates concurrent access, so a second
> instance won't corrupt your data. But each Room instance carries its **own
> connection pool and its own invalidation tracker** — so you pay double the memory
> and, more importantly, **a write through instance A won't notify the observable
> queries of instance B**. Your `Flow` silently stops updating. That's the real bug,
> and it's why one instance is strongly recommended.

### 🔍 How Android really does it — Hilt's `@Singleton` (the better way)

```mermaid
flowchart LR
    A["@Provides @Singleton<br/>fun provideDb()"] --> B[SingletonComponent]
    B --> C[UserRepository]
    B --> D[OrderRepository]
    C --> E[UserViewModel]
    D --> F[OrderViewModel]
```

Hilt keeps **one instance per component** and *injects* it, so you get the single
instance **without** a global static field — which means tests can swap in an
in‑memory database with `@TestInstallIn`. Same guarantee, none of the testing pain.

### 🧩 How each Android example maps onto the pattern

| Android API | **Who holds the instance** | **How you get it** | Scope of "one" | Strict singleton? |
|---|---|---|---|---|
| Room `AppDatabase` | your `companion object` | `getInstance(context)` | per process | ✅ if you write it that way |
| `WorkManager` | the library's static field | `WorkManager.getInstance(ctx)` | per process | ✅ |
| `Glide` | internal static field | `Glide.get(context)` | per process | ✅ |
| Retrofit / OkHttp | **you** | you keep one and share it | whatever you choose | ❌ *recommended*, not enforced |
| `FirebaseAuth` | Firebase's registry | `getInstance()` | per `FirebaseApp` | ❌ multiple named apps allowed |
| Kotlin `object Foo` | the JVM class loader | `Foo` | per classloader/process | ✅ language‑guaranteed |
| Hilt `@Singleton` | `SingletonComponent` | constructor injection | per component | ✅ **and injectable** |
| `getSystemService()` | the system | ask the `Context` | per process/user | ↔ Service Locator, not Singleton |

**The test for any row:** ask *"can I legally create a second one?"* If yes, it's a
**shared instance by convention** (Retrofit), not the Singleton pattern. And note the
last row — being globally reachable does **not** make something a Singleton.

### ✅ When to use
- Exactly one instance must coordinate access to a shared resource (DB, cache,
  logging, network client, preferences).
- Creating the object is expensive and it's stateless or safely shared.

### 🚫 When to avoid
- You need it in tests but can't swap it → singletons are **hard to mock**.
- It becomes a "global bag of mutable state" (a hidden dependency everyone reaches
  into). Prefer **DI‑scoped singletons** (`@Singleton` with Hilt/Dagger) — you get
  one instance *and* testability.
- Per‑user / per‑request data — a singleton outlives those scopes.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| One instance, controlled access | Global state → hidden coupling |
| Avoids re‑creating an expensive object | Hard to unit‑test / mock |
| Simple to call from anywhere | Concurrency bugs if mutable state isn't guarded |
| | Can **pin a large object graph** for the whole process lifetime |

### 📱 In Android / libraries
1. ✅ **Room** — the recommended `AppDatabase.getInstance()` double‑checked pattern.
2. ≈ **Retrofit / OkHttp** — you're *advised* to share a single instance, but neither
   class *enforces* singleton‑ness; you could create many.
3. ✅ **`WorkManager.getInstance(context)`**, ≈ **`Glide.get(context)`** — process
   singletons exposed via a `getInstance`/`get` accessor.
4. ↔ **`getSystemService(...)`** (`InputMethodManager`, etc.) — this is a
   **Service Locator** returning shared system services, not a class‑level Singleton.
5. ≈ **`FirebaseApp` / `FirebaseAuth.getInstance()`** — there's a *default* instance,
   but Firebase explicitly supports **multiple named apps**, so it's not a strict
   singleton.
6. ≈ **EventBus** — `EventBus.getDefault()` (a default shared bus).
7. ✅ Kotlin **`object`** declarations (a `NetworkModule`, `AppConstants`, etc.).
8. ≈ The **`Application`** class — exactly one per process (framework‑managed).
9. ✅ **Hilt `@Singleton`** — one instance per `SingletonComponent` (≈ per process).
10. ⚠️ **`LocalBroadcastManager.getInstance()`** — a singleton, but the class is
    **fully deprecated**; prefer `Flow`/`LiveData` or a scoped observable instead.

### Kotlin shortcut
Just use `object`. Reach for double‑checked locking only when you must pass a
runtime argument (like `Context`) into the singleton. In apps that already use
Hilt, prefer a **`@Singleton`‑scoped** binding over a hand‑rolled singleton — same
single‑instance guarantee, but injectable and test‑friendly.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/singleton>
- `object` declarations: <https://kotlinlang.org/docs/object-declarations.html>
- Hilt scopes: <https://developer.android.com/training/dependency-injection/hilt-android#component-scopes>

---

## Simple (Static) Factory

> Not one of the 23 GoF patterns, but by far the **most common "factory" you'll
> actually see** — and frequently mislabelled as Factory Method. Worth its own
> short section.

### In one line
A single method (often `static`/`companion`) that decides which concrete object to
return, hiding `new`/constructor details behind one call.

### Real‑world analogy
A **vending machine.** You press "B4" and it hands you the right snack. You don't
know or care which internal slot/mechanism produced it — one entry point, one
decision, one product out.

### UML

```mermaid
classDiagram
    class ShapeFactory {
        +create(kind, size)$ Shape
    }
    class Shape {
        <<interface>>
        +area() Double
    }
    class Circle
    class Square
    Shape <|.. Circle
    Shape <|.. Square
    ShapeFactory ..> Circle : creates
    ShapeFactory ..> Square : creates
    Client ..> ShapeFactory : create(...)
```

Note there is **no factory hierarchy** — just one method with a `when`. That's what
separates it from Factory Method.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Client** | Your code: *"give me a circle."* |
| **ShapeFactory** | The one method that knows every concrete class. |
| **Shape** | The interface the client gets back. |
| **Circle / Square** | The concrete things — the client never names them. |

**One sentence:** *the Client asks the Factory for a shape by a simple key; the
Factory picks the class and returns it as the interface.*

### Kotlin example

```kotlin
enum class ShapeKind { CIRCLE, SQUARE }
interface Shape { fun area(): Double }

class Circle(private val r: Double) : Shape {
    override fun area() = Math.PI * r * r
}
class Square(private val side: Double) : Shape {
    override fun area() = side * side
}

object ShapeFactory {                       // one place that knows the concrete types
    fun create(kind: ShapeKind, size: Double): Shape = when (kind) {
        ShapeKind.CIRCLE -> Circle(size)
        ShapeKind.SQUARE -> Square(size)
    }
}

val s = ShapeFactory.create(ShapeKind.CIRCLE, 2.0)
```

### 🧩 How each Android example maps onto the pattern

| Android API | **The factory method** | **Decides based on** | **Product** returned |
|---|---|---|---|
| `BitmapFactory.decodeFile/Stream/Resource` | static method per source | which method you call + options | `Bitmap` |
| `Calendar.getInstance()` | static | the device **locale** | `GregorianCalendar` (or another) |
| `NumberFormat.getCurrencyInstance()` | static | locale + which "get*Instance" | a `NumberFormat` subclass |
| `Executors.newFixedThreadPool(n)` | static | which method + args | an `ExecutorService` impl |
| `Integer.valueOf(n)` | static | the value (**cached** −128..127) | `Integer` (shared if small) |
| `Uri.parse(s)` | static | the string's shape | a `Uri` subclass |
| `Typeface.createFromAsset()` | static | the asset path | `Typeface` |

**The test for any row:** **one method** hides `new` and picks the concrete class —
usually with a `when`/`if` or an argument. **No subclassing is involved**, which is
exactly what separates it from Factory Method.

### ✅ When to use
- Construction logic is non‑trivial (validation, defaults, picking a subtype) and
  you don't want it duplicated at every call site.
- You want to hide concrete classes and return an interface type.
- You need a **named** constructor (`Color.fromHex()` reads better than an overload).

### 🚫 When to avoid
- There's only one concrete type and a plain constructor is clear → don't wrap it.
- You need **new types added without editing existing code** → the `when` violates
  Open/Closed; use **Factory Method** (subclassing) instead.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| One place for construction logic | Adding a type means editing the `when` (not Open/Closed) |
| Callers depend on the interface | Can become a dumping ground of `when` branches |
| Named, readable creators | Static methods are harder to mock than an injected factory |

### Simple Factory vs Factory Method vs Abstract Factory
| | Chooses via… | Produces |
|--|--------------|----------|
| **Simple Factory** | a `when`/`if` inside one method | one product (by argument) |
| **Factory Method** | **subclass override** of a creation hook | one product (by subtype) |
| **Abstract Factory** | picking a concrete factory object | a **family** of related products |

### 📱 In Android / libraries
1. ✅ **`BitmapFactory.decodeFile/decodeStream/decodeResource()`** — static creators
   returning a `Bitmap` from many sources.
2. ✅ **`Typeface.createFromAsset()`**, **`Drawable.createFromStream()`**.
3. ✅ **`Calendar.getInstance()`**, **`NumberFormat.getCurrencyInstance()`**,
   **`DateFormat.getDateInstance()`** — return a locale‑appropriate concrete subtype.
4. ✅ **`Executors.newFixedThreadPool()` / `newSingleThreadExecutor()`** — static
   factories for `ExecutorService`.
5. ✅ **`Integer.valueOf()`**, **`List.of()`**, **`Uri.parse()`** — static factories
   (`valueOf` also caches → Flyweight).
6. ✅ **`Color.valueOf()` / `Color.parseColor()`**.
7. ≈ **`LayoutInflater.from(context)`** — an accessor that hands back an inflater.
8. ✅ Your own **`companion object { fun create(...) }`** / `operator fun invoke()`
   named constructors.

### Kotlin shortcut
A top‑level function, a `companion object` function, or `operator fun invoke()` on a
companion (so `MyType(args)` calls your factory while the real constructor stays
private).

### 📚 Learn more
- Factory comparison: <https://refactoring.guru/design-patterns/factory-comparison>
- Effective Java Item 1 — static factory methods (concept).

---

## Factory Method

### In one line
Define an interface/skeleton for creating an object, but let **subclasses decide
which concrete class** to instantiate — creation varies by **inheritance**, not by
an `if`/`when`.

### Real‑world analogy
A logistics company has a `planDelivery()` method. The **Road** division returns a
`Truck`; the **Sea** division returns a `Ship`. The caller just asks for "a
transport" — each division's factory decides the concrete vehicle.

### UML

```mermaid
classDiagram
    class Dialog {
        <<abstract>>
        +render() void
        +createButton()* Button
    }
    class WindowsDialog {
        +createButton() Button
    }
    class WebDialog {
        +createButton() Button
    }
    class Button { <<interface>> }
    class WinButton
    class HtmlButton

    Dialog <|-- WindowsDialog
    Dialog <|-- WebDialog
    Button <|.. WinButton
    Button <|.. HtmlButton
    WindowsDialog ..> WinButton : creates
    WebDialog ..> HtmlButton : creates
```

### Kotlin example

```kotlin
interface Button { fun render(): String }
class TextButton : Button { override fun render() = "[ OK ]" }
class ImageButton : Button { override fun render() = "🖼️" }

abstract class Screen {
    // The "factory method" subclasses override:
    abstract fun createButton(): Button

    fun show() = println("Rendering ${createButton().render()}")
}

class AccessibleScreen : Screen() {
    override fun createButton() = TextButton()
}
class MediaScreen : Screen() {
    override fun createButton() = ImageButton()
}
```

The base `Screen.show()` code never changes when you add a new button type — you
just add a new `Screen` subclass. That's the **Open/Closed principle** in action.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Dialog** | The base class with the *algorithm* (`render()`) but a **hole** in it. |
| `createButton()*` | The hole — abstract, so subclasses must fill it. |
| **WindowsDialog / WebDialog** | Subclasses that each fill the hole differently. |
| **Button** | The product interface `render()` works against. |

**One sentence:** *the base class does all the work but says "I don't know which
button to make — my subclass will tell me."*

> 🔑 **The difference from Simple Factory in one line:** Simple Factory decides with
> an **`if`/`when` inside a method**; Factory Method decides by **which subclass you
> instantiated**.

### ✅ When to use
- A class can't anticipate which concrete objects it must create.
- You want subclasses to specify the objects they create.
- You're duplicating `when(type) { ... new X() ... }` construction logic.

### 🚫 When to avoid
- You only ever create one concrete type → a plain constructor is fine.
- A simple lambda or a Kotlin `fun` factory is enough (see shortcut).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Decouples creation from use | More classes/subclasses |
| Easy to add new products (Open/Closed) | Can be overkill for 1–2 types |
| Centralises construction logic | Parallel class hierarchies |

### 📱 In Android / libraries
> Many APIs *named* "factory" are actually **Simple/Static Factory** (see the
> previous section). True **Factory Method** = a subclass overrides a creation hook.

### 🧩 How each Android example maps onto the pattern

| Android API | **Creator** (declares the hook) | **You override** | **Product** it returns | Who calls the hook |
|---|---|---|---|---|
| `ViewModelProvider.Factory` | the `Factory` interface | `create(modelClass)` | your `ViewModel` | `ViewModelProvider` |
| `RecyclerView.Adapter` | `Adapter` (abstract) | `onCreateViewHolder()` | your `ViewHolder` | `RecyclerView` |
| `FragmentFactory` | `FragmentFactory` | `instantiate()` | a `Fragment` | `FragmentManager` |
| `WorkerFactory` | `WorkerFactory` | `createWorker()` | a `Worker` | `WorkManager` |
| Retrofit `CallAdapter.Factory` | `Factory` (abstract) | `get(...)` | a `CallAdapter` | Retrofit at build time |
| Gson `TypeAdapterFactory` | the interface | `create(gson, type)` | a `TypeAdapter` | Gson |
| `ThreadFactory` | the interface | `newThread(r)` | a `Thread` | `ExecutorService` |

**The test for any row:** the **framework decides *when*** to create; **you decide
*what***, by overriding a method. If instead a library method picks the type from an
argument with a `when`, that's a **Simple Factory**.

### 🔍 How Android really does it — `ViewModelProvider.Factory`

Jetpack needs to create *your* ViewModel, but it has never heard of your class or its
constructor arguments. So it defines the **hook** and lets you fill it in:

```mermaid
classDiagram
    class ViewModelProviderFactory {
        <<interface>>
        +create(modelClass) T
    }
    class DefaultFactory {
        +create(modelClass) T
    }
    class MyFactory {
        -repo UserRepository
        +create(modelClass) T
    }
    class ViewModelProvider {
        +get(class) ViewModel
    }
    class UserViewModel

    ViewModelProviderFactory <|.. DefaultFactory : no-arg ViewModels
    ViewModelProviderFactory <|.. MyFactory : YOU write this
    ViewModelProvider --> ViewModelProviderFactory : calls create()
    MyFactory ..> UserViewModel : builds with the repo
```

**The flow, step by step:**
1. Your Fragment asks `ViewModelProvider` for a `UserViewModel`.
2. The provider first checks the `ViewModelStore` — already exists (e.g. after a
   rotation)? Return it, **don't create**.
3. Otherwise it calls **`factory.create(UserViewModel::class.java)`**.
4. **Your** override runs and constructs the ViewModel with its dependencies.

```kotlin
class MyFactory(private val repo: UserRepository) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        // ALWAYS check — the contract says throw if you can't build this type:
        require(modelClass.isAssignableFrom(UserViewModel::class.java)) {
            "Unknown ViewModel class: ${modelClass.name}"
        }
        @Suppress("UNCHECKED_CAST")
        return UserViewModel(repo) as T      // ← the factory method you override
    }
}

val vm = ViewModelProvider(this, MyFactory(repo))[UserViewModel::class.java]
```

> ℹ️ **Modern API note:** newer Jetpack versions prefer the
> `create(modelClass, extras: CreationExtras)` overload (it carries things like
> `SavedStateHandle`). The `Class<T>`‑only overload above still works and is the
> clearest illustration of the pattern. In practice **Hilt's `@HiltViewModel`
> generates this factory for you**, so you rarely write one by hand.

**Why a Factory Method and not a Simple Factory:** the decision isn't made by a
`when` inside a library function — it's made by **which subclass/implementation you
supply**. (Hilt's `@HiltViewModel` just generates this factory for you.)

### 🔍 How Android really does it — `onCreateViewHolder()`

```mermaid
flowchart LR
    A[RecyclerView needs a row] --> B{"Pool has a spare?"}
    B -->|yes| C[reuse it]
    B -->|no| D["calls YOUR<br/>onCreateViewHolder()"]
    D --> E[your ViewHolder subclass]
    E --> F[onBindViewHolder fills data]
```

`RecyclerView` decides **when** a holder is needed; your override decides **what** to
create. That split — framework controls timing, you control the type — is Factory
Method in one line.

1. ✅ **`ViewModelProvider.Factory.create()`** — you subclass/implement it to decide
   which `ViewModel` to build. Textbook Factory Method.
2. ✅ **`FragmentFactory.instantiate()`** — override to control how fragments are
   created (enables constructor injection). *(`Fragment.instantiate()` is
   **deprecated** — use `FragmentFactory`.)*
3. ✅ **`WorkerFactory.createWorker()`** — override to construct `Worker`s (e.g. with
   injected deps).
4. ✅ **`RecyclerView.Adapter.onCreateViewHolder()`** — your override *creates* the
   `ViewHolder`; RecyclerView calls it. A creation hook = Factory Method.
5. ✅ Gson **`TypeAdapterFactory.create()`**, Retrofit **`CallAdapter.Factory` /
   `Converter.Factory`** — you implement `create()` to return the right handler.
6. ✅ **`LayoutInflater.Factory2.onCreateView()`** — override to intercept/produce
   views during inflation.
7. ✅ **`ThreadFactory.newThread()`** — implement to customise thread creation.
8. ↔ **`BitmapFactory`, `Calendar.getInstance()`, `Executors.new*()`,
   `Typeface.createFrom*()`** — these are **Simple/Static Factory**, *not* Factory
   Method (no subclass override involved).
9. ↔ **`LayoutInflater.from(context)`** — an accessor/**Simple Factory**.
10. ✅ **`AppComponentFactory`** (advanced) — override framework instantiation of
    `Activity`/`Service`/etc.


### Kotlin shortcut
When you don't actually need subclassing, a top‑level function or `companion object`
is a **Simple Factory** (note: this is Simple Factory, *not* Factory Method):

```kotlin
enum class Mode { TEXT, IMAGE }

fun buttonFor(mode: Mode): Button = when (mode) {
    Mode.TEXT  -> TextButton()
    Mode.IMAGE -> ImageButton()
}
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/factory-method>
- Factory comparison: <https://refactoring.guru/design-patterns/factory-comparison>

---

## Abstract Factory

### In one line
Create **families of related objects** that are meant to be used together, without
naming their concrete classes.

### Real‑world analogy
An IKEA furniture *style*. A "Modern" factory produces a Modern chair, Modern sofa,
Modern table — all matching. A "Victorian" factory produces a matching Victorian
set. You pick the *style factory* once; everything it builds is consistent.

### UML

```mermaid
classDiagram
    class WidgetFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class MaterialFactory
    class CupertinoFactory
    WidgetFactory <|.. MaterialFactory
    WidgetFactory <|.. CupertinoFactory

    class Button { <<interface>> }
    class Checkbox { <<interface>> }
    Button <|.. MaterialButton
    Button <|.. CupertinoButton
    Checkbox <|.. MaterialCheckbox
    Checkbox <|.. CupertinoCheckbox
    MaterialFactory ..> MaterialButton : creates
    MaterialFactory ..> MaterialCheckbox : creates
    CupertinoFactory ..> CupertinoButton : creates
    CupertinoFactory ..> CupertinoCheckbox : creates
```

### 🤔 The diagram in plain English
Read the diagram as a **grid** — that's the whole idea:

| | **Button** | **Checkbox** |
|--|-----------|--------------|
| **MaterialFactory** | MaterialButton | MaterialCheckbox |
| **CupertinoFactory** | CupertinoButton | CupertinoCheckbox |

| Box | Who it is |
|-----|-----------|
| **WidgetFactory** | The contract: *"whoever you are, you can make a button AND a checkbox."* |
| **MaterialFactory / CupertinoFactory** | One **row** of the grid — a matching family. |
| **Button / Checkbox** | The **columns** — product types, one interface each. |

**One sentence:** *pick one factory (one row) and everything it hands you is
guaranteed to match — you can never accidentally mix a Material button with an iOS
checkbox.* That guarantee is the entire point, and it's what Factory Method can't give
you.

### Kotlin example

```kotlin
interface Button   { fun render(): String }
interface Checkbox { fun render(): String }

interface Theme {                       // the Abstract Factory
    fun button(): Button
    fun checkbox(): Checkbox
}

class MaterialTheme : Theme {
    override fun button()   = object : Button   { override fun render() = "Material Button" }
    override fun checkbox() = object : Checkbox { override fun render() = "☑ Material" }
}
class CupertinoTheme : Theme {
    override fun button()   = object : Button   { override fun render() = "iOS Button" }
    override fun checkbox() = object : Checkbox { override fun render() = "✓ iOS" }
}

// The app picks ONE theme; every widget it makes matches.
fun buildScreen(theme: Theme) {
    println(theme.button().render())
    println(theme.checkbox().render())
}
```

### Factory Method vs Abstract Factory (the classic confusion)
- **Factory Method** = *one* product, chosen by a subclass. (One method.)
- **Abstract Factory** = *a family* of products that go together. (Many methods on
  one factory interface.)

### ✅ When to use
- Your code must work with several **families/variants** (themes, platforms,
  environments: prod vs mock) and must not mix them.

### 🚫 When to avoid
- You only have one family, or products don't need to match. It adds a lot of
  interfaces for little gain.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Guarantees compatible product sets | Many interfaces/classes |
| Swap whole family in one line | Adding a new *product type* touches every factory |
| Isolates concrete classes | Can feel heavy in app code |

### 📱 In Android / libraries
> Genuine, in‑framework Abstract Factories are **rarer** than the internet suggests.
> Honest examples:
1. ✅ **`XmlPullParserFactory`** — one factory object creates a *family* of related
   products (`XmlPullParser` **and** `XmlSerializer`). Closest canonical example.
2. ✅ **`AppComponentFactory`** — separate creation methods for a family of framework
   components (`Activity`, `Service`, `Receiver`, `Provider`, `Application`).
3. ≈ **Test doubles** — a hand‑written `FakeDataFactory` vs `RealDataFactory`
   returning matching fakes/reals for tests. Common app‑level use.
4. ≈ **Dagger/Hilt components** — an object graph accessor that hands back a family
   of related bindings (Abstract‑Factory‑*like*, not textbook).
5. ↔ **Day‑night theming / `values-night/` resource qualifiers** — a great *analogy*
   for "swap a whole matching family," but it's the resource system, **not** an
   object‑oriented Abstract Factory.
6. ↔ **`SocketFactory` / `SSLSocketFactory`, `DocumentBuilderFactory`** — these
   mainly produce **one** product type → closer to **Factory Method/Simple Factory**.
7. ↔ **Material vs Material3** — independent, *mixable* component libraries; there's
   no shared factory guaranteeing a compatible family, so not a real Abstract Factory.

### 🧩 How each Android example maps onto the pattern

| Android API | **Abstract Factory** | **Family it produces** | Why the family must match |
|---|---|---|---|
| `XmlPullParserFactory` | the factory object | `XmlPullParser` **+** `XmlSerializer` | reader and writer must share config |
| `AppComponentFactory` | your subclass | `Activity` + `Service` + `Receiver` + `Provider` + `Application` | one consistent instantiation policy |
| Test doubles | `FakeDataFactory` vs `RealDataFactory` | matching repositories/data sources | never mix a fake repo with a real DB |
| Hilt component | the generated component | all bindings in a scope | one consistent object graph |

**The test for any row:** the factory must expose **two or more `create*()` methods
producing different product types** that are **meant to be used together**. One method
= Factory Method. Products that don't need to match = not Abstract Factory.

> ⚠️ Genuine Abstract Factories are **rare** in the Android SDK. Most "families" you
> hear cited (day/night resources, Material vs Material3) are analogies, not the
> object‑oriented pattern.

### Kotlin shortcut
Pass an interface with several factory functions, or a `sealed interface Theme`
with `object` variants.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/abstract-factory>

---

## Builder

### In one line
Construct a **complex object step by step**, especially when it has many optional
parameters — without a monster constructor.

### Real‑world analogy
Ordering a burger at a counter: "bun, patty, no onions, extra cheese, add bacon."
You add ingredients one at a time and finally say **"build it."** The kitchen
assembles your exact burger.

### The problem it fixes (telescoping constructors)

```kotlin
// 😱 Which boolean is which? What do I pass if I only want a title?
// Hypothetical all-args constructor call:
// NotificationSpec("Title", null, true, false, 0, null, true, false)
```

### UML

```mermaid
classDiagram
    class NotificationBuilder {
        -title String
        -text String
        -autoCancel Boolean
        +setTitle(String) NotificationBuilder
        +setText(String) NotificationBuilder
        +setAutoCancel(Boolean) NotificationBuilder
        +build() Notification
    }
    class Notification
    NotificationBuilder ..> Notification : build() creates
```

Each setter **returns `this`**, so calls **chain** fluently.

### Kotlin example (classic fluent builder)

```kotlin
class Pizza private constructor(
    val size: String,
    val cheese: Boolean,
    val toppings: List<String>,
) {
    class Builder(private val size: String) {
        private var cheese = true
        private val toppings = mutableListOf<String>()

        fun cheese(on: Boolean)   = apply { cheese = on }
        fun addTopping(t: String) = apply { toppings += t }
        // toList() defensively copies so a reused Builder can't mutate a built Pizza:
        fun build() = Pizza(size, cheese, toppings.toList())
    }
}

val pizza = Pizza.Builder("L")
    .addTopping("mushroom")
    .addTopping("olives")
    .cheese(false)
    .build()
```

`apply { ... }` returns the receiver, giving you the fluent `return this` for free.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Builder** | A scratchpad that collects your choices, one call at a time. |
| Each `setX()` | Records one option — and **returns the Builder itself**, which is what lets you chain. |
| `build()` | "I'm done" — validates everything and produces the finished object. |
| **Product** | The finished, usually **immutable** object. |

**Why chaining works:** every setter ends with `return this`, so
`.setTitle(...)` hands the Builder straight back, ready for `.setText(...)`.

### 🧩 How each Android example maps onto the pattern

| Android API | **Builder** | **Required args** (constructor) | **Optional args** (setters) | **Product** from `build()` * |
|---|---|---|---|---|
| Notifications | `NotificationCompat.Builder` | context, channel id | title, text, icon, actions, priority… | `Notification` (immutable) |
| Dialogs | `AlertDialog.Builder` | context | title, message, buttons, items… | `AlertDialog` — via **`.create()`** (or `.show()`), not `.build()` |
| Networking | `Retrofit.Builder` | — | baseUrl, client, converters, call adapters | `Retrofit` (immutable, shareable) |
| HTTP client | `OkHttpClient.Builder` | — | interceptors, timeouts, cache, dispatcher | `OkHttpClient` |
| Database | `Room.databaseBuilder(...)` | context, class, name | migrations, callbacks, journal mode | `RoomDatabase` — entry point is a **static factory**, terminal call is still `.build()` |
| Background work | `OneTimeWorkRequest.Builder` | worker class | constraints, backoff, input data, tags | `WorkRequest` |
| URLs | `Uri.Builder` | — | scheme, authority, path, query params | `Uri` |

\* Most builders finish with `build()`; `AlertDialog.Builder` uses `create()` / `show()`.
Same pattern, different method name.

**The test for any row:** there must be **two distinct types** — a mutable builder and
a separate (usually immutable) product from `build()`/`create()`. If chaining just
mutates *one* object and there's no product, that's a **fluent interface**, not a
Builder (e.g. `Intent.putExtra()`).

### 🔍 How Android really does it — `NotificationCompat.Builder`

A notification has ~40 optional settings. A constructor would be unusable:

```mermaid
classDiagram
    class NotificationCompatBuilder {
        -mContentTitle
        -mContentText
        -mPriority
        -mActions List
        +setContentTitle(t) Builder
        +setContentText(t) Builder
        +setSmallIcon(i) Builder
        +addAction(a) Builder
        +build() Notification
    }
    class Notification {
        <<the built result>>
    }
    class NotificationManager

    NotificationCompatBuilder --> NotificationCompatBuilder : every setter returns this
    NotificationCompatBuilder ..> Notification : build() produces
    NotificationManager ..> Notification : notify(id, notification)
```

**The flow, step by step:**
1. `NotificationCompat.Builder(context, CHANNEL_ID)` — the **two mandatory** values go
   in the constructor. *(On API 26+ that channel must already exist, and you still
   need `setSmallIcon()` for the notification to post.)*
2. Each `.setX()` stores a value **and returns the same builder**, so calls chain.
3. `.build()` assembles the final `Notification` from everything you configured.
4. You hand that to `NotificationManager`.

```kotlin
val notification = NotificationCompat.Builder(context, CHANNEL_ID)
    .setSmallIcon(R.drawable.ic_msg)     // ─┐
    .setContentTitle("New message")      //  │ each returns the Builder,
    .setContentText("Tap to read")       //  │ so the chain keeps flowing
    .setPriority(NotificationCompat.PRIORITY_HIGH)
    .addAction(replyAction)              // ─┘
    .build()                             // ← NOW the Notification exists

NotificationManagerCompat.from(context).notify(1, notification)
```

**Imagine the alternative** — this is what Builder saves you from:
```kotlin
// Hypothetical telescoping constructor:
// NotificationSpec("New message", "Tap to read", icon,
//                  null, true, 0, false, PRIORITY_HIGH, null, false, ...)  // 😱
```

### 🔍 How Android really does it — `Retrofit.Builder` / `OkHttpClient.Builder`

```mermaid
flowchart LR
    A["Retrofit.Builder()"] --> B[".baseUrl(...)"]
    B --> C[".client(okHttp)"]
    C --> D[".addConverterFactory(...)"]
    D --> E[".build()"]
    E --> F["Retrofit<br/>(immutable, thread-safe)"]
```

The payoff is **immutable configuration**: once built, a `Retrofit` instance is safe
to share across your whole app from any thread, because its setup can't be changed
afterwards. To vary one setting you call `retrofit.newBuilder()`, which copies the
config into a fresh builder rather than mutating the original.

### ✅ When to use
- An object has **many optional parameters** or must be **immutable**.
- Construction has steps/validation that shouldn't leak to the caller.
- You want readable call‑sites (`.setX().setY().build()`).

### 🚫 When to avoid
- The object has 1–3 parameters → just use a constructor (or Kotlin **default &
  named arguments**, which make most builders unnecessary — see shortcut).

> **But named/default args do *not* fully replace Builders when:** your API is called
> from **Java** (no named args there); construction needs **staged validation** or a
> required order; you must **accumulate a collection** across calls; or you need
> **binary‑compatible API evolution** (adding a builder setter is safer than changing
> a constructor signature). This is why the Android SDK still ships Builders.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Readable, self‑documenting calls | Extra Builder class boilerplate |
| Great for immutable objects | Overkill for simple objects |
| Step‑by‑step validation | Two objects to maintain |

### 🧭 Builder vs Fluent Interface vs Kotlin DSL
These get lumped together but differ:
- **Builder (GoF)** — a *separate* builder object accumulates parts and produces a
  distinct, usually **immutable** product via `build()`/`create()`.
- **Fluent interface** — method chaining that returns `this` to configure a
  **mutable** object in place (no separate product). Chaining ≠ Builder.
- **Kotlin DSL** — a type‑safe builder using a lambda‑with‑receiver (see shortcut).

### 📱 In Android / libraries — *the pattern you meet most*
1. ✅ **`AlertDialog.Builder`** — `.setTitle().setMessage().setPositiveButton().create()`.
2. ✅ **`NotificationCompat.Builder`** — the canonical Android builder.
3. ✅ **`Retrofit.Builder`** — `.baseUrl().addConverterFactory().build()`.
4. ✅ **`OkHttpClient.Builder`** — `.addInterceptor().connectTimeout().build()`.
5. ✅ **`Room.databaseBuilder(...)...build()`**, **`OneTimeWorkRequest.Builder`**,
   **`Constraints.Builder`**, **`Data.Builder`**.
6. ✅ **`Uri.Builder`** — `.scheme().authority().appendPath().build()`.
7. ✅ **`GsonBuilder`** — `.setPrettyPrinting().create()`,
   **`MediaMetadata.Builder`**, **`Person.Builder`**.
8. ≈ **`StringBuilder`** — builder‑*like* (mutable char accumulator); a classic, but
   not a GoF product/Builder split.
9. ↔ **`Intent` (chained `putExtra`)**, **`Snackbar.make(...).setAction(...)`** —
   these are **fluent/configuration** APIs mutating one object, *not* a Builder that
   returns a separate immutable product.
10. ↔ **`ConstraintSet`** — a mutable configurator you `applyTo(layout)`, not a
    Builder.

### Kotlin shortcut — you often don't need a Builder
Kotlin's **named + default arguments** replace most builders:

```kotlin
data class Pizza(
    val size: String,
    val cheese: Boolean = true,
    val toppings: List<String> = emptyList(),
)

val p = Pizza(size = "L", cheese = false, toppings = listOf("olives"))
```

For a DSL‑style builder, use a **type‑safe builder** with a lambda receiver:

```kotlin
class PizzaBuilder {
    var size: String = "M"
    private val toppings = mutableListOf<String>()
    fun addTopping(t: String) { toppings += t }
    fun build() = Pizza(size, cheese = true, toppings = toppings.toList())
}

fun pizza(block: PizzaBuilder.() -> Unit): Pizza =
    PizzaBuilder().apply(block).build()

val p2 = pizza {
    size = "L"
    addTopping("mushroom")
}
```

This lambda‑with‑receiver style is how `buildString {}`, the Gradle Kotlin DSL, and
Jetpack Compose layouts read.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/builder>
- Type‑safe builders (Kotlin): <https://kotlinlang.org/docs/type-safe-builders.html>

---

## Prototype

### In one line
Create new objects by **cloning an existing one** instead of building from scratch.

### Real‑world analogy
A photocopier. Rather than re‑typing a document, you copy the original and tweak
the copy. Cheaper than recreating it.

### UML

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +clone() Prototype
    }
    class Shape {
        +x int
        +y int
        +clone() Shape
    }
    Prototype <|.. Shape
    Shape ..> Shape : returns a copy
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Prototype** | The contract: *"I can duplicate myself."* |
| **Shape** | A real object that knows how to copy itself. |
| `Shape ..> Shape` | The odd‑looking self‑arrow: **a Shape produces another Shape.** |

**One sentence:** *instead of asking a factory to build a new object from scratch, you
ask an existing object to hand you a copy of itself — then tweak the copy.*

### Kotlin example

Kotlin `data class` gives you a prototype for free via `copy()`:

```kotlin
data class Enemy(val hp: Int, val speed: Int, val weapon: String)

val template = Enemy(hp = 100, speed = 5, weapon = "sword")
// Spawn variants by cloning + tweaking — no re-building from zero:
val boss   = template.copy(hp = 500)
val archer = template.copy(weapon = "bow", speed = 8)
```

> ⚠️ **`copy()` is a *shallow* copy** and only copies **primary‑constructor**
> properties. Nested mutable objects (e.g. a `MutableList` field) are **shared**
> between the original and the copy — mutate one and you mutate both. For true
> independence, use immutable fields (as above) or deep‑copy nested state yourself.

### 🧩 How each Android example maps onto the pattern

| Android API | **Prototype** (the original) | **How you clone** | Deep or shallow? |
|---|---|---|---|
| Kotlin `data class` | any UI state / model | `state.copy(field = new)` | **shallow** — nested mutables are shared |
| `Intent(Intent)` | an existing intent | copy constructor | shallow (extras copied by reference) |
| `Bundle(Bundle)` | an existing bundle | copy constructor | shallow — use `deepCopy()` for nested |
| `Bitmap.copy(cfg, mut)` | a loaded bitmap | `copy()` | **deep** — new pixel buffer |
| `Paint(Paint)`, `Rect(Rect)`, `Matrix(Matrix)` | a configured object | copy constructor | deep enough (value types) |
| `Drawable.constantState.newDrawable()` | a loaded drawable | `newDrawable()` | **shares** state — call `mutate()` first! |
| MVI reducers | previous screen state | `copy()` in the reducer | shallow (fine — state is immutable) |

**The test for any row:** you produce a new object **from an existing configured
one**, rather than building it from scratch. **Always ask "deep or shallow?"** — the
`Drawable.mutate()` row is a real bug source: tint one drawable and you tint them all.

### ✅ When to use
- Object creation is **expensive** (heavy computation, DB/network) and you already
  have a good instance to copy.
- You need many near‑identical objects differing in a few fields.
- You want to avoid a big factory hierarchy just to produce configured objects.

### 🚫 When to avoid
- Objects are cheap to build normally.
- Deep object graphs with shared mutable state → cloning becomes a **deep‑copy
  minefield** (shallow vs deep copy bugs).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Skip costly re‑initialisation | Deep vs shallow copy is tricky |
| Add/remove products at runtime | Cloning circular refs is hard |
| Fewer subclasses than Factory | `Cloneable` in Java is famously flawed |

### 📱 In Android / libraries
1. ✅ **Kotlin `data class` `copy()`** — the everyday (shallow) prototype, esp. for
   immutable UI state in MVVM/MVI reducers.
2. ✅ **Copy constructors**: `Intent(Intent)`, `Bundle(Bundle)`, `ContentValues(cv)`,
   `Matrix(src)`, `Rect(r)`, `Paint(p)` — construct a new object *from* an existing
   one. (Note: `Bundle(Bundle)` is a **shallow** copy; use `deepCopy()` for nested.)
3. ✅ **`Bitmap.copy(config, mutable)`** — produces an independent bitmap copy.
4. ≈ **`Drawable.getConstantState()?.newDrawable()`** — creates a new drawable
   **sharing** constant state (a Flyweight/prototype hybrid, **not** an independent
   clone). Call **`mutate()`** before changing it, or you'll affect all instances.
   *(`getConstantState()` returns `null` for drawables that don't support state
   sharing — handle that case instead of silently skipping the copy.)*
5. ≈ **`Object.clone()` / `Cloneable`** (`ArrayList.clone()`) — Java's built‑in
   clone; famously error‑prone (shallow, no constructor call) → avoid in new code.
6. ✅ **MVI/state reducers** — `state.copy(field = newValue)` on every update.
7. ↔ **`Parcelable`** — this is **serialization/marshalling** (write to a `Parcel`,
   read back), *not* the Prototype pattern, even though a round‑trip yields a copy.

### Kotlin shortcut
`data class` + `copy()` (shallow). You almost never implement `Cloneable` by hand.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/prototype>
- `data class` (copy semantics): <https://kotlinlang.org/docs/data-classes.html>

---

## Dependency Injection

> **Not a GoF creational pattern.** DI is an application of the **Inversion of
> Control** principle/technique. It's placed in this "creational" chapter purely
> because it governs *how objects get their collaborators* and is arguably the most
> impactful object‑construction technique in modern Android (it underpins MVVM,
> testing, and Hilt).

### In one line
Don't let a class **create** its own dependencies — **give** them to it from
outside (via constructor, setter, or a DI framework).

### Real‑world analogy
A barista doesn't grow coffee beans and mine the water. The café **supplies** them.
The barista just uses whatever ingredients are handed over — so you can swap in
decaf beans (a test double) without changing the barista.

### The problem it fixes

```kotlin
// ❌ Tight coupling: ViewModel builds its own Retrofit + Repository.
class UserViewModel {
    private val repo = UserRepository(
        Retrofit.Builder().baseUrl("https://api.example.com/").build()
    )
    // Impossible to test with a fake repo. Impossible to reuse.
}
```

```kotlin
// ✅ Dependencies injected via constructor — testable & flexible.
class UserViewModel(private val repo: UserRepository) { /* ... */ }

// In a test:
val vm = UserViewModel(FakeUserRepository())
```

### UML

```mermaid
classDiagram
    class UserViewModel {
        -repo UserRepository
    }
    class UserRepository { <<interface>> }
    class RealUserRepository
    class FakeUserRepository
    class Injector { +provideViewModel() UserViewModel }

    UserRepository <|.. RealUserRepository
    UserRepository <|.. FakeUserRepository
    UserViewModel --> UserRepository : depends on abstraction
    Injector ..> UserViewModel : constructs & injects
    Injector ..> RealUserRepository : chooses implementation
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **UserViewModel** | Your logic. It *needs* a repository but refuses to build one. |
| **UserRepository** | The **interface** — the only thing the ViewModel knows about. |
| **RealUserRepository** | The production implementation (network/DB). |
| **FakeUserRepository** | The test double — same interface, no network. |
| **Injector** | Hilt/Dagger (or your own code) deciding **which** one to hand over. |

**Notice the arrow directions — that's the whole pattern:**
- `UserViewModel --> UserRepository` — it depends on the **interface**, never a
  concrete class.
- Both `Real` and `Fake` point **up** at the interface, so either one fits.
- The **Injector** is the only thing that knows the concrete class exists.

**One sentence:** *the ViewModel says what it needs; someone else decides what to give
it — which is exactly why you can hand it a fake in a test.*

### The three flavours
1. **Constructor injection** (preferred) — dependencies are constructor params.
2. **Field/property injection** — framework sets `@Inject` fields (used for
   Android‑framework types like `Activity`/`Fragment` you don't construct yourself).
3. **Method/setter injection** — passed into a setter.

### Hilt scopes (control how long an injected instance lives)
A scope binds one instance to a component's lifetime:
`@Singleton` (app/process) · `@ActivityRetainedScoped` (survives config change) ·
`@ViewModelScoped` · `@ActivityScoped` · `@FragmentScoped`. Unscoped bindings create
a fresh instance per injection.

### DI vs Service Locator (know the difference)
- **DI** — dependencies are **pushed in** from the outside (constructor params). The
  class doesn't know where they came from → easy to test.
- **Service Locator** — the class **pulls** dependencies from a global registry
  (`ServiceLocator.get<Repo>()` / global Koin `get()`). Convenient, but it hides
  dependencies and is harder to test. `getSystemService()` is a framework Service
  Locator. Prefer DI; treat global `get()`‑style access as Service Locator.

### Hilt example (the Google‑recommended Android framework)

```kotlin
@HiltAndroidApp
class MyApp : Application()

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton
    fun retrofit(): Retrofit = Retrofit.Builder()
        .baseUrl("https://api.example.com/")
        .build()
}

class UserRepository @Inject constructor(private val retrofit: Retrofit)

@HiltViewModel
class UserViewModel @Inject constructor(
    private val repo: UserRepository
) : ViewModel()

@AndroidEntryPoint
class UserActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModels()   // fully wired for you
}
```

### ✅ When to use
- **Almost always** in production apps of non‑trivial size — it's the foundation of
  testability and modularity.
- Whenever a class currently `new`s up something it shouldn't own (network, DB).

### 🚫 When to avoid
- Tiny apps / prototypes where a full DI framework is more setup than value →
  **manual DI** (just pass constructor params from a composition root) is perfectly
  valid.
- Prefer injecting *services/collaborators* over raw values. Injecting a bare
  `String`/`Int` is a smell **unless** it's a real configuration value — then give it
  a **`@Qualifier`** (e.g. `@BaseUrl String`) or wrap it in a config type.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Huge testability boost (swap fakes) | Learning curve (Dagger/Hilt annotations) |
| Loose coupling, reusable classes | Build‑time codegen; longer builds |
| Centralised object graph & scoping | Error messages can be cryptic |
| Easy to swap implementations | Overkill for tiny apps |

### 🧩 How each Android example maps onto the pattern

| Android tool | **Injector** (who wires) | **Client** (who receives) | **Dependency** given | Injection style |
|---|---|---|---|---|
| Hilt | generated components | `@HiltViewModel` ViewModel | repositories, use cases | constructor |
| Hilt | generated components | `@AndroidEntryPoint` Activity/Fragment | anything `@Inject`‑ed | **field** (you don't build Activities) |
| Dagger 2 | `@Component` | any `@Inject constructor` class | whole graph | constructor |
| Manual DI | your `AppContainer` in `Application` | ViewModel factories | repositories | constructor, passed by hand |
| `@AssistedInject` | Hilt + generated factory | a ViewModel needing a runtime id | graph deps **+** runtime args | constructor (mixed) |
| `HiltWorker` | `HiltWorkerFactory` | your `Worker` | repositories | constructor via factory |
| Testing | `@TestInstallIn` / `@BindValue` | the class under test | **fakes** | replaces a binding |

**The test for any row:** the class **declares what it needs** and **never constructs
it**. If a class reaches out to fetch its own dependency (`ServiceLocator.get()`,
`getSystemService()`, a global Koin `get()`), that's **Service Locator** — convenient,
but the dependency is hidden from the constructor and harder to fake.

### 🔍 How Android really does it — the Hilt object graph

The best way to understand DI is to see the **whole graph** Hilt builds for you:

```mermaid
flowchart TD
    subgraph SC["SingletonComponent (app process)"]
        R["Retrofit — @Singleton"]
        DB["AppDatabase — @Singleton"]
        API["UserApi"]
        DAO["UserDao"]
        REPO["UserRepository<br/>@Inject constructor (unscoped:<br/>a new one per injection)"]
    end
    subgraph ARC["ActivityRetainedComponent (survives rotation)"]
        subgraph VMC["ViewModelComponent"]
            VM["UserViewModel — @HiltViewModel"]
        end
        subgraph AC["ActivityComponent"]
            ACT["UserActivity — @AndroidEntryPoint"]
        end
    end

    R --> API
    DB --> DAO
    API --> REPO
    DAO --> REPO
    REPO --> VM
    ACT -.->|"by viewModels() —<br/>obtains, doesn't own"| VM
```

**The component hierarchy** (each inherits its parent's bindings):

```
SingletonComponent ─┬─► ActivityRetainedComponent ─┬─► ViewModelComponent
                    │                              └─► ActivityComponent ─► FragmentComponent ─► ViewComponent
                    └─► ServiceComponent
```

That's why `@HiltViewModel` ViewModels can inject `@Singleton` objects, and why they
survive rotation — `ActivityRetainedComponent` outlives the Activity. Note that
`ServiceComponent` (scoped with `@ServiceScoped`) hangs off `SingletonComponent`
directly, so it's a **sibling** branch, not a child of the Activity chain.

**The flow, step by step:**
1. `UserActivity` asks for a `UserViewModel` via `by viewModels()`.
2. Hilt sees `UserViewModel` needs a `UserRepository`.
3. `UserRepository` needs a `UserApi` **and** a `UserDao`.
4. Those need `Retrofit` and `AppDatabase` — both `@Singleton`, so Hilt **reuses the
   existing instances** rather than building new ones.
5. Hilt constructs everything bottom‑up and hands the Activity a fully wired ViewModel.

**You wrote none of that wiring.** You only declared *what each class needs* in its
constructor; Hilt worked out the order.

**And this is why it's testable** — swap one node, the rest is untouched:
```kotlin
@Test fun `shows error when repo fails`() {
    val vm = UserViewModel(FakeUserRepository(shouldFail = true))
    //                     └── no Retrofit, no Room, no device ──┘
}
```

### 📱 In Android / libraries
1. ✅ **Hilt** (`@HiltViewModel`, `@Inject`, `@Module`, `@Provides`) — the standard.
2. ✅ **Dagger 2** — the compile‑time DI engine Hilt is built on.
3. ✅ **Constructor injection** into your own `ViewModel`/`Repository`/use‑case
   classes (no interface required for concrete leaf classes).
4. ✅ **`@AssistedInject`** — mix graph deps with runtime params.
5. ✅ **`HiltWorker` / `WorkerFactory`**, **`FragmentFactory`** — DI into
   framework‑instantiated types (these are *factories that enable* DI).
6. ✅ **Testing** — `@BindValue`, `HiltAndroidRule`, `@TestInstallIn` swap fakes.
7. ✅ **Manual DI** — a hand‑written `AppContainer`/composition root passing
   constructor args (the Google‑sample approach for small apps).
8. ≈ **Koin** — a Kotlin DSL container; used as DI, though global `get()` calls have
   **Service Locator** semantics.
9. ↔ **`getSystemService()`** — a **Service Locator**, not DI.
10. ↔ **Retrofit** — `retrofit.create(Api::class.java)` **creates a dynamic proxy**;
    it does **not** "inject" your implementation. (See Proxy in Ch. 04.)

### Kotlin shortcut
For small apps, a hand‑written **AppContainer** (a class holding your singletons and
factory functions), created once in `Application` and passed down, is "manual DI" —
no library, fully testable. Reaching into it globally would make it a Service Locator.

### 📚 Learn more
- DI on Android: <https://developer.android.com/training/dependency-injection>
- Hilt: <https://developer.android.com/training/dependency-injection/hilt-android>
- Manual DI: <https://developer.android.com/training/dependency-injection/manual>

---

## Object Pool

> Not a GoF pattern, but **extremely relevant to Android** (and often confused with
> Flyweight). Where Flyweight *shares immutable* data, an Object Pool *reuses
> mutable* instances to avoid the cost of creating/destroying them.

### In one line
Keep a **pool of reusable, pre‑allocated objects** and hand them out on demand
instead of constantly creating and garbage‑collecting new ones.

### Real‑world analogy
A **library of books.** You don't buy (allocate) and burn (GC) a book each time you
read — you **borrow** one, return it when done, and someone else reuses it.

### UML

```mermaid
classDiagram
    class ObjectPool~T~ {
        -available List~T~
        -inUse Set~T~
        +acquire() T
        +release(T) void
    }
    ObjectPool o--> Reusable : reuses
    Client ..> ObjectPool : acquire / release
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **ObjectPool** | The lending library. |
| `-available` | Objects sitting on the shelf, free to lend. |
| `-inUse` | Objects currently borrowed by someone. |
| `acquire()` | *"Lend me one"* — takes from the shelf, or makes one if empty. |
| `release()` | *"I'm done"* — puts it **back on the shelf** instead of throwing it away. |

**One sentence:** *nothing is ever created or destroyed if it can be borrowed and
returned instead.* The critical rule: **you must give it back**, and whoever borrows
it next must reset it.

### Kotlin example

```kotlin
class ConnectionPool(size: Int, private val factory: () -> Connection) {
    private val free = ArrayDeque<Connection>().apply {
        repeat(size) { addLast(factory()) }
    }
    fun acquire(): Connection = free.removeFirstOrNull() ?: factory()
    fun release(conn: Connection) { free.addLast(conn) }
}
```

### 🧩 How each Android example maps onto the pattern

| Android API | **Pool** (who lends) | **Reusable object** | Borrow | Return |
|---|---|---|---|---|
| `RecyclerView` | `RecycledViewPool` | `ViewHolder` (+ its view tree) | scroll‑in → reuse or `onCreateViewHolder` | scroll‑out → `onViewRecycled` |
| Handler messages | `Message`'s static pool | `Message` | `Message.obtain()` | `recycle()` (the Looper does it) |
| Threads | `ThreadPoolExecutor` | worker `Thread` | `execute(task)` | task finishes, thread idles |
| Image loading | Glide `BitmapPool` | `Bitmap` memory | decode needs a bitmap | image released |
| Androidx utility | `Pools.SimplePool` | anything you choose | `acquire()` | `release(obj)` |
| Networking | OkHttp `ConnectionPool` | keep‑alive socket | new request to same host | request completes |
| Touch/velocity | — | `MotionEvent`, `VelocityTracker` | `obtain()` | `recycle()` |

**The test for any row:** the object is **mutable**, used by **one owner at a time**,
and **given back** when done. Contrast with Flyweight, where an **immutable** object
is shared by **everyone at once** and never returned.

> ⚠️ **The bug this pattern causes:** a reused object still holds the **previous**
> user's data. That's why you must reset every field in `onBindViewHolder` — and why
> "wrong image on the wrong row" is the classic RecyclerView bug.

### 🔍 How Android really does it — `RecyclerView` recycling

This is *the* reason `RecyclerView` scales, and it's pure Object Pool. **There are
several tiers of reuse**, not one:

```mermaid
flowchart TD
    A[Row scrolls off screen] --> C["mCachedViews<br/>(small, keeps position + data — no re-bind)"]
    A2["A layout pass<br/>(notifyDataSetChanged / DiffUtil)"] --> B["Scrap<br/>(transient — lives only inside that one layout pass)"]
    B --> C
    C -->|evicted| D["onViewRecycled()<br/>→ RecycledViewPool (shared, by viewType)"]
    E[New row needs to appear] --> F{"Reusable holder available?"}
    F -->|"from scrap / cache"| G[reuse, often WITHOUT re-binding]
    F -->|"from the pool"| H["onBindViewHolder(holder, pos)"]
    F -->|"none compatible"| I["onCreateViewHolder()<br/>inflate a new view"]
    D --> F
    I --> H
```

**The flow, step by step:**
1. A row leaves the screen during a normal scroll and its `ViewHolder` goes straight
   into **`mCachedViews`**. (**Scrap** is a different route: the `LayoutManager`
   detaches views into it during a *layout pass* — the kind triggered by
   `notifyDataSetChanged()` or a `DiffUtil` update — and it only lives for that pass.)
2. `mCachedViews` is special: it remembers the holder's **position and data**, so if
   you scroll back immediately it's reused **without re‑binding at all**.
3. When evicted from that cache, `onViewRecycled()` runs and the holder enters the
   **`RecycledViewPool`**, keyed by `viewType`. Its data is now considered stale.
4. Needing a new row, `RecyclerView` looks for a compatible holder. From the pool it
   must call `onBindViewHolder()` to load fresh data.
5. `onCreateViewHolder()` runs **whenever no compatible holder exists** — commonly at
   startup, on a new `viewType`, when the pool has been drained, or when the
   per‑`viewType` cap (`setMaxRecycledViews()`) is so low that the pool throws away
   holders it could have kept.

```kotlin
// Called relatively rarely — inflation is EXPENSIVE:
override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): VH { … }

// Called far more often, during scrolling — keep it CHEAP:
override fun onBindViewHolder(holder: VH, position: Int) {
    holder.name.text = items[position].name   // just swap the data
}
```

> 📊 **Concrete example:** a phone screen showing ~10 rows typically needs on the
> order of a dozen holders for a 10,000‑item list — not 10,000. The exact number
> depends on viewport size, view types and cache settings, so treat it as an
> illustration rather than a fixed figure.

> 💡 **Two practical takeaways:**
> 1. **Keep `onBindViewHolder` cheap** — it runs frequently while scrolling.
> 2. **Reset every field** there. A pooled holder still shows the *previous* row's
>    data, which is why "wrong image on wrong row" is such a common bug.

> ℹ️ **Fair to `ListView`:** it recycled views too (via `convertView`).
> `RecyclerView`'s advance is that recycling is *mandatory and structured* — the
> ViewHolder pattern is enforced, with multiple cache tiers and per‑type pools.

### 🔍 How Android really does it — `Message.obtain()`

```kotlin
// ❌ allocates a new object every time
val msg = Message()

// ✅ takes one from the static pool (falls back to allocating if empty)
val msg = Message.obtain()
handler.sendMessage(msg)   // the Looper recycles it back to the pool after dispatch
```
Work delivered through a `Handler`/`Looper` — `post {}`, `postDelayed`,
`sendMessage` — flows through `Message` objects. On a busy main thread that's a lot of
short‑lived objects, so pooling avoids constant GC churn. *(Touch input uses a
similar but separate pool: `MotionEvent.obtain()` / `recycle()`.)*

### Flyweight vs Object Pool (don't mix them up)
| | **Flyweight** | **Object Pool** |
|--|---------------|-----------------|
| Goal | Save memory by **sharing** | Save alloc/GC by **reusing** |
| State | Immutable, shared concurrently | Mutable, one user at a time |
| Lifecycle | Lives forever, shared | Borrow → use → return |

### ✅ When to use / 🚫 When to avoid
- ✅ Objects are **expensive to create** and needed **frequently** (connections,
  threads, bitmaps, list item views).
- 🚫 Cheap objects — pooling adds complexity and can *waste* memory holding idle
  instances. Forgetting to `release()` (or reusing after release) causes subtle bugs.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Fewer allocations → less GC/jank | Must manage acquire/release correctly |
| Reuses expensive resources | Stale state if not reset on reuse |
| Predictable memory footprint | Idle objects consume memory |

### 📱 In Android / libraries
1. ✅ **`RecyclerView` view recycling** — reuses a small pool of `ViewHolder`s
   (`RecyclerView.RecycledViewPool`) for huge lists. **This is Object Pool**, often
   mislabelled Flyweight.
2. ✅ **`Message.obtain()` / `Message.recycle()`** — `Handler`/`Looper` recycle a
   static pool of `Message` objects.
3. ✅ **`ThreadPoolExecutor`** — reuses worker threads.
4. ✅ **Glide's `BitmapPool`** — reuses `Bitmap` memory across image loads. *(Fresco
   solves the same problem differently, with reference‑counted native‑heap bitmaps
   behind `CloseableReference<Bitmap>` — same goal, different mechanism.)*
5. ✅ **`androidx.core.util.Pools.SimplePool` / `SynchronizedPool`** — Android's
   built‑in generic object pool utility.
6. ✅ **OkHttp `ConnectionPool`** — reuses HTTP connections/sockets.
7. ✅ **`VelocityTracker.obtain()` / `recycle()`**, **`MotionEvent.obtain()`**.
8. ≈ **`TypedArray.recycle()`** — pooled/recycled resource holders.
9. ✅ **Room/SQLite connection pooling** under the hood.
10. ✅ **`Paint`/`Path` reuse** in `onDraw` — informal pooling to avoid per‑frame
    allocation (allocate once, reuse; a hand‑rolled pool of one).

### 📚 Learn more
- `androidx.core.util.Pools`: <https://developer.android.com/reference/androidx/core/util/Pools>
- RecyclerView recycling: <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.RecycledViewPool>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [02 · SOLID Principles](02-solid-principles.md) | [README](README.md) | [04 · Structural](04-structural-patterns.md) |
