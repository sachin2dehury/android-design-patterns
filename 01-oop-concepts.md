# 01 · OOP Concepts — The Foundation

> **Every design pattern in this guide is built from these ideas.** If patterns feel
> like magic, it's usually because one of these four pillars isn't solid yet. This
> chapter fixes that — in plain language, with Android examples you already use.

**In this chapter:**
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

---

## Class vs Object

Beginners mix these up constantly, so let's nail it first.

| | **Class** | **Object (instance)** |
|--|-----------|------------------------|
| What | A **blueprint** / template | A **real thing** built from it |
| Exists | At compile time | At runtime, in memory |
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

---

## 1. Encapsulation

### In one line
**Hide an object's internal data** and expose only a controlled, safe way to use it.

### Real‑world analogy
An **ATM.** You press buttons and get cash. You can't reach inside and grab the
money directly, or set your balance to ₹1,00,000. The machine **protects its
internal state** and only allows valid operations.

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

### How you do it
- Make fields **`private`** (or `private set`).
- Expose **public methods/properties** that validate before changing state.
- Kotlin adds **backing fields** and **custom getters/setters** for fine control.

```kotlin
class Temperature {
    var celsius: Double = 0.0
        set(value) {
            // REJECT invalid input — don't silently "fix" it.
            // Silently clamping hides caller bugs; `isFinite()` also rules out NaN,
            // which would otherwise slip past any range check (NaN comparisons are false).
            require(value.isFinite()) { "Temperature must be a finite number" }
            require(value >= ABSOLUTE_ZERO) { "Below absolute zero: $value" }
            field = value
        }

    val fahrenheit: Double                            // computed, no storage
        get() = celsius * 9 / 5 + 32

    companion object { const val ABSOLUTE_ZERO = -273.15 }
}
```

> ⚠️ **Clamp vs reject.** `coerceIn()` is fine when clamping is genuinely the desired
> behaviour (e.g. a UI progress bar). For *validation*, prefer `require()` — silently
> changing a caller's value hides bugs. And remember **`NaN` passes every range
> comparison**, so check `isFinite()` explicitly.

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

### 📚 Learn more
- Kotlin visibility modifiers: <https://kotlinlang.org/docs/visibility-modifiers.html>
- Kotlin properties & backing fields: <https://kotlinlang.org/docs/properties.html>

---

## 2. Abstraction

### In one line
Expose **what** an object does, hide **how** it does it.

### Real‑world analogy
**Driving a car.** You use a steering wheel, pedals, and a gear stick. You have no
idea how fuel injection, the differential, or the ECU work — and you don't need to.
The car exposes a *simple interface* over enormous complexity.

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
// ABSTRACTION: callers know WHAT (save/load a user), not HOW (Room? network? file?)
interface UserStorage {
    suspend fun save(user: User)
    suspend fun load(id: String): User?
}

// One HOW:
class RoomUserStorage(private val dao: UserDao) : UserStorage {
    override suspend fun save(user: User) = dao.upsert(user.toEntity())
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
10. ✅ **`WorkManager`** — abstracts `JobScheduler` vs `AlarmManager` per API level.

### 📚 Learn more
- Kotlin interfaces: <https://kotlinlang.org/docs/interfaces.html>
- Abstract classes: <https://kotlinlang.org/docs/classes.html#abstract-classes>

---

## 3. Inheritance

### In one line
A class can **reuse and extend** another class's code — an **"is‑a"** relationship.

### Real‑world analogy
**A dog is an animal.** Every animal breathes and eats; a dog adds barking and
fetching. The dog doesn't re‑define breathing — it **inherits** it.

### UML

```mermaid
classDiagram
    class Animal {
        #name String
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

### Kotlin example

⚠️ **Kotlin classes are `final` by default** — you must mark them `open` to allow
inheritance. (Java is the opposite: open unless `final`.)

```kotlin
open class Animal(val name: String) {          // `open` = can be subclassed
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
3. ✅ **Custom views** — `class CircleView : View(context)`, overriding `onDraw`,
   `onMeasure`.
4. ✅ **`class MyApp : Application()`** — override `onCreate` for app‑wide setup.
5. ✅ **`RecyclerView.ViewHolder` subclasses** — `class UserVH : ViewHolder(itemView)`.
6. ✅ **`class MyVM : ViewModel()`**, `class MyWorker : CoroutineWorker(...)`.
7. ✅ **`AppCompatTextView` → `TextView` → `View`** — the widget hierarchy.
8. ✅ **`ViewGroup : View`** — a container *is a* view (also Composite).
9. ✅ **`RuntimeException : Exception : Throwable`** — the exception hierarchy.
10. ⚠️ **Modern trend:** Jetpack Compose largely **replaces view inheritance with
    composition** (functions calling functions) — a deliberate move away from deep
    class trees.

### 📚 Learn more
- Kotlin inheritance: <https://kotlinlang.org/docs/inheritance.html>

---

## 4. Polymorphism

### In one line
**"Many forms"** — the same call does different things depending on the actual object
behind it.

### Real‑world analogy
A **universal remote's "power" button.** Point it at a TV, it turns on the TV; at a
stereo, the stereo. **One button (interface), many behaviours (implementations).**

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

### 📚 Learn more
- Kotlin polymorphism / overriding: <https://kotlinlang.org/docs/inheritance.html#overriding-methods>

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

### 📚 Learn more
- Kotlin delegation: <https://kotlinlang.org/docs/delegation.html>
- See [Strategy](05-behavioral-patterns.md#strategy) and [Decorator](04-structural-patterns.md#decorator).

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
   ViewModel and **cancelled in `onCleared()`**. Textbook composition.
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
  `Context`, `Animator`, `ViewModel` (open class).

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

data class Circle(val r: Double) : Shape {        // value object
    override val area get() = Math.PI * r * r     // polymorphism
}

data class Rect(val w: Double, val h: Double) : Shape {
    override val area get() = w * h
}

fun describe(s: Shape) = when (s) {               // exhaustive — no `else` needed
    is Circle -> "Circle area ${s.area}"
    is Rect   -> "Rect area ${s.area}"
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

➡️ Next: **[02 · SOLID Principles](02-solid-principles.md)** — five rules that turn
these concepts into maintainable code.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [00 · Introduction](00-introduction.md) | [README](README.md) | [02 · SOLID Principles](02-solid-principles.md) |
