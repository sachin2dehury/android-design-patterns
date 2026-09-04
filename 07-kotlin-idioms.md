# 07 · Kotlin Idioms & Modern Pattern Shortcuts

> Kotlin has language features that **replace or dramatically shrink** many classic
> patterns. A senior Kotlin dev often reaches for these *instead of* writing a full
> GoF pattern. This chapter shows the idiom, the pattern it replaces, and when to
> use it.

**In this chapter:**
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

## object and companion object

Kotlin builds the Singleton into the language. No double‑checked locking needed —
the compiler guarantees a single, thread‑safe instance, created on first access via
JVM class‑initialisation. *(That's "lazy" in the sense of deferred, but it is not the
same machinery as `by lazy`: the whole object initialises at once the first time it's
touched.)*

```kotlin
// Singleton — one instance, thread-safe, lazy. That's it.
object Analytics {
    fun track(event: String) { /* … */ }
}
Analytics.track("open")

// companion object → factory methods + "static"-like members
class User private constructor(val name: String) {
    companion object {
        fun create(name: String): User = User(name.trim())   // factory
        const val MAX_NAME = 50
    }
}
val u = User.create("  Sam ")
```

> **Replaces:** Singleton, Simple/static Factory.
> ⚠️ Don't store a `Context`/`Activity` in a top‑level `object` — it lives for the
> whole process and **leaks**. Use `applicationContext` or DI‑scoped singletons.

📚 <https://kotlinlang.org/docs/object-declarations.html>

---

## Class delegation with by

`by` auto‑forwards every interface method to a wrapped object. You override only
what you want to change — the compiler writes the boilerplate delegation for you.

```kotlin
interface Repository { fun load(): String; fun save(v: String) }

class RealRepository : Repository {
    override fun load() = "data"
    override fun save(v: String) { /* … */ }
}

// Decorator via delegation: adds logging, forwards the rest automatically.
class LoggingRepository(private val delegate: Repository) : Repository by delegate {
    override fun load(): String {
        Log.d("Repo", "load()")
        return delegate.load()          // only override what changes
    }
    // save() is auto-delegated — no code needed.
}
```

> **Replaces:** Decorator, Proxy, and the "wrapper" boilerplate. This is one of
> Kotlin's most underused superpowers.
>
> ⚠️ **The delegate can't see your overrides.** If `RealRepository.load()` internally
> called `save()`, that call resolves **inside `RealRepository`** — it does *not*
> dispatch to `LoggingRepository.save()`. Delegation has no "open recursion": your
> overrides are visible only to *callers* of the outer class. Also note `by` works
> for **interfaces only** — you cannot delegate to a superclass.

📚 <https://kotlinlang.org/docs/delegation.html>

---

## Delegated properties: lazy and observable

The `by` keyword also works on **properties**, delegating get/set to a helper. The
standard library ships several that replace hand‑written patterns.

```kotlin
class Screen {
    // Virtual Proxy / lazy init — created on first access, thread-safe by default.
    val heavy: Engine by lazy { Engine() }

    // Observer on a single property — fires on every change.
    var name: String by Delegates.observable("") { _, old, new ->
        println("name: $old -> $new")
    }

    // Read from a map / SharedPreferences / bundle via delegation.
    // var token: String by preferences
}
```

Common built‑ins:
| Delegate | Replaces | Use for |
|----------|----------|---------|
| `by lazy { }` | Virtual Proxy / lazy Singleton | expensive one‑time init |
| `Delegates.observable` | Observer (single field) | react to a property change |
| `Delegates.vetoable` | guarded setter | reject invalid values |
| `by viewModels()` | Factory + lifecycle | get a Jetpack `ViewModel` |
| `remember { ... }` / `var x by remember { mutableStateOf(...) }` (Compose) | Memoization | keep state across recomposition |

> ⚠️ `by lazy` defaults to `LazyThreadSafetyMode.SYNCHRONIZED`. Use
> `lazy(LazyThreadSafetyMode.NONE) { }` only when access is single‑threaded.

📚 <https://kotlinlang.org/docs/delegated-properties.html>

---

## Higher-order functions

A function that takes or returns a function replaces a whole `interface` +
implementing classes. **A lambda is a one‑method strategy or command.**

```kotlin
// Strategy as a parameter — no interface, no classes:
fun processList(items: List<Int>, transform: (Int) -> Int): List<Int> =
    items.map(transform)

processList(listOf(1, 2, 3)) { it * 2 }        // double strategy
processList(listOf(1, 2, 3)) { it * it }       // square strategy

// Command as a lambda you store and run later:
val undoStack = ArrayDeque<() -> Unit>()
fun delete(item: Item) {
    item.hide()
    undoStack.addLast { item.show() }          // the "undo command"
}
undoStack.removeLastOrNull()?.invoke()         // run it
```

> **Replaces:** Strategy, Command, Template Method (via function params), simple
> Observer callbacks. If a "pattern" has one method, a lambda usually wins.

📚 <https://kotlinlang.org/docs/lambdas.html>

---

## Sealed classes

A `sealed` hierarchy is a closed set of types the compiler knows exhaustively. With
`when`, you get **exhaustiveness checking** — add a subtype and every `when` that
forgets it fails to compile.

> 📍 **Where subtypes may live:** since **Kotlin 1.5**, direct subclasses of a sealed
> class or interface can be in **any file in the same package and compilation
> module** — the old "same file" rule is gone. Across modules the hierarchy is still
> closed, which is what makes exhaustiveness safe.

```kotlin
// UI state (State pattern) — one of a fixed set:
sealed interface UiState {
    data object Loading : UiState
    data class Success(val data: List<Item>) : UiState
    data class Error(val message: String) : UiState
}

@Composable
fun render(state: UiState) = when (state) {     // exhaustive — no `else`
    UiState.Loading      -> Spinner()
    is UiState.Success   -> List(state.data)
    is UiState.Error     -> Message(state.message)
}

// Type-safe result (replaces exceptions/null for expected failures):
sealed interface Result<out T> {
    data class Ok<T>(val value: T) : Result<T>
    data class Err(val cause: Throwable) : Result<Nothing>
}
```

> **Replaces:** State, Visitor (via exhaustive `when`), the "Either/Result" pattern,
> and many enum‑plus‑switch designs. This is *the* idiomatic way to model UI state
> in MVVM/MVI.

📚 <https://kotlinlang.org/docs/sealed-classes.html>

---

## Scope functions and DSL builders

`apply`, `also`, `let`, `run`, `with` configure objects fluently. Combined with a
**lambda with receiver**, they create type‑safe builders (DSLs) without a Builder
class.

```kotlin
// `apply` returns the receiver → instant fluent "builder":
val paint = Paint().apply {
    color = Color.RED
    isAntiAlias = true
    strokeWidth = 4f
}

// Type-safe builder DSL (how Compose, Gradle KTS, buildString read):
fun buildString(block: StringBuilder.() -> Unit): String =
    StringBuilder().apply(block).toString()

val msg = buildString {
    append("Hello")
    append(", ")
    append("world")
}
```

Which scope function?
| Function | Receiver | Returns | Typical use |
|----------|----------|---------|-------------|
| `apply` | `this` | the object | configure & return it (builder) |
| `also` | `it` | the object | side‑effects (logging) |
| `let` | `it` | lambda result | null‑checks, transform |
| `run` | `this` | lambda result | compute from an object |
| `with` | `this` | lambda result | group calls on one object |

> **Replaces:** Builder (for most cases — with named/default args), fluent config.
>
> 💡 **Writing your own nested DSL? Use `@DslMarker`.** Annotate the receiver classes
> with a `@DslMarker` annotation and the compiler stops an inner block from silently
> calling the *outer* builder's methods — the mistake that makes hand‑rolled DSLs
> mysteriously misbehave. Compose's and Gradle's DSLs rely on this.

📚 Scope functions: <https://kotlinlang.org/docs/scope-functions.html> ·
Type‑safe builders: <https://kotlinlang.org/docs/type-safe-builders.html>

---

## Data classes

`data class` auto‑generates `equals`, `hashCode`, `toString`, and `copy()`. `copy()`
**is** the Prototype pattern; immutable data classes are the value objects behind
MVI state.

```kotlin
data class Filter(val query: String = "", val page: Int = 1, val sort: Sort = Sort.NEW)

val base = Filter()
val nextPage = base.copy(page = 2)              // Prototype: clone + tweak
val searched = base.copy(query = "kotlin")      // no mutation, no builder
```

> **Replaces:** Prototype (`copy()`), Builder (with default args), manual value
> objects. Immutable `data class` + `copy()` is the foundation of predictable state.
>
> ⚠️ **`copy()` is a *shallow* copy** — it duplicates references, not the objects
> behind them. If `Filter` held a `val tags: MutableList<String>`, `base` and
> `nextPage` would share the **same list**. Keep nested types immutable (`List`, not
> `MutableList`) or copy them yourself.
>
> ⚠️ Also note `equals`/`hashCode`/`copy`/`componentN` are generated from the
> **primary‑constructor properties only** — a property declared in the body is
> ignored by all of them.

📚 <https://kotlinlang.org/docs/data-classes.html>

---

## Extension functions

Add behavior to a type you don't own, without subclassing or wrapping — a lightweight
alternative to Decorator/Adapter for *stateless* additions.

```kotlin
// "Decorate" View with new behavior — no subclass, no wrapper object:
fun View.fadeIn(duration: Long = 300) {
    alpha = 0f
    isVisible = true
    animate().alpha(1f).setDuration(duration).start()
}

myButton.fadeIn()

// Adapter-ish conversion helpers:
fun UserDto.toDomain() = User(id, name.trim())
```

> **Replaces:** *stateless* Decorator/Adapter helpers, utility classes. (You can't
> add real per‑instance state — for that, use delegation or a wrapper.)
>
> ⚠️ **Extensions are resolved statically.** Which function runs is decided by the
> variable's **declared type**, not the object's runtime type — so extensions never
> participate in polymorphism and can never be overridden:
> ```kotlin
> open class A ; class B : A()
> fun A.name() = "A"
> fun B.name() = "B"
> val x: A = B()
> x.name()      // "A" — the declared type wins, not the runtime type
> ```
> If you need behaviour that varies by runtime type, use a real member or interface.

📚 <https://kotlinlang.org/docs/extensions.html>

---

## Idiom to pattern cheat table

| You reach for… (Kotlin) | …instead of writing (GoF/pattern) |
|-------------------------|-----------------------------------|
| `object Foo` | Singleton |
| `companion object { fun create() }` | Simple / static factory |
| `class B(a: A) : A by a` | Decorator, Proxy (wrapper) |
| `by lazy { }` | Virtual Proxy, lazy Singleton |
| `Delegates.observable` | Observer (single property) |
| `(T) -> R` lambda param | Strategy, Template step, Command |
| `sealed interface` + `when` | State, Visitor, Result/Either |
| `apply { }` / DSL builder | Builder |
| named + default args | Builder (telescoping constructor fix) |
| `data class` + `copy()` | Prototype, value object, MVI state |
| extension function | Decorator/Adapter (stateless) |
| `StateFlow` / `Flow` | Observer / reactive streams |

### The meta‑lesson
Patterns are **language‑independent solutions**, but **more expressive languages need
less ceremony** to express them. In Kotlin:
- One‑method interfaces → **lambdas**.
- Wrapper boilerplate → **`by` delegation**.
- Closed type hierarchies + switch → **`sealed` + `when`**.
- Cloning & immutability → **`data class` + `copy()`**.

Learn the *intent* of each pattern (Chapters 03–06), then use the **lightest** tool
that expresses it. Don't write a 5‑class Strategy when a lambda will do — but *do*
recognise that the lambda **is** the Strategy pattern.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [06 · Architectural](06-architectural-patterns.md) | [README](README.md) | [08 · Cheatsheet](08-cheatsheet.md) |
