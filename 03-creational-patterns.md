# 03 · Creational Patterns

> **Creational patterns are not academic wrappers around `new` — they are how you control *object lifetime, allocation cost, and constructor coupling* on a device where the OS kills and recreates screens on every rotation.**
> When you scatter raw constructors across Activities and ViewModels, you end up with duplicate database connections that stop `Flow`s from emitting, 12-argument constructors nobody can read, and classes that cannot be unit-tested without a real server. Creational patterns separate **using** an object from **how, when, and how many times** it gets born.

**In this chapter:**
[Singleton](#singleton) ·
[Simple/Static Factory](#simple-static-factory) ·
[Factory Method](#factory-method) ·
[Abstract Factory](#abstract-factory) ·
[Builder](#builder) ·
[Prototype](#prototype) ·
[Dependency Injection](#dependency-injection) ·
[Object Pool](#object-pool)

---

### 🗣️ Plain-English Jargon Translator

Before diving in, pin down the terms that get mixed up across tutorials and interviews:

| Term | Plain-English meaning | Not the same as / Why the distinction matters |
|---|---|---|
| **Instantiation (`new` / constructor call)** | Allocating memory and initializing a concrete class right here, right now. | Hardcoding a constructor call binds the caller to that **exact concrete class** and **forces a fresh allocation** every time. |
| **Creation Hook (Factory Method)** | An abstract or overridable method (`create()`, `onCreateViewHolder()`) where a framework decides *when* to build an object, and your subclass decides *what* concrete class to return. | Not a static helper method (`BitmapFactory.decodeFile()`), which is a **Simple Factory** with no subclassing. |
| **Telescoping Constructor** | A constructor (or chain of overloaded constructors) with 6–15 positional parameters, half of them `null` or `false`. | Replaced by **Builder** (for Java binary compatibility or staged assembly) or **Kotlin named + default arguments**. |
| **Shallow Copy vs. Deep Copy** | A **shallow copy** duplicates the outer object shell but points to the *same* nested lists/maps; a **deep copy** duplicates the nested objects too. | `data class.copy()` and `Bundle(Bundle)` are **shallow** — mutating a nested list inside the copy silently mutates the original. |
| **Inversion of Control (IoC) / Dependency Injection (DI)** | Handing a class its collaborators from the outside (usually via constructor parameters) instead of letting the class construct them itself. | Not a **Service Locator** (`getSystemService()`, global `get()`), where the class reaches out into a global registry and hides its dependencies. |
| **Object Pool vs. Flyweight** | An **Object Pool** lends out a **mutable** object (`ViewHolder`, `Message`) to one owner at a time, who resets and returns it; a **Flyweight** shares one **immutable** object (`Drawable.ConstantState`) across many owners simultaneously. | Calling `RecyclerView` a Flyweight is the #1 Android interview trap — `ViewHolder`s are mutated on every scroll (`onBindViewHolder`), making it an **Object Pool**. |

> 🧠 **Reframe:** Every creational pattern answers one of four questions: *"How do I guarantee only **one** instance exists?"* (**Singleton**), *"Who decides **which concrete subtype** to instantiate?"* (**Simple Factory, Factory Method, Abstract Factory, DI**), *"How do I assemble **complex or cloned configurations** cleanly?"* (**Builder, Prototype**), or *"How do I avoid **allocating and garbage-collecting** inside a 16.6 ms frame?"* (**Object Pool**).

### 🧭 Quick Pattern Picker — Which Creation Pattern Do You Need?

| If you are facing this problem… | Reach for… | What it controls | Everyday Android / Kotlin example |
|---|---|---|---|
| Opening two database or work-queue instances wastes RAM and breaks change notifications | **[Singleton](#singleton)** | **Instance count** (exactly one per scope/process) | Room `AppDatabase`, Kotlin `object`, Hilt `@Singleton` |
| Callers shouldn't know which concrete class to pick or how to parse raw inputs | **[Simple (Static) Factory](#simple-static-factory)** | **Concrete class selection** inside one function | `BitmapFactory.decodeResource()`, `Uri.parse()` |
| A framework runs the lifecycle loop, but *your* code must supply the custom object | **[Factory Method](#factory-method)** | **Creation via subclass override** (framework decides *when*, you decide *what*) | `ViewModelProvider.Factory.create()`, `onCreateViewHolder()` |
| You must swap a whole matching set of collaborators (e.g., prod vs. fake, reader + writer) | **[Abstract Factory](#abstract-factory)** | **Families of compatible objects** that must never be mixed | `XmlPullParserFactory`, `AppComponentFactory`, test-double factories |
| An object has 10+ optional settings and must be immutable once constructed | **[Builder](#builder)** | **Step-by-step assembly** before producing an immutable product | `NotificationCompat.Builder`, `Retrofit.Builder`, `AlertDialog.Builder` |
| You need a new immutable state or heavy object that differs from an existing one in 1–2 fields | **[Prototype](#prototype)** | **Creation by cloning** an existing configured instance | Kotlin `data class.copy()`, `Bitmap.copy()`, `Intent(Intent)` |
| A class constructs its own `Retrofit`/`Room` instances, making unit testing impossible | **[Dependency Injection](#dependency-injection)** | **External wiring** (collaborators pushed in via constructor) | Hilt `@HiltViewModel` / `@Inject`, manual `AppContainer` |
| Allocating heavy objects on every scroll frame triggers GC pauses and dropped frames | **[Object Pool](#object-pool)** | **Instance reuse** (borrow → reset → use → return) | `RecyclerView.RecycledViewPool`, `Message.obtain()`, Glide `BitmapPool` |

---

## Singleton

### In one line
Guarantee a class has **exactly one instance** (within a defined process or component scope) and give callers a **single, coordinated access point** to reach it.

### 🌍 Real‑world analogy
> A country has **one** central government. No matter which local office you walk into, you're dealing with the same single government — not spinning up a fresh copy of the treasury each time you ask a question.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Heavy resources like a SQLite database (`RoomDatabase`) hold file locks, connection pools, and an in-memory `InvalidationTracker` table. If Screen A and Screen B each call `Room.databaseBuilder(...).build()` in the same process, you pay double the RAM and — by default (unless multi-instance invalidation is explicitly enabled) — **writes through Instance A never notify `Flow` observers registered on Instance B**.
- **The invariant:** **At most one initialized instance exists per process (or DI component scope), and every caller receives a reference to that identical instance, even under concurrent first access from multiple threads.**

| Approach | What happens in production |
|---|---|
| 🔴 **Naive (`new` / `databaseBuilder()` per screen)** | Multiple connection pools open against the same file; `Flow<List<User>>` on Screen A silently stops updating when Screen B inserts a row. |
| 🟢 **Singleton (`object`, double-checked lock, or `@Singleton`)** | First caller initializes the instance inside a thread-safe lock; every subsequent caller shares the single connection pool and invalidation tracker. |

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

### 💻 Kotlin example

Kotlin has a first‑class keyword for this — `object`:

```kotlin
object AnalyticsTracker {
    private val eventCount = java.util.concurrent.atomic.AtomicInteger(0)
    fun track(event: String) {
        val currentCount = eventCount.incrementAndGet()   // atomic: safe from many threads
        Log.d("Analytics", "$event ($currentCount)")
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
locking** idiom (here shown for a real Room `AppDatabase` — `abstract class AppDatabase : RoomDatabase()` because Room generates `AppDatabase_Impl` as a subclass, so it cannot have a `private constructor`):

```kotlin
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao

    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun getInstance(context: Context): AppDatabase =
            INSTANCE ?: synchronized(this) {
                INSTANCE ?: Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "app.db",
                ).build().also { INSTANCE = it }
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

### 🔍 Step-by-step dry run / state trace (`AppDatabase.getInstance` under two racing threads)

Why does `getInstance()` check `INSTANCE == null` **twice**? Walk through what happens when Thread A (`Dispatchers.IO`) and Thread B (`main`) call `getInstance(context)` at the exact same millisecond on cold start:

| Step | Thread & Action | `INSTANCE` state | Lock state | Outcome & why both checks matter |
|---:|---|---|---|---|
| 1 | **Thread A** calls `getInstance(activityContext)` | `null` | Acquired by Thread A | Outer `INSTANCE ?:` sees `null` → Thread A enters `synchronized(this)` and holds the lock. |
| 2 | **Thread B** calls `getInstance(activityContext)` | `null` | Held by Thread A | Outer `INSTANCE ?:` also sees `null` → Thread B blocks waiting at `synchronized(this)`. |
| 3 | **Thread A** runs inside `synchronized` block | `null` | Held by Thread A | Inner `INSTANCE ?:` sees `null` → calls `Room.databaseBuilder(context.applicationContext, AppDatabase::class.java, "app.db").build()`, assigns `INSTANCE`, and releases the lock. |
| 4 | **Thread B** acquires `synchronized` lock | `AppDatabase@4f2a` | Held by Thread B | **Inner `INSTANCE ?:` sees non-null `AppDatabase@4f2a`!** Without this second check, Thread B would construct a second database. |
| 5 | **Thread C** calls `getInstance(activityContext)` later | `AppDatabase@4f2a` | Free | **Outer `INSTANCE ?:` sees `AppDatabase@4f2a` immediately** (thanks to `@Volatile` visibility) and returns without ever acquiring the lock. |

### 🔍 How Android really does it — the Room database instance

Creating a `RoomDatabase` is expensive (opens a file, builds a schema), so every
Android app keeps exactly one. Note that `AppDatabase` is an `abstract class` extending `RoomDatabase()` (Room's annotation processor generates the concrete `AppDatabase_Impl` subclass, which `Room.databaseBuilder(...).build()` instantiates):

```mermaid
classDiagram
    class AppDatabase {
        <<abstract>>
        -INSTANCE$ AppDatabase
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
val database = AppDatabase.getInstance(context)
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
3. ✅ **`WorkManager.getInstance(context)`**, ✅ **`Glide.get(context)`** — process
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

> ➡️ **Curiosity Bridge:** Singleton controls *how many* instances exist (exactly one). But what if you need *many* instances of different subtypes, and you don't want callers scattering `when (type)` construction logic everywhere? That brings us to **Simple (Static) Factory**.

---

## Simple (Static) Factory

> Not one of the 23 GoF patterns, but by far the **most common "factory" you'll
> actually see** — and frequently mislabelled as Factory Method. Worth its own
> short section.

### In one line
A single method (often `static`/`companion`) that decides which concrete object to
return, hiding `new`/constructor details behind one call.

### 🌍 Real‑world analogy
> A **vending machine.** You press "B4" and it hands you the right snack. You don't
> know or care which internal slot/mechanism produced it — one entry point, one
> decision, one product out.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Raw constructors have two hard limits in Kotlin and Java: a constructor **must have the same name as its class** (so you can't name two `Int` constructors `Color.fromRgb(int)` and `Color.fromResource(int)` without signature collisions) and a constructor **can only return its own exact class** (never a cached instance or a hidden package-private subtype like `StringUri`, `HierarchicalUri`, or `OpaqueUri`).
- **The invariant:** **Callers pass raw inputs to a single named entry point and receive a valid, initialized product typed as the shared interface/supertype, without ever referencing concrete implementation classes.**

```kotlin
// fragment
// 🔴 Naive: every caller duplicates parsing/branching and knows concrete classes
val shape: Shape = if (rawKind == "circle") Circle(radius = 2.0) else Square(side = 2.0)

// 🟢 Simple Factory: one named entry point owns the decision; callers only know Shape
val shape: Shape = ShapeFactory.create(ShapeKind.CIRCLE, size = 2.0)
```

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

### 💻 Kotlin example

```kotlin
enum class ShapeKind { CIRCLE, SQUARE }
interface Shape { fun area(): Double }

class Circle(private val radius: Double) : Shape {
    override fun area() = Math.PI * radius * radius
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

val shape = ShapeFactory.create(ShapeKind.CIRCLE, 2.0)
```

### 🔍 Step-by-step dry run / state trace (`ShapeFactory.create`)

| Step | Caller Action | Inside `ShapeFactory` | Returned Reference | What the Caller Sees |
|---:|---|---|---|---|
| 1 | `ShapeFactory.create(ShapeKind.CIRCLE, 2.0)` | `when (kind)` matches `ShapeKind.CIRCLE` → instantiates `Circle(radius = 2.0)` | `Circle@1a2b` | `Shape` (concrete `Circle` type is hidden) |
| 2 | `shape.area()` | Polymorphic dispatch invokes `Circle.area()` (`π × 2.0 × 2.0`) | `12.56637...` | `Double` result |
| 3 | `ShapeFactory.create(ShapeKind.SQUARE, 3.0)` | `when (kind)` matches `ShapeKind.SQUARE` → instantiates `Square(side = 3.0)` | `Square@3c4d` | `Shape` (same interface, different concrete class) |

### 🔍 How Android really does it — `BitmapFactory` and `Uri.parse()`

In the Android SDK, you never call `new Bitmap(...)` or `new StringUri(...)` directly:
1. **`BitmapFactory.decodeResource(res, R.drawable.hero)`** inspects the image header (PNG, JPEG, WebP), allocates native/managed pixel memory, applies `BitmapFactory.Options` downsampling (`inSampleSize`), and returns a ready-to-draw `Bitmap`.
2. **`Uri.parse("https://developer.android.com/jetpack")`** hides the package-private `StringUri` implementation behind the abstract `Uri` class (while `Uri.fromParts()` and `Uri.Builder` can construct package-private `OpaqueUri` or `HierarchicalUri` instances).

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

### Simple Factory vs Factory Method vs Abstract Factory
| | Chooses via… | Produces |
|--|--------------|----------|
| **Simple Factory** | a `when`/`if` inside one method | one product (by argument) |
| **Factory Method** | **subclass override** of a creation hook | one product (by subtype) |
| **Abstract Factory** | picking a concrete factory object | a **family** of related products |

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

> ➡️ **Curiosity Bridge:** Simple Factory puts a `when` block inside one static method. That works great when *you* know every subtype upfront — but how can Google's `ViewModelProvider` or `RecyclerView` create *your* app's custom `UserViewModel` or `UserViewHolder` when Jetpack was compiled years before your class existed? It can't use a `when` block. It needs **Factory Method**.

---

## Factory Method

### In one line
Define an interface/skeleton for creating an object, but let **subclasses decide
which concrete class** to instantiate — creation varies by **inheritance**, not by
an `if`/`when`.

### 🌍 Real‑world analogy
> A logistics company has a `planDelivery()` method. The **Road** division returns a
> `Truck`; the **Sea** division returns a `Ship`. The caller just asks for "a
> transport" — each division's factory decides the concrete vehicle.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Framework classes like `ViewModelProvider`, `RecyclerView`, and `WorkManager` own the **lifecycle timing** (surviving screen rotation, recycling scrolled rows, retrying background jobs), so *they* must decide **when** to construct an instance. But your `UserViewModel(userRepository)` or `UserViewHolder(binding)` lives in *your* app module with custom constructor arguments the framework cannot guess via `Class.newInstance()`.
- **The invariant:** **The framework/base class executes the lifecycle workflow and calls an abstract creation hook (`create()`, `onCreateViewHolder()`) only when a new instance is genuinely required; the caller's subclass/implementation supplies the exact concrete instance.**

| Approach | What breaks in Android |
|---|---|
| 🔴 **Direct construction (`val viewModel = UserViewModel(repo)` in `onCreate()`)** | Every screen rotation constructs a brand-new `UserViewModel`, wiping UI state and re-firing network requests. |
| 🔴 **Framework reflection (`modelClass.newInstance()`)** | Crashes immediately with `InstantiationException` the moment your `ViewModel` or `Worker` takes a `UserRepository` constructor parameter. |
| 🟢 **Factory Method (`ViewModelProvider.Factory.create()`)** | `ViewModelProvider` checks `ViewModelStore` first (surviving rotation!) and calls your factory's `create()` hook **only** on the very first creation. |

### UML

```mermaid
classDiagram
    class Screen {
        <<abstract>>
        +show() void
        +createButton()* Button
    }
    class AccessibleScreen {
        +createButton() Button
    }
    class MediaScreen {
        +createButton() Button
    }
    class Button {
        <<interface>>
        +render() String
    }
    class TextButton {
        +render() String
    }
    class ImageButton {
        +render() String
    }

    Screen <|-- AccessibleScreen
    Screen <|-- MediaScreen
    Button <|.. TextButton
    Button <|.. ImageButton
    AccessibleScreen ..> TextButton : creates
    MediaScreen ..> ImageButton : creates
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Screen** | The base class with the *algorithm* (`show()`) but a **hole** in it. |
| `createButton()*` | The hole — abstract, so subclasses must fill it. |
| **AccessibleScreen / MediaScreen** | Subclasses that each fill the hole differently (`TextButton` vs `ImageButton`). |
| **Button** | The product interface `show()` works against. |

**One sentence:** *the base class does all the work but says "I don't know which
button to make — my subclass will tell me."*

> 🔑 **The difference from Simple Factory in one line:** Simple Factory decides with
> an **`if`/`when` inside a method**; Factory Method decides by **which subclass you
> instantiated**.

### 💻 Kotlin example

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

### 🔍 Step-by-step dry run / state trace (`Screen.show()` across subclasses)

| Step | Caller Action | Base Template Method (`Screen.show()`) | Subclass Override Dispatched (`createButton()`) | Output Printed |
|---:|---|---|---|---|
| 1 | `AccessibleScreen().show()` | Calls `this.createButton().render()` | `AccessibleScreen.createButton()` → `TextButton()` | `"Rendering [ OK ]"` |
| 2 | `MediaScreen().show()` | Calls `this.createButton().render()` | `MediaScreen.createButton()` → `ImageButton()` | `"Rendering 🖼️"` |
| 3 | Add `VoiceScreen : Screen()` | **Unchanged** (`Screen.show()` is untouched) | `VoiceScreen.createButton()` → `VoiceButton()` | `"Rendering 🎙️"` |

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
class MyFactory(private val userRepository: UserRepository) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        // ALWAYS check — the contract says throw if you can't build this type:
        require(modelClass.isAssignableFrom(UserViewModel::class.java)) {
            "Unknown ViewModel class: ${modelClass.name}"
        }
        @Suppress("UNCHECKED_CAST")
        return UserViewModel(userRepository) as T      // ← the factory method you override
    }
}

val viewModel = ViewModelProvider(this, MyFactory(userRepository))[UserViewModel::class.java]
```

Trace what happens across a screen rotation when `UserActivity` requests `UserViewModel`:

| Step | Lifecycle Event & Action | `ViewModelStore` State | Does `MyFactory.create()` Run? | Result Returned to Activity |
|---:|---|---|---|---|
| 1 | Cold launch: `ViewModelProvider(this, MyFactory(userRepository))[UserViewModel::class.java]` | Empty (`{}`) | ✅ **Yes** — invokes `MyFactory.create()`, which calls `UserViewModel(userRepository)` | `UserViewModel@8a1f` (stored in `ViewModelStore`) |
| 2 | User rotates device → old `UserActivity` destroyed, new `UserActivity` created | Retains `{"UserViewModel": UserViewModel@8a1f}` | — | — |
| 3 | New `UserActivity.onCreate()` calls `ViewModelProvider(this, MyFactory(userRepository))[UserViewModel::class.java]` | Hit! Found `UserViewModel@8a1f` | ❌ **No** — cached instance reused without calling `create()` | Exact same `UserViewModel@8a1f` |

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

> ➡️ **Curiosity Bridge:** Factory Method produces *one* product per creation hook. What happens when your app has multiple related products (`Button` + `Checkbox`, or `UserDao` + `OrderDao` + `AuthTokenStore`) that must come from the **exact same family** so you never accidentally pair a production API client with an in-memory test database? That requires **Abstract Factory**.

---

## Abstract Factory

### In one line
Create **families of related objects** that are meant to be used together, without
naming their concrete classes.

### 🌍 Real‑world analogy
> An IKEA furniture *style*. A "Modern" factory produces a Modern chair, Modern sofa,
> Modern table — all matching. A "Victorian" factory produces a matching Victorian
> set. You pick the *style factory* once; everything it builds is consistent.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** When an app supports multiple environments (Production vs. Instrumentation Test, or Material vs. Cupertino widgets, or XML parser + serializer pairs), picking each collaborator with separate `if (isTest)` branches risks a **mixed-family bug** — e.g., an integration test using `FakeAuthRepository` alongside `RealPaymentGateway`, charging a real credit card during a test run.
- **The invariant:** **Once a single concrete `AbstractFactory` instance is selected at startup, every product created through its methods is guaranteed to belong to the same compatible family.**

```kotlin
// fragment
// 🔴 Naive: independent creation decisions can drift and mix incompatible families
val button = if (useCupertino) CupertinoButton() else MaterialButton()
val checkbox = MaterialCheckbox() // 🐛 Bug: forgot the if-check; mixed iOS button with Material checkbox!

// 🟢 Abstract Factory: pick the factory ONCE; every product it creates is guaranteed to match
val widgetFactory: WidgetFactory = if (useCupertino) CupertinoWidgetFactory() else MaterialWidgetFactory()
val button = widgetFactory.createButton()
val checkbox = widgetFactory.createCheckbox()
```

### UML

```mermaid
classDiagram
    class WidgetFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class MaterialWidgetFactory
    class CupertinoWidgetFactory
    WidgetFactory <|.. MaterialWidgetFactory
    WidgetFactory <|.. CupertinoWidgetFactory

    class Button {
        <<interface>>
        +render() String
    }
    class Checkbox {
        <<interface>>
        +render() String
    }
    Button <|.. MaterialButton
    Button <|.. CupertinoButton
    Checkbox <|.. MaterialCheckbox
    Checkbox <|.. CupertinoCheckbox
    MaterialWidgetFactory ..> MaterialButton : creates
    MaterialWidgetFactory ..> MaterialCheckbox : creates
    CupertinoWidgetFactory ..> CupertinoButton : creates
    CupertinoWidgetFactory ..> CupertinoCheckbox : creates
```

### 🤔 The diagram in plain English
Read the diagram as a **grid** — that's the whole idea:

| | **Button** | **Checkbox** |
|--|-----------|--------------|
| **MaterialWidgetFactory** | MaterialButton | MaterialCheckbox |
| **CupertinoWidgetFactory** | CupertinoButton | CupertinoCheckbox |

| Box | Who it is |
|-----|-----------|
| **WidgetFactory** | The contract: *"whoever you are, you can make a button AND a checkbox."* |
| **MaterialWidgetFactory / CupertinoWidgetFactory** | One **row** of the grid — a matching family. |
| **Button / Checkbox** | The **columns** — product types, one interface each. |

**One sentence:** *pick one factory (one row) and everything it hands you is
guaranteed to match — you can never accidentally mix a Material button with an iOS
checkbox.* That guarantee is the entire point, and it's what Factory Method can't give
you.

### 💻 Kotlin example

```kotlin
interface Button   { fun render(): String }
interface Checkbox { fun render(): String }

class MaterialButton    : Button   { override fun render() = "Material Button" }
class MaterialCheckbox  : Checkbox { override fun render() = "☑ Material" }
class CupertinoButton   : Button   { override fun render() = "iOS Button" }
class CupertinoCheckbox : Checkbox { override fun render() = "✓ iOS" }

interface WidgetFactory {               // the Abstract Factory
    fun createButton(): Button
    fun createCheckbox(): Checkbox
}

class MaterialWidgetFactory : WidgetFactory {
    override fun createButton(): Button     = MaterialButton()
    override fun createCheckbox(): Checkbox = MaterialCheckbox()
}
class CupertinoWidgetFactory : WidgetFactory {
    override fun createButton(): Button     = CupertinoButton()
    override fun createCheckbox(): Checkbox = CupertinoCheckbox()
}

// The app picks ONE widget factory; every widget it makes matches.
fun buildScreen(factory: WidgetFactory) {
    println(factory.createButton().render())
    println(factory.createCheckbox().render())
}
```

### 🔍 Step-by-step dry run / state trace (`buildScreen(factory)`)

| Step | Caller Action | Concrete Factory Bound to `factory` | Product Created | Family Consistency Guarantee |
|---:|---|---|---|---|
| 1 | `val factory: WidgetFactory = MaterialWidgetFactory()` | `MaterialWidgetFactory` (Row 1 of grid) | — | Family locked to `Material` for all downstream calls |
| 2 | `factory.createButton().render()` | `MaterialWidgetFactory.createButton()` | `MaterialButton` (`"Material Button"`) | Matches `Material` family |
| 3 | `factory.createCheckbox().render()` | `MaterialWidgetFactory.createCheckbox()` | `MaterialCheckbox` (`"☑ Material"`) | Guaranteed `Material` — impossible to accidentally get `CupertinoCheckbox` |

### 🔍 How Android really does it — `XmlPullParserFactory` and `AppComponentFactory`

1. **`XmlPullParserFactory.newInstance()`** configures namespace awareness and features once on the factory, then produces both an **`XmlPullParser`** (`newPullParser()`) and a matching **`XmlSerializer`** (`newSerializer()`) that come from the same backing XML provider implementation.
2. **`AppComponentFactory`** (API 28+) gives your app a single factory class with five creation hooks — `instantiateApplication()`, `instantiateActivity()`, `instantiateService()`, `instantiateReceiver()`, and `instantiateProvider()` — ensuring the entire family of OS entry points shares one consistent instantiation policy.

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

### Kotlin shortcut
Pass an interface with several factory functions, or a `sealed interface Theme`
with `object` variants.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/abstract-factory>

> ➡️ **Curiosity Bridge:** All three Factory patterns pick *which class* to instantiate when the inputs are simple. What if you know the exact class you want (`Notification` or `Retrofit`), but it has **40 optional settings**, needs validation across fields, and separates **mutable step-by-step assembly** from the **constructed product**? That is the job of **Builder**.

---

## Builder

### In one line
Construct a **complex object step by step**, especially when it has many optional
parameters — without a monster constructor.

### 🌍 Real‑world analogy
> Ordering a burger at a counter: "bun, patty, no onions, extra cheese, add bacon."
> You add ingredients one at a time and finally say **"build it."** The kitchen
> assembles your exact burger.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Objects like `Notification` (~40 optional settings), `OkHttpClient` (~30 timeouts, interceptors, and pools), and `Retrofit` have dozens of optional parameters where callers only ever customize 3–5 fields at a time. A telescoping constructor (`NotificationSpec("Title", null, true, false, 0, null, true, false)`) is unreadable, and mutating a shared configuration object in place across threads invites race conditions.
- **The invariant:** **Builder separates *mutable step-by-step assembly* (inside a temporary, single-owner `Builder` scratchpad) from the *constructed product* returned by `build()` / `create()` — which is completely immutable in modern Kotlin/Java classes like `Pizza`, `Retrofit`, and `OkHttpClient` (even if legacy Android SDK products like `android.app.Notification` still expose public fields such as `flags`).**

```kotlin
// fragment
// 🔴 Naive (telescoping constructor): Which boolean is which? What do I pass if I only want a title?
// NotificationSpec("Title", null, true, false, 0, null, true, false)

// 🟢 Builder: required fields in Builder(...), optional fields named via chained setters, constructed product out
val notification = NotificationCompat.Builder(context, CHANNEL_ID)
    .setSmallIcon(R.drawable.ic_msg)
    .setContentTitle("Title")
    .setAutoCancel(true)
    .build()
```

### UML

```mermaid
classDiagram
    class PizzaBuilder {
        -size String
        -cheese Boolean
        -toppings MutableList~String~
        +cheese(Boolean) PizzaBuilder
        +addTopping(String) PizzaBuilder
        +build() Pizza
    }
    class Pizza {
        +size String
        +cheese Boolean
        +toppings List~String~
    }
    PizzaBuilder ..> Pizza : build() creates
```

Each setter **returns `this`**, so calls **chain** fluently.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **PizzaBuilder** | A mutable scratchpad that collects your choices, one call at a time. |
| Each setter (`cheese()`, `addTopping()`) | Records one option — and **returns the `PizzaBuilder` itself**, which is what lets you chain. |
| `build()` | "I'm done" — snapshots the choices and produces the finished `Pizza`. |
| **Pizza** | The finished, **immutable** product (`val` properties and defensive `toList()` copy). |

**Why chaining works:** every setter ends with `return this` (or `apply { ... }`), so
`.addTopping(...)` hands the `PizzaBuilder` straight back, ready for `.cheese(...)`.

### 💻 Kotlin example (classic fluent builder)

```kotlin
class Pizza private constructor(
    val size: String,
    val cheese: Boolean,
    val toppings: List<String>,
) {
    class Builder(private val size: String) {
        private var cheese = true
        private val toppings = mutableListOf<String>()

        fun cheese(enabled: Boolean)     = apply { cheese = enabled }
        fun addTopping(topping: String)  = apply { toppings += topping }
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

### 🔍 Step-by-step dry run / state trace (`Pizza.Builder`)

| Step | Caller Action | Builder Scratchpad State (`size`, `cheese`, `toppings`) | Returned Value | Product State |
|---:|---|---|---|---|
| 1 | `Pizza.Builder("L")` | `size = "L"`, `cheese = true`, `toppings = []` | `Builder@10a` | Not created yet |
| 2 | `.addTopping("mushroom")` | `size = "L"`, `cheese = true`, `toppings = ["mushroom"]` | `Builder@10a` (`this`) | Not created yet |
| 3 | `.addTopping("olives")` | `size = "L"`, `cheese = true`, `toppings = ["mushroom", "olives"]` | `Builder@10a` (`this`) | Not created yet |
| 4 | `.cheese(false)` | `size = "L"`, `cheese = false`, `toppings = ["mushroom", "olives"]` | `Builder@10a` (`this`) | Not created yet |
| 5 | `.build()` | Copies `toppings.toList()` into private `Pizza(...)` constructor | `Pizza@99f` | Immutable `Pizza("L", false, ["mushroom", "olives"])` |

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

### 🧩 How each Android example maps onto the pattern

| Android API | **Builder** | **Required args** (constructor) | **Optional args** (setters) | **Product** from `build()` * |
|---|---|---|---|---|
| Notifications | `NotificationCompat.Builder` | context, channel id | title, text, icon, actions, priority… | `Notification` (separate built product; legacy public fields like `flags` still exist) |
| Dialogs | `AlertDialog.Builder` | context | title, message, buttons, items… | `AlertDialog` — via **`.create()`** (or `.show()`), not `.build()` |
| Networking | `Retrofit.Builder` | — | baseUrl, client, converters, call adapters | `Retrofit` (immutable, shareable) |
| HTTP client | `OkHttpClient.Builder` | — | interceptors, timeouts, cache, dispatcher | `OkHttpClient` (immutable, shareable) |
| Database | `Room.databaseBuilder(...)` | context, class, name | migrations, callbacks, journal mode | `RoomDatabase` — entry point is a **static factory**, terminal call is still `.build()` |
| Background work | `OneTimeWorkRequest.Builder` | worker class | constraints, backoff, input data, tags | `WorkRequest` |
| URLs | `Uri.Builder` | — | scheme, authority, path, query params | `Uri` (immutable) |

\* Most builders finish with `build()`; `AlertDialog.Builder` uses `create()` / `show()`.
Same pattern, different method name.

**The test for any row:** there must be **two distinct types** — a mutable builder for step-by-step assembly and
a separate constructed product from `build()`/`create()` (which is immutable in modern classes like `Pizza`, `Retrofit`, and `OkHttpClient`). If chaining just
mutates *one* object in place and there's no separate product, that's a **fluent interface**, not a
Builder (e.g. `Intent.putExtra()`).

### 🧭 Builder vs Fluent Interface vs Kotlin DSL
These get lumped together but differ:
- **Builder (GoF)** — a *separate* builder object accumulates parts and produces a
  distinct, usually **immutable** product via `build()`/`create()`.
- **Fluent interface** — method chaining that returns `this` to configure a
  **mutable** object in place (no separate product). Chaining ≠ Builder.
- **Kotlin DSL** — a type‑safe builder using a lambda‑with‑receiver (see shortcut).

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

val customPizza = Pizza(size = "L", cheese = false, toppings = listOf("olives"))
```

For a DSL‑style builder, use a **type‑safe builder** with a lambda receiver:

```kotlin
class PizzaBuilder {
    var size: String = "M"
    private val toppings = mutableListOf<String>()
    fun addTopping(topping: String) { toppings += topping }
    fun build() = Pizza(size, cheese = true, toppings = toppings.toList())
}

fun pizza(block: PizzaBuilder.() -> Unit): Pizza =
    PizzaBuilder().apply(block).build()

val dslPizza = pizza {
    size = "L"
    addTopping("mushroom")
}
```

This lambda‑with‑receiver style is how `buildString {}`, the Gradle Kotlin DSL, and
Jetpack Compose layouts read.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/builder>
- Type‑safe builders (Kotlin): <https://kotlinlang.org/docs/type-safe-builders.html>

> ➡️ **Curiosity Bridge:** Builder assembles a complex object from scratch. What if you *already* have a fully configured immutable object (`UiState` with 12 fields, or an `OkHttpClient` with 8 interceptors) and you just need a new instance with **one field tweaked**? Re-specifying all 12 fields is noisy and error-prone — instead, you clone the existing object with **Prototype**.

---

## Prototype

### In one line
Create new objects by **cloning an existing one** instead of building from scratch.

### 🌍 Real‑world analogy
> A photocopier. Rather than re‑typing a document, you copy the original and tweak
> the copy. Cheaper than recreating it.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** In modern Android unidirectional data flow (`StateFlow<CheckoutUiState>` in Jetpack Compose / MVVM / MVI), `StateFlow` uses structural equality (`equals()`) to decide whether to emit a new state and trigger recomposition. If you mutate a property in place (`state.isLoading = false`), `oldState == newState` evaluates to `true` because both references point to the same mutated object — **your UI silently freezes and never recomposes**. Yet manually copying 10 unchanged properties every time one flag flips is brittle.
- **The invariant:** **Cloning produces a distinct object reference whose fields match the source template except for explicitly overridden properties, leaving the original instance untouched.**

```kotlin
// fragment
// 🔴 Naive (in-place mutation): StateFlow sees the same reference/equality and NEVER recomposes Compose UI!
currentState.isLoading = false

// 🟢 Prototype (data class copy): creates a brand-new immutable instance with one field changed
_uiState.update { currentState -> currentState.copy(isLoading = false) }
```

### UML

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +copy() Prototype
    }
    class Enemy {
        +hp Int
        +speed Int
        +weapons List~String~
        +copy(hp, speed, weapons) Enemy
    }
    Prototype <|.. Enemy
    Enemy ..> Enemy : copy() returns a clone
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Prototype** | The contract: *"I can duplicate myself."* |
| **Enemy** | A real object (`hp`, `speed`, `weapons`) that knows how to copy itself via `copy()`. |
| `Enemy ..> Enemy` | The self‑arrow: **an `Enemy` produces another `Enemy` clone with selected fields tweaked.** |

**One sentence:** *instead of asking a factory to build a new object from scratch, you
ask an existing object to hand you a copy of itself — then tweak the copy.*

### 💻 Kotlin example

Kotlin `data class` gives you a prototype for free via `copy()`:

```kotlin
data class Enemy(
    val hp: Int,
    val speed: Int,
    val weapons: List<String>,
)

val template = Enemy(hp = 100, speed = 5, weapons = listOf("sword"))
// Spawn variants by cloning + tweaking — no re-building from zero:
val boss   = template.copy(hp = 500)
val archer = template.copy(speed = 8, weapons = listOf("bow", "dagger"))
```

> ⚠️ **`copy()` is a *shallow* copy** and only copies **primary‑constructor**
> properties. Nested mutable objects (e.g. if `weapons` were a `MutableList<String>`) are **shared**
> between the original and the copy — mutate one and you mutate both. For true
> independence, use immutable `List<String>` fields (as above) or deep‑copy nested state yourself.

### 🔍 Step-by-step dry run / state trace (`template.copy()` and the shallow-copy trap)

| Step | Operation | `template` State | New Instance State | Shared vs. Independent Memory |
|---:|---|---|---|---|
| 1 | `val template = Enemy(hp = 100, speed = 5, weapons = listOf("sword"))` | `Enemy@101(100, 5, ["sword"])` | — | Baseline prototype in memory |
| 2 | `val boss = template.copy(hp = 500)` | `Enemy@101(100, 5, ["sword"])` (unchanged) | `Enemy@202(500, 5, ["sword"])` | New `Enemy` shell; `speed = 5` and `weapons` reference copied from `template` |
| 3 | `val archer = template.copy(speed = 8, weapons = listOf("bow", "dagger"))` | `Enemy@101(100, 5, ["sword"])` (unchanged) | `Enemy@303(100, 8, ["bow", "dagger"])` | New `Enemy` shell; `hp = 100` preserved from `template` |
| 4 | ⚠️ *What if `weapons` were `MutableList<String>` and you ran `boss.weapons.add("axe")`?* | `Enemy@101(100, 5, ["sword", "axe"])` (**silently mutated!**) | `Enemy@202(500, 5, ["sword", "axe"])` | Because `copy()` is **shallow**, `template.weapons` and `boss.weapons` point to the **same list reference** unless kept as immutable `List<String>` |

### 🔍 How Android really does it — MVI `state.copy()`, `OkHttpClient.newBuilder()`, and `Drawable.mutate()`

1. **MVI / MVVM State Reducers (`state.copy()`):** Every user intent clones the current immutable `UiState` via `copy()`, changing only the updated properties so `StateFlow` detects the change cleanly.
2. **`okHttpClient.newBuilder()` (Builder + Prototype hybrid):** Clones an existing `OkHttpClient`'s connection pool, dispatcher, and interceptors into a fresh builder so one call can override `.readTimeout(60, TimeUnit.SECONDS)` without creating a second connection pool.
3. **`Drawable.constantState.newDrawable()` + `mutate()`:** Android shares one `ConstantState` across all inflation sites of the same resource icon. If you tint one icon without calling `.mutate()` first, every icon using that resource across the screen changes color!

### 🧩 How each Android example maps onto the pattern

| Android API | **Prototype** (the original) | **How you clone** | Deep or shallow? |
|---|---|---|---|
| Kotlin `data class` | any UI state / model | `state.copy(field = new)` | **shallow** — nested mutables are shared |
| `Intent(Intent)` | an existing intent | copy constructor | allocates a **new `Bundle` copy** for `mExtras`, while reference objects inside the bundle remain shallowly shared |
| `Bundle(Bundle)` | an existing bundle | copy constructor | shallow map copy — use `deepCopy()` for nested bundles/arrays |
| `Bitmap.copy(cfg, mut)` | a loaded bitmap | `copy()` | **deep** — new pixel buffer |
| `Paint(Paint)`, `Rect(Rect)`, `Matrix(Matrix)` | a configured object | copy constructor | deep enough (value types) |
| `Drawable.constantState.newDrawable()` | a loaded drawable | `newDrawable()` | **shares** state — call `mutate()` first! |
| MVI reducers | previous screen state | `copy()` in the reducer | shallow (fine — state is immutable) |

**The test for any row:** you produce a new object **from an existing configured
one**, rather than building it from scratch. **Always ask "deep or shallow?"** — the
`Drawable.mutate()` row is a real bug source: tint one drawable and you tint them all.

### ⚠️ Android‑specific gotchas (shallow copies & shared Drawable state)
- **Never put a `MutableList` inside a `data class` UI state.** If you write `state.items.add(newItem); _state.value = state.copy()`, both the old state and the new state point to the **same `MutableList` instance** — `oldState == newState` is `true`, so `StateFlow` drops the emission! Always use immutable `List<T>` and `state.copy(items = state.items + newItem)`.
- **Always call `drawable.mutate()` before tinting or changing alpha on a shared resource drawable**, or you will mutate the shared `ConstantState` prototype for other views.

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

> ➡️ **Curiosity Bridge:** We now have patterns to build singletons, pick subtypes via factories, assemble complex configs via builders, and clone prototypes. Who wires all of these objects together across an entire Android app without every `ViewModel` hardcoding calls to `Retrofit.Builder()` or `AppDatabase.getInstance()`? That is **Dependency Injection**.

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

### 🌍 Real‑world analogy
> A barista doesn't grow coffee beans and mine the water. The café **supplies** them.
> The barista just uses whatever ingredients are handed over — so you can swap in
> decaf beans (a test double) without changing the barista.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** If `UserViewModel` constructs its own `UserRepository(Retrofit.Builder()...)` inside its class body, you cannot instantiate `UserViewModel` in a local JVM unit test without making real HTTP calls, and you cannot share a single `OkHttpClient` or `AppDatabase` cleanly without falling back to untestable global singletons. Furthermore, on Android, **the OS instantiates `Activity`, `Fragment`, and `Service` classes via no-arg constructors**, so you need a principled way to wire their dependencies on creation.
- **The invariant:** **Every business class declares its required collaborators in its constructor signature and never constructs or locates them itself; an external composition root (manual `AppContainer` or Dagger/Hilt component graph) constructs and supplies those collaborators matching their lifecycle scope.**

```kotlin
// ❌ Tight coupling: ViewModel builds its own Retrofit + Repository.
class UserViewModel {
    private val userRepository = UserRepository(
        Retrofit.Builder().baseUrl("https://api.example.com/").build()
    )
    // Impossible to test with a fake repo. Impossible to reuse.
}
```

```kotlin
// ✅ Dependencies injected via constructor — testable & flexible.
class UserViewModel(private val userRepository: UserRepository) { /* ... */ }

// In a test:
val viewModel = UserViewModel(FakeUserRepository())
```

### UML

```mermaid
classDiagram
    class UserViewModel {
        -repo UserRepository
    }
    class UserRepository {
        <<interface>>
    }
    class RealUserRepository
    class FakeUserRepository
    class Injector {
        +provideViewModel() UserViewModel
    }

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

### 💻 Kotlin example — Hilt (the Google‑recommended Android framework)

#### The three flavours of injection
1. **Constructor injection** (preferred) — dependencies are constructor params.
2. **Field/property injection** — framework sets `@Inject` fields (used for
   Android‑framework types like `Activity`/`Fragment` you don't construct yourself).
3. **Method/setter injection** — passed into a setter.

```kotlin
@HiltAndroidApp
class MyApp : Application()

@Module
@InstallIn(SingletonComponent::class)
object DataModule {
    @Provides @Singleton
    fun provideRetrofit(): Retrofit = Retrofit.Builder()
        .baseUrl("https://api.example.com/")
        .build()

    @Provides
    fun provideUserApi(retrofit: Retrofit): UserApi =
        retrofit.create(UserApi::class.java)

    @Provides @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()

    @Provides
    fun provideUserDao(db: AppDatabase): UserDao = db.userDao()
}

class UserRepository @Inject constructor(
    private val api: UserApi,
    private val dao: UserDao,
)

@HiltViewModel
class UserViewModel @Inject constructor(
    private val userRepository: UserRepository
) : ViewModel()

@AndroidEntryPoint
class UserActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModels()   // fully wired for you
}
```

### 🔍 Step-by-step dry run / state trace (Hilt resolving `by viewModels()`)

| Step | Trigger / Node Requested | Component Scope Checked | Action Taken by Hilt Generated Code | Instance Produced |
|---:|---|---|---|---|
| 1 | `UserActivity` accesses `viewModel` (`by viewModels()`) | `ViewModelComponent` | Hilt's generated `ViewModelProvider.Factory` requests `UserViewModel` | Pending dependencies… |
| 2 | `UserViewModel` constructor requires `UserRepository` | Unscoped (inside `SingletonComponent` / `ViewModelComponent`) | Sees `@Inject constructor(api: UserApi, dao: UserDao)` on `UserRepository` | Pending `UserApi` & `UserDao`… |
| 3 | `UserApi` & `UserDao` require `Retrofit` & `AppDatabase` | `SingletonComponent` (`@Singleton`) | Checks `SingletonComponent` memoized slots for `Retrofit` and `AppDatabase` (creates once if absent, otherwise reuses cached singletons), then provides `UserApi` and `UserDao` | `Retrofit@11a`, `AppDatabase@22b` → `UserApi@33c`, `UserDao@34d` |
| 4 | Unwind & construct `UserRepository` | Unscoped | Calls `new UserRepository(UserApi@33c, UserDao@34d)` | `UserRepository@44c` (fresh instance) |
| 5 | Unwind & construct `UserViewModel` | `ViewModelComponent` (survives rotation via `ViewModelStore` + `ActivityRetainedComponent`) | Calls `new UserViewModel(UserRepository@44c)` and stores in `ViewModelStore` | `UserViewModel@88e` |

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

```text
SingletonComponent ─┬─► ActivityRetainedComponent ─┬─► ViewModelComponent
                    │                              └─► ActivityComponent ─┬─► FragmentComponent ─► ViewWithFragmentComponent
                    │                                                     └─► ViewComponent
                    └─► ServiceComponent
```

That's why `@HiltViewModel` ViewModels can inject `@Singleton` objects, and why a
`ViewModel` survives rotation — `ComponentActivity` retains `ViewModelStore` (and Hilt
retains `ActivityRetainedComponent`) across configuration changes. Under
`ActivityComponent`, notice the two sibling view branches: `FragmentComponent` (with its
child `ViewWithFragmentComponent` for views annotated with `@WithFragmentBindings`) and
`ViewComponent` (for views directly inside an Activity). Meanwhile, `ServiceComponent`
(scoped with `@ServiceScoped`) hangs off `SingletonComponent` directly as a sibling
branch.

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
    val viewModel = UserViewModel(FakeUserRepository(shouldFail = true))
    //                            └── no Retrofit, no Room, no device ──┘
}
```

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

### ⚠️ Android‑specific gotchas — Hilt scopes & DI vs Service Locator
- **Hilt scopes (control how long an injected instance lives):** A scope binds one instance to a component's lifetime: `@Singleton` (app/process) · `@ActivityRetainedScoped` (survives config change) · `@ViewModelScoped` · `@ActivityScoped` · `@FragmentScoped`. Unscoped bindings create a fresh instance per injection. **Only scope when correctness or cost requires it** — over-scoping pins objects in memory for the life of the component.
- **DI vs Service Locator (know the difference):**
  - **DI** — dependencies are **pushed in** from the outside (constructor params). The class doesn't know where they came from → easy to test.
  - **Service Locator** — the class **pulls** dependencies from a global registry (`ServiceLocator.get<Repo>()` / global Koin `get()`). Convenient, but it hides dependencies and is harder to test. `getSystemService()` is a framework Service Locator. Prefer DI; treat global `get()`‑style access as Service Locator.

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

> ➡️ **Curiosity Bridge:** Dependency Injection wires up your services and ViewModels at screen launch. What happens when an object must be needed **hundreds of times per second during a 60 Hz / 120 Hz scroll** — like a `RecyclerView` row view or a `Looper` `Message` — where calling `LayoutInflater.inflate()` or `new` on every frame blows your 8.3 ms frame budget? You stop allocating and start recycling with an **Object Pool**.

---

## Object Pool

> Not a GoF pattern, but **extremely relevant to Android** (and often confused with
> Flyweight). Where Flyweight *shares immutable* data, an Object Pool *reuses
> mutable* instances to avoid the cost of creating/destroying them.

### In one line
Keep a **pool of reusable, pre‑allocated objects** and hand them out on demand
instead of constantly creating and garbage‑collecting new ones.

### 🌍 Real‑world analogy
> A **library of books.** You don't buy (allocate) and burn (GC) a book each time you
> read — you **borrow** one, return it when done, and someone else reuses it.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** At 60 Hz your main thread has **16.6 ms per frame** (and at 120 Hz, just **8.3 ms**). Inflating an XML row layout (`LayoutInflater.inflate`) parses binary XML and constructs a tree of 5–15 `View` objects via reflection, taking several milliseconds per row. If scrolling through a 10,000-item list inflated a new view tree for every row entering the screen and discarded every row leaving the screen, your app would stutter continuously from XML inflation + garbage-collection pauses.
- **The invariant:** **At any moment, each pooled object is owned by at most one caller (`inUse`) or sits idle in the pool (`available`); when returned and re-acquired, its mutable state is overwritten (`onBindViewHolder` / reset) before being shown or used again.**

| Approach | Cost during a fast fling across 1,000 rows |
|---|---|
| 🔴 **Naive (inflate on scroll-in, GC on scroll-out)** | 1,000 XML inflations + 1,000 view trees garbage-collected → severe frame drops (jank) and memory churn. |
| 🟢 **Object Pool (`RecycledViewPool` + `onBindViewHolder`)** | ~12–15 `ViewHolder`s inflated once at startup; scrolling simply detaches off-screen holders, rebinds their text/image fields in microseconds, and reattaches them at the bottom. |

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

### 💻 Kotlin example

```kotlin
class Connection {
    var inUse: Boolean = false
    fun reset() {
        inUse = false
    }
}

class ConnectionPool(
    private val maxPoolSize: Int,
    private val factory: () -> Connection = { Connection() },
) {
    private val availableConnections = ArrayDeque<Connection>().apply {
        repeat(maxPoolSize) { addLast(factory()) }
    }

    fun acquire(): Connection =
        (availableConnections.removeFirstOrNull() ?: factory()).apply {
            inUse = true
        }

    fun release(connection: Connection) {
        require(connection !in availableConnections) { "Connection already released to pool" }
        connection.reset()
        if (availableConnections.size < maxPoolSize) {
            availableConnections.addLast(connection)
        }
    }
}
```

### 🔍 Step-by-step dry run / state trace (`ConnectionPool` with `maxPoolSize = 1`)

| Step | Caller Action | `availableConnections` Queue | Currently Borrowed (`inUse = true`) | What Happened Under the Hood |
|---:|---|---|---|---|
| 0 | `val pool = ConnectionPool(maxPoolSize = 1)` | `[Conn@01]` | *(none)* | Pre-allocated 1 reusable `Connection` (`inUse = false`) |
| 1 | `val first = pool.acquire()` | `[]` (empty) | `Conn@01` | Popped `Conn@01` from queue and set `inUse = true` — **zero allocation** |
| 2 | `val second = pool.acquire()` | `[]` (empty) | `Conn@01`, `Conn@02` | Queue was empty → fallback `factory()` allocated `Conn@02` (`inUse = true`) |
| 3 | `pool.release(first)` | `[Conn@01]` | `Conn@02` | Checked against double-release, called `first.reset()`, and returned `Conn@01` to shelf |
| 4 | `val third = pool.acquire()` | `[]` (empty) | `Conn@02`, `Conn@01` | Reused `Conn@01` immediately — **zero allocation** |

### 🔍 How Android really does it — `RecyclerView` recycling

This is *the* reason `RecyclerView` scales, and it's pure Object Pool. **There are
several tiers of reuse**, not one:

```mermaid
flowchart TD
    A[Row scrolls off screen] --> C["mCachedViews<br/>(small, keeps position + data — no re-bind)"]
    A2["In-place layout pass<br/>(notifyItemChanged / DiffUtil)"] --> B["mAttachedScrap<br/>(transient — lives only inside that one layout pass)"]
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
   into **`mCachedViews`**. (**`mAttachedScrap`** is a different route: the `LayoutManager`
   temporarily detaches visible views into scrap during an in-place *layout pass* — such as
   `notifyItemChanged(pos)` or a `DiffUtil` pass — so they can be reattached in the same
   pass without going through the pool, whereas `notifyDataSetChanged()` without stable IDs
   sends holders to the pool for a full rebind.)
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
val freshMessage = Message()

// ✅ takes one from the static pool (falls back to allocating if empty)
val pooledMessage = Message.obtain()
handler.sendMessage(pooledMessage)   // the Looper recycles it back to the pool after dispatch
```
Work delivered through a `Handler`/`Looper` — `post {}`, `postDelayed`,
`sendMessage` — flows through `Message` objects. On a busy main thread that's a lot of
short‑lived objects, so pooling avoids constant GC churn. *(Touch input uses a
similar but separate pool: `MotionEvent.obtain()` / `recycle()`.)*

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

### ⚠️ Android‑specific gotchas (stale ViewHolder state & use-after-recycle)
- **The #1 `RecyclerView` bug (stale state on recycled holders):** Because a pooled `ViewHolder` still holds the **previous** user's data, writing `if (item.isVip) holder.badge.visibility = VISIBLE` without an `else` branch leaves the VIP badge visible on non-VIP rows that reuse that holder! Always set **every** field unconditionally in `onBindViewHolder`.
- **Never touch a `Message`, `MotionEvent`, or `TypedArray` after calling `recycle()`:** Once returned to the pool, another thread or handler can acquire and mutate it immediately.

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

### Kotlin shortcut
Use `androidx.core.util.Pools.SimplePool<T>(maxSize)` (or `SynchronizedPool<T>(maxSize)` for multithreaded access) instead of rolling your own `ArrayDeque` pool by hand.

### 📚 Learn more
- `androidx.core.util.Pools`: <https://developer.android.com/reference/androidx/core/util/Pools>
- RecyclerView recycling: <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.RecycledViewPool>

> ➡️ **Curiosity Bridge:** Object Pool saves memory and CPU by lending out *mutable* objects (`ViewHolder`, `Message`) to one owner at a time. In [04 · Structural Patterns](04-structural-patterns.md), we move from *creating* objects to *wiring and wrapping* them together — where you'll meet Object Pool's twin, **Flyweight** (saving RAM by sharing *immutable* state across many owners at once), alongside **Adapter, Bridge, Composite, Decorator, Facade, and Proxy**.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [02 · SOLID Principles](02-solid-principles.md) | [README](README.md) | [04 · Structural](04-structural-patterns.md) |
