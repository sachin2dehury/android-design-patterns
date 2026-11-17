# 02 · SOLID Principles

> **SOLID is not five academic rules to recite in interviews — it is the diagnostic checklist that explains why a 2,000-line God `Activity` turns every 5-minute product request into a two-day regression hunt.**
> Nobody wakes up intending to write an unmaintainable Android app; God Activities happen one innocent line at a time when networking, JSON parsing, discount math, SQLite queries, and `TextView` updates all land inside `onCreate()`. Each of the five SOLID principles names one specific structural smell and shows you exactly where to cut the tangle so your code survives two years of feature requests.
>
> **Attribution (often stated wrongly):** Robert C. Martin ("Uncle Bob") *collected
> and popularised* these five — he didn't invent them all. **Open/Closed** comes from
> **Bertrand Meyer**, **Liskov Substitution** from **Barbara Liskov**, and the
> **"SOLID" acronym** itself was coined later by **Michael Feathers**.
>
> Read them as **smell detectors**, not laws. Each one names a specific pain, and
> tells you the cure.

**In this chapter:**
[Plain-English Jargon Translator](#plain-english-jargon-translator) ·
[The 5 at a glance](#the-5-at-a-glance) ·
[S — Single Responsibility](#s--single-responsibility-principle-srp) ·
[O — Open/Closed](#o--openclosed-principle-ocp) ·
[L — Liskov Substitution](#l--liskov-substitution-principle-lsp) ·
[I — Interface Segregation](#i--interface-segregation-principle-isp) ·
[D — Dependency Inversion](#d--dependency-inversion-principle-dip) ·
[All five together](#all-five-together-one-screen-refactored) ·
[SOLID → patterns map](#solid--design-patterns-map) ·
[Criticism & balance](#criticism--balance)

---

## Plain-English Jargon Translator

SOLID discussions often use architectural words that sound intimidating until you see what they mean in everyday Android code:

| Term | Plain-English meaning | What it looks like on Android |
|---|---|---|
| **Instance vs Reference** | An **instance** is the real object in memory; a **reference** is the variable holding its address so you can call methods on it. | `private val repo: UserRepository` is a reference held by `UserViewModel` pointing to whatever `UserRepository` instance Hilt passed in. |
| **Lifecycle & Configuration change** | The birth-to-death stages of a component, and device events (like screen rotation) that destroy and recreate `Activity` instances. | Storing network calls inside `Activity.onCreate()` breaks on rotation; keeping them in `ViewModel` + `Repository` survives rotation. |
| **Contract / Interface** | A set of method signatures a type promises to support, acting as a plug socket between two layers. | `interface OrderReader { suspend fun getOrders(): List<Order> }` is a contract between UI state and data storage. |
| **Abstraction** | Representing *what* an operation does (`PricingRule.priceFor(order)`) without exposing *how* any specific rule computes it. | `OrderViewModel` calls `calcTotal(orders)` without knowing how sale discounts or tax rules work internally. |
| **Coupling & Cohesion** | **Coupling** is how glued together two classes are (want **low**); **cohesion** is how focused one class is on a single purpose (want **high**). | Splitting `ProfileActivity` into `UserApi`, `UserDao`, `CalculateDiscountUseCase`, and `ProfileViewModel` lowers coupling and raises cohesion. |
| **Boilerplate** | Repetitive ceremony code you are forced to write even when your class doesn't need it. | Implementing empty `beforeTextChanged` and `onTextChanged` methods on `TextWatcher` just to use `afterTextChanged`. |
| **Thread-safe** | Safe to access from multiple threads concurrently without race conditions or corrupted state. | Exposing `StateFlow` from a `ViewModel` while background coroutines fetch from `Repository` on `Dispatchers.IO`. |
| **Callback** | A listener interface or lambda passed to another object so it can notify you when an event occurs. | `View.OnClickListener` (1 method, segregated) vs `Animator.AnimatorListener` (4 callback methods). |
| **Precondition & Postcondition** | A **precondition** is what must be true *before* a method is called; a **postcondition** is what the method guarantees is true *after* it returns. | An `InputStream` subclass whose `read()` returns `0` instead of `-1` at end-of-stream causes caller loops (`while (read() != -1)`) to spin forever, breaking Liskov Substitution. |

> 🧠 **Reframe:** You don't apply SOLID to make diagrams look pretty. You apply SOLID so that when product asks for a new payment method, a database migration, or a redesigned screen, **you only touch the one file responsible for that change**.

---

## The 5 at a glance

| | Principle | One line | The smell it fixes |
|--|-----------|----------|--------------------|
| **S** | Single Responsibility | A class should have **one reason to change** | God classes / 2000‑line Activity |
| **O** | Open/Closed | Open for **extension**, closed for **modification** | Editing the same `when` for every new type |
| **L** | Liskov Substitution | Subtypes must be **usable as** their base type | Overrides that throw or do nothing |
| **I** | Interface Segregation | Many **small** interfaces beat one fat one | Empty method implementations |
| **D** | Dependency Inversion | Depend on **abstractions**, not concretions | `ViewModel` that `new`s up Retrofit |

```mermaid
flowchart LR
    S["S · One job per class"] --> Q[Maintainable, testable code]
    O["O · Extend, don't edit"] --> Q
    L["L · Subtypes behave"] --> Q
    I["I · Small interfaces"] --> Q
    D["D · Depend on abstractions"] --> Q
```

> **The connecting idea:** all five reduce **coupling** and raise **cohesion** — the
> two quality measures from the [OOP chapter](01-oop-concepts.md#coupling--cohesion).

> **Curiosity bridge:** Let's start with the principle that fixes the single most common anti-pattern in Android codebases: the 2,000-line God `Activity`.

---

## S — Single Responsibility Principle (SRP)

### In one line
**A class should have only one reason to change.**

### Real‑world analogy
A **newspaper article written by three departments.** If the same page must be signed
off by the sports desk, the legal team, *and* the ad department, every one of them can
force a rewrite — and they'll conflict. Give each its own page and each can change
independently. SRP is about **who can force a change**, not about size.

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** On Android, UI rendering is tied to the main thread and `Activity` rotation lifecycles, database schemas change with local migrations, backend JSON contracts evolve with server deploys, and business rules change with product experiments. When all four live in one `Activity`, a backend JSON change can break UI animations, and you cannot unit-test a 1-line discount formula without booting an Android emulator.
- **The invariant:** **Every class owns exactly one axis of change (one stakeholder/concern); changing the database schema, HTTP format, business rule, or UI layout modifies only the single class dedicated to that concern.**

### What "one reason to change" really means
Not "one method" — **one *actor* / one *concern*.** Ask: *who* would request a change
to this class? If the answer is "the design team **and** the backend team **and** the
analytics team", it has three responsibilities.

### ❌ Violation — the classic God Activity

```kotlin
class ProfileActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 1. NETWORKING — changes if the API changes
        // (On the main thread this immediately throws NetworkOnMainThreadException on API 11+;
        // and even if wrapped in a background thread here, rotating the phone destroys the
        // Activity and fires a duplicate request!)
        val json = URL("https://api.app.com/user").readText()

        // 2. PARSING — changes if the response shape changes
        val user = Gson().fromJson(json, User::class.java)

        // 3. BUSINESS RULES — changes if pricing rules change
        val discount = if (user.orders > 10) 0.2 else 0.0

        // 4. PERSISTENCE — changes if we switch DB
        openOrCreateDatabase("app", MODE_PRIVATE, null)
            .execSQL("INSERT INTO users VALUES ('${user.name}')")

        // 5. UI — changes if the design changes
        findViewById<TextView>(R.id.name).text = user.name
    }
}
```

**Five reasons to change, one class.** Untestable, unmergeable, unmaintainable.

### ✅ Fix — split by reason to change

```kotlin
// 1. Networking + parsing
class UserApi(private val retrofit: Retrofit) {
    suspend fun fetchUser(): UserDto = retrofit.create(Service::class.java).user()
}

// 2. Persistence
@Dao
interface UserDao {
    @Insert
    suspend fun save(user: UserEntity)
}

// 3. Data coordination (single source of truth)
class UserRepository(private val api: UserApi, private val dao: UserDao) {
    suspend fun refresh(): User {
        val user = api.fetchUser().toDomain()
        dao.save(user.toEntity())
        return user
    }
}

// 4. Business rules
class CalculateDiscountUseCase {
    operator fun invoke(user: User) = if (user.orders > 10) 0.2 else 0.0
}

// 5. UI state
class ProfileViewModel(
    private val repo: UserRepository,
    private val calcDiscount: CalculateDiscountUseCase,
) : ViewModel() { /* exposes StateFlow */ }

// 6. Pure rendering
class ProfileActivity : AppCompatActivity() { /* observes and renders only */ }
```

Each class now has **one** reason to change — and each is independently testable.

### ✅ When to apply / 🚫 When you're overdoing it
- ✅ A class name contains "And"/"Manager"/"Utils"; a file exceeds ~300 lines; you
  scroll to find things; merge conflicts are constant.
- 🚫 **Don't** create a class per method. Splitting a 30‑line class into six 5‑line
  classes adds navigation cost with no benefit. Group by *reason to change*, not by
  line count.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Easy to test each piece in isolation | More files/classes to navigate |
| Changes stay local (fewer regressions) | Over‑splitting fragments logic |
| Parallel teamwork, fewer conflicts | Needs judgement about "one reason" |

### 📱 In Android / libraries
1. ✅ **MVVM layering itself** — Activity renders, ViewModel holds UI logic,
   Repository handles data. Google's architecture *is* SRP applied.
2. ✅ **`ViewModel` vs `Repository` vs `DataSource`** — three distinct reasons to
   change (UI state, caching policy, one specific data origin).
3. ✅ **Use Cases** (`GetUserUseCase`) — one business action per class.
4. ✅ **`RecyclerView` collaborators** — `Adapter` (binding), `LayoutManager`
   (positioning), `ItemAnimator` (animation), `ItemDecoration` (dividers),
   `DiffUtil` (diffing). Five responsibilities, five types.
5. ✅ **Room split** — `@Entity` (schema), `@Dao` (queries), `RoomDatabase` (config).
6. ✅ **Retrofit split** — service interface (endpoints), `Converter.Factory`
   (serialisation), `Interceptor` (headers/auth), `CallAdapter` (return types).
7. ✅ **WorkManager** — `Worker` (the job), `Constraints` (when), `WorkRequest`
   (scheduling policy).
8. ✅ **Compose** — small composables, each rendering one thing; state hoisted out.
9. ✅ **Mappers** (`UserDto.toDomain()`) — conversion isolated from both layers.
10. ⚠️ **Anti‑example:** a shared `Utils.kt` with `formatDate()`, `uploadImage()`,
    `validateEmail()` — classic low cohesion, an SRP violation at file level.

### 🧩 How each Android example maps onto SRP

| Android example | The **one responsibility** | The **one reason it changes** |
|---|---|---|
| Activity / Fragment in MVVM | render state and forward user events | the **UI design** changes |
| `ViewModel` | hold and shape the state one screen needs | the **screen's behaviour** changes |
| `Repository` | decide *where* data comes from (cache vs network) | the **caching / sync policy** changes |
| `DataSource` (Room DAO, Retrofit API) | talk to exactly **one** origin | that origin's **schema or endpoint** changes |
| `GetUserUseCase` | perform one business action | the **business rule** changes |
| `RecyclerView.Adapter` | bind data into a `ViewHolder` | row **content** changes |
| `RecyclerView.LayoutManager` | position children | the **layout** changes |
| `ItemAnimator` / `ItemDecoration` | animate / decorate rows | visual polish changes |
| Room `@Entity` / `@Dao` / `RoomDatabase` | schema / queries / database config | table shape / one query / the db version |
| Retrofit `Converter.Factory` / `Interceptor` / `CallAdapter` | serialise / decorate the request / adapt the return type | data format / auth policy / async style |
| `Worker` / `Constraints` / `WorkRequest` | do the job / say *when* / say *how it's scheduled* | job logic / conditions / scheduling policy |
| `UserDto.toDomain()` mapper | translate between two layers' models | either model changes |
| ❌ `Utils.kt` | *many unrelated things* | almost **anything** — the giveaway |

**The test for any row:** say the type's job out loud in one sentence **without using
the word "and"**. If you can't, it has more than one responsibility.

### 📚 Learn more
- Android architecture (SRP in practice): <https://developer.android.com/topic/architecture>

> **Curiosity bridge:** SRP splits a God class so each piece has one job. But what happens when that single job is *"process payments"* or *"calculate shipping"* and product asks you to add a new payment method every sprint? How do you add new behavior without constantly editing and re-testing the class you just cleaned up? That brings us to the **Open/Closed Principle (OCP)**.

---

## O — Open/Closed Principle (OCP)

### In one line
Software entities should be **open for extension, but closed for modification** — add
new behaviour by adding new code, not by editing working code.

### Real‑world analogy
A **power strip.** To add a new device you plug it in — you don't rewire the strip.
The strip is *closed* (you never open the casing) yet *open* (accepts new devices).

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Every time you open an existing, production-tested class (`PaymentProcessor`, `OkHttpClient`, `RecyclerView`) to add another branch to a `when` or `if/else` chain, you risk breaking already-working branches, invalidating existing unit tests, and creating Git merge conflicts with teammates adding other variants.
- **The invariant:** **Along a known axis of variation, the orchestrating caller (`PaymentProcessor`) depends only on a stable contract (`interface PaymentMethod`); adding a new variant (`CryptoPayment`) is achieved purely by adding a new class, leaving the orchestrator's source file untouched.**

### ❌ Violation — the ever‑growing `when`

```kotlin
class PaymentProcessor {
    fun pay(method: String, amountMinor: Long) {
        when (method) {
            "card"   -> println("Card: $amountMinor")
            "upi"    -> println("UPI: $amountMinor")
            "wallet" -> println("Wallet: $amountMinor")
            // Every new method = EDIT this class = risk breaking card/upi/wallet
        }
    }
}
```

Every new payment type forces you to **modify tested code** and re‑test everything.

### ✅ Fix — extend via polymorphism

```kotlin
interface PaymentMethod {
    fun pay(amountMinor: Long)
}

class CardPayment   : PaymentMethod { override fun pay(amountMinor: Long) = println("Card: $amountMinor") }
class UpiPayment    : PaymentMethod { override fun pay(amountMinor: Long) = println("UPI: $amountMinor") }
class CryptoPayment : PaymentMethod { override fun pay(amountMinor: Long) = println("Crypto: $amountMinor") }
//   ↑ NEW type added without touching ANY existing class

class PaymentProcessor {
    fun pay(method: PaymentMethod, amountMinor: Long) = method.pay(amountMinor)  // never changes
}
```

`PaymentProcessor` no longer changes when you add a payment type — it is **closed
against that specific axis of variation** (new payment methods) while staying **open**
to extension.

> ⚠️ **Nothing is "closed forever."** OCP is always **relative to one axis of
> change**. This design is closed against *new payment methods*, but if you later need
> *refunds* or *per‑method fees*, the interface itself must change. Choose the axis
> you actually expect to vary.

### Kotlin extension functions: extend without modifying

```kotlin
// You can't edit android.view.View, but you can add functionality to it:
fun View.fadeIn(duration: Long = 300) {
    alpha = 0f; isVisible = true
    animate().alpha(1f).setDuration(duration).start()
}
```

> ⚠️ **Important limit:** extensions are **statically dispatched** — they *add* new
> functions but cannot **override** or polymorphically extend existing behaviour, and
> can't touch `private` members. Great for utility APIs; not a substitute for
> Strategy/Decorator when you need runtime behaviour changes.

> ⚠️ **Nuance:** a `sealed class` + exhaustive `when` deliberately **inverts** OCP —
> it makes adding a *type* a compile error everywhere. That's a *feature* when you
> want the compiler to force you to handle every case (UI state). Choose
> intentionally: `sealed` for a **closed, known** set; `interface` for an **open,
> extensible** set.

### ✅ When to apply / 🚫 When to avoid
- ✅ You keep editing the same `when`/`if` chain to add variants; you're building a
  library others extend; variation points are known.
- 🚫 Don't pre‑build extension points "just in case" — that's speculative generality.
  A useful discipline is the **Rule of Three**: duplicate once, tolerate it; by the
  **third** occurrence, abstract. Two data points rarely reveal the right seam.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| New features don't break old code | More interfaces/classes |
| Existing tests stay valid | Premature abstraction is costly |
| Plugin‑style architecture | Can be over‑applied |

### 📱 In Android / libraries
1. ✅ **OkHttp `Interceptor`** — add logging, auth, retries by **adding** an
   interceptor; OkHttp's core is never modified.
2. ✅ **`RecyclerView.ItemDecoration`** — add dividers/spacing without touching
   `RecyclerView` or your adapter.
3. ✅ **`RecyclerView.LayoutManager`** — write a custom one; `RecyclerView` needs no
   change.
4. ✅ **Retrofit `Converter.Factory` / `CallAdapter.Factory`** — support a new format
   or return type by registering a new factory.
5. ≈ **Kotlin extension functions** — add functionality to `View`, `String`, `Context`
   without modifying or subclassing them. *(Statically dispatched — they extend the
   API surface, not polymorphic behaviour.)*
6. ✅ **Glide/Coil `Transformation`** — add blur/crop by adding a class.
7. ✅ **Compose `Modifier` chain** — `Modifier.padding().clickable()` extends
   behaviour without editing the composable.
8. ✅ **`TimeInterpolator`** — plug in a custom animation curve.
9. ✅ **Timber `Tree`** — plant a new `Tree` to change logging destination.
10. ✅ **`WorkManager` `Worker` subclasses** / **Hilt modules** — new bindings added
    without editing the injector.

### 🧩 How each Android example maps onto OCP

| Android API | **Closed** — the code you never edit | **Open** — the extension point | How you actually extend it |
|---|---|---|---|
| OkHttp | the call's chain execution | `Interceptor` | `.addInterceptor(AuthInterceptor())` |
| `RecyclerView` | `RecyclerView` itself | `ItemDecoration` | `addItemDecoration(DividerItemDecoration(…))` |
| `RecyclerView` | its layout and scroll driving code | `LayoutManager` | write a subclass, then `setLayoutManager()` |
| Retrofit | request execution | `Converter.Factory`, `CallAdapter.Factory` | `.addConverterFactory(…)` |
| Glide / Coil | the image‑loading pipeline | `Transformation` | `.transform(BlurTransformation())` |
| Compose | the composable's own body | `Modifier` | `Modifier.padding().clickable()` |
| Animation framework | `ValueAnimator`'s frame loop | `TimeInterpolator` | `setInterpolator(MyCurve())` |
| Timber | every `Timber.d()` call site | `Tree` | `Timber.plant(CrashlyticsTree())` |
| `WorkManager` | the scheduling engine | `Worker` / `CoroutineWorker` | add a new worker class |
| Hilt | the generated component code | `@Module` + `@Provides` / `@Binds` | add a binding — the injector is never edited |
| Kotlin extension functions ≈ | `View`, `String`, `Context` | new top‑level functions | *statically dispatched: it widens the API surface, it does not add polymorphic behaviour* |

**The test for any row:** to add the new behaviour, did you **add a file** or **edit an
existing `when`**? Adding a file = OCP satisfied.

### 📚 Learn more
- Strategy pattern (OCP's main tool): [05 · Strategy](05-behavioral-patterns.md#strategy)
- <https://refactoring.guru/design-patterns/strategy>

> **Curiosity bridge:** OCP works because the caller trusts that *any* new class implementing `PaymentMethod` or extending `RecyclerView.Adapter` will behave properly when plugged in. What happens when a subtype lies — claiming to be an `Adapter` or a `Bird`, but throwing an exception when called? That is the exact trap prevented by the **Liskov Substitution Principle (LSP)**.

---

## L — Liskov Substitution Principle (LSP)

### In one line
**Anywhere you use a base type, you must be able to swap in any subtype without
breaking things.**

### Real‑world analogy
A **rental car agency.** You book "a car" and they can hand you any model — sedan,
hatchback, EV — and your plan still works: it steers, brakes, and carries luggage.
But if they hand you a **go‑kart** (technically drivable, no doors, no boot, illegal
on highways), your plan breaks. It satisfies the *label* "vehicle" while violating
the *contract* you relied on.

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Polymorphic callers (like `RecyclerView` driving an `Adapter`, or `ViewGroup` measuring child `View`s) invoke methods blindly through the base type reference without checking `if (adapter is ReadOnlyAdapter)`. If a subtype secretly tightens requirements, skips required side effects (like `setMeasuredDimension()`), or throws `UnsupportedOperationException`, the framework crashes at runtime.
- **The invariant:** **Every subtype must honor the full behavioral contract of its supertype — accepting at least the same inputs (no stronger preconditions), guaranteeing at least the same outputs/side effects (no weaker postconditions), and never throwing unexpected exceptions.**

### ❌ Violation — the classic Penguin / Square problems

```kotlin
open class Bird {
    open fun fly() = println("Flying")
}

class Penguin : Bird() {
    override fun fly() = throw UnsupportedOperationException("Penguins can't fly!")
    // 💥 Substituting a Penguin where a Bird is expected CRASHES the caller
}

fun makeItFly(bird: Bird) = bird.fly()    // works for Sparrow, explodes for Penguin
```

The Android flavour of this bug:

```kotlin
class VH(view: View) : RecyclerView.ViewHolder(view)

// ❌ A "read-only" adapter that breaks its parent's contract
class ReadOnlyAdapter(private val items: List<String>) : RecyclerView.Adapter<VH>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int) =
        VH(LayoutInflater.from(parent.context).inflate(R.layout.row, parent, false))

    override fun getItemCount() = items.size

    override fun onBindViewHolder(holder: VH, position: Int) {
        throw IllegalStateException("Not supported")   // 💥 RecyclerView WILL call this
    }
}
```

`RecyclerView` substitutes *any* `Adapter` and **will** call `onBindViewHolder`.
Throwing there breaks the contract the base class promises.

### ✅ Fix — model the real capabilities

```kotlin
interface Bird {                     // what ALL birds do
    fun eat()
}
interface FlyingBird : Bird {        // only some birds fly
    fun fly()
}

class Sparrow : FlyingBird {
    override fun eat() = println("Pecking")
    override fun fly() = println("Flying")
}
class Penguin : Bird {               // simply isn't a FlyingBird
    override fun eat() = println("Eating fish")
}

fun makeItFly(bird: FlyingBird) = bird.fly()   // impossible to pass a Penguin
```

The compiler now prevents the bug instead of failing at runtime.

### The rules a subtype must respect
1. **Don't strengthen preconditions** — don't demand *more* than the parent
   (e.g. parent accepts any `String`, child rejects empty ones).
2. **Don't weaken postconditions** — don't return *less* than promised
   (e.g. parent guarantees a non‑null list, child returns `null`).
3. **Don't introduce failures outside the base contract** — a subtype may throw where
   the base documents that it can, but must not invent new failure modes the caller
   was never told to expect.
4. **Preserve invariants** — a subclass must not break rules the base guarantees.

> 🚩 **Fastest smell detector:** an override that is **empty**, **throws
> unconditionally**, or **ignores its parameters** is almost always an LSP violation.

### ✅ When to apply / 🚫 Notes
- ✅ Any time you design an inheritance hierarchy or implement a framework interface.
- 🚫 When a subtype can't honour the contract, **don't inherit** — use composition or
  a narrower interface (see [ISP](#i--interface-segregation-principle-isp)).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Polymorphism actually works safely | Requires careful hierarchy design |
| No surprise runtime crashes | Sometimes needs more interfaces |
| Callers can trust the base type | Contracts are often undocumented |

### 📱 In Android / libraries
1. ✅ **Any `View` subclass** — `RecyclerView`, `Button`, and your custom view must
   all work wherever a `View` is expected (measured, laid out, drawn). Break
   `onMeasure`'s contract (e.g. ignore the `MeasureSpec`) and layouts misbehave.
2. ✅ **`RecyclerView.Adapter`** — must return a consistent `getItemCount()` and
   correctly implement all abstract methods; violating it causes
   "Inconsistency detected" / `IndexOutOfBoundsException` crashes.
3. ✅ **`Parcelable`** — `writeToParcel`/`createFromParcel` must be symmetric (same
   order and types), or restore silently corrupts data or crashes.
4. ✅ **`equals()`/`hashCode()`** — equal objects **must** have equal hash codes.
   Break it and `HashMap`/`HashSet` silently lose your entries. A true contract
   violation with real consequences.
5. ≈ **`Comparator`** — must be transitive and consistent; a bad one can trigger
   `IllegalArgumentException: Comparison method violates its general contract!`
   *(Caveat: the JDK detects this only sometimes — TimSort raises it opportunistically,
   so a broken comparator may just produce wrong order silently.)*
6. ✅ **`InputStream` subclasses** — must honour `read()` returning `-1` at EOF, or
   every consumer loops forever.
7. ≈ **`Fragment` / `Activity` `super` calls** — omitting `super.onCreate()` throws
   `SuperNotCalledException`. *(Really lifecycle/**Template Method** contract
   enforcement, but the same "honour your base class" idea.)*
8. ≈ **`Application` context used where an `Activity` context is required** —
   breaks theming/dialogs. *(More precisely a **capability/precondition** typing
   problem than a clean LSP violation.)*
9. ↔ **`Collections.unmodifiableList()`** — throws on `add()`. Widely cited as *the*
   LSP violation, but **`java.util.List` explicitly documents `add` as an optional
   operation**, so the wrapper honours its contract. The real lesson is that it's a
   **weak interface design** — which is exactly why Kotlin splits `List` (read‑only)
   from `MutableList` at the type level. *(Reminder: Kotlin's `List` is read‑only,
   not a guarantee of immutability.)*
10. ⚠️ **Your own code:** an interface method you implement as `TODO()` or `{}` in one
    implementation is the LSP violation you're most likely to actually ship.

### 🧩 How each Android example maps onto LSP

| Android supertype | The contract every subtype must honour | What actually breaks when it's violated |
|---|---|---|
| `View` | `onMeasure()` must respect the incoming `MeasureSpec` **and** call `setMeasuredDimension()` (directly or via `super.onMeasure()`) | layouts size wrongly, or an `IllegalStateException` ending in `#onMeasure() did not set the measured dimension by calling setMeasuredDimension()` |
| `RecyclerView.Adapter` | `getItemCount()` must match the data you bind, and every change must be notified | `IndexOutOfBoundsException` / "Inconsistency detected" crashes |
| `Parcelable` | `writeToParcel` and `createFromParcel` must be **symmetric** (same order, same types) | silently corrupted data after process death |
| `equals()` / `hashCode()` | equal objects **must** produce equal hash codes | `HashMap` / `HashSet` quietly lose entries — no exception, just wrong behaviour |
| `Comparator` ≈ | ordering must be transitive and consistent | results are **unspecified**. TimSort *may* detect it and throw `IllegalArgumentException` (often "Comparison method violates its general contract!"), but neither the detection nor that message is guaranteed — frequently you just get a silently wrong order |
| `InputStream` | `read()` must return **`-1`** at end of stream | consumers loop forever |
| `Fragment` / `Activity` callbacks ≈ | callbacks whose base implementation is marked `@CallSuper` — such as `Activity.onCreate()` — must call `super` | `SuperNotCalledException` *(strictly Template Method contract enforcement. Don't over‑generalise: not every override requires `super`)* |
| `Context` ≈ | an `Application` context has a `Resources.Theme` but no Activity‑specific themed wrapper or window token | inflated UI can pick up the wrong theme, and showing a normal dialog typically fails with `BadTokenException` *(really a precondition/capability mismatch)* |
| `Collections.unmodifiableList()` ↔ | `List.add` is a **documented optional operation** | `UnsupportedOperationException` — legal per the contract, but proof the interface was weakly designed (exactly why Kotlin splits `List` from `MutableList`) |
| ⚠️ your own `TODO()` override | the interface promised the method works | the crash you actually ship |

**The test for any row:** could a caller holding **only the supertype** be surprised by
what your subtype does? If yes, the subtype broke the contract.

### 📚 Learn more
- Kotlin collections (read‑only vs mutable): <https://kotlinlang.org/docs/collections-overview.html>

> **Curiosity bridge:** Look back at why devs write LSP-breaking `TODO()` or `throw UnsupportedOperationException()` overrides in the first place: usually, an interface was so bloated that it forced their simple class to implement five methods it had no business having! That brings us directly to the **Interface Segregation Principle (ISP)**.

---

## I — Interface Segregation Principle (ISP)

### In one line
**No client should be forced to depend on methods it doesn't use** — prefer many
small, focused interfaces over one fat one.

### Real‑world analogy
A **hotel key card.** Your card opens your room and the gym — nothing else. Staff get
different cards for housekeeping, the safe, and the server room. Nobody carries a
master key they don't need. **Each role gets exactly the access it uses.**

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** When a single fat interface (`MediaPlayer`, `AppRepository`, `TextWatcher`) bundles 10 methods across different roles, every implementer (including test fakes!) is forced to write dummy or throwing stubs for methods it doesn't support, and every read-only caller is coupled to write/admin method changes it never calls.
- **The invariant:** **Interfaces are scoped to the narrowest cohesive role a caller actually needs (`Playable`, `OrderReader`, `OnClickListener`), so no implementation is forced to stub out unused methods and no caller can invoke operations outside its role.**

### ❌ Violation — the fat interface

```kotlin
interface MediaPlayer {
    fun play()
    fun pause()
    fun stop()
    fun record()          // not all players record!
    fun castToTv()        // not all players cast!
    fun adjustSubtitles() // audio players have no subtitles!
}

class SimpleAudioPlayer : MediaPlayer {
    override fun play()  { /* real */ }
    override fun pause() { /* real */ }
    override fun stop()  { /* real */ }
    override fun record() {}                     // 😐 empty — forced to implement
    override fun castToTv() {}                   // 😐 empty
    override fun adjustSubtitles() = TODO()      // 💥 crashes if called (also LSP!)
}
```

**Empty or throwing implementations are the tell‑tale sign of ISP violation.**

### ✅ Fix — split into role interfaces

```kotlin
interface Playable   { fun play(); fun pause(); fun stop() }
interface Recordable { fun record() }
interface Castable   { fun castToTv() }

// Implement only what you actually are:
class SimpleAudioPlayer : Playable {
    override fun play()  { /* ... */ }
    override fun pause() { /* ... */ }
    override fun stop()  { /* ... */ }
}

class SmartVideoPlayer : Playable, Recordable, Castable {
    override fun play()  { /* ... */ }
    override fun pause() { /* ... */ }
    override fun stop()  { /* ... */ }
    override fun record() { /* ... */ }
    override fun castToTv() { /* ... */ }
}
```

### The Android classic: `TextWatcher`

```kotlin
// ❌ Forced to implement 3 methods when you care about 1:
editText.addTextChangedListener(object : TextWatcher {
    override fun beforeTextChanged(text: CharSequence?, start: Int, count: Int, after: Int) {}  // empty
    override fun onTextChanged(text: CharSequence?, start: Int, before: Int, count: Int) {}     // empty
    override fun afterTextChanged(text: Editable?) { validate(text.toString()) }                // ← the one you want
})

// ✅ Androidx KTX gives you a focused, single-purpose entry point:
editText.doAfterTextChanged { validate(it.toString()) }
```

> ⚠️ **Be precise about what fixed what.** `TextWatcher` is a fat callback interface,
> and KTX gives you a **focused API** over it. But strictly, KTX doesn't *segregate
> the interface* — it hides it behind a convenience function (the `TextWatcher` is
> still created for you underneath). **True ISP** means defining smaller interfaces
> in the first place; **default/no‑op implementations and `*Adapter` classes remove
> boilerplate without segregating anything.** Both are useful — just don't confuse
> them in an interview.

### ✅ When to apply / 🚫 When to avoid
- ✅ Implementers keep writing empty methods; an interface has 6+ unrelated methods;
  different clients use disjoint subsets.
- 🚫 Don't split into single‑method interfaces reflexively — cohesive groups
  (`play/pause/stop` genuinely belong together) should stay together.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| No dummy/empty implementations | More interface types to track |
| Smaller, easier mocks in tests | Can fragment a cohesive concept |
| Changes affect fewer clients | Naming gets harder |

### 📱 In Android / libraries
**True segregation (small, focused interfaces):**
1. ✅ **`View.OnClickListener` / `OnLongClickListener` / `OnFocusChangeListener`** —
   deliberately kept as **separate one‑method interfaces** instead of one fat
   `ViewListener`. Textbook ISP done right.
2. ✅ **Kotlin `fun interface` (SAM)** — encourages single‑method interfaces a lambda
   can satisfy.
3. ✅ **Splitting `UserRepository` into `UserReader` / `UserWriter`** — read‑only
   clients can't call writes, and mocks stay tiny.
4. ✅ **Room DAOs split per entity** rather than one giant `AppDao` with 60 queries.
5. ✅ **Retrofit service interfaces split per feature** (`UserApi`, `OrderApi`)
   instead of one `ApiService` with 80 endpoints.

**Fat interfaces (the problem) and their *convenience* mitigations:**

6. ⚠️ **`TextWatcher`** (3 methods, usually 1 wanted) → mitigated by KTX
   `doAfterTextChanged { }`.
7. ⚠️ **`Animator.AnimatorListener`** (4 methods) → **`AnimatorListenerAdapter`**
   (a real class with empty defaults) → KTX **`doOnEnd { }`**.
8. ⚠️ **`Application.ActivityLifecycleCallbacks`** — **7 required methods**; you
   usually want one. *(Correction to a common claim: the original seven are still
   **required**; API 29 added newer pre/post callbacks that do have defaults.)*
9. ≈ **`DefaultLifecycleObserver`** — a real interface with **no‑op default methods**,
   so you override only what you need. Reduces boilerplate (Java 8 default methods)
   rather than truly segregating.
10. ≈ **`RecyclerView.OnScrollListener`** — an abstract class with empty defaults,
    same trade‑off. **`SensorEventListener`** remains a mild offender
    (`onAccuracyChanged` is almost always empty).

> 🔑 **The distinction to remember:** *segregation* changes the **interface**;
> *defaults/adapters* only change how much **boilerplate you type**.

### 🧩 How each Android example maps onto ISP

| Android interface | The **client** | Methods it genuinely needs | Verdict |
|---|---|---|---|
| `OnClickListener` / `OnLongClickListener` / `OnFocusChangeListener` | whoever owns the view | **1** each | ✅ **segregated by design** — three tiny interfaces instead of one fat `ViewListener` |
| Kotlin `fun interface` (SAM) | any caller | **1** | ✅ single‑method by construction; a lambda satisfies it |
| `UserReader` / `UserWriter` split | a read‑only screen | reads only | ✅ writes aren't even callable from that screen |
| Room DAOs split per cohesive area | one feature | its own queries | ✅ versus one `AppDao` with 60 methods *(a DAO may span several entities — split by what changes together)* |
| Retrofit API per feature | one feature | its own endpoints | ✅ versus one `ApiService` with 80 endpoints |
| `TextWatcher` | usually "text changed" only | **1 of 3** | ⚠️ fat — KTX `doAfterTextChanged { }` hides the pain |
| `Animator.AnimatorListener` | usually "on end" | **1 of 4** | ⚠️ fat — `AnimatorListenerAdapter`, then KTX `doOnEnd { }` |
| `Application.ActivityLifecycleCallbacks` | usually one callback | **1 of 7 required** | ⚠️ fat — the original seven are still **required** (later additions do have defaults) |
| `DefaultLifecycleObserver` ≈ | usually 1–2 | every method has a no‑op default | ≈ **convenience, not segregation** — the interface is still wide |
| `RecyclerView.OnScrollListener` ≈ / `SensorEventListener` | 1 | empty defaults / `onAccuracyChanged` is nearly always empty | ≈ the same trade‑off |

**The test for any row:** count the methods a client is **forced to write but leaves
empty**. Zero = segregated. More than zero = a fat interface, whether or not defaults
hide the typing.

### 🔍 Segregated vs fat, drawn

```mermaid
classDiagram
    class OnClickListener {
        <<interface>>
        +onClick(View)
    }
    class OnLongClickListener {
        <<interface>>
        +onLongClick(View) Boolean
    }
    class MyFragment
    OnClickListener <|.. MyFragment

    class TextWatcher {
        <<interface>>
        +beforeTextChanged()
        +onTextChanged()
        +afterTextChanged()
    }
    class MyTextWatcher {
        +beforeTextChanged() EMPTY
        +onTextChanged() EMPTY
        +afterTextChanged() WANTED
    }
    TextWatcher <|.. MyTextWatcher
```

`MyFragment` implements **only** what it uses. `MyTextWatcher` is forced to write two
empty methods — that's the cost ISP is trying to remove.

### 📚 Learn more
- Kotlin functional (SAM) interfaces: <https://kotlinlang.org/docs/fun-interfaces.html>
- Android KTX: <https://developer.android.com/kotlin/ktx>

> **Curiosity bridge:** We now have focused classes (SRP), extensible contracts (OCP), honest subtypes (LSP), and lean role interfaces (ISP). One final question ties the whole architecture together: *who creates and wires the concrete database or network implementations into your `ViewModel` so high-level UI policy never depends on low-level I/O libraries?* Enter the **Dependency Inversion Principle (DIP)**.

---

## D — Dependency Inversion Principle (DIP)

### In one line
**High‑level modules should not depend on low‑level modules. Both should depend on
abstractions.** Also: abstractions shouldn't depend on details — details depend on
abstractions.

### Real‑world analogy
A **wall socket.** Your laptop (high‑level) doesn't wire directly into the power
station (low‑level). Both conform to a **standard socket** (the abstraction). Swap
the power source to solar and your laptop neither knows nor cares.

### Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** High-level business and UI logic (`UserViewModel`, `CalculateTotalUseCase`) contains the rules that make your app unique, while low-level details (`Retrofit`, `Room`, `SharedPreferences`) are slow, device/network-dependent plumbing. If `UserViewModel` directly constructs `Retrofit.Builder()` or `Room.databaseBuilder()`, your core logic cannot compile or run in a fast JVM unit test without real network sockets and an Android `Context`.
- **The invariant:** **High-level policy modules define and depend only on domain-owned abstractions (`interface UserRepository`); low-level data modules implement those abstractions from the outside, so all source-code dependencies point inward toward high-level policy.**

### ⚠️ DIP ≠ DI (an important distinction)
- **DIP** is the *principle*: depend on abstractions.
- **Dependency Injection** is a *technique* for supplying those dependencies.
- **DI frameworks** (Hilt/Dagger/Koin) are *tools* that automate the technique.

You can follow DIP with no framework at all (manual constructor injection).

### ❌ Violation — high‑level logic welded to low‑level details

```kotlin
class UserViewModel(context: Context) : ViewModel() {
    // Depends on CONCRETE Retrofit + Room classes:
    private val api = Retrofit.Builder()
        .baseUrl("https://api.app.com/")
        .addConverterFactory(GsonConverterFactory.create())
        .build()
        .create(UserApi::class.java)

    private val db = Room.databaseBuilder(context, AppDb::class.java, "db").build()
    // ❌ Cannot unit-test (needs a real network + device)
    // ❌ Cannot swap Retrofit for Ktor without editing this class
    // ❌ Holding a Context in a ViewModel is itself a leak risk
}
```

### ✅ Fix — invert the dependency

```mermaid
flowchart TD
    subgraph Before["❌ Before: direct dependency"]
        VM1[UserViewModel] --> R1[Retrofit + Room]
    end
    subgraph After["✅ After: both depend on the abstraction"]
        VM2[UserViewModel] --> I["UserRepository<br/>(interface)"]
        Impl["DefaultUserRepository"] -.implements.-> I
    end
```

```kotlin
// The ABSTRACTION — owned by the high-level (domain) layer:
interface UserRepository {
    suspend fun getUser(id: String): User
}

// High-level module depends only on the abstraction:
class UserViewModel(private val repo: UserRepository) : ViewModel() {
    fun load(id: String) = viewModelScope.launch { /* repo.getUser(id) */ }
}

// Low-level DETAIL depends on the abstraction (arrow inverted!).
// @Inject constructor tells Hilt how to build it.
class DefaultUserRepository @Inject constructor(
    private val api: UserApi,
) : UserRepository {
    override suspend fun getUser(id: String) = api.fetch(id).toDomain()
}

// Testing becomes trivial:
class FakeUserRepository : UserRepository {
    override suspend fun getUser(id: String) = User(id, "Test User")
}

val vm = UserViewModel(FakeUserRepository())   // no network, no device, instant test
```

**The key insight:** the `UserRepository` interface belongs to the **domain layer**,
not the data layer. That's what "inverts" the dependency — the data layer now points
*inward*, which is exactly the rule behind
[Clean Architecture](06-architectural-patterns.md#clean-architecture).

### Hilt version

```kotlin
// 1. Tell Hilt how to build the concrete UserApi:
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton
    fun provideUserApi(): UserApi = Retrofit.Builder()
        .baseUrl("https://api.app.com/")
        .addConverterFactory(GsonConverterFactory.create())
        .build()
        .create(UserApi::class.java)
}

// 2. Bind the interface to its implementation (@Binds needs an abstract module):
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    abstract fun bindUserRepository(impl: DefaultUserRepository): UserRepository
}

// 3. The ViewModel receives the ABSTRACTION, never the implementation:
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repo: UserRepository
) : ViewModel()
```

### ✅ When to apply / 🚫 When to avoid
- ✅ Crossing a layer/module boundary (UI→domain→data); anything touching network,
  DB, filesystem, time, or randomness; anything you need to fake in tests.
- 🚫 Don't create an interface for **every** class. A `data class`, a pure mapper, or
  a leaf utility with one implementation and no I/O doesn't need one — that's
  "interface bloat".

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Unit‑testable without device/network | More interfaces + wiring |
| Swap implementations freely | Indirection: "find implementation" navigation |
| Enables modularisation | Overuse creates ceremony |
| Parallel team development | DI framework learning curve |

### 📱 In Android / libraries
1. ✅ **Hilt/Dagger `@Binds`** — bind `UserRepository` → `DefaultUserRepository`; the
   ViewModel only ever sees the interface.
2. ✅ **`interface UserRepository` in `:core:domain`, impl in `:core:data`** — the
   strict Clean Architecture inversion: the data module *depends on* domain, not the
   other way round. *(One valid layout among several — Google's modularization guide
   documents feature modules depending on data modules instead. See
   [Clean Architecture](06-architectural-patterns.md#clean-architecture).)*
3. ✅ **Constructor injection into `ViewModel`** via `@HiltViewModel` /
   `ViewModelProvider.Factory`.
4. ✅ **Testing with fakes** — `@TestInstallIn` / `@BindValue` swap a real repository
   for a fake in instrumented tests.
5. ✅ **`CoroutineDispatcher` injection** — inject a dispatcher instead of hardcoding
   `Dispatchers.IO`, so tests can pass `StandardTestDispatcher`.
6. ✅ **`Clock`/time abstraction** — inject a time provider rather than calling
   `System.currentTimeMillis()`, making time‑dependent logic testable.
7. ↔ **Retrofit service interfaces** — you depend on `interface UserApi` and Retrofit
   creates a **dynamic proxy** at runtime. Useful, but this is **Proxy / code
   generation**, not application‑level DIP: `UserApi` is a low‑level,
   framework‑annotated detail, not a domain‑owned port.
8. ↔ **Room `@Dao` interfaces** — you depend on the interface; Room generates
   `UserDao_Impl`. Same caveat: **code generation**, not a domain abstraction.
   *(The canonical DIP example remains a **consumer‑owned** `UserRepository` port
   defined in your domain layer.)*
9. ✅ **`WorkerFactory` / `FragmentFactory`** — let you inject dependencies into
   framework‑instantiated classes.
10. ✅ **Compose previews & `@PreviewParameter`** — pass fake state/repos so previews
    render without real data sources.

### 🧩 How each Android example maps onto DIP

| Android example | **High‑level policy** | The **abstraction** it depends on | The **low‑level detail** | Real dependency inversion? |
|---|---|---|---|---|
| Hilt `@Binds` | `UserViewModel` | `UserRepository` | `DefaultUserRepository` | ✅ — you own the interface |
| a domain‑owned port | `:feature:profile` | `UserRepository` declared in `:core:domain` | the implementation in `:core:data` | ✅ — in this strict layout `:core:data` depends on `:core:domain`. *(This is one valid arrangement, not a universal Android rule — see [Clean Architecture](06-architectural-patterns.md#clean-architecture) for the trade‑off.)* |
| a `Clock` / time provider | expiry or scheduling logic | your `TimeProvider` | `System.currentTimeMillis()` | ✅ — you own it |
| `CoroutineDispatcher` injection | any suspending logic | `CoroutineDispatcher` | `Dispatchers.IO` or `StandardTestDispatcher` | ✅ — a stable, general‑purpose abstraction you choose per call site |
| constructor injection into a `ViewModel` | the ViewModel | its constructor parameter types | whatever Hilt supplies | ⚠️ **DI, not automatically DIP** — it inverts only if those parameter types are abstractions you own |
| `@TestInstallIn` / `@BindValue` | the test | the same port | a fake implementation | ⚠️ a *consequence* of DIP, not DIP itself |
| Compose `@PreviewParameter` | the preview | your state type | fake data | ⚠️ just supplies sample values — no inversion involved |
| `WorkerFactory` / `FragmentFactory` | your DI graph | the factory extension point | framework instantiation | ⚠️ an extension point that *lets* you inject *(`WorkerFactory` is an abstract class; `FragmentFactory` is a subclassable class — neither is an interface)* |
| Retrofit `UserApi` ↔ | your repository | `interface UserApi` | a generated dynamic **proxy** | ↔ — you author it, but it's framework‑annotated and lives in the **data** layer. Useful and testable, but it is not a domain‑owned port |
| Room `@Dao` ↔ | your repository | `UserDao` | the generated `UserDao_Impl` | ↔ — same caveat |

**The test for any row:** ask *"who owns the interface, and who has to change if I swap
the implementation?"* Real inversion means the **consumer** owns the abstraction. If a
framework defines it, you still get the testability benefit — just not the
architectural one.

### 🔍 What "inverted" actually means

```mermaid
flowchart TB
    subgraph BEFORE["❌ Before — the arrow points down at a detail"]
        VM1["UserViewModel<br/>high-level policy"] --> API1["RetrofitUserApi<br/>low-level detail"]
    end
    subgraph AFTER["✅ After — the detail points up at the abstraction"]
        VM2["UserViewModel<br/>high-level policy"] --> PORT["UserRepository<br/>interface, owned by domain"]
        IMPL["DefaultUserRepository<br/>low-level detail"] -.->|implements| PORT
    end
```

Nothing about the arrow from the ViewModel changed — what flipped is the **detail's**
arrow. It now points *up* at an abstraction your domain owns, so the domain layer can
be compiled, read and tested without Retrofit or Room anywhere in sight.

### 📚 Learn more
- DI on Android: <https://developer.android.com/training/dependency-injection>
- Hilt: <https://developer.android.com/training/dependency-injection/hilt-android>
- See [Dependency Injection](03-creational-patterns.md#dependency-injection)

> **Curiosity bridge:** Seeing each principle in isolation is helpful, but in a real Android pull request, you apply all five at the same time. Let's take one messy `OrderActivity` that violates every letter of SOLID, refactor it, and trace a user action through both versions step by step.

---

## All five together: one screen refactored

### ❌ Before — violates all five

```kotlin
class OrderActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // S: networking + parsing + rules + persistence + UI in one class.
        // Calling URL.readText() on the main thread crashes immediately with
        // NetworkOnMainThreadException (API 11+); even if wrapped in a background
        // thread inside Activity, rotating the phone destroys the Activity and
        // fires a duplicate network request!
        val json = URL("https://api/orders").readText()
        val orders = Gson().fromJson(json, Array<Order>::class.java)

        // O: adding a discount type means editing this when
        val total = orders.sumOf {
            when (it.type) {
                "normal" -> it.price
                "sale"   -> it.price * 0.9
                else     -> it.price
            }
        }
        findViewById<TextView>(R.id.total).text = "$total"
    }
}
```

### ✅ After — each principle applied

```kotlin
// ---------- I: small, focused interfaces ----------
// Read-only clients depend on THIS, not on a fat repository with writes too.
interface OrderReader {                           // I
    suspend fun getOrders(): List<Order>
}
interface OrderWriter {
    suspend fun submit(order: Order)
}

// D: the domain owns the port; the data layer implements it.
interface OrderRepository : OrderReader, OrderWriter   // D

// ---------- O: new pricing rules are ADDED, not edited in ----------
interface PricingRule {                           // O
    fun priceFor(order: Order): Double
}
class NormalPricing : PricingRule { override fun priceFor(o: Order) = o.price }
class SalePricing   : PricingRule { override fun priceFor(o: Order) = o.price * 0.9 }

// ---------- S: one job — compute the total ----------
class CalculateTotalUseCase(                      // S
    private val rules: Map<String, PricingRule>,
    private val fallback: PricingRule,            // injected once, not allocated per item
) {
    operator fun invoke(orders: List<Order>) = orders.sumOf { order ->
        val rule = rules[order.type] ?: fallback  // explicit, documented fallback
        rule.priceFor(order)
    }
}

// ---------- S + D + I: UI state only, depends on the READ port ----------
@HiltViewModel
class OrderViewModel @Inject constructor(
    private val reader: OrderReader,              // I: only needs reads → asks for reads
    private val calcTotal: CalculateTotalUseCase, // S: delegates pricing calculation to a dedicated use case
) : ViewModel() {
    private val _total = MutableStateFlow(0.0)
    val total: StateFlow<Double> = _total.asStateFlow()

    init {
        load()                                    // runs once per ViewModel lifetime (survives rotation!)
    }

    fun load() = viewModelScope.launch {
        _total.value = calcTotal(reader.getOrders())
    }
}

// ---------- L: honours the Activity contract ----------
@AndroidEntryPoint
class OrderActivity : AppCompatActivity() {       // S: renders only
    private val viewModel: OrderViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)        // L: honours base lifecycle contract
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.total.collect { currentTotal ->
                    findViewById<TextView>(R.id.total).text = currentTotal.toString()
                }
            }
        }
    }
}
```

### The Hilt wiring that makes it real

```kotlin
@Singleton
class DefaultOrderRepository @Inject constructor(
    private val api: OrderApi,
) : OrderRepository {
    override suspend fun getOrders(): List<Order> = api.fetchOrders()
    override suspend fun submit(order: Order) = api.postOrder(order)
}

@Module
@InstallIn(SingletonComponent::class)
abstract class OrderModule {
    @Binds abstract fun bindRepo(impl: DefaultOrderRepository): OrderRepository

    // Expose the SAME @Singleton instance through the narrow read-only port (ISP):
    @Binds abstract fun bindReader(repo: OrderRepository): OrderReader
}

@Module
@InstallIn(SingletonComponent::class)
object PricingModule {
    @Provides fun provideRules(): Map<String, @JvmSuppressWildcards PricingRule> = mapOf(
        "normal" to NormalPricing(),
        "sale"   to SalePricing(),
    )
    @Provides fun provideFallback(): PricingRule = NormalPricing()

    @Provides fun provideCalcTotal(
        rules: Map<String, @JvmSuppressWildcards PricingRule>,
        fallback: PricingRule,
    ) = CalculateTotalUseCase(rules, fallback)
}
```

> **Why the wiring matters:** an interface you declare but never inject (a mistake
> that's easy to make in "SOLID example" code) demonstrates nothing. `OrderReader` is
> only real ISP because the ViewModel actually **asks for the narrow type**, and
> `@Singleton` on `DefaultOrderRepository` guarantees `OrderRepository` and
> `OrderReader` resolve to the exact same instance.

### 🔍 Step-by-step execution trace: God Activity vs SOLID-refactored screen

Let's trace what happens at runtime when the user opens the Orders screen with two items (`Order(type="normal", price=100.0)` and `Order(type="sale", price=200.0)`) and then rotates their phone:

| Step | Event / Input | ❌ Before (`OrderActivity` God Class) | ✅ After (SOLID-Refactored Flow) | SOLID Principle Paying Off |
|---:|---|---|---|---|
| 1 | Screen launches (`onCreate`) | Calling `URL("...").readText()` on the main thread crashes immediately with `android.os.NetworkOnMainThreadException` (enforced since API 11); even if wrapped in a background thread inside `OrderActivity`, networking is tied to the dying UI lifecycle. | `OrderActivity` requests `viewModel`; `OrderViewModel.init` calls `load()` once, launching a coroutine in `viewModelScope`. | **S (SRP)**: `OrderActivity` only renders; `OrderViewModel` coordinates UI state. |
| 2 | Fetch orders list | Hardcoded `URL("https://api/orders").readText()` + `Gson().fromJson(...)` inside `Activity`. | `OrderViewModel` calls `reader.getOrders()` on the narrow `OrderReader` interface; Hilt supplies `DefaultOrderRepository` (or a 3-line `FakeOrderReader` in unit tests). | **I (ISP) & D (DIP)**: ViewModel depends only on a read-only abstraction, never on URL/Gson/write methods. |
| 3 | Compute price for `Order("normal", 100.0)` | Branches inside `when (it.type)` in `Activity` → `100.0`. | `CalculateTotalUseCase` looks up `rules["normal"]` → dispatches polymorphically to `NormalPricing.priceFor()` → `100.0`. | **S (SRP) & O (OCP)**: Pricing math lives in its own use case and pluggable `PricingRule` classes. |
| 4 | Compute price for `Order("sale", 200.0)` | Branches inside `when (it.type)` in `Activity` → `200.0 * 0.9 = 180.0`. Sum = `280.0`. | `CalculateTotalUseCase` looks up `rules["sale"]` → dispatches to `SalePricing.priceFor()` → `180.0`. Sum = `280.0`. | **O (OCP) & L (LSP)**: Every `PricingRule` subtype honors `priceFor(order)` without surprise exceptions. |
| 5 | Render total & rotate screen | If networking was wrapped in a background thread inside `OrderActivity`, rotating the phone destroys the `Activity` and fires a duplicate network request from scratch! | `_total.value = 280.0` emits via `StateFlow`. On screen rotation, `OrderViewModel` survives untouched and the new `OrderActivity` immediately renders `280.0`. | **S (SRP)**: Separating UI lifecycle (`Activity`) from state holder (`ViewModel`) survives Android configuration changes effortlessly. |

> **Curiosity bridge:** Look closely at the classes we just created in that refactoring: `PricingRule` is the **Strategy** pattern, `OrderRepository` is the **Repository** pattern, `StateFlow` is the **Observer** pattern, and Hilt's `@Provides` is a **Factory** + **Dependency Injection**. Here is how every SOLID principle maps directly onto the patterns in the rest of this guide.

---

## SOLID → design patterns map

Patterns are how you *implement* these principles:

| Principle | Patterns that embody it | Chapter |
|-----------|------------------------|---------|
| **S** — Single Responsibility | MVVM, Repository, Use Case, Mapper, Facade | [06](06-architectural-patterns.md), [04](04-structural-patterns.md) |
| **O** — Open/Closed | Strategy, Decorator, Template Method, Chain of Responsibility, Factory Method | [05](05-behavioral-patterns.md), [04](04-structural-patterns.md), [03](03-creational-patterns.md) |
| **L** — Liskov Substitution | Template Method, Composite, Null Object | [05](05-behavioral-patterns.md), [04](04-structural-patterns.md) |
| **I** — Interface Segregation | Adapter, Facade, Observer (small listeners) | [04](04-structural-patterns.md), [05](05-behavioral-patterns.md) |
| **D** — Dependency Inversion | Dependency Injection, Repository, Abstract Factory, Bridge | [03](03-creational-patterns.md), [06](06-architectural-patterns.md) |

> Multiple principles usually apply at once — treat this as a starting map, not a
> strict one‑to‑one assignment.

---

## Criticism & balance

Being honest about SOLID (senior‑level nuance worth knowing):

1. **It's not a law.** SOLID is heuristics from 1990s enterprise OOP. Dogmatic
   application produces interface‑per‑class codebases that are *harder* to read.
2. **SRP's "one reason to change" is famously vague.** Reasonable engineers disagree
   about what counts as a responsibility. Use it as a conversation starter.
3. **Over‑abstraction has a real cost.** Every interface adds a navigation hop.
   If there's exactly one implementation and no test seam needed, you may not need
   the interface (YAGNI).
4. **Kotlin softens some of it.** Higher‑order functions replace many Strategy
   interfaces; `sealed` + `when` deliberately trades OCP for exhaustiveness;
   extension functions give OCP without inheritance.
5. **Functional styles achieve the same goals differently** — immutability and pure
   functions reduce coupling without class hierarchies.

> **The pragmatic rule:** apply a principle when you can *name the pain it removes*.
> If you can't name the pain, you're adding complexity, not quality.

---

## ✅ Chapter recap

| | Principle | Ask yourself | Android example |
|--|-----------|--------------|-----------------|
| **S** | Single Responsibility | "How many reasons would this class change?" | ViewModel / Repository / UseCase split |
| **O** | Open/Closed | "Do I edit old code to add a feature?" | OkHttp `Interceptor` |
| **L** | Liskov Substitution | "Can any subtype replace the base safely?" | `View.onMeasure()` / `InputStream` EOF contract |
| **I** | Interface Segregation | "Am I writing empty methods?" | `TextWatcher` → `doAfterTextChanged` |
| **D** | Dependency Inversion | "Am I depending on a concrete class?" | Hilt `@Binds` to an interface |

➡️ Next: **[03 · Creational Patterns](03-creational-patterns.md)** — now that you know *why* we decouple interfaces from implementations (SOLID) and *how* objects interact in memory (OOP), a practical question remains: *somewhere in your app, somebody still has to call the constructor to create those objects.* Chapter 03 shows you the 8 Creational Patterns (`Singleton`, `Builder`, `Factory Method`, `Abstract Factory`, `Dependency Injection`, and more) that construct objects cleanly without re-coupling your code.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [01 · OOP Concepts](01-oop-concepts.md) | [README](README.md) | [03 · Creational](03-creational-patterns.md) |
