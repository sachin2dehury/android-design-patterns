# 07 · Kotlin Idioms & Modern Pattern Shortcuts

> **Classic GoF patterns are not universal laws of nature — many of them are workarounds for language features that 1994 C++, Smalltalk, and Java did not have.**
> When a language lacks first-class functions, default arguments, closed algebraic types, and compiler-generated forwarding, engineers invent 30-line structural ceremonies (`Strategy` interfaces, `Builder` classes, `Visitor` double-dispatch, manual `Decorator` wrappers) to express simple ideas. Kotlin turns that boilerplate into **1-line compiler-enforced idioms** — while implementing the exact same runtime design and mental model under the hood.

**In this chapter:**
[Jargon Translator](#plain-english-jargon-translator) ·
[object / companion](#object-and-companion-object) ·
[Class delegation `by`](#class-delegation-with-by) ·
[Delegated properties](#delegated-properties-lazy-and-observable) ·
[Higher‑order functions](#higher-order-functions) ·
[Sealed classes](#sealed-classes) ·
[Scope functions & DSLs](#scope-functions-and-dsl-builders) ·
[Data classes](#data-classes) ·
[Extension functions](#extension-functions) ·
[Cheat table](#idiom-to-pattern-cheat-table)

---

## Plain-English Jargon Translator

Before reading the idioms below, pin down these eight terms — confusing them is the source of most Kotlin pattern bugs:

| Term | Plain-English meaning | Why the distinction matters |
|---|---|---|
| **Receiver (`this`)** | The object you are standing *inside* when a block runs; you call its methods directly (`append("Hi")`) without a prefix. | Used by `apply`, `run`, `with`, and DSL builders (`StringBuilder.() -> Unit`). |
| **Lambda argument (`it`)** | The object passed *into* a 1-parameter lambda from the outside; you refer to it explicitly (`it.length`). | Used by `let`, `also`, `.map { it * 2 }`, and `.filter { it.isValid }`. |
| **Delegation (`by`)** | Handing over an interface's methods (or a property's `get`/`set`) to a helper object so the compiler writes the forwarding code. | Eliminates manual wrapper classes for **Decorator**, **Proxy**, and **lazy/observable state**. |
| **Exhaustive `when`** | A compiler check proving every possible subtype of a `sealed` hierarchy or `enum` is handled — no catch-all `else` needed. | Adding a new state fails compilation at every unhandled call site instead of failing silently at runtime. |
| **Reified type (`reified T`)** | An `inline` function superpower that preserves the actual type `T` at runtime instead of erasing it like normal JVM generics. | Lets you write `inline fun <reified T : Activity> Context.startActivity() = startActivity(Intent(this, T::class.java))` and call `startActivity<DetailActivity>()` without passing `DetailActivity::class.java`. |
| **Shallow copy vs. Deep copy** | **Shallow copy** duplicates only the outer object and copies references to inner objects; **deep copy** clones the inner objects too. | `data class.copy()` is **shallow** — if a property holds a `MutableList`, both copies point to the exact same list in memory. |
| **Static dispatch** | The compiler picks which function to call at **compile time** based on the variable's declared type (`val shape: Shape`). | **Extension functions** use static dispatch — they cannot be overridden polymorphically like virtual member functions. |
| **Dynamic dispatch** | The JVM picks which overridden method to run at **runtime** based on the actual object instance (`Circle` vs. `Square`). | Normal `open`/`override` interface and class methods use dynamic (`invokevirtual`/`invokeinterface`) dispatch. |

> 🧠 **Reframe:** Don't memorize "Kotlin deleted the Strategy pattern." Instead, recognize that **a lambda `(T) -> R` *is* the Strategy pattern**, **`by` *is* the Decorator/Proxy wrapper**, and **`sealed interface` *is* the State pattern** — with the compiler writing the ceremony for you.

---

## object and companion object

Kotlin builds the **Singleton** and **Static Factory** directly into the language. You never write double-checked locking by hand — the compiler guarantees a single, thread-safe instance initialized on first access via the JVM class loader.

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
// fragment
// 🔴 Classic Java-style ceremony in Kotlin: manual volatile + synchronized lock
class ManualAnalytics private constructor() {
    companion object {
        @Volatile private var instance: ManualAnalytics? = null
        fun getInstance(): ManualAnalytics =
            instance ?: synchronized(this) {
                instance ?: ManualAnalytics().also { instance = it }
            }
    }
}
```

```kotlin
// 🟢 Idiomatic Kotlin: 1-keyword Singleton + Factory companion
object Analytics {
    fun track(eventName: String) { /* ... */ }
}
Analytics.track("screen_open")

// companion object → factory methods + constants + private constructor guard
class User private constructor(val name: String) {
    companion object {
        const val MAX_NAME_LENGTH = 50
        fun create(rawName: String): User {
            val cleanName = rawName.trim().take(MAX_NAME_LENGTH)
            return User(cleanName)
        }
    }
}
val currentUser = User.create("  Sam ")
```

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
- **`object Analytics`** compiles to a `public final class Analytics` with a `private` constructor and a `public static final Analytics INSTANCE = new Analytics();` initialized inside the class's `<clinit>` static initializer block.
- The JVM specification guarantees that `<clinit>` runs **at most once**, under an internal class-initialization lock, the first time any thread references `Analytics.INSTANCE`. *(That makes it lazy at the class level, though distinct from per-property `by lazy`.)*
- **`companion object`** compiles to a static nested singleton (`User$Companion`) held in a `public static final User.Companion Companion` field on `User`. Adding `@JvmStatic` generates a true static forwarding method on `User` for Java callers.

> **Replaces:** [Singleton](03-creational-patterns.md#singleton), [Simple/Static Factory](03-creational-patterns.md#simple-static-factory).
> ⚠️ **The Android leak trap:** Never store an `Activity`, `Fragment`, or `View` reference inside a top-level `object`. An `object` lives for the entire OS process lifetime; holding a UI context pins the destroyed `Activity` and its entire View hierarchy in RAM. Pass `context.applicationContext` or use a Hilt lifecycle scope (`@ActivityScoped`, `@ViewModelScoped`).

📚 <https://kotlinlang.org/docs/object-declarations.html>

---

## Class delegation with by

The `by` keyword on a class header instructs the compiler to **auto-forward every method of an interface** to a wrapped inner object. You override only the methods you want to intercept — the compiler writes the remaining forwarding methods for you.

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
interface Repository {
    fun load(): String
    fun save(payload: String)
    fun clearCache()
}

class RealRepository : Repository {
    override fun load(): String {
        save("audit_read")          // internal self-call on `this`
        return "cached_data"
    }
    override fun save(payload: String) { /* write to disk */ }
    override fun clearCache() { /* wipe disk */ }
}

// 🔴 Classic Decorator ceremony: manually forward every untouched method
class ManualLoggingRepository(private val delegate: Repository) : Repository {
    override fun load(): String = delegate.load()               // pure boilerplate
    override fun save(payload: String) {
        println("Repo: save($payload)")
        delegate.save(payload)
    }
    override fun clearCache() = delegate.clearCache()           // pure boilerplate
}

// 🟢 Kotlin Idiom: `by delegate` auto-generates load() and clearCache()
class LoggingRepository(private val delegate: Repository) : Repository by delegate {
    override fun save(payload: String) {
        println("Repo: save($payload)")
        delegate.save(payload)          // override ONLY what changes
    }
}
```

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
At compile time, `class LoggingRepository(private val delegate: Repository) : Repository by delegate` stores `delegate` as a private `final` field and emits synthetic forwarding methods (`public String load() { return this.delegate.load(); }`) for every interface member you did not explicitly override. There is **zero reflection** and **zero runtime proxy overhead** (`java.lang.reflect.Proxy` is not used).

### 🔍 Step-by-Step Trace: Why Self-Calls Inside the Delegate Bypass Your Wrapper

> ⚠️ **The Broken Self-Call Trap (No Open Recursion):** If a method inside `RealRepository` calls *another* method on `this`, that internal call stays inside `RealRepository` — it **never** routes back out through `LoggingRepository`.

Using the `RealRepository` and `LoggingRepository` classes directly above (where `RealRepository.load()` calls `save("audit_read")` internally, and `LoggingRepository` overrides `save(payload: String)` while leaving `load()` auto-forwarded):

| Step | Caller & Call Site | Value of `this` at Runtime | Method Actually Executed | Why This Happens |
|---:|---|---|---|---|
| 1 | `val repo = LoggingRepository(RealRepository())` | — | Constructor stores `delegate = RealRepository` | Two distinct objects exist on the heap: outer `LoggingRepository` (`@101`) and inner `RealRepository` (`@202`). |
| 2 | Caller runs `repo.load()` | `this = LoggingRepository (@101)` | `LoggingRepository.load()` (auto-forwarded to `delegate.load()`) | External call enters through the outer wrapper (`@101`). |
| 3 | `delegate.load()` runs inside `RealRepository` | `this = RealRepository (@202)` | `RealRepository.load()` | Execution is now inside `@202`; `@202` has no pointer back to `@101`. |
| 4 | `RealRepository.load()` calls `this.save("audit_read")` | `this = RealRepository (@202)` | **`RealRepository.save()`** ❌ *(skips `LoggingRepository.save()`!)* | `this` is `@202`, not `@101` — the outer `save()` override is completely bypassed. |

> **Rule of thumb:** `by` works on **interfaces only** (you cannot delegate to an `open class`), and your overrides are visible only to **external callers** of the wrapper, never to internal self-calls inside the delegate.

📚 <https://kotlinlang.org/docs/delegation.html>

---

## Delegated properties: lazy and observable

The `by` keyword also works on **individual properties**, routing their `get()` and `set()` calls through a delegate object (`getValue` / `setValue` operator functions). The standard library ships property delegates that replace entire hand-written patterns.

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
// fragment
// 🔴 Classic Java-style lazy field + manual listener notification
class LegacyScreen {
    private var engine: HeavyEngine? = null
    fun getEngine(): HeavyEngine {
        if (engine == null) engine = HeavyEngine()
        return engine!!
    }

    var searchQuery: String = ""
        set(value) {
            val previous = field
            field = value
            onQueryChanged(previous, value)
        }
}
```

```kotlin
import kotlin.properties.Delegates

// 🟢 Kotlin Idiom: property delegates express intent in one line
class ModernScreen {
    // Virtual Proxy / lazy init — allocated on first read, thread-safe by default
    val heavyEngine: HeavyEngine by lazy { HeavyEngine() }

    // Single-property Observer — fires on every assignment
    var searchQuery: String by Delegates.observable("") { _, oldQuery, newQuery ->
        println("Query changed: '$oldQuery' -> '$newQuery'")
    }

    // Guarded setter — rejects invalid writes before mutating state
    var age: Int by Delegates.vetoable(0) { _, _, proposedAge ->
        proposedAge >= 0
    }
}
```

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
For `val heavyEngine: HeavyEngine by lazy { HeavyEngine() }`, the compiler generates a hidden field `private final Lazy heavyEngine$delegate = LazyKt.lazy(...)` and rewrites `getHeavyEngine()` to call `heavyEngine$delegate.getValue(this, $$delegatedProperties[0])`.
- By default, `lazy` uses **`LazyThreadSafetyMode.SYNCHRONIZED`**, which wraps initialization in a double-checked locking `synchronized` block and nulls out the initializer lambda once complete so captured variables can be garbage-collected.
- On the Android Main thread (where access is strictly single-threaded), `lazy(LazyThreadSafetyMode.NONE) { ... }` skips lock acquisition overhead entirely.

| Built-in Delegate | Pattern It Replaces | Typical Android Use Case |
|---|---|---|
| `by lazy { }` | [Proxy (Virtual)](04-structural-patterns.md#proxy) / lazy Singleton | Deferring expensive regex, database, or heavy SDK initialization until first use |
| `Delegates.observable` | [Observer](05-behavioral-patterns.md#observer) (single field) | Triggering a UI redraw or analytics log when a property changes |
| `Delegates.vetoable` | Guarded setter / validation proxy | Rejecting out-of-range configuration values |
| `by viewModels()` | [Factory](03-creational-patterns.md#factory-method) + lifecycle cache | Scoping a Jetpack `ViewModel` to an `Activity` or `Fragment` |
| `var count by remember { mutableStateOf(0) }` | Memoization + [Observer](05-behavioral-patterns.md#observer) | Retaining reactive state across Jetpack Compose recompositions |

📚 <https://kotlinlang.org/docs/delegated-properties.html>

---

## Higher-order functions

Because functions are first-class values in Kotlin, a function that accepts or returns another function `(T) -> R` replaces an entire single-method `interface` plus all its concrete implementation classes. **A lambda is a one-method Strategy, Command, or Observer callback.**

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
// 🔴 Classic GoF Strategy ceremony: interface + concrete class per algorithm
interface PriceStrategy {
    fun calculate(baseCents: Int): Int
}
class RegularPriceStrategy : PriceStrategy {
    override fun calculate(baseCents: Int): Int = baseCents
}
class BlackFridayPriceStrategy : PriceStrategy {
    override fun calculate(baseCents: Int): Int = (baseCents * 70) / 100
}

// 🟢 Kotlin Idiom: pass the algorithm directly as a function parameter
fun checkout(itemsCents: List<Int>, pricingStrategy: (Int) -> Int): Int =
    itemsCents.sumOf(pricingStrategy)

val regularTotal = checkout(listOf(1000, 2000)) { price -> price }
val saleTotal    = checkout(listOf(1000, 2000)) { price -> (price * 70) / 100 }

// 🟢 Command pattern as a queue of lambdas with undo support:
val undoStack = ArrayDeque<() -> Unit>()
fun deleteItem(item: TodoItem) {
    item.markHidden()
    undoStack.addLast { item.markVisible() }   // captures `item` in a closure
}
undoStack.removeLastOrNull()?.invoke()         // executes the undo command
```

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
- **Non-inlined lambdas:** For non-capturing lambdas, Kotlin allocates **zero per-call objects** (compiled to a singleton `FunctionN.INSTANCE` class in Kotlin < 2.0 or `invokedynamic` + D8 desugared singleton class in Kotlin 2.0+). A lambda that **captures** external variables (like `item` in `deleteItem` above) allocates a small closure object holding those references on each call.
- **`inline` higher-order functions:** Marking `inline fun checkout(...)` copies both the function body and the lambda's bytecode directly into the call site — eliminating the `Function1` object allocation and virtual call overhead completely (how `List.map`, `filter`, and `sumOf` work in the standard library).
- **Bonus — `reified` type parameters:** Because `inline` pastes the bytecode at the call site, adding `inline fun <reified T> Gson.fromJson(json: String): T` lets the compiler embed the literal `T::class.java` token instead of losing `T` to JVM type erasure.

> **Replaces:** [Strategy](05-behavioral-patterns.md#strategy), [Command](05-behavioral-patterns.md#command), [Template Method](05-behavioral-patterns.md#template-method) (passing step hooks as parameters), and simple [Observer](05-behavioral-patterns.md#observer) listeners. When an interface has only one method and you need named type documentation, use `fun interface` (SAM conversion).

📚 <https://kotlinlang.org/docs/lambdas.html> · <https://kotlinlang.org/docs/inline-functions.html>

---

## Sealed classes

A `sealed class` or `sealed interface` defines a **closed set of subtypes** known to the compiler at compile time. Paired with `when`, it unlocks **compiler-enforced exhaustiveness** — if a teammate adds a fourth state next month, every `when` expression in the app that forgets to handle it refuses to compile.

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
// fragment
// 🔴 Loose flags / nullable soup: permits impossible states (isLoading = true AND error != null)
class LegacyUiState(
    val isLoading: Boolean = false,
    val items: List<String>? = null,
    val errorMessage: String? = null
)
```

```kotlin
// 🟢 Kotlin Idiom: mutually exclusive states + exhaustive `when`
sealed interface FeedUiState {
    data object Loading : FeedUiState
    data class Success(val articles: List<String>) : FeedUiState
    data class Error(val reason: String, val canRetry: Boolean) : FeedUiState
}

fun renderFeed(state: FeedUiState): String = when (state) { // exhaustive — NO `else` branch!
    FeedUiState.Loading    -> "Showing shimmer spinner..."
    is FeedUiState.Success -> "Loaded ${state.articles.size} articles" // smart-cast to Success
    is FeedUiState.Error   -> "Error: ${state.reason} (retry=${state.canRetry})"
}

// Type-safe Result (replaces throwing exceptions for expected domain failures):
sealed interface NetworkResult<out T> {
    data class Ok<T>(val body: T) : NetworkResult<T>
    data class HttpError(val code: Int, val message: String) : NetworkResult<Nothing>
}
```

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
- A `sealed class` compiles to an `abstract class` with a **package-private / synthetic constructor** and a Kotlin metadata list of all permitted subclasses (`PermittedSubclasses` attribute on modern classfiles).
- **`data object Loading`** (stabilized in Kotlin 1.9) compiles to a singleton (`INSTANCE`) with a clean `toString()` (`"Loading"` instead of `"Loading@4f023edb"`) and proper `equals`/`hashCode`.
- 📍 **Where subtypes may live:** Since **Kotlin 1.5**, direct subclasses of a `sealed class` or `sealed interface` may live in **any file within the same package and compilation module** — not just the same single file. Outside that module, no class can extend the hierarchy, which is why the compiler can guarantee `when` exhaustiveness.

> **Replaces:** [State](05-behavioral-patterns.md#state), [Visitor](05-behavioral-patterns.md#visitor) (via exhaustive `when` over a closed AST/hierarchy), the functional `Either`/`Result` pattern, and fragile boolean-flag state combinations in [MVVM/MVI](06-architectural-patterns.md#mvi-model-view-intent).

📚 <https://kotlinlang.org/docs/sealed-classes.html>

---

## Scope functions and DSL builders

Kotlin's five scope functions (`apply`, `also`, `let`, `run`, `with`) execute a block of code in the context of an object. Combined with **named/default arguments** and **lambdas with receiver (`T.() -> Unit`)**, they eliminate the need for hand-written `Builder` classes in pure Kotlin code.

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
// fragment
// 🔴 Classic Java-style setup: repetitive variable prefixing on every line
val legacyPaint = Paint()
legacyPaint.color = Color.RED
legacyPaint.isAntiAlias = true
legacyPaint.strokeWidth = 4f
```

```kotlin
// 🟢 1. `apply` configures an object inside `this` and returns the object itself:
val borderPaint = Paint().apply {
    color = Color.RED
    isAntiAlias = true
    strokeWidth = 4f
}

// 🟢 2. Type-safe DSL builder via lambda-with-receiver (`StringBuilder.() -> Unit`):
inline fun buildGreeting(block: StringBuilder.() -> Unit): String =
    StringBuilder().apply(block).toString()

val message = buildGreeting {
    append("Hello, ")        // `this` is the StringBuilder receiver
    append("Android!")
}
```

### Which Scope Function Should You Pick?

| Function | Inside the block, the object is… | Return value of the expression | Best used for… |
|---|---|---|---|
| **`apply`** | **`this`** (receiver) | **The object itself** | Configuring an object's properties fluently (`Paint().apply { ... }`) |
| **`also`** | **`it`** (argument) | **The object itself** | Tapping into a chain for side effects (`saveUser(user).also { log(it) }`) |
| **`let`** | **`it`** (argument) | **The lambda's result** | Null-safe transformations (`token?.let { fetchProfile(it) }`) |
| **`run`** | **`this`** (receiver) | **The lambda's result** | Grouping object configuration + computing a final result |
| **`with`** | **`this`** (receiver) (`with(obj) { }`) | **The lambda's result** | Calling multiple methods on a non-null object (`with(canvas) { draw... }`) |

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
All five scope functions (`apply`, `also`, `let`, `run`, `with`) are declared as **`inline` functions** in the Kotlin standard library (`Standard.kt`). At compile time, the compiler splices the block directly into the surrounding method — **zero lambda objects are allocated**, and `Paint().apply { color = Color.RED }` produces the **exact same bytecode** as writing `val p = Paint(); p.color = Color.RED`.

> **Replaces:** [Builder](03-creational-patterns.md#builder) (paired with named/default constructor arguments) and fluent setter chains.
> 💡 **Writing a nested DSL? Always add `@DslMarker`.** Inside a nested DSL block (`table { tr { ... } }`), both the outer `TableBuilder` and inner `RowBuilder` are active `this` receivers. Marking both builder classes with a custom `@DslMarker` annotation prevents the inner `tr` block from accidentally calling methods on the outer `table` receiver — how Jetpack Compose, Gradle Kotlin DSL, and Ktor prevent scope leakage:
> ```kotlin
> @DslMarker annotation class HtmlDsl
> @HtmlDsl class TableBuilder { fun tr(block: RowBuilder.() -> Unit) = RowBuilder().apply(block) }
> @HtmlDsl class RowBuilder { fun td(text: String) {} }
> fun table(block: TableBuilder.() -> Unit) = TableBuilder().apply(block)
>
> table {
>     tr {
>         td("Cell")
>         // tr { }        // ❌ Compile error: can't call outer TableBuilder.tr() implicitly here!
>         this@table.tr {} // ✅ Allowed only when explicitly qualified with `this@table`
>     }
> }
> ```

📚 Scope functions: <https://kotlinlang.org/docs/scope-functions.html> ·
Type‑safe builders: <https://kotlinlang.org/docs/type-safe-builders.html>

---

## Data classes

Marking a class with `data` instructs the compiler to generate `equals()`, `hashCode()`, `toString()`, `componentN()` (destructuring), and **`copy()`** from its primary constructor properties. `copy()` **is** the [Prototype pattern](03-creational-patterns.md#prototype) built into the language, and immutable `data class` instances are the backbone of unidirectional state in Jetpack Compose and MVI.

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
// fragment
// 🔴 Classic value object + Prototype ceremony: manual Java equals/hashCode/toString/copy boilerplate
class LegacyFilter(val query: String, val page: Int) {
    fun copy(query: String = this.query, page: Int = this.page) = LegacyFilter(query, page)
    override fun equals(other: Any?): Boolean =
        other is LegacyFilter && query == other.query && page == other.page
    override fun hashCode(): Int = 31 * query.hashCode() + page
}
```

```kotlin
// 🟢 Kotlin Idiom: 1 line generates equals, hashCode, toString, destructuring, and copy()
enum class SortOrder { NEWEST, POPULAR }

data class SearchFilter(
    val query: String = "",
    val page: Int = 1,
    val sort: SortOrder = SortOrder.NEWEST,
    val tags: List<String> = emptyList()     // immutable List — safe to share across copies!
)

val initialFilter  = SearchFilter()
val pageTwoFilter  = initialFilter.copy(page = 2)             // Prototype: clone + tweak
val kotlinSearch   = pageTwoFilter.copy(query = "coroutines") // original instances never mutate
val (queryText, currentPage) = kotlinSearch                   // destructuring via component1/2
```

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
- The compiler generates `public final SearchFilter copy(String query, int page, SortOrder sort, List<String> tags)` plus synthetic `copy$default(...)` bitmask bridge methods to support default arguments when cloning.
- ⚠️ **Primary-constructor rule:** Only properties declared inside the **primary constructor parentheses `(...)`** participate in `equals()`, `hashCode()`, `toString()`, and `copy()`. A property declared inside the class body `{ var cachedHash: Int = 0 }` is completely ignored when comparing or copying instances.

### 🔍 Step-by-Step Trace: The Shallow-Copy Reference Trap

Because `copy()` performs a **shallow copy**, placing a `MutableList` inside a `data class` silently links the original and the clone to the **exact same list on the heap**:

```kotlin
// fragment
// 🔴 BUGGY: MutableList inside a data class shares the underlying list across copies
data class BuggyCart(val userId: String, val items: MutableList<String>)

// 🟢 SAFE: Read-only List inside a data class forces a new list on update
data class SafeCart(val userId: String, val items: List<String>)
```

| Step | Code Executed | Original Cart `items` Heap Address & Contents | Cloned Cart `items` Heap Address & Contents | Why This Happens (and How It Breaks State Diffing) |
|---:|---|---|---|---|
| 1 | `val cartA = BuggyCart("u1", mutableListOf("Book"))` | `@7a0` → `["Book"]` | — | `cartA.items` points to `ArrayList` at heap address `@7a0`. |
| 2 | `val cartB = cartA.copy()` | `@7a0` → `["Book"]` | **`@7a0`** → `["Book"]` | `copy()` is shallow — `cartB.items` also points to `@7a0` (`["Book"]`)! |
| 3 | `cartB.items.add("Laptop")` | **`@7a0` → `["Book", "Laptop"]`** 💥 | **`@7a0` → `["Book", "Laptop"]`** 💥 | Mutates the shared list `@7a0` to `["Book", "Laptop"]` in **both** `cartA` and `cartB`! And if `stateFlow.value` held `cartA` and you assign `stateFlow.value = cartB`, `cartA == cartB` evaluates `["Book", "Laptop"] == ["Book", "Laptop"]` → `true`, so **`StateFlow` drops the update and Compose never recomposes!** |
| 4 | **🟢 Fix (`SafeCart`):** `val initialCart = SafeCart("u1", listOf("Book"))` then `val updatedCart = initialCart.copy(items = initialCart.items + "Laptop")` | `@7a0` → `["Book"]` | **`@9c4`** → `["Book", "Laptop"]` | `+ "Laptop"` creates a new list `@9c4`, leaving `initialCart.items` untouched (`["Book"] != ["Book", "Laptop"]`) so `StateFlow` emits properly. |

📚 <https://kotlinlang.org/docs/data-classes.html>

---

## Extension functions

Extension functions let you attach new behavior to a class you do not own (`View`, `String`, `Context`, or a third-party SDK model) **without subclassing it or wrapping it in a Decorator**. They replace *stateless* Decorator utilities, `*Utils` static helper classes, and [Adapter/Mapper](06-architectural-patterns.md#mapper-data-mapper) conversion functions.

### 🔴 Classic Ceremony vs. 🟢 Kotlin Idiom

```kotlin
// fragment
// 🔴 Classic Java utility class ceremony: awkward outside-in call syntax
object ViewUtils {
    fun fadeIn(targetView: View, durationMs: Long) {
        targetView.alpha = 0f
        targetView.visibility = View.VISIBLE
        targetView.animate().alpha(1f).setDuration(durationMs).start()
    }
}
// Call site: ViewUtils.fadeIn(submitButton, 300L)
```

```kotlin
// 🟢 Kotlin Idiom: extension function reads like a native method on View
fun View.fadeIn(durationMs: Long = 300L) {
    alpha = 0f                                 // `this` is the View receiver
    visibility = View.VISIBLE
    animate().alpha(1f).setDuration(durationMs).start()
}
// Call site: submitButton.fadeIn()

// 🟢 Stateless Adapter / Mapper conversion between layer models:
fun UserNetworkDto.toDomainUser(): User =
    User.create(rawName = fullName.orEmpty())
```

### ⚙️ Under-the-Hood Mechanism / Bytecode Reality
An extension function does **not** modify the target class's bytecode or insert methods into `android.view.View`. Instead, `fun View.fadeIn(durationMs: Long)` compiles to a **static method** in a file-level class (`public static final void fadeIn(View $this$fadeIn, long durationMs)`), passing the receiver object as the first hidden parameter (`$this$fadeIn`). Assuming the file is named `ViewExtensions.kt`, the compiler generates `ViewExtensionsKt.fadeIn(submitButton, 300L)`.

Because extensions compile to static methods:
1. **They cannot hold per-instance state** (no backing fields — if you need extra state per instance, use a real wrapper/Decorator class).
2. **They cannot access `private` or `protected` members** of the receiver class.
3. **They are resolved statically at compile time**, never dynamically at runtime.

### 🔍 Step-by-Step Trace: Static Dispatch vs. Dynamic Dispatch

```kotlin
open class Shape {
    open fun memberLabel(): String = "Shape (member)"
}
class Circle : Shape() {
    override fun memberLabel(): String = "Circle (member)"
}

fun Shape.extensionLabel(): String = "Shape (extension)"
fun Circle.extensionLabel(): String = "Circle (extension)"

val shape: Shape = Circle()   // declared type = Shape, runtime instance = Circle
```

| Call Expression | Declared Type of `shape` | Runtime Instance in Memory | Bytecode Instruction Emitted | Output Returned | Why This Happens |
|---|---|---|---|---|---|
| `shape.memberLabel()` | `Shape` | `Circle` | `invokevirtual Shape.memberLabel()` | **`"Circle (member)"`** | **Dynamic dispatch:** JVM checks the runtime vtable of `Circle`. |
| `shape.extensionLabel()` | `Shape` | `Circle` | `invokestatic ShapesKt.extensionLabel(Shape)` | **`"Shape (extension)"`** ⚠️ | **Static dispatch:** Compiler binds the overload using the **declared type (`Shape`)** at compile time. |

> **Rule of thumb:** If you need polymorphic behavior that changes based on the runtime subtype, write a real interface/class member method (`open`/`override`) or an exhaustive `when` on a `sealed interface` — never rely on overloaded extension functions.

📚 <https://kotlinlang.org/docs/extensions.html>

---

## Idiom to pattern cheat table

| You reach for… (Kotlin) | …instead of writing (GoF/pattern) | Bytecode / Runtime Mechanism |
|-------------------------|-----------------------------------|------------------------------|
| `object Analytics` | [Singleton](03-creational-patterns.md#singleton) | Final class + `static final INSTANCE` initialized in `<clinit>` |
| `companion object { fun create() }` | [Simple / Static Factory](03-creational-patterns.md#simple-static-factory) | Static nested `Companion` singleton + private host constructor |
| `class Wrapper(d: Api) : Api by d` | [Decorator](04-structural-patterns.md#decorator), [Proxy](04-structural-patterns.md#proxy) | Compiler-generated forwarding methods to a private `delegate` field |
| `by lazy { }` | [Virtual Proxy](04-structural-patterns.md#proxy), lazy Singleton | `SynchronizedLazyImpl` double-checked locking wrapper |
| `Delegates.observable` | [Observer](05-behavioral-patterns.md#observer) (single property) | `ObservableProperty` calling `afterChange` inside generated setter |
| `(T) -> R` lambda parameter | [Strategy](05-behavioral-patterns.md#strategy), [Template Method](05-behavioral-patterns.md#template-method) step, [Command](05-behavioral-patterns.md#command) | `Function1` singleton/closure (or zero-overhead splice when `inline`) |
| `sealed interface` + `when` | [State](05-behavioral-patterns.md#state), [Visitor](05-behavioral-patterns.md#visitor), Result/Either | Module-closed type hierarchy + compile-time exhaustiveness check |
| `apply { }` / `@DslMarker` builder | [Builder](03-creational-patterns.md#builder) | Inlined receiver block (`T.() -> Unit`) with zero wrapper allocation |
| Named + default arguments | [Builder](03-creational-patterns.md#builder) (telescoping constructor fix) | Synthetic `$default` bitmask bridge constructor |
| `data class` + `copy()` | [Prototype](03-creational-patterns.md#prototype), value object, [MVI](06-architectural-patterns.md#mvi-model-view-intent) state | Generated shallow `copy()`, `equals()`, `hashCode()`, `toString()` |
| `fun Receiver.ext()` | [Decorator](04-structural-patterns.md#decorator) / [Adapter](04-structural-patterns.md#adapter) (stateless) | Static method taking receiver as first parameter (`$this$ext`) |
| `StateFlow` / `Flow` | [Observer](05-behavioral-patterns.md#observer) / reactive streams | Coroutine-suspended cold/hot asynchronous state streams |

### The meta‑lesson
Patterns are **language‑independent solutions to recurring design forces**, while **more expressive languages need far less structural ceremony** to express them. In Kotlin:
- One‑method interfaces → **lambdas (`(T) -> R`) or `fun interface`**.
- Wrapper boilerplate → **`by` interface delegation**.
- Closed type hierarchies + switch → **`sealed interface` + exhaustive `when`**.
- Cloning & immutable state transitions → **`data class` + `copy()`**.

Learn the *intent* and *trade-offs* of each pattern (Chapters 03–06), then pick the **lightest language feature** that enforces that invariant. Don't write a 5-class Strategy hierarchy when a lambda parameter will do — and when someone asks in an architecture review or interview how your code stays decoupled, point to the lambda and explain that it **is** the Strategy pattern.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [06 · Architectural](06-architectural-patterns.md) | [README](README.md) | [08 · Cheatsheet](08-cheatsheet.md) |
