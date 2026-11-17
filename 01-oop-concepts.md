# 01 · OOP Concepts — The Foundation

> **Object-Oriented Programming on Android is not about textbook animals barking — it is how you control who is allowed to touch your screen's state, swap a slow database for an instant in-memory fake in tests, and survive when the OS destroys your `Activity` on screen rotation.**
> Every design pattern in this guide is built from four OOP pillars (`Encapsulation`, `Abstraction`, `Inheritance`, `Polymorphism`) plus `Composition`. Once you see how they work in memory — what a class blueprint is versus a live heap instance, and how an interface contract decouples two objects — every pattern in Chapters 03–07 stops looking like magic and becomes obvious.

**In this chapter:**
[Plain-English Jargon Translator](#plain-english-jargon-translator) ·
[What is OOP?](#what-is-oop) ·
[Class vs Object](#class-vs-object) ·
[1. Encapsulation](#1-encapsulation) ·
[2. Abstraction](#2-abstraction) ·
[3. Inheritance](#3-inheritance) ·
[4. Polymorphism](#4-polymorphism) ·
[Composition over Inheritance](#composition-over-inheritance) ·
[Association / Aggregation / Composition](#association-aggregation-composition) ·
[Interface vs Abstract Class](#interface-vs-abstract-class) ·
[Coupling & Cohesion](#coupling--cohesion) ·
[Kotlin specifics](#kotlin-specifics-you-must-know)

---

## Plain-English Jargon Translator

Before we look at code, let's translate the core vocabulary that trips beginners up when reading OOP and Android documentation:

| Term | Plain-English meaning | What it looks like on Android |
|---|---|---|
| **Instance (Object)** | A real, live copy of a class sitting in your phone's RAM right now, with its own field values. | `val alice = User("Alice", 30)` creates one `User` instance in memory. |
| **Reference** | A pointer (memory address) stored in a variable that tells the runtime *where* an instance lives in RAM. | When you write `val sameAlice = alice`, both variables hold a reference to the exact same `User` instance. |
| **Lifecycle** | The sequence of states an object passes through from creation (`onCreate`) to destruction (`onDestroy` / `onCleared`). | An `Activity` has a short UI lifecycle tied to the screen; a `ViewModel` has a longer lifecycle that survives rotation. |
| **Configuration change** | A device state change (screen rotation, dark mode toggle, foldable posture change, locale switch) where Android destroys and recreates your `Activity` instance. | Rotating the phone kills `MainActivity@4f2a` and creates a brand-new `MainActivity@9c1b`. |
| **Contract / Interface** | A promise of *what* methods exist (names, inputs, outputs) with zero commitment to *how* they are implemented inside. | `interface UserStorage` promises `save(user)` and `load(id)`. |
| **Abstraction** | Hiding complex implementation details behind a simple contract so callers only care about *what* happens, not *how*. | Calling `drawable.draw(canvas)` without knowing whether it paints a PNG bitmap, an SVG vector, or a solid color. |
| **Coupling** | How tightly two classes depend on each other's concrete details. Low coupling means you can replace one without rewriting the other. | Injecting `UserRepository` (interface) gives low coupling; calling `Retrofit.Builder()` inside `ViewModel` creates high coupling. |
| **Cohesion** | How strongly everything inside a single class belongs together. High cohesion means one focused purpose; low cohesion means a grab-bag of unrelated methods. | `EmailValidator` has high cohesion; `CommonUtils` with 40 unrelated helpers has low cohesion. |
| **Boilerplate** | Repetitive setup code required by a language or framework that adds noise without adding business value. | Manual getter/setter methods in Java, or empty callback methods in `TextWatcher`. |
| **Thread-safe** | Guaranteed to behave correctly even when multiple threads read and write the object at the same time. | Updating UI state via `MutableStateFlow.update { ... }` is thread-safe across background coroutine dispatchers. |
| **Callback** | An object or lambda you register with another component so it can notify you later when an event finishes or a button is tapped. | `view.setOnClickListener { ... }` registers a click callback with the `View`. |

> 🧠 **Reframe:** Keep one question in mind throughout this chapter: *When requirements change next month, how many files am I forced to edit?* Every OOP principle below exists to shrink that number toward **one**.

---

## What is OOP?

**Object‑Oriented Programming** is a way of organising code around **objects** —
bundles of *data* (state) and *behaviour* (functions) that model a real thing.

Instead of one giant script that does everything, you build a set of objects that
each know one job and talk to each other.

### Why it matters on Android
The entire Android SDK is object‑oriented. `Activity`, `View`, `Intent`,
`ViewModel` — each is a class you instantiate, configure, extend, or pass around.
You cannot read the framework fluently without these concepts.

### The four pillars (the classic exam answer)

```mermaid
flowchart TD
    OOP[Object-Oriented Programming]
    OOP --> E["🔒 Encapsulation<br/>hide internals, expose a safe API"]
    OOP --> A["🎭 Abstraction<br/>show what it does, not how"]
    OOP --> I["🧬 Inheritance<br/>reuse via 'is-a'"]
    OOP --> P["🔀 Polymorphism<br/>one interface, many behaviours"]
```

**A one‑sentence memory hook:**
> **Encapsulation** hides the *data*. **Abstraction** hides the *complexity*.
> **Inheritance** reuses the *code*. **Polymorphism** varies the *behaviour*.

> **Curiosity bridge:** Before we can use any of the four pillars, we have to clear up the single most common beginner confusion in OOP: what is the difference between the `class` you write in Android Studio and the `object` that lives in the phone's RAM?

---

## Class vs Object

Beginners mix these up constantly, so let's nail it first.

| | **Class** | **Object (instance)** |
|--|-----------|------------------------|
| What | A **blueprint** / template | A **real thing** built from it |
| Exists | Defined in source code (loaded once as a `Class` metadata object at runtime) | At runtime, in memory |
| Count | One definition | Many instances |
| Analogy | House **blueprint** | The actual **houses** built |

```kotlin
// CLASS — the blueprint. No memory used for user data yet.
class User(val name: String, var age: Int)

// OBJECTS — two separate instances, each with its own state.
val alice = User("Alice", 30)
val bob   = User("Bob", 25)

alice.age = 31          // changes ONLY alice
println(bob.age)        // 25 — bob is unaffected
```

### 📱 In Android
- `Activity` is a **class**; the running screen the user sees is an **object**.
- `RecyclerView.ViewHolder` is a class; each row on screen holds an instance.
- `Intent`, `Bundle`, `Paint` — you `new` up objects from SDK classes constantly.

### 🧩 How each Android example maps onto class vs object

| Android **class** (the blueprint) | The **object** (what exists at runtime) | How many exist |
|---|---|---|
| your `MainActivity` | the screen currently on display | at most one live instance per activity record — and a configuration change normally **destroys and recreates** it (unless you handle that change via `android:configChanges`) |
| `RecyclerView.ViewHolder` subclass | one holder per visible row (plus a few cached) | roughly *visible rows*, **not** one per data item |
| `Intent` | each `Intent(this, Detail::class.java)` you build | as many as you create |
| `Paint` | one `Paint` you allocate as a field | reuse **one**; allocating inside `onDraw()` adds GC pressure and frame time — Android Lint's `DrawAllocation` check flags it |

**The test for any row:** the class is what you can `import`; the object is what has an
address in memory and its own state.

### 🔍 Step-by-step dry run: what happens in memory (`Class` vs `Object`)

Let's trace the `User` snippet above — plus what happens to an Android `Activity` when the user rotates their screen — step by step in RAM:

| Step | Code / System Action | Stack References | Heap Instances (in RAM) | Why this matters on Android |
|---:|---|---|---|---|
| 0 | App compiles `class User(val name: String, var age: Int)` | *(none yet)* | *(0 instances)* | A `class` definition takes zero per-user memory until instantiated. |
| 1 | `val alice = User("Alice", 30)` | `alice` → `@101` | `@101`: `User(name="Alice", age=30)` | Constructor allocates heap block `@101` and initializes its fields. |
| 2 | `val bob = User("Bob", 25)` | `alice` → `@101`<br>`bob` → `@202` | `@101`: `User(name="Alice", age=30)`<br>`@202`: `User(name="Bob", age=25)` | Two independent objects built from one class blueprint. |
| 3 | `alice.age = 31` | `alice` → `@101`<br>`bob` → `@202` | `@101`: `User(name="Alice", age=31)`<br>`@202`: `User(name="Bob", age=25)` | Mutating `@101` leaves `@202` untouched (`bob.age` is still `25`). |
| 4 | User rotates phone while viewing `MainActivity` | System drops `@4f2a`, creates `@9c1b` | Old `MainActivity@4f2a` destroyed; new `MainActivity@9c1b` allocated | The `MainActivity` **class** stays the same, but the **instance** is brand-new — any plain field on `@4f2a` is lost unless held in a `ViewModel` or `SavedStateHandle`. |

> **Curiosity bridge:** Now that we can see live objects sitting in memory with their own fields (`age`, `balance`), what stops any random screen in your app from reaching into an object and setting `balance = -5000`? That brings us to the first pillar: **Encapsulation**.

---

## 1. Encapsulation

### In one line
**Hide an object's internal data** and expose only a controlled, safe way to use it.

### Real‑world analogy
An **ATM.** You press buttons and get cash. You can't reach inside and grab the
money directly, or set your balance to ₹1,00,000. The machine **protects its
internal state** and only allows valid operations.

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** In a multi-screen Android app, if an object's fields are `public var`, any caller can write invalid values (`balance = -5000`) or mutate state without triggering required side effects (like redrawing a `View` or emitting a new `StateFlow` value).
- **The invariant:** **Encapsulation enforces domain validation invariants at a single guarded gate (`init`, method, or setter) so the object's validity rules (`balanceMinor >= 0`) hold true before and after every call.** *(Note: encapsulation alone is a single-threaded validity gate — for multi-threaded or concurrent coroutine access, you also pair that gate with `@Synchronized`, a coroutine `Mutex`, or `AtomicLong`.)*

### The problem it fixes

```kotlin
// ❌ NO encapsulation — anyone can corrupt the state
class BankAccount {
    var balance: Double = 0.0     // public and mutable!
}

val acc = BankAccount()
acc.balance = -5000.0             // 😱 negative balance, no validation, no log
```

```kotlin
// ✅ Encapsulated — state can only change through validated methods
class BankAccount(initial: Long = 0) {
    // Money in MINOR UNITS (paise/cents) as Long — never Double.
    // Floating point can't represent 0.1 exactly, so Double loses money.
    var balanceMinor: Long = initial
        private set                              // readable outside, writable only inside

    init {
        require(initial >= 0) { "Opening balance cannot be negative" }
    }

    fun deposit(amountMinor: Long) {
        require(amountMinor > 0) { "Deposit must be positive" }
        balanceMinor += amountMinor
    }

    fun withdraw(amountMinor: Long): Boolean {
        if (amountMinor <= 0 || amountMinor > balanceMinor) return false   // rules enforced here
        balanceMinor -= amountMinor
        return true
    }
}

val acc = BankAccount(10_000)   // ₹100.00
// acc.balanceMinor = -5000     ❌ won't compile — setter is private
acc.deposit(5_000)              // ✅ the only legal path in
```

> 💡 **Two production lessons hiding in here:** validate in the **`init` block** too
> (a constructor is a way in!), and **never use `Double` for money** — use `Long`
> minor units or `BigDecimal`.

### 🔍 Step-by-step dry run: `BankAccount` state trace

Watch how the invariant (`balanceMinor >= 0`) is protected across valid and invalid calls:

| Step | Operation Called | Guard Check Inside `BankAccount` | `balanceMinor` State | Outcome / Verdict | Why the invariant holds |
|---:|---|---|---|---|---|
| 0 | `val acc = BankAccount(10_000)` | `init`: `require(10_000 >= 0)` passes | `10_000` (₹100.00) | Instance created | Constructor validates initial state before returning. |
| 1 | `acc.balanceMinor = -5_000` | Compiler checks visibility of setter (`private set`) | `10_000` (unchanged) | ❌ **Compile error** | Illegal direct write is caught before the app can even build. |
| 2 | `acc.deposit(5_000)` | `require(5_000 > 0)` passes | `15_000` (₹150.00) | ✅ Deposit succeeds | State advances only after positive-amount check succeeds. |
| 3 | `acc.withdraw(20_000)` | `20_000 > balanceMinor (15_000)` triggers guard | `15_000` (unchanged) | Returns `false` | Overdraft rejected; `balanceMinor` never drops below `0`. |
| 4 | `acc.withdraw(4_000)` | `4_000 > 0 && 4_000 <= 15_000` passes | `11_000` (₹110.00) | Returns `true` | Valid withdrawal updates state through the single validated gate. |

### How you do it
- Make fields **`private`** (or `private set`).
- Expose **public methods/properties** that validate before changing state.
- Kotlin adds **backing fields** and **custom getters/setters** for fine control.

```kotlin
class Temperature {
    var celsius: Double = 0.0
        set(value) {
            // REJECT invalid input — don't silently "fix" it.
            // Every ordered comparison (<, >, <=, >=) with NaN evaluates to false,
            // so `require(value >= ABSOLUTE_ZERO)` already rejects NaN, whereas a
            // negated guard `if (value < ABSOLUTE_ZERO) throw ...` would let NaN slip
            // through! Checking `value.isFinite()` up front also blocks +Infinity/-Infinity.
            require(value.isFinite()) { "Temperature must be a finite number" }
            require(value >= ABSOLUTE_ZERO) { "Below absolute zero: $value" }
            field = value
        }

    val fahrenheit: Double                            // computed, no storage
        get() = celsius * 9 / 5 + 32

    companion object { const val ABSOLUTE_ZERO = -273.15 }
}
```

> ⚠️ **Clamp vs reject (and the `NaN` trap).** `coerceIn()` is fine when clamping is
> genuinely the desired behaviour (e.g. a UI progress bar). For *validation*, prefer
> `require()` — silently changing a caller's value hides bugs. And watch out for IEEE-754
> floating-point rules: **every ordered comparison (`<`, `>`, `<=`, `>=`) with `NaN`
> evaluates to `false`**. That means `require(value >= -273.15)` already rejects `NaN`
> (`NaN >= -273.15` is `false`), whereas a negated guard `if (value < -273.15) throw ...`
> evaluates to `false` and lets `NaN` slip right through! Pairing `require(value.isFinite())`
> with `require(value >= ABSOLUTE_ZERO)` makes the intent explicit and additionally blocks
> `+Infinity` and `-Infinity`.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Invalid states become impossible | More boilerplate than a public field |
| Change internals without breaking callers | Over‑encapsulation adds pointless getters |
| One place to validate/log/debug | |

### 📱 In Android / libraries
1. ✅ **`ViewModel` exposing `StateFlow`** — the classic Android encapsulation idiom:
   ```kotlin
   private val _uiState = MutableStateFlow(UiState())   // mutable, private
   val uiState: StateFlow<UiState> = _uiState.asStateFlow()  // read-only, public
   ```
   The UI can **read** state but only the ViewModel can **change** it.
2. ✅ **`LiveData` vs `MutableLiveData`** — same idea, pre‑Flow.
3. ✅ **`View`'s private fields + `setVisibility()`/`getVisibility()`** — you never
   touch internal view flags directly; you call a method that also triggers the
   right invalidation/relayout.
4. ✅ **`SharedPreferences`** — no public map; you go through `getString()` /
   `edit().putString().apply()`.
5. ≈ **Room `@Entity` + DAO** — the DAO is the *intended* access boundary and hides
   SQL/cursor handling. (Honest caveat: it isn't a hard wall — you can still open the
   database and run raw SQL.)
6. ✅ **`Context.getSystemService()`** — internals hidden behind one accessor.
7. ✅ **`ListAdapter` / `AsyncListDiffer`** — you call `submitList()`; the differ owns
   the list internally. *(Note: the base `RecyclerView.Adapter` holds **no** list —
   you supply one. `ListAdapter` is the class that encapsulates it.)*
8. ✅ **`Bundle` / `Intent` extras** — `putExtra()`/`getStringExtra()` guard a
   private map.
9. ✅ **Kotlin `private set`** on any state holder, plus **`internal`** to hide types
   outside the module.
10. ⚠️ **Anti‑example:** a `public var` in a ViewModel that any Fragment can write —
    a real bug source (two screens fighting over state).

### 🧩 How each Android example maps onto encapsulation

Read this if you're wondering *"what exactly is being encapsulated here?"* Every row
names the **hidden state**, the **one legal entrance**, and the **rule that entrance
enforces**.

| Android API | 🔒 What's hidden | 🚪 The main way in | What that entrance enforces |
|---|---|---|---|
| `ViewModel` + `StateFlow` | `private val _uiState: MutableStateFlow` | `uiState: StateFlow` (read‑only) | exactly **one writer** — the ViewModel |
| `LiveData` / `MutableLiveData` | `setValue()` / `postValue()` | `observe()` on the `LiveData` supertype | observers read, never publish |
| `View.setVisibility()` | the visibility bits inside `mViewFlags` | `setVisibility()` / `getVisibility()` | the setter invalidates the view (or its parent) as needed, and additionally calls `requestLayout()` when crossing **to or from `GONE`**, since that changes the space taken |
| `SharedPreferences` | the in‑memory map **and** the backing XML file | `getString()` / `edit()…apply()` | writes go through an `Editor` and land atomically |
| Room `@Entity` + DAO ≈ | SQL strings, `Cursor` iteration, threading | annotated DAO methods | queries are verified at **compile time** *(soft wall — raw SQL is still reachable)* |
| `Context.getSystemService()` | the system‑service registry and its Binder handles | one `getSystemService(name)` call | you never construct service objects yourself *(caching one is allowed, just rarely useful and lifecycle‑sensitive)* |
| `ListAdapter` / `AsyncListDiffer` | the current list **and** the background diff | `submitList(newList)` | a non‑trivial diff runs on a background executor and is applied on the main one; superseded in‑flight diffs are discarded *(trivial cases — first insert, clearing to null — are applied synchronously)* |
| `Bundle` / `Intent` extras | an `ArrayMap<String, Object>`, and the parcel it was built from | `putExtra()` / `getStringExtra()` | a Bundle read from a parcel unparcels on first access; one you built in memory has no parcel bytes at all |
| Kotlin `private set` | the **setter** only | the public getter | outside code can read, never write |
| ⚠️ `public var` in a ViewModel | *nothing* | *no gate at all* | any Fragment can overwrite state — the exact bug encapsulation prevents |

**The test for any row:** can you point at **state you cannot reach directly** *and*
**a named member you're expected to go through**? Then it's encapsulation. No gate =
a public field wearing a class.

### 🔍 The capsule, drawn

```mermaid
flowchart LR
    subgraph VM["UserViewModel — the capsule"]
        P["🔒 _uiState : MutableStateFlow<br/>private — the only writer"]
        G["🚪 uiState : StateFlow<br/>public, read-only"]
        P -->|asStateFlow| G
    end
    UI["UserScreen (Compose / Fragment)"] -->|collects| G
    UI -.->|"❌ won't compile"| P
```

The arrow that *doesn't exist* is the point: the UI has **no path** to `_uiState`, so
"who changed my state?" always has exactly one answer.

### 📚 Learn more
- Kotlin visibility modifiers: <https://kotlinlang.org/docs/visibility-modifiers.html>
- Kotlin properties & backing fields: <https://kotlinlang.org/docs/properties.html>

> **Curiosity bridge:** Encapsulation protects *one* class's internal fields from being corrupted by outside callers. But what if the class itself talks to a slow SQLite database or HTTP server — how do we hide that complex machinery so callers don't get welded to Room or Retrofit? That brings us to **Abstraction**.

---

## 2. Abstraction

### In one line
Expose **what** an object does, hide **how** it does it.

### Real‑world analogy
**Driving a car.** You use a steering wheel, pedals, and a gear stick. You have no
idea how fuel injection, the differential, or the ECU work — and you don't need to.
The car exposes a *simple interface* over enormous complexity.

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Real Android data sources (Room SQLite databases, Retrofit HTTP clients, DataStore files) require an Android `Context`, disk I/O, or network sockets — none of which exist in a fast local JVM unit test, and any of which you might swap out as your app evolves.
- **The invariant:** **Callers depend strictly on the contract signature (`interface UserStorage`) and zero implementation details; any implementation that honors the contract can be substituted without changing a single line of caller code.**

### Encapsulation vs Abstraction (the classic interview trap)
They're related but different:

| | **Encapsulation** | **Abstraction** |
|--|-------------------|-----------------|
| Hides | **Data** / internal state | **Complexity** / implementation |
| Level | Implementation detail | Design level |
| How | `private`, getters/setters | `interface`, `abstract class` |
| Question it answers | "Who can touch this field?" | "What can this thing do?" |

> Memory hook: **Encapsulation is about *protection*; abstraction is about
> *simplification*.** You often use both together.

### Kotlin example

```kotlin
data class User(val id: String, val name: String)

// ABSTRACTION: callers know WHAT (save/load a user), not HOW (Room? network? file?)
interface UserStorage {
    suspend fun save(user: User)
    suspend fun load(id: String): User?
}

// One HOW:
class RoomUserStorage(private val dao: UserDao) : UserStorage {
    override suspend fun save(user: User) { dao.upsert(user.toEntity()) }
    override suspend fun load(id: String) = dao.findById(id)?.toDomain()
}

// A completely different HOW — callers don't change at all:
class InMemoryUserStorage : UserStorage {
    private val map = mutableMapOf<String, User>()
    override suspend fun save(user: User) { map[user.id] = user }
    override suspend fun load(id: String) = map[id]
}

// The caller depends only on the abstraction:
class UserRepository(private val storage: UserStorage)
```

Swapping Room for an in‑memory fake in tests is now a **one‑line change** — that's
abstraction paying off.

### 🔍 Step-by-step dry run: how `UserRepository` runs in production vs unit tests

Notice how the exact same `UserRepository` bytecode executes in both environments without a single edit:

| Step | Caller Action | What `UserRepository` Sees | In Production (`RoomUserStorage`) | In Unit Test (`InMemoryUserStorage`) | Why the invariant holds |
|---:|---|---|---|---|---|
| 1 | Construct repository | `storage: UserStorage` reference | DI wiring (e.g. Hilt — see Chapter 03) passes `RoomUserStorage(userDao)` | Test passes `InMemoryUserStorage()` | Both classes implement `UserStorage`. |
| 2 | Call `storage.save(User("u1", "Sam"))` | `UserStorage.save(user)` | Maps `User` → `UserEntity` and `@Upsert` executes an `INSERT`, falling back to an `UPDATE` on primary-key conflict, on a background I/O thread | Puts `"u1" to User("u1", "Sam")` into `mutableMapOf` in RAM (`< 1 ms`) | Caller only awaits `suspend fun save()`; storage mechanism is invisible. |
| 3 | Call `storage.load("u1")` | `UserStorage.load("u1"): User?` | Runs `SELECT * FROM users WHERE id = 'u1'`, maps cursor row to `User` | Looks up `map["u1"]` in RAM and returns `User("u1", "Sam")` | Both return the exact same domain `User` for the same `id`. |

### Abstract class vs interface — quick rule
- Need **shared code/state** across subtypes → **abstract class**.
- Need a **capability contract** that unrelated types can implement → **interface**.
- (Full comparison [below](#interface-vs-abstract-class).)

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Swap implementations freely (testing!) | Too many interfaces = indirection soup |
| Callers stay simple | An abstraction with one impl can be premature |
| Enables Dependency Inversion (SOLID's D) | Leaky abstractions mislead |

### 📱 In Android / libraries
1. ✅ **`interface UserRepository` + `DefaultUserRepository`** — the standard
   Android data‑layer abstraction (lets you inject a fake in tests).
2. ✅ **`Drawable`** — an abstract class; you call `draw(canvas)` without knowing if
   it's a `BitmapDrawable`, `VectorDrawable`, or `ColorDrawable`.
3. ✅ **`RecyclerView.LayoutManager`** — abstract; `LinearLayoutManager` and
   `GridLayoutManager` hide wildly different measuring logic behind one API.
4. ✅ **`Retrofit` service interfaces** — you declare `@GET suspend fun users()`;
   Retrofit hides HTTP, threading, and parsing entirely.
5. ≈ **Room / `SQLiteOpenHelper`** — Room abstracts cursor handling and object
   mapping behind DAO interfaces. *(Caveat: `SQLiteOpenHelper` does **not** hide SQL
   — you still write raw SQL and manage transactions; Room is the real abstraction.)*
6. ✅ **`Context`** — an abstract class; `Activity`, `Service`, and `Application`
   provide different implementations of the same API surface.
7. ✅ **`View.OnClickListener`** — a contract; the framework calls you, never caring
   what your class is.
8. ✅ **`Animator`** (abstract) → `ValueAnimator`, `ObjectAnimator`, `AnimatorSet`.
9. ✅ **`InputStream`/`OutputStream`** — abstract I/O over files, network, memory.
10. ✅ **`WorkManager`** — abstracts the underlying scheduler details for you.

### 🧩 How each Android example maps onto abstraction

| Android API | The **abstraction** (what you call) | The **implementations** (how) | Complexity it hides |
|---|---|---|---|
| `interface UserRepository` | `getUser(id)`, `refresh()` | `DefaultUserRepository`, `FakeUserRepository` | cache policy, network, database |
| `Drawable` (abstract class) | `draw(canvas)`, `setBounds()` | `BitmapDrawable`, `VectorDrawable`, `ColorDrawable`, `LayerDrawable` | whether pixels come from a bitmap, replayed path commands, or a solid fill |
| `RecyclerView.LayoutManager` | `onLayoutChildren()`, `scrollVerticallyBy()` | `LinearLayoutManager`, `GridLayoutManager`, `StaggeredGridLayoutManager` | all measuring and positioning maths |
| Retrofit service interface | `@GET suspend fun users(): List<User>` | a **dynamic proxy** Retrofit builds at runtime | HTTP, serialisation, and adapting the call to `suspend`/RxJava *(mapping errors to **domain** types is still your code)* |
| Room DAO ≈ | `@Query suspend fun findById(id)` | the generated `UserDao_Impl` | SQL binding and `Cursor` iteration *(`SQLiteOpenHelper` hides far less — you still write the SQL yourself)* |
| `Context` | `getString()`, `startActivity()`, `getSystemService()` | the real implementation is the hidden `ContextImpl`; `Service` and `Application` extend `ContextWrapper` and **delegate** to it, while `Activity` extends `ContextThemeWrapper` (itself a `ContextWrapper`) so it can add a theme | process and app plumbing |
| `View.OnClickListener` | `onClick(view)` | your lambda, class, or Activity | the framework never learns your concrete type |
| `Animator` (abstract) | `start()`, `cancel()`, `setDuration()` | `ValueAnimator`, `ObjectAnimator`, `AnimatorSet` | the frame loop and interpolation *(the base class holds listener/pause state and declares the duration API; subclasses store the actual duration and interpolator)* |
| `InputStream` / `OutputStream` | `read()` / `write()` | file, byte‑array, socket and asset streams | where the bytes physically live |
| `WorkManager` | `WorkRequest` + `Worker` | an in‑process `GreedyScheduler` for immediate work, plus a persistent `SystemJobScheduler` backed by `JobScheduler` | which scheduler runs your job *(WorkManager 2.11+ requires `minSdk 23` and always uses the `JobScheduler` path; 2.10.x still had an `AlarmManager`‑backed `SystemAlarmScheduler` for API 21–22)* |

**The test for any row:** callers name only the **what** (a type they usually can't
instantiate), and the **how** can be swapped without editing them.

### 📚 Learn more
- Kotlin interfaces: <https://kotlinlang.org/docs/interfaces.html>
- Abstract classes: <https://kotlinlang.org/docs/classes.html#abstract-classes>

> **Curiosity bridge:** Interfaces let unrelated classes fulfill the same contract from scratch, but what when ten screens or custom views genuinely share hundreds of lines of existing lifecycle or drawing plumbing? Instead of copy-pasting that base machinery, we reach for **Inheritance**.

---

## 3. Inheritance

### In one line
A class can **reuse and extend** another class's code — an **"is‑a"** relationship.

### Real‑world analogy
**A dog is an animal.** Every animal breathes and eats; a dog adds barking and
fetching. The dog doesn't re‑define breathing — it **inherits** it.

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Android framework components like `Activity` and `View` manage thousands of lines of OS plumbing (window tokens, touch dispatch, measure/layout/draw passes, configuration state saving) that app developers cannot rewrite from scratch for every screen.
- **The invariant:** **A subclass (`Dog`, `MainActivity`) must be a genuine `"is-a"` specialization of its base class (`Animal`, `AppCompatActivity`) and must preserve all base lifecycle invariants (such as `@CallSuper` setup in `super.onCreate()`).**

### UML

```mermaid
classDiagram
    class Animal {
        #String name
        +eat() void
        +makeSound() void
    }
    class Dog {
        +makeSound() void
        +fetch() void
    }
    class Cat {
        +makeSound() void
    }
    Animal <|-- Dog
    Animal <|-- Cat
```

> 💡 **UML arrow note:** `Animal <|-- Dog` and `Dog --|> Animal` are the exact same inheritance arrow pointing toward the parent class (`Animal`) from opposite sides.

### Kotlin example

⚠️ **Kotlin classes are `final` by default** — you must mark them `open` to allow
inheritance. (Java is the opposite: open unless `final`.)

```kotlin
open class Animal(protected val name: String) { // `open` = can be subclassed; `protected` matches `#` in UML
    open fun makeSound() = println("...")      // `open` = can be overridden
    fun eat() = println("$name is eating")     // NOT open — can't be overridden
}

class Dog(name: String) : Animal(name) {
    override fun makeSound() = println("Woof!")   // `override` is mandatory
    fun fetch() = println("$name fetches the ball")
}

class Cat(name: String) : Animal(name) {
    override fun makeSound() = println("Meow")
}
```

### Calling the parent
```kotlin
class Puppy(name: String) : Animal(name) {
    override fun makeSound() {
        super.makeSound()          // run the parent's version first
        println("(tiny) Woof!")
    }
}
```

This is exactly what you do in Android's `Activity` lifecycle:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)    // ← required here; the framework checks
    setContentView(R.layout.main)
}
```

> ⚠️ **Not *every* override needs `super`.** It's required where the base class
> actually does necessary work — those are usually annotated **`@CallSuper`** (and
> `Activity.onCreate()` is enforced at runtime with `SuperNotCalledException`). For
> overrides you fully replace, like `View.onDraw()`, calling `super` may be optional
> or even wrong. **Read the docs / look for `@CallSuper`.**

### 🔍 Step-by-step dry run: method lookup & `@CallSuper` chain in `Activity.onCreate()`

Here is what actually happens inside Android's `ActivityThread` when the OS launches your `MainActivity` and calls `onCreate(savedInstanceState)`:

| Step | Active Method Frame | Base / Child State Updated | What Happens if `super.onCreate()` is Omitted | Why the invariant holds |
|---:|---|---|---|---|
| 1 | `ActivityThread.performLaunchActivity` calls `activity.attach(...)`, then sets `activity.mCalled = false` and invokes `MainActivity.onCreate(savedInstanceState)` | `PhoneWindow` is created in `Activity.attach()` *before* `onCreate()`; `activity.mCalled` is reset to `false` right before entering your override | `activity.mCalled` starts as `false` | `PhoneWindow` exists before `onCreate()`, and the framework arms the `mCalled` guard flag. |
| 2 | `super.onCreate(savedInstanceState)` walks up `AppCompatActivity` → `FragmentActivity` → `ComponentActivity` → `Activity.onCreate()` | Restores saved state, `FragmentController`, `SavedStateRegistry`, and `Lifecycle`, and `Activity.onCreate()` sets `mCalled = true` | `mCalled` remains `false`; lifecycle/saved-state/Fragment restoration never runs | Base chain initializes lifecycle and state infrastructure and flips `mCalled = true`. |
| 3 | Control returns to `MainActivity.onCreate()` → runs `setContentView(R.layout.main)`, then `onCreate()` returns to `ActivityThread` | Inflates your XML layout into the `PhoneWindow` attached in Step 1; `ActivityThread` checks `if (!activity.mCalled)` | After `onCreate()` returns, `ActivityThread` sees `!activity.mCalled` and immediately throws `SuperNotCalledException` | Framework verifies the base contract ran before proceeding to `onStart()`. |

### 🚫 When inheritance goes wrong
- **Deep hierarchies** (5+ levels) become impossible to reason about.
- **The fragile base class problem** — changing a parent silently breaks children.
- **Inheriting for code reuse instead of "is‑a"** — a `Stack` should *not* extend
  `ArrayList` just to reuse it (you'd inherit `get(index)`, breaking stack rules).
- Java/Kotlin allow only **single** class inheritance (multiple interfaces are fine).

> ✅ **Test before you extend:** can you honestly say *"a Dog **is an** Animal"*?
> If it's really *"a Car **has an** Engine"*, use **composition** instead.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Reuse without duplication | Tight coupling parent↔child |
| Natural for genuine "is‑a" | Fragile base class problem |
| Enables polymorphism | Only one superclass allowed |
| Framework extension points | Deep trees are unreadable |

### 📱 In Android / libraries
1. ✅ **`class MainActivity : AppCompatActivity()`** — the single most common
   inheritance in all Android code.
2. ✅ **`AppCompatActivity` → `FragmentActivity` → `ComponentActivity` → `Activity`**
   — a real framework hierarchy you extend the bottom of.
3. ✅ **Custom views** — `class CircleView(context: Context) : View(context)`, overriding `onDraw`,
   `onMeasure`.
4. ✅ **`class MyApp : Application()`** — override `onCreate` for app‑wide setup.
5. ✅ **`RecyclerView.ViewHolder` subclasses** — `class UserVH(itemView: View) : RecyclerView.ViewHolder(itemView)`.
6. ✅ **`class MyVM : ViewModel()`**, `class MyWorker(appContext: Context, params: WorkerParameters) : CoroutineWorker(appContext, params)`.
7. ✅ **`AppCompatTextView` → `TextView` → `View`** — the widget hierarchy.
8. ✅ **`ViewGroup : View`** — a container *is a* view (also Composite).
9. ✅ **`RuntimeException : Exception : Throwable`** — the exception hierarchy.
10. ⚠️ **Modern trend:** Jetpack Compose largely **replaces view inheritance with
    composition** (functions calling functions) — a deliberate move away from deep
    class trees.

### 🧩 How each Android example maps onto inheritance

| Android code | **Base class** | What you inherit for free | What you actually override |
|---|---|---|---|
| `class MainActivity : AppCompatActivity()` | `AppCompatActivity` | lifecycle, window, theming, `setContentView`, Activity Result APIs | `onCreate()` |
| the AppCompat chain | `AppCompatActivity` → `FragmentActivity` → `androidx.activity.ComponentActivity` → `androidx.core.app.ComponentActivity` → `android.app.Activity` | each layer adds one concern: compat theming, then a fragment host, then ViewModel/result/back plumbing, then core lifecycle | you subclass only the **most‑derived** one |
| `class CircleView(context: Context) : View(context)` | `View` | the measure → layout → draw pipeline, touch dispatch, attribute parsing | `onDraw()`, `onMeasure()` |
| `class MyApp : Application()` | `Application` | the process‑wide `Context` and lifecycle‑callback registry | `onCreate()` |
| `class UserVH(itemView: View) : RecyclerView.ViewHolder(itemView)` | `ViewHolder` | `itemView` plus the position bookkeeping the recycler relies on | you *add* view references and your own `bind()` |
| `class MyVM : ViewModel()` | `ViewModel` | `viewModelScope`, plus the clearing hook | `onCleared()` — *note it survives configuration changes only when you obtain it through `ViewModelProvider` / `by viewModels()`, which retains it in a `ViewModelStoreOwner`. Constructing one with `MyVM()` gets you none of that.* |
| `class SyncWorker(appContext: Context, params: WorkerParameters) : CoroutineWorker(appContext, params)` | `CoroutineWorker` | input params, coroutine context, result plumbing | `doWork()` |
| `AppCompatTextView → TextView → View` | `TextView` | text layout, spans, input handling | AppCompat layers on backported tinting/theming |
| `ViewGroup : View` | `View` | everything a view can do | `onLayout()` (abstract) plus child management |
| `RuntimeException : Exception : Throwable` | `Throwable` | message, cause, stack trace | usually nothing — you extend it purely to name a failure |

**The test for any row:** say *"a `MainActivity` **is a** `AppCompatActivity`"* out loud.
If "is‑a" sounds wrong, you wanted composition instead.

### 📚 Learn more
- Kotlin inheritance: <https://kotlinlang.org/docs/inheritance.html>

> **Curiosity bridge:** Once you have several subclasses (`TextView`, `ImageView`, `CircleView`) or interface implementations (`CardPayment`, `UpiPayment`), how does Android's rendering loop call `view.draw(canvas)` on 50 different widgets without a 50-branch `if/else` statement? That magic is **Polymorphism**.

---

## 4. Polymorphism

### In one line
**"Many forms"** — the same call does different things depending on the actual object
behind it.

### Real‑world analogy
A **universal remote's "power" button.** Point it at a TV, it turns on the TV; at a
stereo, the stereo. **One button (interface), many behaviours (implementations).**

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Android's UI renderer (`ViewGroup.dispatchDraw`) was compiled years before you ever wrote your custom `CircleView`. If the framework had to use a giant `when (view)` block listing every widget class, you could never create a custom `View` or `Drawable` without recompiling the Android OS itself.
- **The invariant:** **A caller holding a base reference (`Animal`, `View`, `PaymentMethod`) invokes a single method signature, and the runtime virtual method table (vtable) dispatches the call to the concrete instance's overridden implementation automatically.**

### The two kinds

#### a) Runtime polymorphism (overriding) — the important one
The method that runs is decided **at runtime** by the object's real type.

```kotlin
val animals: List<Animal> = listOf(Dog("Rex"), Cat("Tom"), Dog("Bolt"))

for (a in animals) {
    a.makeSound()      // Woof! / Meow / Woof!  — same call, different results
}
```

The `for` loop doesn't contain a single `if` about types. Adding a `Cow` class means
**zero changes** to this loop — that's the Open/Closed principle in action.

#### 🔍 Step-by-step dry run: runtime polymorphic dispatch (`List<Animal>` & Android `List<View>`)

Watch how the exact same `a.makeSound()` (or `view.onDraw(canvas)`) instruction resolves to different code on every iteration of the loop:

| Iteration | Static Type Seen by Compiler | Actual Runtime Object on Heap | Method Selected by Runtime vtable | Output / Screen Effect |
|---:|---|---|---|---|
| `i = 0` | `Animal` (or `View`) | `Dog("Rex")` (or `TextView`) | `Dog.makeSound()` (`TextView.onDraw()`) | Prints `"Woof!"` (draws text glyphs) |
| `i = 1` | `Animal` (or `View`) | `Cat("Tom")` (or `ImageView`) | `Cat.makeSound()` (`ImageView.onDraw()`) | Prints `"Meow"` (draws bitmap drawable) |
| `i = 2` | `Animal` (or `View`) | `Dog("Bolt")` (or `CircleView`) | `Dog.makeSound()` (`CircleView.onDraw()`) | Prints `"Woof!"` (draws custom circle) |

#### b) Compile‑time polymorphism (overloading)
Same method name, **different parameters**, chosen at compile time.

```kotlin
class Formatter {
    fun format(value: Int)    = "Int: $value"
    fun format(value: Double) = "Double: $value"
    fun format(a: Int, b: Int) = "Pair: $a,$b"
}
```

> ⚠️ Strictly, overloading is "ad‑hoc polymorphism" — many purists count only
> **overriding** as true OOP polymorphism. Know both for interviews.

### Substitutability (why polymorphism works)
You can store a `Dog` in an `Animal` variable and treat it as an `Animal`:
```kotlin
val pet: Animal = Dog("Rex")     // upcasting — always safe
pet.makeSound()                  // Woof! (runtime type wins)

if (pet is Dog) pet.fetch()      // smart cast — Kotlin narrows the type for you
```

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Removes big `if/else`/`when` type checks | Indirection: harder to trace which impl ran |
| Add new types without touching callers | Slight runtime dispatch cost (negligible) |
| Backbone of Strategy, State, Template Method | Overuse hides logic |

### 📱 In Android / libraries
1. ✅ **`View.onDraw(canvas)`** — the framework calls `onDraw` on *every* view; each
   subclass paints itself differently. Pure runtime polymorphism.
2. ≈ **`RecyclerView` multiple view types** — `onCreateViewHolder` returns different
   `ViewHolder` subclasses. *(Honest caveat: this isn't *automatic* polymorphism —
   typical adapters still branch on `viewType` and cast in `onBindViewHolder`. Making
   it truly polymorphic is a deliberate design choice, e.g. a sealed item type with a
   `bind()` on each ViewHolder.)*
3. ✅ **`Drawable.draw(canvas)`** — `BitmapDrawable`, `VectorDrawable`, and
   `ColorDrawable` all respond to the same call, each painting differently.
4. ✅ **`LayoutManager`** — `RecyclerView` calls the same methods on `Linear`, `Grid`,
   or `StaggeredGrid`.
5. ✅ **`Interpolator.getInterpolation(t)`** — linear, bounce, overshoot.
6. ✅ **`Fragment` lifecycle callbacks** — the FragmentManager calls `onCreateView`
   on each fragment, each returning its own UI.
7. ✅ **`Comparator.compare()`** passed to `sortedWith` — different sorting rules.
8. ✅ **`View.setOnClickListener {}`** — every listener implementation reacts
   differently to the same `onClick` call.
9. ✅ **Overloading in the SDK** — `Log.d(tag, msg)` vs `Log.d(tag, msg, throwable)`;
   `Intent.putExtra()` has ~20 overloads.
10. ✅ **`Context`** — `startActivity()` behaves differently from an `Activity` vs an
    `Application` context (a real‑world polymorphism gotcha: the latter needs
    `FLAG_ACTIVITY_NEW_TASK`).

### 🧩 How each Android example maps onto polymorphism

| Android API | The **one call site** | The **many real types** behind it | What varies at runtime |
|---|---|---|---|
| `View.onDraw(canvas)` | `View.draw()` during the draw pass | `TextView`, `ImageView`, your `CircleView` | what gets painted |
| `Drawable.draw(canvas)` | a `View` drawing its background | `BitmapDrawable`, `VectorDrawable`, `ColorDrawable` | bitmap blit vs path replay vs flat fill |
| `LayoutManager.onLayoutChildren()` | `RecyclerView` during layout | `Linear`, `Grid`, `StaggeredGrid` | where children land |
| `Interpolator.getInterpolation(t)` | the animation loop, once per frame | linear, bounce, overshoot | the easing curve |
| `Fragment.onCreateView()` | `FragmentManager` during a transaction | every fragment you wrote | which UI is inflated |
| `Comparator.compare(a, b)` | `sortedWith()` / `Collections.sort()` | any comparator or lambda | the ordering rule |
| `OnClickListener.onClick(v)` | `View.performClick()` | every listener you registered | the reaction |
| multiple RecyclerView view types ≈ | `onCreateViewHolder(parent, viewType)` | different `ViewHolder` subclasses | *only truly polymorphic if each holder has its own `bind()` — branching on `viewType` and casting is not* |
| `Log.d(tag, msg)` vs `Log.d(tag, msg, tr)` | your call site | — | nothing at runtime: this is **compile‑time** overload resolution |
| `Context.startActivity()` | your call | an `Activity` context vs an `Application` context | the app context needs `FLAG_ACTIVITY_NEW_TASK` |

**The test for any row:** if you could delete an `if`/`when` on type because the object
already knows what to do, that's **runtime** polymorphism. If the compiler picked the
method from the argument types, that's **overloading**.

### 🔍 One call, many outcomes

```mermaid
flowchart TB
    F["Caller / Framework: view.draw(canvas)"] --> D{"Which View subclass is this at runtime?"}
    D -->|TextView| T["TextView.onDraw()<br/>draws glyphs via a text layout"]
    D -->|ImageView| I["ImageView.onDraw()<br/>draws a Drawable"]
    D -->|CircleView| C["CircleView.onDraw()<br/>canvas.drawCircle(...)"]
```

The framework never wrote a single `if` about your class — it just called `onDraw()`
and your object supplied the behaviour. That is why adding a new view type requires
**zero** changes to the framework.

### 📚 Learn more
- Kotlin polymorphism / overriding: <https://kotlinlang.org/docs/inheritance.html#overriding-methods>

> **Curiosity bridge:** Inheritance + polymorphism look so convenient that beginners try to model *everything* as a class hierarchy (`Bird` → `Penguin`, `BaseActivity` → `BaseNetworkActivity` → `BaseAuthNetworkActivity`). Why does that almost always end in disaster — and what should you do instead? Enter **Composition over Inheritance**.

---

## Composition over Inheritance

> The single most valuable design lesson in this chapter — and the reason most modern
> patterns exist.

### The idea
Instead of *"a Duck **is a** Bird with flying built in"*, say
*"a Duck **has a** FlyBehaviour"* and plug it in.

### Real‑world analogy
**LEGO vs a moulded plastic toy.** A moulded toy (inheritance) is one fixed shape —
to get a variant you need a whole new mould. LEGO (composition) lets you snap
different parts together and swap a wheel for a rotor whenever you like. Same bricks,
endless combinations.

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Kotlin and Java allow only **single class inheritance**, and inheritance locks behavior in at compile time. If a screen needs $M$ layout styles, $N$ animation styles, and $K$ data policies, subclassing requires $M \times N \times K$ classes — or forces a giant `BaseActivity` where half the subclasses throw `UnsupportedOperationException` for features they don't want.
- **The invariant:** **Each independent axis of behavior is extracted into its own focused collaborator interface (`FlyBehaviour`, `LayoutManager`, `ItemAnimator`) and held as a `"has-a"` reference, so behaviors combine linearly ($M + N + K$ classes) and can be swapped at runtime or in tests.**

### The problem inheritance creates

```kotlin
// ❌ Inheritance-based: what about penguins?
open class Bird {
    open fun fly() = println("Flying")
}
class Penguin : Bird() {
    override fun fly() = throw UnsupportedOperationException("Penguins can't fly!")
    // 💥 A subclass that BREAKS the parent's contract = Liskov violation
}
```

### The composition fix

```kotlin
// ✅ Composition: behaviour is a plug-in component
fun interface FlyBehaviour { fun fly() }

val flyWithWings = FlyBehaviour { println("Flying with wings") }
val cannotFly    = FlyBehaviour { println("I can't fly") }

class Bird(private val flyBehaviour: FlyBehaviour) {
    fun performFly() = flyBehaviour.fly()
}

val duck    = Bird(flyWithWings)
val penguin = Bird(cannotFly)      // no exception, no broken contract
```

You've just implemented the **Strategy pattern** — that's how tightly OOP principles
and design patterns are linked.

### 🔍 Step-by-step dry run: inheritance trap vs composed `Bird`

Compare what happens at runtime when a caller invokes `fly()` / `performFly()` on a penguin:

| Step | Action | Inheritance (`class Penguin : Bird()`) | Composition (`Bird(flyBehaviour)`) | Why composition wins |
|---:|---|---|---|---|
| 1 | Instantiate | `val penguin: Bird = Penguin()` | `val penguin = Bird(cannotFly)` | `Penguin` no longer pretends to inherit wing-flying code. |
| 2 | Invoke fly action | `penguin.fly()` dispatches to `Penguin.fly()` | `penguin.performFly()` delegates to `cannotFly.fly()` | Delegation forwards to a valid plug-in behavior. |
| 3 | Runtime result | 💥 Throws `UnsupportedOperationException` (crashes caller) | ✅ Prints `"I can't fly"` cleanly (or `cannotFly` isn't even wired to flight-only callers) | Zero surprise exceptions; behavior can even be swapped mid-flight if `flyBehaviour` is a `var`. |

### Quick decision rule
| Ask | If yes → |
|-----|----------|
| Is X genuinely a *kind of* Y? (`Dog` is an `Animal`) | **Inheritance** |
| Does X *have* / *use* Y? (`Car` has an `Engine`) | **Composition** |
| Do I want to swap the behaviour at runtime? | **Composition** |
| Am I inheriting only to reuse a method? | **Composition** |

### 👍 Pros / 👎 Cons
| 👍 Pros (composition) | 👎 Cons |
|--------|--------|
| Swap behaviour at **runtime** | More objects to wire up |
| No fragile base class problem | Indirection: behaviour lives elsewhere |
| Combine many behaviours (no `m×n` subclasses) | Slightly more initial setup |
| Far easier to unit‑test (inject a fake part) | Can feel indirect to beginners |
| Avoids the single‑superclass limit | |

> ⚠️ This is a *preference*, not a ban. Inheritance is still right for genuine "is‑a"
> relationships and framework extension points — which is why you'll always write
> `class MainActivity : AppCompatActivity()`.

### 📱 In Android
1. ✅ **Jetpack Compose** — built almost entirely on composition; you nest functions
   instead of subclassing `View`.
2. ✅ **Kotlin delegation `class A : B by b`** — composition with zero boilerplate.
3. ✅ **`RecyclerView` + `LayoutManager` + `ItemAnimator` + `ItemDecoration`** —
   RecyclerView *composes* pluggable collaborators rather than subclassing for each
   combination.
4. ✅ **`ViewModel` holding a `Repository`** (has‑a), not extending it.
5. ✅ **`CoordinatorLayout.Behavior`** — attach behaviour to a view instead of
   subclassing the view.
6. ✅ **`WorkManager` `Constraints`** — composed configuration objects.
7. ✅ **`OkHttpClient` interceptors** — behaviour added by composition.

### 🧩 How each Android example maps onto composition

| Android API | The subclass tree it **avoids** | The composed collaborator (`has‑a`) | Why composing wins here |
|---|---|---|---|
| Jetpack Compose | one `View` subclass per widget variant | child composables called inside a function | behaviour combines freely; no class explosion |
| Kotlin `class A : B by b` | a base class you'd otherwise extend just to reuse its code | the delegate `b` — an **interface** implementation | you choose which members to forward and which to replace *(`by` only works for an **interface**, never a superclass)* |
| `RecyclerView` collaborators | a `GridRecyclerViewWithDividers` subclass | `LayoutManager`, `ItemAnimator`, `ItemDecoration`, `Adapter` | 4 pluggable axes instead of one subclass per combination |
| `ViewModel` holding a `Repository` | `class UserViewModel : UserRepository()` | an injected `UserRepository` | a fake swaps in for tests, and no repository API leaks onto the ViewModel |
| `CoordinatorLayout.Behavior` | subclassing every child view | a `Behavior` attached through layout params | the same behaviour is reused across unrelated views |
| `WorkManager` `Constraints` | `NetworkOnlyWorker`, `ChargingWorker`, `NetworkAndChargingWorker`… | a `Constraints` object on the request | constraints **combine** instead of multiplying classes |
| `OkHttpClient` interceptors | `LoggingOkHttpClient : OkHttpClient()` | a list of `Interceptor`s | order and count are decided at runtime |

**The test for any row:** count how many classes you'd need if every combination
required its own subclass. If the answer grows multiplicatively, composition is the
answer.

### 📚 Learn more
- Kotlin delegation: <https://kotlinlang.org/docs/delegation.html>
- See [Strategy](05-behavioral-patterns.md#strategy) and [Decorator](04-structural-patterns.md#decorator).

> **Curiosity bridge:** Once you start connecting objects with `"has-a"` references instead of inheritance, a critical Android lifecycle question pops up: *when the outer object dies (like an `Activity` or `ViewModel`), does the inner object die with it, or does it live on?* That is the exact difference between **Association, Aggregation, and Composition**.

---

## Association, Aggregation, Composition

These three describe **how strongly objects are related** — and they're exactly the
UML arrows used throughout this guide.

| Relationship | Meaning | Lifetime | UML | Example |
|--------------|---------|----------|-----|---------|
| **Association** | "knows about" | Independent | `-->` | `Student --> Teacher` |
| **Aggregation** | "has‑a" (shared) | Independent | `o--` | `Playlist o-- Song` (song survives) |
| **Composition** | "owns" (exclusive) | Dies together | `*--` | `Activity *-- Window` |

```mermaid
classDiagram
    Playlist o-- Song : aggregation (song outlives playlist)
    House *-- Room : composition (rooms die with house)
    Student --> Teacher : association (just knows)
```

```kotlin
// AGGREGATION — songs exist independently; playlist just references them
class Playlist(val songs: MutableList<Song> = mutableListOf())

// COMPOSITION — rooms are created and owned by the house; delete house → rooms gone
class House {
    private val rooms = listOf(Room("Kitchen"), Room("Bedroom"))
}
```

> ⚠️ **Composition is about *ownership intent*, not garbage collection.** UML
> composition says "the whole is responsible for the part's lifecycle" — it does not
> promise the JVM frees it at a precise moment.

### 📱 In Android
1. ≈ **`Activity` and its `Window`** — an Activity creates and owns its window;
   *composition‑like*. (Tagged ≈ because `Window` instances are also owned by other
   constructs such as `Dialog`.)
2. ✅ **`ViewModel` owns its `viewModelScope`** — the scope is created with the
   ViewModel and **cancelled when the `ViewModel` is cleared** (`ViewModel.clear()` cancels the scope right before calling `onCleared()`). Textbook composition.
3. ✅ **`Lifecycle` owned by its `LifecycleOwner`** — dies with the owner.
4. ≈ **`ViewGroup` and its children** — a parent manages child layout and drawing.
   *(Precision: the **child** stores its own `LayoutParams`; the parent creates and
   interprets them.)*
5. ✅ **Aggregation — `RecyclerView.Adapter` and its item list** — items are created
   elsewhere and outlive the adapter.
6. ✅ **Aggregation — a `Repository` holding injected `DataSource`s** — the DI graph
   owns them; the repository just references them.
7. ✅ **Association — a `Presenter` referencing a `View` interface** — it merely knows
   about it (and must release it to avoid leaks).
8. ✅ **Association — a `ViewModel` referencing a `UseCase`** — a stored reference
   with independent lifetimes.

### 🧩 How each Android example maps onto the three relationships

| Android relationship | Kind | The **whole** | The **part** | Lifetime rule |
|---|---|---|---|---|
| `Activity` and its `Window` | composition | `Activity` | its `PhoneWindow` | created with, torn down with the activity |
| `ViewGroup` and its children ≈ | exclusive containment | parent | child views | a child has **one** parent at a time, but it can be removed and re‑parented — so it isn't strict "dies with the whole" composition. The **child** stores its own `LayoutParams`; the parent creates and interprets them |
| `ViewModel` and `viewModelScope` | **composition** | `ViewModel` | `CoroutineScope` | the scope is **cancelled automatically when the ViewModel is cleared** (`ViewModel.clear()` cancels the scope right before calling `onCleared()`) — textbook ownership |
| `LifecycleOwner` and `Lifecycle` | **composition** | the owner | `Lifecycle` | dies with the owner |
| `RecyclerView.Adapter` and its item list | **aggregation** | your adapter subclass | `List<Item>` | items are created elsewhere and outlive the adapter *(the **base** `RecyclerView.Adapter` holds no list — your subclass, or `ListAdapter`, supplies one)* |
| `Repository` and its `DataSource`s | **aggregation** | repository | data sources | the DI graph owns them; the repository only references them |
| `Presenter` → `View` interface | **association** | — | — | just a reference — and you **must** release it or you leak the view |
| `ViewModel` → `UseCase` | **association** | — | — | a stored reference with fully independent lifetimes |

**The test for any row:** ask *"if I destroy the whole, must the part die too?"*
Yes → composition. No, but it's mine to hold → aggregation. Neither → association.

> **Curiosity bridge:** Whether you connect objects via inheritance or composition, you constantly have to define the contract between them. In Kotlin and Java, you have two tools for that job — `interface` and `abstract class`. How do you know which one to pick?

---

## Interface vs Abstract Class

The most common Android interview question after "what is a ViewModel".

| | **Interface** | **Abstract class** |
|--|---------------|---------------------|
| Multiple inheritance | ✅ implement many | ❌ extend only one |
| **State** (backing fields) | ❌ no backing fields | ✅ can hold state |
| Constructor | ❌ none | ✅ yes |
| Default implementations | ✅ (Kotlin & Java 8+) | ✅ |
| Visibility | Contract members are public; **`private` helper members are allowed** | full range (`private`/`protected`/…) |
| Use for | **capability** ("can be clicked") | **shared base with state/construction** |

> ⚠️ Two common myths corrected: Kotlin interfaces **can** contain `private` helper
> functions, and they **can** share implementation code (default method bodies). The
> real dividing line is **state**: interfaces have *no backing fields* and *no
> constructor*.

```kotlin
interface Clickable {                     // capability
    fun onClick()
    fun showTooltip() = log("Tip!")       // default implementation allowed
    private fun log(msg: String) =        // ✅ private interface member is legal
        println("[Clickable] $msg")
}

abstract class BaseFragment : Fragment() { // shared base + STATE
    protected val analytics = Analytics()  // ← state: interfaces can't do this
    abstract fun screenName(): String

    override fun onResume() {
        super.onResume()
        analytics.track(screenName())      // shared behaviour for all screens
    }
}

// A class can do BOTH:
class HomeFragment : BaseFragment(), Clickable {
    override fun screenName() = "home"
    override fun onClick() { /* ... */ }
}
```

**Rule of thumb:** start with an **interface** (more flexible, easier to test). Reach
for an **abstract class** only when subtypes must share **state** or constructor
logic.

### 📱 In Android
- **Interfaces:** `OnClickListener`, `Parcelable`, `Runnable`, `Comparable`, your
  `UserRepository`.
- **Abstract classes:** `RecyclerView.Adapter`, `RecyclerView.ViewHolder`, `Drawable`,
  `Context`, `Animator`, `ViewModel`.

### 🧩 How each Android example maps onto the choice

| Android type | Interface or abstract class? | Why it *had* to be that |
|---|---|---|
| `View.OnClickListener` | **interface** | a pure capability — any class, even an `Activity`, can be clickable |
| `Parcelable` | **interface** | a capability bolted onto otherwise unrelated model classes |
| `Runnable`, `Comparator<T>` | **interface** | single‑method contracts, so a lambda can satisfy them (SAM). *(Careful: `Comparable<T>` is **not** a Kotlin `fun interface` — implement it with a class or object.)* |
| your `UserRepository` | **interface** | so a test can substitute a fake without inheriting anything |
| `RecyclerView.Adapter` | **abstract class** | it holds **state** (observers, `hasStableIds`) and gives you real methods like `notifyItemChanged()` |
| `RecyclerView.ViewHolder` | **abstract class** | it stores `itemView` and position bookkeeping — state again |
| `Drawable` | **abstract class** | it keeps bounds, current state and a callback |
| `Context` | **abstract class** | a large shared API surface with real implementations behind it |
| `Animator` | **abstract class** | it holds listener and pause state, and declares the duration/interpolator API that subclasses fill in |
| `ViewModel` | **abstract class** — with **no abstract members** | you extend it purely to inherit real behaviour (`viewModelScope`, the `onCleared()` hook), not to fill in blanks |

**The test for any row:** does the base type need to **hold a field** or **run
constructor logic**? Then it must be a **class**, not an interface. Make that class
`abstract` only when it is *incomplete* or must never be instantiated on its own —
state alone doesn't require `abstract`.

> **Curiosity bridge:** Now you know every structural tool in OOP (`class`, `object`, `interface`, `abstract class`, inheritance, composition). How do you measure whether the classes you built with these tools are actually *well-designed* or a tangled mess? With two simple metrics: **Coupling & Cohesion**.

---

## Coupling & Cohesion

Two words that describe **whether your OOP design is actually good.**

### Coupling — *how much classes depend on each other* → **want LOW**

```kotlin
// ❌ HIGH coupling: ViewModel is welded to Retrofit + Room specifics
class BadViewModel {
    private val api = Retrofit.Builder().baseUrl("…").build().create(Api::class.java)
}

// ✅ LOW coupling: depends on an abstraction, injected from outside
class GoodViewModel(private val repo: UserRepository) : ViewModel()
```

### Cohesion — *how focused one class is* → **want HIGH**

```kotlin
// ❌ LOW cohesion — this class does four unrelated jobs
class Utils {
    fun formatDate() {}
    fun uploadFile() {}
    fun validateEmail() {}
    fun calculateTax() {}
}

// ✅ HIGH cohesion — each class has one clear purpose
class DateFormatter { fun format() {} }
class FileUploader  { fun upload() {} }
class EmailValidator{ fun validate() {} }
```

> **Goal: low coupling, high cohesion.** Almost every design pattern and SOLID
> principle is a technique for achieving these two things.

### 📱 In Android
- **Low coupling:** constructor‑injecting a `UserRepository` interface into a
  ViewModel (Hilt), so tests pass a fake.
- **High cohesion:** scope a `ViewModel` to a **state owner** (usually one screen, but
  a shared/graph‑scoped ViewModel is legitimate); give a `UseCase` one meaningful,
  reusable policy; organise `Repository` types around **data boundaries**, not
  mechanically one per table.
- **Red flags:** a `Utils.kt` file with 40 unrelated functions; an Activity that
  parses JSON *and* animates *and* queries the DB.

> These are **heuristics, not quotas.** "One ViewModel per screen" is a good default,
> not a rule — judge by what changes together.

### 🧩 How each Android practice maps onto coupling & cohesion

| Android practice | Effect on **coupling** | Effect on **cohesion** | Why |
|---|---|---|---|
| Constructor‑injecting a `UserRepository` **interface** | ⬇️ low | — | the ViewModel names an abstraction, never Retrofit or Room |
| Injecting a `CoroutineDispatcher` | ⬇️ low | — | no hard‑coded `Dispatchers.IO`, so tests can drive time |
| One `UseCase` class per business action | ⬇️ | ⬆️ high | each type holds exactly one policy |
| A Room DAO per cohesive area | ⬇️ | ⬆️ high | queries live next to the data they describe *(one DAO per entity is a convention, not a rule — a DAO may join several entities)* |
| Feature modules depending only on `:core:domain` | ⬇️ low | ⬆️ high | features can't reach each other's internals |
| ❌ `Utils.kt` with 40 unrelated functions | — | ⬇️ very low | nothing in the file changes for the same reason |
| ❌ An Activity that parses JSON **and** animates **and** queries the DB | ⬆️ high | ⬇️ low | three unrelated reasons to edit one file |
| ❌ `Retrofit.Builder()` constructed inside a ViewModel | ⬆️ high | ⬇️ | the ViewModel is welded to one HTTP client, so tests must stand up or intercept real HTTP instead of passing a fake |

**The test for any row:** if changing a library forces you to edit a class that has
nothing to do with that library, coupling is too high. If a file changes for several
unrelated reasons, cohesion is too low.

> **Curiosity bridge:** All the OOP rules above apply to both Java and Kotlin, but Kotlin bakes several OOP best practices (like `final` by default, `sealed` hierarchies, and `by` delegation) directly into the compiler — along with a few gotchas around `val`, `data class`, and extension functions that you must know before writing Android production code.

---

## Kotlin specifics you must know

Kotlin changes several OOP defaults compared to Java — these trip people up:

| Topic | Kotlin behaviour | Why it matters |
|-------|------------------|----------------|
| **Classes are `final`** | Must mark `open` to subclass | Prevents accidental fragile inheritance (Effective Java's advice, enforced) |
| **`override` is mandatory** | Compiler error without it | No accidental overrides |
| **No `static`** | Use `companion object` / top‑level functions | `companion object` is a real object |
| **`data class`** | Auto `equals`/`hashCode`/`toString`/`copy` | Value objects for free |
| **`sealed`** | Closed type hierarchy | Exhaustive `when` — great for state |
| **`object`** | Built‑in singleton | No hand‑written Singleton |
| **`by` delegation** | Auto‑forward interface methods | Composition without boilerplate |
| **Properties, not fields** | `val`/`var` with custom get/set | Encapsulation without getter/setter noise |
| **Null safety** | `String` vs `String?` | Removes a whole class of runtime bugs |

### Visibility modifiers (know all four)
| Modifier | Visible where | Android use |
|----------|---------------|-------------|
| `public` (default) | everywhere | your API surface |
| `internal` | **within the same module** | ⭐ the one Java lacks — perfect for multi‑module apps: expose a repo to your feature module but hide it from the whole app |
| `protected` | the class + subclasses | shared base‑class state |
| `private` | the class (or file, if top‑level) | implementation details |

### Immutability — `val` is not "deeply immutable"
```kotlin
val list = mutableListOf(1, 2, 3)
list.add(4)             // ✅ allowed! `val` only stops REASSIGNMENT of the reference
// list = mutableListOf() ❌ this is what `val` prevents

val readOnly: List<Int> = list   // read-only VIEW, not an immutable copy
list.add(5)                      // readOnly now shows 5 too — it's the same object!
```
> **Kotlin `List` is read‑only, not immutable.** For a true snapshot use
> `list.toList()` (defensive copy) or `kotlinx.collections.immutable`. This matters
> hugely for MVI state — see [Prototype](03-creational-patterns.md#prototype).

### Equality: `==` vs `===`, and the `data class` contract
```kotlin
data class User(val id: String, val name: String) {
    var lastSeen: Long = 0L        // ⚠️ NOT in the primary constructor
}

val a = User("1", "Sam").apply { lastSeen = 100 }
val b = User("1", "Sam").apply { lastSeen = 999 }

a == b     // true  — structural equality (calls equals())
a === b    // false — referential identity (same object?)
```
Three gotchas that bite in production:
1. **`equals`/`hashCode` use only *primary‑constructor* properties.** `lastSeen`
   above is ignored — so `a == b` is `true` despite different values.
2. **`copy()` is shallow** and also only copies constructor properties.
3. **Never use a mutable object as a `HashMap`/`HashSet` key** — mutate it and its
   hash changes, so you can never find it again.

### Extension functions are *statically* dispatched
```kotlin
open class Base
class Derived : Base()

fun Base.name() = "Base"
fun Derived.name() = "Derived"

val d: Base = Derived()
println(d.name())    // "Base"  ← resolved by the DECLARED type, not runtime type!
```
Extensions are **not** polymorphic, can't access `private` members, and a real
**member function always wins** over an extension with the same signature. They're
great for utility APIs — but they don't override behaviour.

```kotlin
// Kotlin-idiomatic OOP in one snippet:
sealed interface Shape {                          // closed hierarchy
    val area: Double                              // abstraction
}

data class Circle(val radius: Double) : Shape {   // value object
    override val area get() = Math.PI * radius * radius // polymorphism
}

data class Rect(val width: Double, val height: Double) : Shape {
    override val area get() = width * height
}

fun describe(shape: Shape) = when (shape) {       // exhaustive — no `else` needed
    is Circle -> "Circle area ${shape.area}"
    is Rect   -> "Rect area ${shape.area}"
}
```

### 📚 Learn more
- Kotlin classes & objects: <https://kotlinlang.org/docs/classes.html>
- Kotlin sealed classes: <https://kotlinlang.org/docs/sealed-classes.html>
- Kotlin null safety: <https://kotlinlang.org/docs/null-safety.html>

---

## ✅ Chapter recap

| Concept | One line | Android example |
|---------|----------|-----------------|
| **Encapsulation** | Hide data behind a safe API | `_uiState` private, `uiState` public |
| **Abstraction** | Hide complexity behind a contract | `interface UserRepository` |
| **Inheritance** | Reuse via "is‑a" | `MainActivity : AppCompatActivity()` |
| **Polymorphism** | One call, many behaviours | `view.onDraw()` per subclass |
| **Composition** | Build from parts ("has‑a") | ViewModel *has a* Repository |
| **Low coupling** | Depend on abstractions | Hilt‑injected interfaces |
| **High cohesion** | One class, one job | One ViewModel per screen |

➡️ Next: **[02 · SOLID Principles](02-solid-principles.md)** — OOP gives you the building blocks (`class`, `interface`, inheritance, composition), but it doesn't stop you from putting networking, database queries, and UI rendering inside a single 2,000-line `Activity`. Next, we learn the five SOLID rules that keep your OOP code clean as your app grows.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [00 · Introduction](00-introduction.md) | [README](README.md) | [02 · SOLID Principles](02-solid-principles.md) |
