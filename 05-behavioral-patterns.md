# 05 · Behavioral Patterns

> **Behavioral patterns are not about class hierarchies — they are about *who is allowed to know whom when things change over time*.**
> In Android, user taps, network responses, configuration changes, and OS process kills happen asynchronously and out of order. When objects call each other directly (`Activity` mutating `Fragment` mutating `Repository`), you get memory leaks on screen rotation, impossible UI states (a loading spinner and an error banner visible at once), and 500-line `when` blocks. Behavioral patterns turn **time, state transitions, and communication** into explicit contracts so objects collaborate without tangling their lifecycles.

**In this chapter:**
[Observer](#observer) ·
[Strategy](#strategy) ·
[State](#state) ·
[Command](#command) ·
[Chain of Responsibility](#chain-of-responsibility) ·
[Template Method](#template-method) ·
[Iterator](#iterator) ·
[Mediator](#mediator) ·
[Memento](#memento) ·
[Visitor](#visitor) ·
[Interpreter](#interpreter) ·
[Null Object](#null-object)

---

### Plain-English Jargon Translator

Before diving into the 12 patterns, pin down these everyday Android terms — loose usage here is the root cause of lifecycle leaks and dropped events:

| Term | Plain-English meaning | Not the same as / Why the distinction matters |
|---|---|---|
| **Callback** | A function you hand to another object saying *"call this back when X happens"* (e.g., `setOnClickListener`). | **Blocking return value** — a callback runs later when the event fires, so holding a reference to a destroyed `Activity` inside a callback leaks the screen. |
| **Stream (`Flow`)** | A conveyor belt that delivers values over time (`0, 1, or many` emissions) instead of returning a single result once. | **`suspend fun`** — a `suspend` function returns one value and finishes; a `Flow` stays open and pushes new values whenever underlying data changes. |
| **Cold vs. Hot Flow** | **Cold (`Flow`)**: a recipe that only runs when someone collects it (each collector gets its own execution). **Hot (`StateFlow` / `SharedFlow`)**: a live radio broadcast that holds/emits values even if nobody is listening. | Treating a cold Room `Flow` like a hot holder re-runs the SQL query for every collector unless you share it with `.stateIn(...)`. |
| **Emission & Collector** | **Emission** is pushing a new value onto the stream (`emit(value)`). **Collector** is the listener pulling values off the stream (`collect { ... }`). | Calling `.collect {}` is a suspending loop that never returns while the stream is open — launching it without lifecycle bounds keeps running in the background. |
| **Interceptor** | A checkpoint sitting in the middle of a request pipeline (like airport security) that can inspect, rewrite, short-circuit, or forward a request. | **Read-only callback** — an interceptor in `Chain of Responsibility` can **stop the chain** entirely (e.g., returning a cached HTTP response without touching the network). |
| **State Machine** | A model where an object is in **exactly one state at a time** (`Loading`, `Success`, or `Error`) and only moves between states via legal transitions. | **Separate boolean flags** (`isLoading`, `hasError`) — 3 booleans create $2^3 = 8$ combinations, 5 of which are impossible UI bugs. |
| **Lifecycle Owner** | An Android component (`Activity`, `Fragment`, `NavBackStackEntry`) with a live OS lifecycle (`CREATED` → `STARTED` → `RESUMED` → `DESTROYED`). | **Singleton / `ViewModel` scope** — `LifecycleOwner` tells observers when the UI is actually visible on screen so background work can pause safely. |
| **`Bundle` & Process Death** | When your `Activity` stops, Android snapshots a small key-value `Bundle` (the **Memento**) via `onSaveInstanceState` and holds it in `system_server` RAM (outside your app process) so your screen can restore its transient state if your app process is killed in the background. | **Screen rotation** — rotation keeps the process alive and keeps `ViewModel`s in RAM; **process death wipes `ViewModel` RAM completely**, leaving only `SavedStateHandle` / `Bundle` (in `system_server` RAM) and disk (Room/DataStore). |

---

### Quick Behavioral Pattern Picker (Grouped by Mental Model)

Don't memorize 12 isolated patterns. Group them into **4 jobs**:

| Category | Pattern | The Question It Answers | Canonical Android Example |
|---|---|---|---|
| **1. State & Notification**<br>*(Reacting to & preserving state over time)* | [**Observer**](#observer) | *"How do I notify the UI automatically whenever data changes without leaking the screen?"* | `StateFlow`, `LiveData`, Room `Flow`, `OnClickListener` |
| | [**State**](#state) | *"How do I make an object change its allowed behavior when its internal status changes — without giant `if/else` blocks?"* | `sealed interface UiState`, `WorkInfo.State`, `Lifecycle.State` |
| | [**Memento**](#memento) | *"How do I snapshot and restore UI state across rotation or OS process death without exposing private fields?"* | `onSaveInstanceState(Bundle)`, `SavedStateHandle`, `rememberSaveable` |
| **2. Pluggable Behavior**<br>*(Swapping algorithms, steps, or actions)* | [**Strategy**](#strategy) | *"How do I swap an entire algorithm at runtime from the outside without changing the caller?"* | `RecyclerView.LayoutManager`, `TimeInterpolator`, `DiffUtil.ItemCallback` |
| | [**Template Method**](#template-method) | *"How does a base class lock the fixed order of steps while letting subclasses fill in specific hooks?"* | `Activity.onCreate/onStart/onResume`, `View.onMeasure/onLayout/onDraw` |
| | [**Command**](#command) | *"How do I package an action as a data object so I can queue, delay, persist, cancel, or undo it?"* | `WorkRequest` in `WorkManager`, `Runnable` on `Handler`, Undo stack |
| **3. Pipelines & Coordination**<br>*(Routing work & untangling components)* | [**Chain of Responsibility**](#chain-of-responsibility) | *"How do I pass a request down a pipeline of handlers where any link can modify it or short-circuit?"* | OkHttp `Interceptor.Chain`, Android touch dispatch (`dispatchTouchEvent`) |
| | [**Mediator**](#mediator) | *"How do I stop $N$ UI widgets from holding direct references to each other?"* | `TabLayoutMediator`, `CoordinatorLayout.Behavior`, `ViewModel` |
| | [**Iterator**](#iterator) | *"How do I step through a collection one item at a time without caring how it is stored?"* | `Iterable` / `Iterator`, SQLite `Cursor.moveToNext()`, Kotlin `Sequence` |
| **4. Specialized**<br>*(Safe defaults, ASTs, and mini-languages)* | [**Null Object**](#null-object) | *"How do I eliminate `null` checks for optional collaborators like analytics or logging?"* | `NoOpAnalytics`, Timber with zero trees, `emptyList()` |
| | [**Visitor**](#visitor) | *"How do I add new operations across a fixed set of AST/bytecode types without modifying their classes?"* | KSP `KSVisitor`, Android Lint `UElementHandler`, ASM `ClassVisitor` |
| | [**Interpreter**](#interpreter) | *"How do I evaluate sentences in a small grammar or DSL?"* | `Regex` / `Pattern`, SQLite query parser, `DateTimeFormatter` |

> 🧠 **Reframe:** Every behavioral pattern replaces **hard-coded control flow** (`if/else`, direct method calls, tight coupling) with **an object boundary** (a subscriber list, a pluggable strategy, a state object, a queued command, or a handler chain).

---

## Observer

### In one line
When one object changes, **all its dependents are notified automatically** —
a publish/subscribe relationship.

### 🌍 Real‑world analogy
A **YouTube channel.** Subscribers don't keep refreshing the page asking "new
video yet?" They **subscribe once**, and the channel **pushes** a notification to
everyone when it uploads. Subscribe/unsubscribe any time.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** Data in Android changes asynchronously (network responses arrive, Room tables update, sensors tick), while UI screens (`Activity`/`Fragment`/Composables) are destroyed and recreated on rotation or stopped in the background.
- **What breaks without it:**
  - **`🔴 Naive way` (Polling or direct UI references):** If `UserRepository` holds a direct reference to `UserActivity` to call `activity.showUsers(list)`, rotating the phone destroys the old `Activity` while `UserRepository` keeps its ~20 MB (illustrative) view hierarchy pinned in RAM (**memory leak**) or crashes when touching detached views.
  - **`🟢 Pattern way` (Observer with lifecycle bounds):** The Subject (`StateFlow` / `LiveData`) holds only an abstract list of `Observer`s and knows zero UI classes. The UI subscribes when `STARTED` and unsubscribes when `STOPPED`.
- **The invariant:** **The Subject never knows the concrete class or count of its Observers, and every active Observer is notified of state changes (or the latest conflated state in `StateFlow`/`LiveData`) until it unsubscribes.**

### UML

```mermaid
classDiagram
    class Subject {
        -observers List~Observer~
        +subscribe(Observer) void
        +unsubscribe(Observer) void
        +notifyAll() void
    }
    class Observer {
        <<interface>>
        +onUpdate(data) void
    }
    class ConcreteObserverA
    class ConcreteObserverB
    Observer <|.. ConcreteObserverA
    Observer <|.. ConcreteObserverB
    Subject --> Observer : notifies 0..*
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Subject** | The thing that *has* the data (a ViewModel, a DB table). |
| **Observer** | Anyone who wants to know when it changes (your UI). |
| `subscribe()` | "Tell me when something happens." |
| `notifyAll()` | "Something happened — here's the new value," sent to everyone. |

**The point:** the Subject holds a *list* of Observers but knows **nothing** about
what they are. Add a second screen, a logger, an analytics tracker — the Subject
never changes.

### 💻 Kotlin example

**Hand‑rolled (to see the raw mechanics):**

```kotlin
fun interface Observer { fun onUpdate(value: Int) }

class Counter {
    private val observers = mutableListOf<Observer>()
    fun subscribe(observer: Observer)   { observers += observer }
    fun unsubscribe(observer: Observer) { observers -= observer }

    var count = 0
        private set

    fun increment() {
        count++
        observers.forEach { it.onUpdate(count) }   // push to all
    }
}

val counter = Counter()
counter.subscribe { updatedCount -> println("UI shows: $updatedCount") }
counter.increment()   // UI shows: 1
```

**The modern Android way (you rarely hand‑roll it):**

```kotlin
// 🔴 Naive / Buggy: collecting without repeatOnLifecycle keeps running in background!
// lifecycleScope.launch { uiState.collect { state -> render(state) } }

// 🟢 LiveData — built-in lifecycle-aware observer
val name = MutableLiveData("Sam")
name.observe(lifecycleOwner) { updated -> textView.text = updated }

// 🟢 Kotlin Flow / StateFlow — coroutine-based observer stream
// UiState sealed interface — see §State below
val uiState = MutableStateFlow<UiState>(UiState.Loading)
lifecycleScope.launch {
    // ⚠️ repeatOnLifecycle stops collecting when the screen is STOPPED.
    // A bare lifecycleScope.launch { collect { } } keeps running in the background.
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        uiState.collect { state -> render(state) }
    }
}
```

#### The observable types in Android (which one when?)
| Type | Hot/Cold | Holds value? | Lifecycle‑aware | Best for |
|------|----------|--------------|-----------------|----------|
| **`LiveData`** | hot | ✅ latest | ✅ built‑in | simple UI state in View‑based apps |
| **`StateFlow`** | hot | ✅ latest (initial **required**) | ❌ use `repeatOnLifecycle` / `collectAsStateWithLifecycle` | UI state in Compose / modern apps |
| **`SharedFlow`** | hot | ⚙️ configurable replay | ❌ | **one‑shot events** (navigate, snackbar) |
| **cold `Flow`** | cold | ❌ (runs per collector) | ❌ | data streams from DB/network |
| **Compose `State`** | hot | ✅ | ✅ (recomposition) | local UI state inside composables |
| **RxJava `Observable`** | hot/cold | varies | ❌ (manual dispose) | legacy / complex stream operators |

Rules of thumb:
- **State that the UI renders** → `StateFlow` (Compose) or `LiveData` (Views).
- **One‑shot UI effects** (snackbar, navigation trigger) → either model them as **acknowledged fields inside `UiState`** (e.g. `val userMessage: Message?` cleared via `viewModel.onMessageShown()`, which survives both cancellation and rotation cleanly) or use a buffered `Channel` (`receiveAsFlow()`). Never use a bare `SharedFlow(replay = 0)` if dropping an emission while the UI is stopped is unacceptable, and remember in-memory channels do not survive system process death.
- **A stream of data** from Room/Retrofit → cold `Flow`, converted to `StateFlow`
  with `.stateIn(...)` at the ViewModel boundary.
- Always collect with **`repeatOnLifecycle(STARTED)`** or
  **`collectAsStateWithLifecycle()`** so collection stops in the background.

### 🔍 Step-by-step dry run / state trace (`StateFlow` + `WhileSubscribed(5_000)`)

Trace what happens when a user opens `UserScreen`, rotates the phone, and presses Home:

| Step | Lifecycle / User Event | Active Subscribers | `StateFlow` Value (`users`) | Upstream Room Query Status | Why This Matters |
|---:|---|---:|---|---|---|
| 1 | Screen enters `STARTED` | `1` | `emptyList()` → `[Sam]` | **Active** (collecting Room `Flow`) | First subscriber triggers `stateIn` to start collecting Room. |
| 2 | DB inserts `"Alex"` | `1` | `[Sam, Alex]` | **Active** (table invalidation emits) | UI recomposes automatically with 2 rows. |
| 3 | User rotates phone (old Activity hits `STOPPED` → recreated Activity hits `STARTED` ~`200 ms` later) | `0` → `1` | `[Sam, Alex]` (cached in `StateFlow`) | **Stays active** (`200 ms < 5,000 ms` timeout) | Subscriber count drops to `0` at `STOPPED` (before `DESTROYED`) and returns to `1` at `STARTED`; `WhileSubscribed(5_000)` bridges rotation without re-running SQL! |
| 4 | User presses Home (`STOPPED` for `> 5 s`) | `0` | `[Sam, Alex]` (last value retained) | **Cancelled** after `5,000 ms` | Saves battery & CPU while app is backgrounded. |
| 5 | User returns to app (`STARTED`) | `1` | `[Sam, Alex]` immediately, then fresh DB check | **Restarted** | Instant UI paint from cached value + fresh upstream sync. |

### 🔍 How Android really does it — Room → ViewModel → UI

This is the flow behind every modern Android app. **One database write repaints the
screen automatically:**

```mermaid
flowchart TD
    A[("Room table")] -->|"table invalidation →<br/>re-runs query → emits"| B[UserRepository]
    B -->|.map / .stateIn| C["UserViewModel<br/>StateFlow&lt;UiState&gt;"]
    C -->|collectAsStateWithLifecycle| D[Compose UI]
    C -->|repeatOnLifecycle + collect| E["Fragment / XML UI"]
    F[WorkManager sync] -->|INSERT| A
    G[User taps refresh] -->|INSERT| A
```

**The flow, step by step:**
1. A background sync (or a user action) **writes a row** to Room.
2. Room's invalidation tracker notices the **table** changed, **re‑runs your query**,
   and the `Flow` emits the new list. *(Invalidation is table‑level, not row‑level —
   any write to that table re‑runs the query.)*
3. The Repository maps entities → domain models and passes them along.
4. The ViewModel converts that into UI state with `.stateIn(viewModelScope, …)`.
5. Every collecting screen **re‑renders**.

*(Note: a Room `Flow` is **cold** — nothing runs until something collects it.
`stateIn` is what turns it into a hot `StateFlow` the UI can share.)*

```kotlin
@Dao interface UserDao {
    @Query("SELECT * FROM users")
    fun observeAll(): Flow<List<UserEntity>>   // ← the Subject
}

class UserViewModel(repo: UserRepository) : ViewModel() {
    val users: StateFlow<List<User>> = repo.observeUsers()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}

@Composable fun UserScreen(vm: UserViewModel = viewModel()) {
    val users by vm.users.collectAsStateWithLifecycle()   // ← the Observer
    LazyColumn { items(users) { UserRow(it) } }
}
```

> 💡 **Why `WhileSubscribed(5_000)`:** it controls when `stateIn` collects from the
> upstream Flow. Collection stops 5 seconds after the last subscriber disappears —
> long enough to bridge a rotation (so you don't re‑query), short enough that a
> backgrounded screen stops hitting the database. That's Observer lifecycle
> management in one argument.

### 🔍 How Android really does it — a click listener

The humblest Observer in the SDK, so you can see the same shape at small scale:

```mermaid
classDiagram
    class View {
        -mOnClickListener OnClickListener
        +setOnClickListener(l)
        +performClick()
    }
    class OnClickListener {
        <<interface>>
        +onClick(View)
    }
    class YourLambda
    OnClickListener <|.. YourLambda
    View --> OnClickListener : notifies on tap
```
`View` stores your listener and calls `onClick()` when tapped. It has no idea whether
you'll navigate, log, or show a dialog — **that's the decoupling.**

### 🧩 How each Android example maps onto the pattern

| Android API | **Subject** (holds state / fires events) | **Observer** | How you subscribe | How you unsubscribe |
|---|---|---|---|---|
| `LiveData` | `MutableLiveData` in a ViewModel | your `Observer` lambda | `observe(owner) { }` | **automatic** — delivery pauses at `STOPPED`, the observer is removed at `DESTROYED` |
| `StateFlow` | `MutableStateFlow` in a ViewModel | the collector | `collect { }` | when the coroutine scope cancels |
| Compose | `StateFlow` / `mutableStateOf` | the composable | `collectAsStateWithLifecycle()` | automatic on leaving composition |
| Room | the table | your `Flow` collector | return `Flow<T>` from a `@Dao` | scope cancellation |
| Clicks | a `View` | `OnClickListener` | `setOnClickListener { }` | `setOnClickListener(null)` |
| Text input | `EditText` | `TextWatcher` | `addTextChangedListener` | `removeTextChangedListener` |
| System events | the OS | `BroadcastReceiver` | `registerReceiver` | **`unregisterReceiver`** ⚠️ manual |
| Lifecycle | `Lifecycle` | `DefaultLifecycleObserver` | `lifecycle.addObserver()` | automatic on destroy |

**The test for any row:** the Subject keeps a **list of listeners** it knows nothing
about, and **pushes** to all of them on change.

> ⚠️ **Read the last two columns together** — the whole risk of Observer on Android is
> the *unsubscribe*. Modern APIs (`LiveData`, `repeatOnLifecycle`,
> `collectAsStateWithLifecycle`) automate it; older ones require manual cleanup (`registerReceiver` without `unregisterReceiver` leaks your `Activity`, while forgetting `removeTextChangedListener` when rebinding a recycled `RecyclerView.ViewHolder` stacks duplicate listeners on the same `EditText`).

### ✅ When to use
- One change must update **many** interested parties (UI ← data).
- You want **loose coupling**: the subject doesn't know who's listening.
- Event/data streams, reactive UI.

### 🚫 When to avoid
- Simple one‑to‑one calls — a direct method call is clearer.
- Uncontrolled observer chains → "who fired what?" debugging nightmares.
- **Forgetting to unsubscribe → memory leaks** (a classic Android bug — hence
  lifecycle‑aware collection).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Loose coupling subject↔observer | Leaks if you forget to unsubscribe |
| Broadcast to many at once | Notification order not guaranteed |
| Add/remove observers at runtime | Hard to trace cascading updates |

### 📱 In Android / libraries — *the backbone of reactive UI*
1. ✅ **`LiveData`** — lifecycle‑aware observable holder.
2. ✅ **Kotlin `Flow` / `StateFlow` / `SharedFlow`** — coroutine streams.
3. ✅ **RxJava `Observable` / `Flowable`** — the reactive granddaddy.
4. ✅ **`View.OnClickListener`, `OnTouchListener`** — UI event observers.
5. ✅ **`TextWatcher`** on `EditText`.
6. ✅ **`BroadcastReceiver`** — system/app event observer.
7. ✅ **`ContentObserver`** — observes `ContentProvider` data changes.
8. ✅ **`ViewTreeObserver`** — layout/scroll/draw callbacks.
9. ✅ **`DataSetObserver`** / `RecyclerView.AdapterDataObserver`.
10. ✅ **`LifecycleObserver` / `DefaultLifecycleObserver`**, `SensorEventListener`.

### Kotlin shortcut
Kotlin's `Delegates.observable` gives you a lightweight single-property observer in one line:

```kotlin
import kotlin.properties.Delegates

var score: Int by Delegates.observable(0) { _, oldValue, newValue ->
    println("Score changed: $oldValue -> $newValue")
}
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/observer>
- LiveData: <https://developer.android.com/topic/libraries/architecture/livedata>
- StateFlow/Flow: <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>

> 🔗 **What's next?** `Observer` tells dependents *when* data changed, but what if the object needs to change *how* it computes or lays out that data at runtime? That brings us to **Strategy**.

---

## Strategy

### In one line
Define a **family of interchangeable algorithms**, put each in its own class, and
**swap them at runtime** without changing the code that uses them.

### 🌍 Real‑world analogy
Google Maps **route options.** The destination is fixed; you pick a *strategy*:
drive, walk, cycle, or transit. Each computes the route differently, but the map
UI calls the same "get directions" method regardless.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** A host class (`RecyclerView`, `ValueAnimator`, `DataProcessor`) must support multiple algorithms (linear list vs. 2-column grid vs. staggered masonry) — including custom ones written by app developers years after the SDK was compiled.
- **What breaks without it:**
  - **`🔴 Naive way` (Hard-coded `when` / `if-else` inside the host):** Putting `when (layoutMode) { LIST -> ...; GRID -> ... }` inside `RecyclerView` means `RecyclerView` (already ~14,000 lines) balloons further and **you cannot add a custom carousel layout without recompiling the Android SDK**.
  - **`🟢 Pattern way` (Pluggable Strategy):** `RecyclerView` delegates all child positioning to a `LayoutManager` interface. Swapping from list to grid is a one-line assignment at runtime.
- **The invariant:** **The Context delegates the varying algorithm exclusively through the Strategy interface and contains zero conditional branches inspecting which concrete Strategy is active.**

### UML

```mermaid
classDiagram
    class DataProcessor {
        -strategy SortStrategy
        +use(SortStrategy) void
        +process(List~Int~) List~Int~
    }
    class SortStrategy {
        <<interface>>
        +sort(List~Int~) List~Int~
    }
    class AscendingSort
    class ReverseSort
    SortStrategy <|.. AscendingSort
    SortStrategy <|.. ReverseSort
    DataProcessor o--> SortStrategy : delegates to
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **DataProcessor** | The context — it has a job to do but not the *how*. |
| **SortStrategy** | The contract: *"whoever you are, you can sort a list."* |
| **AscendingSort / ReverseSort** | Interchangeable algorithms implementing `SortStrategy`. |
| `o-->` | `DataProcessor` **holds** one strategy and can swap it at any time via `use()`. |

**Notice `DataProcessor` has no `if`/`when`.** It just calls `strategy.sort(data)`. Adding a
custom sort order means adding **one strategy** and changing nothing else.

**One sentence:** *the object keeps a plug‑in algorithm and delegates to it, so
behaviour can change at runtime without touching the object.*

### 💻 Kotlin example

```kotlin
// 🔴 Naive: adding a new sort mode forces you to edit DataProcessor
// fun process(data: List<Int>, mode: String) = if (mode == "ASC") ... else ...

// 🟢 Strategy: open for extension, swappable at runtime
fun interface SortStrategy { fun sort(list: List<Int>): List<Int> }

val ascendingSort = SortStrategy { it.sorted() }              // TimSort ascending
val reverseSort   = SortStrategy { it.sortedDescending() }

class DataProcessor(private var strategy: SortStrategy) {
    fun use(strategy: SortStrategy) { this.strategy = strategy }
    fun process(data: List<Int>) = strategy.sort(data)
}

val processor = DataProcessor(ascendingSort)
println(processor.process(listOf(3, 1, 2)))   // [1, 2, 3]
processor.use(reverseSort)
println(processor.process(listOf(3, 1, 2)))   // [3, 2, 1]
```

### 🔍 Step-by-step dry run / state trace

| Step | Caller Action | `processor.strategy` Reference | Input `data` | Delegated Call | Output |
|---:|---|---|---|---|---|
| 1 | `val processor = DataProcessor(ascendingSort)` | `ascendingSort` | — | — | Context initialized with ascending strategy |
| 2 | `processor.process(listOf(3, 1, 2))` | `ascendingSort` | `[3, 1, 2]` | `ascendingSort.sort([3, 1, 2])` | `[1, 2, 3]` |
| 3 | `processor.use(reverseSort)` | `reverseSort` | — | — | Strategy swapped at runtime; `DataProcessor` unchanged |
| 4 | `processor.process(listOf(3, 1, 2))` | `reverseSort` | `[3, 1, 2]` | `reverseSort.sort([3, 1, 2])` | `[3, 2, 1]` |

### 🔍 How Android really does it — `RecyclerView.LayoutManager`

The **same** `RecyclerView`, the **same** adapter and data — change one object and
you get a completely different layout:

```mermaid
classDiagram
    class RecyclerView {
        -mLayout LayoutManager
        +setLayoutManager(lm)
    }
    class LayoutManager {
        <<abstract>>
        +onLayoutChildren()
        +scrollVerticallyBy()
    }
    class LinearLayoutManager
    class GridLayoutManager
    class StaggeredGridLayoutManager

    LayoutManager <|-- LinearLayoutManager : one column
    LayoutManager <|-- GridLayoutManager : N columns
    LayoutManager <|-- StaggeredGridLayoutManager : Pinterest style
    RecyclerView o--> LayoutManager : delegates ALL positioning
```

**The flow:** `RecyclerView` handles recycling, scrolling and touch — but when it's
time to decide *where each row goes*, it calls `mLayout.onLayoutChildren()`. It never
asks "am I a grid or a list?"

```kotlin
recyclerView.layoutManager = LinearLayoutManager(context)              // list
recyclerView.layoutManager = GridLayoutManager(context, 2)             // 2-col grid
recyclerView.layoutManager = StaggeredGridLayoutManager(3, VERTICAL)   // masonry
// Same adapter, same data — ONE line changes the entire layout algorithm.
```

> 💡 **This is Strategy's payoff:** to add a brand‑new layout (e.g. a carousel), you
> write a new `LayoutManager` — and never touch `RecyclerView`. That's also the
> **Open/Closed principle** in action.

### 🔍 How Android really does it — animation `Interpolator`

```mermaid
flowchart LR
    A["Animator<br/>t = 0.0 → 1.0"] --> B{"Interpolator<br/>getInterpolation(t)"}
    B --> C["Linear → 0.5"]
    B --> D["Accelerate → 0.25"]
    B --> E["Overshoot → 1.1 (!)"]
    C --> F[final position]
    D --> F
    E --> F
```
The animator always reports "50% of the time has passed"; the **Interpolator decides
what 50% of the way *looks* like**. Swap `LinearInterpolator` for
`OvershootInterpolator` and the motion feels completely different — with zero changes
to the animation code.

### 🧩 How each Android example maps onto the pattern

| Android API | **Context** (delegates the work) | **Strategy interface** | Concrete strategies | What varies |
|---|---|---|---|---|
| `RecyclerView` | `RecyclerView` | `LayoutManager` | `Linear`, `Grid`, `StaggeredGrid` | where each row is positioned |
| Animation | `ValueAnimator` | `TimeInterpolator` | `Linear`, `Accelerate`, `Overshoot` | how progress maps to motion |
| List updates | `ListAdapter` | `DiffUtil.ItemCallback` | your comparison rules | what counts as "the same item" |
| Item animations | `RecyclerView` | `ItemAnimator` | `DefaultItemAnimator`, custom | how add/remove animates |
| Sorting | `Collections.sort` | `Comparator` | any comparison | the ordering rule |
| Image loading | Glide/Coil request | `Transformation` | `CircleCrop`, `Blur` | how the bitmap is processed |
| Networking | OkHttp | `Authenticator`, `CookieJar` | your implementations | auth/cookie policy |
| Background work (≈) | `WorkRequest` | `BackoffPolicy` (closed 2-value enum) | `LINEAR`, `EXPONENTIAL` | retry timing |

**The test for any row:** the **Context column never changes** when you add a new
strategy — `RecyclerView`'s source doesn't grow when you write a custom
`LayoutManager`. If the caller has a `when` picking behaviour, it isn't Strategy yet.

### ✅ When to use
- You have **several ways to do one thing** and want to choose at runtime.
- You're replacing big `if/else`/`when` blocks that pick behavior.
- You want to isolate algorithm details from the code that uses them.

### 🚫 When to avoid
- Only one algorithm, unlikely to change.
- In Kotlin a single strategy is often just a **lambda / higher‑order function**
  parameter — no interface or classes needed (see shortcut).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Swap algorithms at runtime | More objects/classes |
| Removes big conditionals | Client must know the strategies |
| Open/Closed: add strategies freely | Overkill for one simple algorithm |

### 📱 In Android / libraries
1. ✅ **`RecyclerView.LayoutManager`** — `LinearLayoutManager`, `GridLayoutManager`,
   `StaggeredGridLayoutManager` are interchangeable layout *strategies*.
2. ✅ **Animation `Interpolator`** — `Linear`, `Accelerate`, `Bounce`, `Overshoot`.
3. ✅ **`RecyclerView.ItemAnimator`** — pluggable animation strategy.
4. ✅ **`DiffUtil.ItemCallback`** — strategy for computing list diffs.
5. ✅ **`Comparator`** passed to `sortedWith` / `Collections.sort`.
6. ✅ **Glide/Coil `Transformation`s** — resize/crop/blur strategies.
7. ✅ **OkHttp `Authenticator` / `CookieJar`** — pluggable strategies.
8. ✅ **`TimeInterpolator` / `TypeEvaluator`** in `ValueAnimator`.
9. ✅ **`SpanSizeLookup`** in `GridLayoutManager`.
10. ≈ **WorkManager `BackoffPolicy`** — selects linear vs. exponential retry timing (a 2-value enum switched on internally rather than an open strategy interface).

### Strategy vs State (they share a UML!)
Same structure, different **intent**. **Strategy**: the client *chooses* an
algorithm and it doesn't change itself. **State**: the object *changes its own*
behavior as its internal state transitions (states can trigger transitions).

### Kotlin shortcut — a lambda **is** a strategy

```kotlin
class DataProcessor(private val sort: (List<Int>) -> List<Int>) {
    fun process(data: List<Int>) = sort(data)
}

println(DataProcessor { it.sorted() }.process(listOf(3, 1, 2)))
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/strategy>
- Higher-order functions (Kotlin): <https://kotlinlang.org/docs/lambdas.html>

> 🔗 **What's next?** In `Strategy`, an outside caller picks the algorithm and it stays put until swapped. What if the object needs to **transition its own behavior automatically from the inside** as events happen (like `Stopped` → `Playing` → `Paused`)? That's **State**.

---

## State

### In one line
Let an object **change its behavior when its internal state changes** — as if it
switched to a different class.

### 🌍 Real‑world analogy
A **traffic light.** In the *Red* state it behaves one way (stop), then transitions
to *Green* (go), then *Yellow* (slow). The same light object behaves completely
differently depending on its current state, and each state knows what comes next.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** Screens, media players, and background jobs move through a finite lifecycle where certain actions or data fields are only valid in specific phases.
- **What breaks without it:**
  - **`🔴 Naive way` (Separate mutable flags & nullable fields):**
    ```kotlin
    // fragment
    // 🔴 3 fields = 8 possible combinations, including impossible UI states!
    var isLoading: Boolean = false
    var users: List<User>? = null
    var errorMessage: String? = null
    ```
    If a developer sets `users = list` on refresh recovery but forgets `errorMessage = null`, the UI renders the user list **and** the error banner simultaneously.
  - **`🟢 Pattern way` (Mutually exclusive State objects / `sealed interface`):** Each state (`Loading`, `Success`, `Error`) is its own type holding only the fields valid in that state, and transitions replace the entire state atomically.
- **The invariant:** **The Context is in exactly one valid State at any instant; data belonging to `StateB` cannot even be referenced while the Context is in `StateA`.**

### UML

```mermaid
classDiagram
    class MediaPlayer {
        -state PlayerState
        +clickPlay() void
    }
    class PlayerState {
        <<sealed interface>>
        +onPlay() PlayerState
    }
    class Playing
    class Paused
    class Stopped
    PlayerState <|.. Playing
    PlayerState <|.. Paused
    PlayerState <|.. Stopped
    MediaPlayer o--> PlayerState : state = state.onPlay()
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **MediaPlayer** | The object whose behaviour changes. It holds **one** current `state` and updates `state = state.onPlay()`. |
| **PlayerState** | The contract every state implements (`onPlay(): PlayerState`). |
| **Playing / Paused / Stopped** | The states — each knows what `onPlay()` does *for it*, **and returns the next `PlayerState`**. |

**The difference from Strategy** (similar diagram, different intent): with Strategy
*you* pick the algorithm from the outside and it stays put. With State, **the states transition
themselves** — `Playing.onPlay()` returns `Paused`. The object rewires its own
behaviour as it runs.

**One sentence:** *the same button does different things depending on which state
object is currently plugged in — and that state returns the state that comes next.*

### 💻 Kotlin example (sealed classes are perfect for this)

```kotlin
sealed interface PlayerState {
    fun onPlay(): PlayerState
}

data object Stopped : PlayerState {
    override fun onPlay() = Playing.also { println("▶ start") }
}
data object Playing : PlayerState {
    override fun onPlay() = Paused.also { println("⏸ pause") }
}
data object Paused : PlayerState {
    override fun onPlay() = Playing.also { println("▶ resume") }
}

class MediaPlayer {
    var state: PlayerState = Stopped
        private set
    fun clickPlay() { state = state.onPlay() }  // behavior & next state depend on current state
}
```

### 🔍 Step-by-step dry run / state trace

| Step | Event / Method Call | Current `player.state` (Before) | `state.onPlay()` Side Effect | Next `player.state` (After) |
|---:|---|---|---|---|
| 0 | `val player = MediaPlayer()` | `Stopped` | — | `Stopped` |
| 1 | `player.clickPlay()` | `Stopped` | Prints `"▶ start"` | `Playing` |
| 2 | `player.clickPlay()` | `Playing` | Prints `"⏸ pause"` | `Paused` |
| 3 | `player.clickPlay()` | `Paused` | Prints `"▶ resume"` | `Playing` |

### 🔍 How Android really does it — sealed UI state

This is the single most common modern Android pattern. **One value describes the
entire screen**, so an impossible combination (spinner *and* error at once) can't be
represented:

```mermaid
classDiagram
    class UiState {
        <<sealed interface>>
    }
    class Loading {
        <<object>>
    }
    class Success {
        +data List~User~
    }
    class Error {
        +message String
    }
    class UserViewModel {
        -_state MutableStateFlow~UiState~
    }
    class Screen

    UiState <|.. Loading
    UiState <|.. Success
    UiState <|.. Error
    UserViewModel --> UiState : emits ONE at a time
    Screen ..> UiState : when(state) - exhaustive
```

**The state machine it encodes:**
```mermaid
stateDiagram-v2
    [*] --> Loading: screen opens
    Loading --> Success: data arrives
    Loading --> Error: network fails
    Error --> Loading: user taps Retry
    Success --> Loading: pull to refresh
```

```kotlin
sealed interface UiState {
    data object Loading : UiState
    data class Success(val users: List<User>) : UiState
    data class Error(val message: String) : UiState
}

@Composable fun UserScreen(state: UiState) = when (state) {   // exhaustive!
    UiState.Loading    -> Spinner()
    is UiState.Success -> UserList(state.users)               // smart-cast
    is UiState.Error   -> ErrorView(state.message)
}
```

> 💡 **Two things the compiler now does for you:**
> 1. **No `else` branch needed** — and if you add an `Empty` state later, *every*
>    `when` that forgot it **fails to compile**. The compiler becomes your checklist.
> 2. **`state.users` only exists inside the `Success` branch** — you literally cannot
>    read data that isn't there. Compare that with the old
>    `isLoading` + `data` + `error` triple, where all three could be set at once.

### 🔍 How Android really does it — `WorkInfo.State`

```mermaid
stateDiagram-v2
    [*] --> BLOCKED: has prerequisites
    [*] --> ENQUEUED: no prerequisites
    BLOCKED --> ENQUEUED: prerequisites met
    BLOCKED --> FAILED: prerequisite failed
    BLOCKED --> CANCELLED
    ENQUEUED --> RUNNING: constraints met
    RUNNING --> SUCCEEDED: one-time work done
    RUNNING --> FAILED
    RUNNING --> ENQUEUED: retry / periodic cycle
    ENQUEUED --> CANCELLED
    RUNNING --> CANCELLED
    SUCCEEDED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```
`WorkManager` exposes this as an observable state, and what your worker is *allowed*
to do depends entirely on which state it's in — State pattern at framework scale.

**Three terminal states for one‑time work**, not one: `SUCCEEDED`, `FAILED`, and `CANCELLED` (periodic work cycles `RUNNING --> ENQUEUED` after each successful interval and only terminates on `CANCELLED`). Work chained after parent prerequisites starts in `BLOCKED` and moves to `ENQUEUED` once all prerequisites succeed. And `cancelWorkById()` works from **any** non‑terminal state — `BLOCKED`, `ENQUEUED`, or `RUNNING`.

### 🧩 How each Android example maps onto the pattern

| Android API | **Context** (has a state) | **The states** | What changes with state |
|---|---|---|---|
| Your UI | ViewModel's `StateFlow` | `sealed interface UiState`: `Loading`/`Success`/`Error` | what the screen renders |
| `WorkManager` | a `WorkInfo` | `ENQUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `BLOCKED`, `CANCELLED` | whether it can run/retry |
| Drawables | a `View` | `StateListDrawable` + `android:state_pressed` etc. | which drawable is painted |
| Bottom sheets | `BottomSheetBehavior` | `COLLAPSED`, `EXPANDED`, `HIDDEN`, `DRAGGING` | gesture handling and height |
| Lifecycle | `Lifecycle` | `INITIALIZED`→`CREATED`→`STARTED`→`RESUMED`→`DESTROYED` | which callbacks are safe |
| Playback | `MediaPlayer` | Idle, Prepared, Started, Paused, Stopped | which methods are legal |
| Motion | `MotionLayout` | start/end `ConstraintSet`s | positions and constraints |

**The test for any row:** the object's **allowed operations or output change** based
on a value it holds, and there are **defined transitions** between those values. If it
would otherwise be a long `if (isLoading) … else if (hasError) …`, State is the fix.

### ✅ When to use
- An object's behavior depends heavily on its state and it's full of
  `if (state == …)` checks.
- You have clear states with defined transitions (players, downloads, forms,
  connection status, checkout flow).

### 🚫 When to avoid
- Only 2 states with trivial differences → a boolean is fine.
- States rarely change or transitions are unclear.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Removes giant state conditionals | More classes/objects |
| Each state is isolated & testable | Overkill for few simple states |
| Transitions are explicit | Can scatter transition logic |

### 📱 In Android / libraries
1. ✅ **`Lifecycle.State`** (`CREATED`, `STARTED`, `RESUMED`…) drives behavior.
2. ✅ **`StateListDrawable`** — different drawable per view state (pressed/focused).
3. ✅ **UI state modeled as a `sealed class`** (`Loading`/`Success`/`Error`) in MVVM/MVI.
4. ✅ **`WorkManager` `WorkInfo.State`** (ENQUEUED, RUNNING, SUCCEEDED, FAILED, BLOCKED, CANCELLED).
5. ✅ **`MotionLayout`** transitions between constraint states.
6. ✅ **`MediaPlayer` playback states** (Idle, Prepared, Started, Paused, Stopped).
7. ✅ **`BottomSheetBehavior` states** (COLLAPSED, EXPANDED, HIDDEN).
8. ✅ **`ConnectivityManager`/`NetworkCallback`** available/lost states.
9. ✅ **`Camera2` session states**.
10. ✅ **`Fragment`/`View` attached/detached** behavioral states.

### Kotlin shortcut
Use `sealed interface` + exhaustive `when` to get compile-time checked state machines without allocating state objects for stateless phases (`data object Loading`).

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/state>
- Sealed classes (Kotlin): <https://kotlinlang.org/docs/sealed-classes.html>

> 🔗 **What's next?** `State` models *what phase an object is in*. What if you also want to model *the user actions or background jobs themselves* as objects so you can queue them, persist them across reboots, or undo them? That brings us to **Command**.

---

## Command

### In one line
**Turn a request into a standalone object** — so you can store it, queue it, log it,
pass it around, and undo it.

### 🌍 Real‑world analogy
A **restaurant order ticket.** The waiter writes your request on a ticket (a command
object). The ticket can be queued, passed to the kitchen, logged, or cancelled. The
waiter (invoker) doesn't cook; the chef (receiver) does. The ticket decouples them.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** A plain function call (`uploadPhoto()`) executes immediately on the current stack frame and vanishes once it returns — you cannot store a stack frame in SQLite to survive a phone reboot, delay it until Wi-Fi connects, or pop it off an Undo stack.
- **What breaks without it:**
  - **`🔴 Naive way` (Direct synchronous method call):** Calling `api.upload(file)` directly when the user taps "Post" fails immediately if the user is in an elevator without signal, and the work is lost forever if the OS kills the app.
  - **`🟢 Pattern way` (Reified Command object):** Packaging the action and its inputs into a `Command` (`WorkRequest`, `Runnable`, `EditCommand`) turns behavior into **data** that an Invoker can queue, serialize to disk, cancel by ID, or reverse.
- **The invariant:** **Every Command encapsulates everything needed to execute (and optionally undo) an action so the Invoker can trigger it without knowing the Receiver or operation details.**

### UML

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute() void
        +undo() void
    }
    class CommandInvoker {
        -history ArrayDeque~Command~
        +executeCommand(Command) void
        +undoLast() void
    }
    class StringBuilder {
        +append(String)
        +delete(Int, Int)
    }
    class InsertTextCommand
    Command <|.. InsertTextCommand
    CommandInvoker o--> Command : holds & triggers
    InsertTextCommand --> StringBuilder : mutates & reverses
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Command** | The contract: *"I am a stored action you can `execute()` and `undo()`."* |
| **InsertTextCommand** | One specific edit action, packaged as an object with its receiver (`doc`) and argument (`text`). |
| **CommandInvoker** | Whoever triggers and tracks commands (`executeCommand`, `undoLast`). |
| **StringBuilder** | The receiver that does the real work. |
| `-history` | The stack of executed `Command`s that makes **undo** possible. |

**The key move:** the Invoker holds `Command` objects, **not** references to the
Receiver. It can store them, delay them, log them, or undo them — none of which you
can do with a plain method call.

**One sentence:** *turn "do this" into an object, and suddenly you can queue it,
schedule it, retry it, and undo it.*

### 💻 Kotlin example (with undo)

```kotlin
// 🔴 Naive: direct mutation leaves no command object to undo or replay
// doc.append("Hello")

// 🟢 Command: each edit encapsulates both execute() and its inverse undo()
interface Command {
    fun execute()
    fun undo()
}

class InsertTextCommand(
    private val doc: StringBuilder,
    private val text: String
) : Command {
    override fun execute() { doc.append(text) }
    override fun undo() { doc.delete(doc.length - text.length, doc.length) }
}

class CommandInvoker {
    private val history = ArrayDeque<Command>()

    fun executeCommand(cmd: Command) {
        cmd.execute()
        history.addLast(cmd)
    }
    fun undoLast() { history.removeLastOrNull()?.undo() }
}

val doc = StringBuilder()
val invoker = CommandInvoker()
invoker.executeCommand(InsertTextCommand(doc, "Hello"))
invoker.executeCommand(InsertTextCommand(doc, " World"))
invoker.undoLast()            // back to "Hello"
```

*(Note: Command undoes work by running an **inverse operation** (`delete` undoing `append`). Saving a full-document snapshot before each edit instead of an inverse operation is the [Memento](#memento) pattern.)*

### 🔍 Step-by-step dry run / state trace

| Step | Call | `history` Stack (After) | `doc.toString()` (After) | What Happened |
|---:|---|---|---|---|
| 0 | `val doc = StringBuilder()` | `[]` | `""` | Initial empty document |
| 1 | `invoker.executeCommand(InsertTextCommand(doc, "Hello"))` | `[Insert("Hello")]` | `"Hello"` | `execute()` appends `"Hello"`; command pushed to `history` |
| 2 | `invoker.executeCommand(InsertTextCommand(doc, " World"))` | `[Insert("Hello"), Insert(" World")]` | `"Hello World"` | `execute()` appends `" World"`; command pushed to `history` |
| 3 | `invoker.undoLast()` | `[Insert("Hello")]` | `"Hello"` | Pops `Insert(" World")` and calls `undo()`, deleting last 6 chars |

### 🔍 How Android really does it — `WorkManager`

A `WorkRequest` is a command object: a unit of work that can be **queued, persisted
across reboots, retried, and cancelled** — because it's data, not a method call:

```mermaid
classDiagram
    class WorkRequest {
        +id UUID
        +constraints Constraints
        +inputData Data
    }
    class WorkManager {
        -queue
        +enqueue(WorkRequest)
        +cancelWorkById(id)
    }
    class Worker {
        <<abstract>>
        +doWork() Result
    }
    class UploadWorker

    Worker <|-- UploadWorker : the actual action
    WorkManager o--> WorkRequest : stores in a DB
    WorkRequest ..> Worker : names what to run
```

**Why turning the request into an object buys you so much:**
1. `enqueue()` **writes it to a database** — it survives the app being killed *and*
   a device reboot.
2. Constraints ("only on Wi‑Fi, only when charging") are **stored with the command**,
   so the system runs it later when they're met.
3. It can be **cancelled by ID** before it ever runs.
4. A failure can **retry with backoff** — you can re‑execute a stored command; you
   can't re‑execute a method call that already returned.

```kotlin
val upload = OneTimeWorkRequestBuilder<UploadWorker>()
    .setConstraints(Constraints.Builder()
        .setRequiredNetworkType(NetworkType.UNMETERED)
        .build())
    .build()

WorkManager.getInstance(context).enqueue(upload)   // fire and forget
WorkManager.getInstance(context).cancelWorkById(upload.id)   // possible ONLY because it's an object
```

### 🔍 How Android really does it — `Runnable` on a `Handler`

```kotlin
val task = Runnable { textView.text = "done" }   // the command object
handler.postDelayed(task, 1000)                  // queue it for later
handler.removeCallbacks(task)                    // ...or cancel it
```
`Runnable` is Java's built‑in Command interface. Because the action is an *object*,
the `Handler` can hold it in a queue, schedule it, and let you take it back out.

### 🧩 How each Android example maps onto the pattern

| Android API | **Command** (the packaged action) | **Invoker** (stores/triggers) | **Receiver** (does the work) | What the object buys you |
|---|---|---|---|---|
| `WorkManager` | `WorkRequest` | `WorkManager` queue | your `Worker` | persistence, constraints, retry, cancel |
| `Handler` | `Runnable` / `Message` | `Handler` + `MessageQueue` | your lambda | delay, reorder, cancel |
| Executors | `Runnable` / `Callable` | `ExecutorService` | your task | queueing, thread pooling |
| Coroutines | the `suspend` block | `Job` / scope | your code | structured cancellation |
| Navigation | a nav action / `Intent` | `NavController` / system | the destination | back stack, deep links |
| Room | `@Transaction` block | Room | your DAO calls | atomic commit / rollback |
| Undo UI | your undo lambda | `Snackbar` action | the model | one‑tap undo |

**The test for any row:** the action is **an object you can hold** before it runs. If
you can put it in a list, cancel it, or run it later, it's a Command — a direct method
call gives you none of that.

### ✅ When to use
- You need **undo/redo**, **queuing**, **scheduling**, **logging**, or **retry** of
  operations.
- You want to decouple the object that *invokes* an operation from the one that
  *performs* it.

### 🚫 When to avoid
- A plain function call does the job (no queue/undo/log needed).
- Simple callbacks are lighter than full command classes.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Undo/redo, queue, log, schedule | A class per operation (or lambdas) |
| Decouples invoker from receiver | More indirection |
| Compose macro‑commands | Can be overkill |

### 📱 In Android / libraries
1. ✅ **`Runnable`** posted to a `Handler`/`View.post{}`/`Executor` — a command.
2. ✅ **`WorkManager` `WorkRequest`** — a queued, persisted, retryable command.
3. ✅ **`Message` + `Handler`** — messages are commands sent to a handler.
4. ≈ **RxJava/Coroutine jobs** encapsulating deferred work.
5. ✅ **`MenuItem` actions / `OnMenuItemClickListener`**.
6. ✅ **`android.content.Intent`** — a request object dispatched to a component.
7. ≈ **Room `@Transaction`** groups operations to run/rollback as a unit.
8. ✅ **`NavController.navigate()`** actions.
9. ✅ **Undo via `Snackbar` "UNDO"** action on delete.
10. ≈ **Compose `remember { }` event lambdas** hoisted as callbacks.

### Kotlin shortcut
In Kotlin, a command without undo is simply a function value `() -> Unit` (or `suspend () -> Unit`) stored in a list or `Channel`.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/command>
- WorkManager: <https://developer.android.com/topic/libraries/architecture/workmanager>

> 🔗 **What's next?** `Command` packages a request into an object. What happens when that request needs to pass through a **pipeline of independent checkpoints** (auth, caching, logging, or nested touch views) where any checkpoint can handle or stop it? That's **Chain of Responsibility**.

---

## Chain of Responsibility

### In one line
Pass a request along a **chain of handlers** until one of them handles it — each
handler decides to process it and/or pass it on.

### 🌍 Real‑world analogy
**Customer support tiers.** Your issue goes to Tier‑1. If they can't solve it, they
escalate to Tier‑2, then Tier‑3. Each level either handles your request or passes
it up the chain.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** A request (an HTTP call in OkHttp, or a finger tap on a nested Android screen) must pass through multiple cross-cutting stages (auth, cache, gzip, logging; or parent `ScrollView` vs. child `Button`), and any stage might legitimately **short-circuit** the rest of the pipeline.
- **What breaks without it:**
  - **`🔴 Naive way` (Monolithic dispatcher):** One giant `executeRequest()` function that hard-codes auth headers, cache lookups, retry loops, and socket I/O in a single 800-line method. You can't reorder steps, inject a debug logger, or skip the network on a cache hit cleanly.
  - **`🟢 Pattern way` (Linked Handler / Interceptor Chain):** Each step implements a single `Handler` / `Interceptor` interface holding a reference to `next` (or `chain.proceed()`).
- **The invariant:** **A caller sends a request to the head of the chain without knowing which handler(s) will process, modify, or short-circuit it.**

### UML

```mermaid
classDiagram
    class Handler {
        <<abstract>>
        -next Handler
        +linkTo(Handler) Handler
        +handle(request) void
    }
    class AuthHandler
    class LogHandler
    class CacheHandler
    Handler <|-- AuthHandler
    Handler <|-- LogHandler
    Handler <|-- CacheHandler
    Handler --> Handler : next
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Handler** | The base link. Each one holds the **`next`** link wired via `linkTo()`. |
| `Handler --> Handler` | The self‑arrow that builds the chain — this is the pattern. |
| **AuthHandler / LogHandler / CacheHandler** | Individual links, each with one job. |

**Each handler makes one decision:** *handle it, or pass it to `next`* — and it may do
both, or **stop the chain entirely** by not calling `next`.

**One sentence:** *a request walks down a line of handlers until one deals with it —
and you can reorder, insert, or remove links without touching the others.*

### 💻 Kotlin example

```kotlin
abstract class Handler {
    private var next: Handler? = null
    fun linkTo(handler: Handler): Handler { next = handler; return handler }
    open fun handle(request: String) { next?.handle(request) }
}

class AuthHandler : Handler() {
    override fun handle(request: String) {
        if (request.contains("token")) println("Auth OK") else return
        super.handle(request)          // pass down the chain
    }
}
class LogHandler : Handler() {
    override fun handle(request: String) {
        println("Logging: $request"); super.handle(request)
    }
}

val chain = AuthHandler().apply { linkTo(LogHandler()) }
chain.handle("GET /users token=abc")
```

### 🔍 Step-by-step dry run / state trace (`AuthHandler` → `LogHandler`)

| Step | Input `request` | `AuthHandler.handle()` | `LogHandler.handle()` | Console Output |
|---:|---|---|---|---|
| 1 | `"GET /users token=abc"` | Contains `"token"` → prints `"Auth OK"`, calls `super.handle()` | Runs → prints `"Logging: ..."` | `"Auth OK"` then `"Logging: GET /users token=abc"` |
| 2 | `"GET /users"` (no token) | Missing `"token"` → `return` (**short-circuits!**) | **Never called** | *(nothing printed)* |
| 3 | `LogHandler` unlinked | Contains `"token"` → prints `"Auth OK"`, `next` is `null` | — | `"Auth OK"` |

### 🔍 How Android really does it — OkHttp's `Interceptor` chain

Every network call passes through a chain. OkHttp splits it into **interceptors you
add** and **internal ones it always runs**:

```mermaid
flowchart TD
    A["Your call: api.getUser()"] --> B["APPLICATION interceptors<br/>(you add these — logging, auth)"]
    B --> C["RetryAndFollowUpInterceptor"]
    C --> D["BridgeInterceptor<br/>(adds standard headers)"]
    D --> E["CacheInterceptor"]
    E --> F{"cached & fresh?"}
    F -->|YES| G["return cached<br/>⛔ downstream is SKIPPED"]
    F -->|NO| H["ConnectInterceptor"]
    H --> I["NETWORK interceptors<br/>(you add these — see the real wire)"]
    I --> J["CallServerInterceptor → server"]
    J -.->|"response unwinds back up"| A
```

**Compare Call A (Cache Miss) vs. Call B (Fresh Cache Hit) through OkHttp's chain:**

| Step | Active Interceptor | Action on Request | Calls `chain.proceed()`? | Downstream Network Hit? | Unwinding Response Path |
|---:|---|---|---|---|---|
| 1A | `AuthInterceptor` (App) | Adds `Authorization: Bearer ...` | ✅ Yes | — | Receives `200 OK` from below |
| 2A | `CacheInterceptor` (Internal) | Checks disk cache → **MISS** | ✅ Yes | ✅ **Yes** (`CallServerInterceptor` reads socket) | Writes response to disk cache, returns `200 OK` |
| 1B | `AuthInterceptor` (App) | Adds `Authorization: Bearer ...` | ✅ Yes | — | Receives cached `200 OK` |
| 2B | `CacheInterceptor` (Internal) | Checks disk cache → **FRESH HIT** | ❌ **No (Short-circuits!)** | ❌ **Skipped** (`Connect` & `CallServer` never run) | Returns cached `200 OK` immediately |

**The flow, step by step:**
1. Each interceptor decides: **handle it, modify it, or pass it on** via
   `chain.proceed(request)`.
2. Your **application** interceptor attaches an auth token, then passes along.
3. `CacheInterceptor` (internal) may **short‑circuit** — returning a cached response
   so everything below it never runs.
4. If the chain reaches the end, `CallServerInterceptor` writes to the socket.
5. The response **unwinds back up** through the interceptors that were actually
   entered.

```kotlin
OkHttpClient.Builder()
    .addInterceptor(LoggingInterceptor())        // APPLICATION: always runs once
    .addInterceptor { chain ->                   // auth
        val req = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer $token")
            .build()
        chain.proceed(req)                       // ← pass down the chain
    }
    .addNetworkInterceptor(WireLogger())         // NETWORK: runs per actual request
    .build()
```

> 💡 **Application vs network interceptor:** **Application interceptors** (`addInterceptor`) run *before* `CacheInterceptor` and `RetryAndFollowUpInterceptor`, so they are invoked once per call **even on a cache hit**, whereas they do not see internal redirects or retries handled inside `RetryAndFollowUpInterceptor`. **Network interceptors** (`addNetworkInterceptor`) sit after `CacheInterceptor` and `RetryAndFollowUpInterceptor`, so they are **skipped on cache hits** and run for every redirect/retry network round‑trip.

> 💡 **Why this is CoR and not Decorator:** a decorator *always* adds to the result.
> A CoR handler may **stop the chain entirely** (the cache hit above) — that ability
> to not call `proceed()` is the defining difference.

### 🔍 How Android really does it — touch event dispatch

Every gesture recurses **down** the view tree through `dispatchTouchEvent()`, and any
unconsumed event bubbles **back up**:

```mermaid
flowchart TD
    A["Finger touches screen"] --> B["Activity.dispatchTouchEvent()"]
    B --> C["ViewGroup.dispatchTouchEvent()"]
    C --> D{"parent.onInterceptTouchEvent(ev)?"}
    D -->|"true — parent steals gesture"| H["active child gets ACTION_CANCEL"]
    H --> J["parent.onTouchEvent(ev)"]
    D -->|"false"| F["child.dispatchTouchEvent(ev)"]
    F --> G{"OnTouchListener consumed?"}
    G -->|"true"| K["✅ done"]
    G -->|"false"| I["child.onTouchEvent(ev)<br/>(OnClickListener fires here)"]
    I -->|"true"| K
    I -->|"false — bubbles up (no ACTION_CANCEL)"| J
```

**The rules that actually matter:**
1. Dispatch is **recursive `dispatchTouchEvent()` calls**, not DOM‑style
   capture/bubble.
2. A parent gets first refusal via `onInterceptTouchEvent()`; a child can block that
   with `requestDisallowInterceptTouchEvent(true)`.
3. Inside a view, an **`OnTouchListener` is consulted before `onTouchEvent()`** — and
   `OnClickListener` fires from within `onTouchEvent()`.
4. Returning `true` on `ACTION_DOWN` **claims the whole gesture stream** — that view
   then receives the following `MOVE`/`UP` events.
5. If a parent intercepts **mid‑gesture**, the child receives **`ACTION_CANCEL`** and
   stops getting events.

> 💡 **This is why a `Button` inside a `ScrollView` sometimes won't click:** once the
> ScrollView recognises a scroll, its `onInterceptTouchEvent` returns `true`, the
> button gets `ACTION_CANCEL`, and the click never completes.

### 🧩 How each Android example maps onto the pattern

| Android API | **The chain** | **Handlers** | How a handler "stops" the chain |
|---|---|---|---|
| OkHttp | `Interceptor.Chain` | your app/network interceptors + internal ones | return a response without calling `proceed()` |
| Touch input | the view tree | each `ViewGroup` / `View` | `onInterceptTouchEvent` → true, or consume in `onTouchEvent` |
| Key events | the view tree | `dispatchKeyEvent` implementations | return `true` |
| Window insets | the view tree | `OnApplyWindowInsetsListener`s | return consumed insets |
| Compose | `Modifier` chain | each modifier node | consume the pointer event |
| Coroutines (≈) | the `Job` hierarchy | `CoroutineExceptionHandler` at root | propagates uncaught exceptions up parent jobs to the root (middle scopes don't intercept/suppress) |
| Retrofit/Gson | the factory list | each `Converter.Factory` | return non‑null (first match wins) |
| Logging | Timber's tree list | each planted `Tree` | *(no stopping — all trees run)* |

**The test for any row:** a request visits handlers **one at a time in order**, and
each can **either handle it or pass it along**. Note the last row: if *every* handler
always runs, that's a broadcast/Observer, not a chain.

### ✅ When to use
- Multiple objects may handle a request and the handler isn't known in advance.
- You want to process a request through a **pipeline** of steps.
- You want to add/reorder/remove processing steps flexibly.

### 🚫 When to avoid
- Only one handler ever → just call it.
- A request might fall off the end unhandled (make sure that's acceptable).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Decouples sender from receiver | Request may go unhandled |
| Add/reorder handlers easily | Harder to debug long chains |
| Single Responsibility per handler | Slight performance cost |

### 📱 In Android / libraries — *very common as "pipelines"*
1. ✅ **OkHttp `Interceptor` chain** — the textbook Android example; each interceptor
   handles or forwards the request/response.
2. ✅ **Touch event dispatch** — `dispatchTouchEvent` → `onInterceptTouchEvent` →
   `onTouchEvent` bubbles through the `View` hierarchy.
3. ✅ **`WindowInsets` dispatch** down the view tree.
4. ✅ **`KeyEvent` dispatch** (`dispatchKeyEvent`).
5. ✅ **Compose `Modifier` chains** (pointer input, etc.).
6. ✅ **Servlet‑style filters** in server frameworks (Ktor pipelines).
7. ✅ **`ViewGroup` event interception** decisions.
8. ≈ **Coroutine `CoroutineExceptionHandler`** propagation up the job hierarchy.
9. ✅ **Retrofit `CallAdapter`/`Converter` factory lists** (first that matches wins).
10. ↔ **Logging trees in Timber** (each planted `Tree` gets the log — closer to Composite/Observer since trees don't short-circuit).

### Note
OkHttp interceptors combine **Chain of Responsibility** (passing along the chain)
with **Decorator** (each wraps the next). Real libraries blend patterns.

### Kotlin shortcut
Chain functional interceptors with `foldRight` over a list of `(Request, (Request) -> Response) -> Response` lambdas.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/chain-of-responsibility>
- OkHttp interceptors: <https://square.github.io/okhttp/features/interceptors/>

> 🔗 **What's next?** `Chain of Responsibility` lets independent handlers decide whether the next step runs at all. What if the **exact sequence of steps is non-negotiable** (`measure` → `layout` → `draw`, or `onCreate` → `onStart` → `onResume`) and the framework only wants you to fill in the blanks? That's **Template Method**.

---

## Template Method

### In one line
Define the **skeleton of an algorithm** in a base class, but let subclasses fill in
**specific steps** without changing the overall structure.

### 🌍 Real‑world analogy
A **recipe framework** for hot drinks: *boil water → add main ingredient → pour into
cup → add condiments*. Coffee and tea follow the **same skeleton**; only the "add
main ingredient" and "add condiments" steps differ per drink.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** Framework pipelines like Android's `View` rendering (`measure` → `layout` → `draw` driven by `ViewRootImpl.performTraversals()`) or `Activity` startup require a strict, unbreakable sequence: a `View` **cannot** draw before it knows its position (`layout`), and cannot know its position before it knows its size (`measure`).
- **What breaks without it:**
  - **`🔴 Naive way` (Subclasses orchestrate the sequence themselves):** If every custom `View` had to call `measure()`, `layout()`, and `draw()` manually in its own order, a developer calling `draw()` before `measure()` would render a `0×0` invisible view or corrupt the canvas clip bounds.
  - **`🟢 Pattern way` (Final Template Method + Protected Hooks):** `View.measure(int, int)` is `final` and invokes your `onMeasure(int, int)` hook, while `ViewRootImpl.performTraversals()` drives the three tree-wide passes in order (`measure` pass → `layout` pass calling `onLayout()` → `draw` pass calling `onDraw(Canvas)`).
- **The invariant:** **The base class controls the exact execution order of steps; subclasses can customize individual steps (`onXxx`) but can never reorder or skip the skeleton.**

### UML

```mermaid
classDiagram
    class Game {
        <<abstract>>
        +play() void
        #initialize()* void
        #startPlay()* void
        #endPlay() void
    }
    class Chess
    class Soccer
    Game <|-- Chess
    Game <|-- Soccer
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Game** | The base class owning the **fixed recipe**. |
| `play()` | The **template method** — the sequence, which nobody may change. |
| `initialize()* / startPlay()*` | The abstract blanks (`*`), filled by subclasses. |
| `endPlay()` | An optional hook with a default implementation. |
| **Chess / Soccer** | Same recipe (`play()`), different step implementations. |

`play()` is the **template method** — concrete and fixed (mark it `final` in
Java, or leave it non‑`open` in Kotlin). Only the `*`‑marked steps are abstract hooks
subclasses fill in.

**Inversion of control in one picture:** the base class calls **your** methods, not
the other way round. You never call `play()`'s steps yourself — you supply them
and the parent decides when each runs.

**One sentence:** *the parent fixes the order of steps; the child fills in what each
step does.*

### 💻 Kotlin example

```kotlin
abstract class Game {
    // Template method — fixed skeleton, non-open (final) so subclasses can't reorder it:
    fun play() {
        initialize()
        startPlay()
        endPlay()
    }
    protected abstract fun initialize()
    protected abstract fun startPlay()
    protected open fun endPlay() { println("Game over") }  // hook w/ default
}

class Chess : Game() {
    override fun initialize() = println("Setup board")
    override fun startPlay() = println("White moves first")
}

Chess().play()
```

### 🔍 Step-by-step dry run / state trace

| Step | Who Calls Whom | Method Executing | Concrete Implementation | Console Output / Effect |
|---:|---|---|---|---|
| 1 | Caller → `Game` (base) | `Chess().play()` | `Game.play()` (final template) | Starts fixed 3-step algorithm |
| 2 | `Game.play()` → `Chess` | `initialize()` | `Chess.initialize()` | Prints `"Setup board"` |
| 3 | `Game.play()` → `Chess` | `startPlay()` | `Chess.startPlay()` | Prints `"White moves first"` |
| 4 | `Game.play()` → `Game` | `endPlay()` | `Game.endPlay()` (default hook) | Prints `"Game over"` |

### 🔍 How Android really does it — the `Activity` lifecycle

You never call `onCreate()`. **The framework owns the algorithm; you fill in the
blanks.** That inversion ("don't call us, we'll call you") *is* Template Method:

```mermaid
sequenceDiagram
    participant OS as Android system
    participant A as YOUR Activity
    OS->>A: onCreate(bundle)
    Note over A: you inflate the layout
    OS->>A: onStart()
    OS->>A: onResume()
    Note over A: ▶ user interacts
    OS->>A: onPause()
    OS->>A: onStop()
    OS->>A: onDestroy() (not guaranteed)
```

*(A **typical** sequence. The OS can kill the process without calling `onDestroy()`
at all — never put critical persistence there.)*

```mermaid
classDiagram
    class Activity {
        +onCreate(Bundle)
        +onStart()
        +onResume()
        +onPause()
        +onDestroy()
    }
    class AppCompatActivity
    class MainActivity {
        +onCreate(Bundle)
    }
    Activity <|-- AppCompatActivity : fills in some steps
    AppCompatActivity <|-- MainActivity : you fill in the rest
```

**The flow, step by step:**
1. The user launches your app. **The system** creates the Activity.
2. It calls the steps **in a fixed order you cannot change** — `onCreate` →
   `onStart` → `onResume`.
3. At each step, **your override** runs.
4. `super.onCreate()` matters because the base class performs required setup (such as
   restoring saved state and wiring up fragments) — and the framework **verifies you
   called it**, throwing `SuperNotCalledException` if you don't.

> 💡 **This is why lifecycle bugs happen:** you don't control *when* your code runs.
> Touch a view before `setContentView`, or start a coroutine in `onStart` without
> cancelling in `onStop`, and you've broken the template's contract.

### 🔍 How Android really does it — `View`'s draw pipeline

```mermaid
flowchart LR
    A["measure() (final)"] --> B["onMeasure()<br/>👈 you override"]
    B --> C["layout()"]
    C --> D["onLayout()<br/>👈 you override"]
    D --> E["draw()"]
    E --> F["onDraw(canvas)<br/>👈 you override"]
```
`View.measure(int, int)` is `final` and invokes your `onMeasure(int, int)` hook, while `ViewRootImpl.performTraversals()` drives three tree‑wide passes in order (`measure` pass → `layout` pass calling `onLayout()` → `draw` pass calling `onDraw(Canvas)`). A view must know its size before its position, and its position before it can paint. You customise the three hooks; the framework guarantees the sequence.

### 🧩 How each Android example maps onto the pattern

| Android API | **Template** (the fixed sequence) | **Hooks you override** | Who calls them |
|---|---|---|---|
| `Activity` | the lifecycle | `onCreate`, `onStart`, `onResume`, `onPause`… | the system (`ActivityThread`) |
| `Fragment` | the fragment lifecycle | `onCreateView`, `onViewCreated`… | `FragmentManager` |
| `View` | `measure` → `layout` → `draw` | `onMeasure`, `onLayout`, `onDraw` | `ViewRootImpl.performTraversals()` |
| `RecyclerView.Adapter` | the binding cycle | `onCreateViewHolder`, `onBindViewHolder` | `RecyclerView` |
| `Service` | the service lifecycle | `onCreate`, `onStartCommand`, `onBind`, `onDestroy` | the system |
| `Application` (≈) | process startup callback | `onCreate` (single lifecycle callback) | the system |
| `CoroutineWorker` | the work execution flow | `suspend doWork()` | `WorkManager` |
| `ContentProvider` | the CRUD contract | `onCreate`, `query`, `insert`, `update`, `delete` | system / client apps |

**The test for any row:** **a base method calls your overridden step hooks in a fixed skeleton order** that you cannot reorder yourself. Single‑method entry points like `Application.onCreate` or `BroadcastReceiver.onReceive` are closer to lifecycle callbacks (`≈`) than multi‑step template skeletons.

> 💡 This is also why **`super.` calls matter**: the base class step often does real
> work, and skipping it breaks the template (see `SuperNotCalledException`).

### ✅ When to use
- Several classes share an algorithm structure but differ in a few steps.
- You want to enforce an invariant order of steps while allowing customization.
- You're eliminating duplicated skeleton code across subclasses.

### 🚫 When to avoid
- Steps vary so much there's no common skeleton.
- **Composition (Strategy)** is often more flexible than inheritance — prefer it
  when you'd otherwise need many subclasses.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Reuse the algorithm skeleton | Inheritance‑based (rigid) |
| Enforce step order | Subclasses tied to base class |
| Hooks with sensible defaults | Can violate Liskov if misused |

### 📱 In Android / libraries — *inheritance‑heavy framework, so it's everywhere*
1. ✅ **`Activity` lifecycle** — you override `onCreate`, `onStart`, `onResume`; the
   framework calls them in a fixed order (the template).
2. ✅ **`Fragment` lifecycle** hooks (`onCreateView`, `onViewCreated`…).
3. ✅ **`RecyclerView.Adapter`** — override `onCreateViewHolder`/`onBindViewHolder`;
   RecyclerView orchestrates when they're called.
4. ✅ **`View.onMeasure` / `onLayout` / `onDraw`** — override steps of the draw pipeline.
5. ✅ **`AsyncTask`** (deprecated) — override `doInBackground`, `onPostExecute`.
6. ≈ **`Application.onCreate`** (single startup lifecycle callback).
7. ✅ **`ContentProvider.onCreate/query/insert`**.
8. ≈ **`Thread.run` / `Runnable.run`**.
9. ≈ **`BroadcastReceiver.onReceive`** (single event callback).
10. ✅ **`Service.onStartCommand`**, `JobService.onStartJob`.

### Kotlin shortcut
Prefer a higher-order function with lambda parameters over an abstract base class when you don't need inheritance state:

```kotlin
fun runGame(
    initialize: () -> Unit,
    startPlay: () -> Unit,
    endPlay: () -> Unit = { println("Game over") }
) {
    initialize()
    startPlay()
    endPlay()
}
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/template-method>
- Activity lifecycle: <https://developer.android.com/guide/components/activities/activity-lifecycle>

> 🔗 **What's next?** `Template Method` sequences steps of an algorithm. How do we step through **elements of any data structure** (an array, a tree, a SQLite `Cursor`, or a `ViewGroup`'s child views) using one uniform loop? That's **Iterator**.

---

## Iterator

### In one line
Access the elements of a collection **one by one** without exposing how the
collection stores them internally.

### 🌍 Real‑world analogy
A **TV remote's channel‑up button.** You step through channels one at a time. You
don't need to know whether channels are stored in an array, a list, or over cable —
"next" just works.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** Data lives in wildly different backing stores (contiguous arrays, linked trees, SQLite `Cursor` windows, XML pull streams, `ViewGroup` child arrays), and two loops may need to walk the **same** collection simultaneously without clobbering each other's cursor index.
- **What breaks without it:**
  - **`🔴 Naive way` (Exposing internal storage or storing cursor position inside the collection):** If `Playlist` stores `var currentIndex = 0` on itself, two nested `for` loops over the same `Playlist` increment the same counter and skip half the elements!
  - **`🟢 Pattern way` (Separate stateful `Iterator` walker):** Calling `playlist.iterator()` allocates a fresh, independent walker object holding its own `index`.
- **The invariant:** **Each `Iterator` instance owns its traversal cursor independently of the underlying `Iterable` collection and of any other active `Iterator`s.**

### UML

```mermaid
classDiagram
    class Iterable {
        <<interface>>
        +iterator() Iterator
    }
    class Iterator {
        <<interface>>
        +hasNext() Boolean
        +next() T
    }
    Iterable ..> Iterator : creates
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Iterable** | *"I can give you a walker."* (the collection) |
| **Iterator** | The walker itself — remembers where it is. |
| `hasNext()` | *"Is there more?"* |
| `next()` | *"Give me the next one and step forward."* |

**Why two types instead of one:** the collection doesn't track your position — the
**iterator** does. That's why two `for` loops can walk the same list at once without
interfering, and why the collection's internal storage stays hidden.

**One sentence:** *ask the collection for a walker, then just ask the walker for the
next item until it says there are none.*

### 💻 Kotlin example

```kotlin
class Countdown(private val start: Int) : Iterable<Int> {
    override fun iterator(): Iterator<Int> = object : Iterator<Int> {
        private var current = start
        override fun hasNext() = current > 0
        override fun next(): Int {
            if (!hasNext()) throw NoSuchElementException()
            return current--
        }
    }
}

for (n in Countdown(3)) println(n)  // 3, 2, 1 — uses the iterator
```

### 🔍 Step-by-step dry run / state trace

| Step | Loop Action (Under the Hood) | Walker `current` (Before → After) | `hasNext()` | `next()` Returns |
|---:|---|---|---|---|
| 0 | `val iterator = Countdown(3).iterator()` | `3` | — | — |
| 1 | Iteration 1 | `3 → 2` | `3 > 0` (`true`) | `3` |
| 2 | Iteration 2 | `2 → 1` | `2 > 0` (`true`) | `2` |
| 3 | Iteration 3 | `1 → 0` | `1 > 0` (`true`) | `1` |
| 4 | Loop termination check | `0` | `0 > 0` (`false`) | Loop exits cleanly (calling `next()` now throws `NoSuchElementException`) |

### 🔍 How Android really does it — `ViewGroup` KTX & `Cursor`

In Android, AndroidX Core KTX (`androidx.core.view`) adds `operator fun ViewGroup.iterator(): MutableIterator<View>` and `val ViewGroup.children: Sequence<View>` (allowing `for (child in viewGroup)` without modifying the SDK `ViewGroup` class to implement `Iterable`), and SQLite's `Cursor` acts as a row-by-row iterator over a shared-memory `CursorWindow`:

```kotlin
// 1. ViewGroup KTX iterator — walks child views without manual 0 until childCount:
for (childView in constraintLayout) {
    childView.isEnabled = false
}

// 2. SQLite Cursor — steps row by row without loading millions of rows into RAM at once:
cursor.use { c ->
    val nameCol = c.getColumnIndexOrThrow("name")   // resolve column index ONCE before loop
    while (c.moveToNext()) {
        val userName = c.getString(nameCol)
    }
}
```

### 🧩 How each Android example maps onto the pattern

| Android API | **Collection** | **The walker** | How you advance |
|---|---|---|---|
| Kotlin/Java collections | `List`, `Set`, `Map` | `Iterator` | `for (x in list)` / `hasNext()`+`next()` |
| Database results | `Cursor` | the cursor itself | `moveToNext()` |
| Lazy pipelines | `Sequence` | `Iterator` | terminal op pulls one at a time |
| Async streams | `Flow` | the collector | `collect { }` (suspending) |
| View children | `ViewGroup` | KTX `iterator()` | `for (child in viewGroup)` |
| JSON | `JSONArray` | index loop / `keys()` | manual index |
| XML | `XmlPullParser` | the parser | `next()` token by token |
| Files | `File.walk()` | a `Sequence` walker | lazy tree traversal |

**The test for any row:** you get items **one at a time** without knowing (or caring)
how they're stored — array, tree, DB rows, or a network stream.

### ✅ When to use
- You need to traverse a collection without exposing its internals.
- You want multiple simultaneous traversals, or custom traversal orders.
- Building your own collection type.

### 🚫 When to avoid
- Standard collections already give you iteration (you rarely write your own).
- A simple `for`/`forEach` over a `List` is enough.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Hides collection internals | Overkill for simple lists |
| Uniform traversal API | Extra objects for custom iterators |
| Multiple concurrent traversals | Can hide costly traversal |

### 📱 In Android / libraries
1. ✅ **`Iterator` / `Iterable`** — the entire Kotlin/Java collections framework.
2. ✅ **`Cursor`** — iterate DB query rows (`moveToNext()`).
3. ✅ **Kotlin `Sequence`** — lazy iteration.
4. ≈ **`RecyclerView`** internally traverses adapter positions.
5. ✅ **`ViewGroup.iterator()`** (KTX) to loop child views.
6. ✅ **`JSONArray` / `XmlPullParser`** token iteration.
7. ✅ **`ListIterator`** for bidirectional traversal.
8. ↔ **`Flow`/`Channel`** — asynchronous push/pull iteration (`collect`).
9. ✅ **`Bundle.keySet()` / `SparseArray` traversal**.
10. ✅ **`File.walk()`** / `walkTopDown()` directory traversal.

### Kotlin shortcut
Use `sequence { yield(item) }` to build lazy custom iterators with zero `hasNext()`/`next()` state-machine boilerplate:

```kotlin
val fibonacci = sequence {
    var current = 0
    var nextValue = 1
    while (true) {
        yield(current)
        val sum = current + nextValue
        current = nextValue
        nextValue = sum
    }
}
println(fibonacci.take(6).toList()) // [0, 1, 1, 2, 3, 5]
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/iterator>
- Kotlin sequences: <https://kotlinlang.org/docs/sequences.html>

> 🔗 **What's next?** `Iterator` walks a single collection cleanly. What happens when a screen has **many sibling widgets** (`TabLayout`, `ViewPager2`, `FloatingActionButton`, `Snackbar`, form fields) that all need to stay in sync without holding spaghetti references to each other? That's **Mediator**.

---

## Mediator

### In one line
Put a **central "hub" object** in charge of how a set of components interact, so they
don't all reference each other directly.

### 🌍 Real‑world analogy
An **air traffic control tower.** Planes don't negotiate directly with each other —
that would be chaos. They all talk to the tower (mediator), which coordinates
takeoffs and landings. Removes the tangled many‑to‑many web.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** $N$ peer components on a screen (`TabLayout`, `ViewPager2`, `EmailField`, `SubmitButton`, `FloatingActionButton`, `Snackbar`) must react to each other's state changes, and direct peer-to-peer wiring grows quadratically as $N(N - 1)$ references.
- **What breaks without it:**
  - **`🔴 Naive way` (Peers hold references to peers):** `TabLayout` imports `ViewPager2` and `ViewPager2` imports `TabLayout`. Neither widget can be reused or tested alone, and adding a 5th widget requires editing the other 4.
  - **`🟢 Pattern way` (Star topology via a Mediator):** Peers report events only to the Mediator (`TabLayoutMediator`, `CoordinatorLayout`, `SignupMediator`), which coordinates the response.
- **The invariant:** **Peer components hold zero references to one another; all cross-component coordination flows through the Mediator hub.**

### UML

```mermaid
classDiagram
    class DialogMediator {
        <<interface>>
        +onEmailChanged() void
    }
    class SignupMediator {
        +email EmailField
        +submit SubmitButton
        +onEmailChanged() void
    }
    class EmailField {
        -mediator DialogMediator
        +text String
    }
    class SubmitButton {
        +enabled Boolean
    }
    DialogMediator <|.. SignupMediator
    EmailField --> DialogMediator : notifies
    SignupMediator --> EmailField : reads text
    SignupMediator --> SubmitButton : updates enabled
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **DialogMediator / SignupMediator** | The control tower — the only object that knows the interaction rules between form fields. |
| **EmailField / SubmitButton** | Peer components that know **only** the mediator (or nothing at all), never each other. |

**Look at the arrows:** `EmailField` notifies `DialogMediator`, and `SignupMediator` updates `SubmitButton` — `EmailField` and `SubmitButton` **never reference each other**. That's the payoff — 5 components need 5 arrows instead of 20.

```mermaid
flowchart LR
    subgraph Without["❌ Without a mediator"]
        A1["View A"] <--> B1["View B"]
        A1 <--> C1["View C"]
        B1 <--> C1
        A1 <--> D1["View D"]
        B1 <--> D1
        C1 <--> D1
    end
    subgraph With["✅ With a mediator"]
        A2["View A"] --> M["Mediator"]
        B2["View B"] --> M
        C2["View C"] --> M
        D2["View D"] --> M
    end
```

**One sentence:** *components stop talking to each other and talk to one hub instead,
turning a tangled web into a simple star.*

### 💻 Kotlin example

```kotlin
fun interface DialogMediator { fun onEmailChanged() }

class SignupMediator : DialogMediator {
    lateinit var email: EmailField
    lateinit var submit: SubmitButton

    override fun onEmailChanged() {
        submit.enabled = email.text.contains("@")   // coordinates components
    }
}

class EmailField(private val mediator: DialogMediator) {
    var text = ""
        set(newValue) { field = newValue; mediator.onEmailChanged() }
}
class SubmitButton { var enabled = false }

val mediator = SignupMediator()
val email = EmailField(mediator).also { mediator.email = it }
val submit = SubmitButton().also { mediator.submit = it }
email.text = "sam"    // submit.enabled == false
email.text = "sam@"   // submit.enabled == true
```

### 🔍 Step-by-step dry run / state trace

| Step | User Action | `email.text` | Notification to Hub | Hub Rule Evaluated | `submit.enabled` |
|---:|---|---|---|---|---|
| 0 | Screen initializes | `""` | — | — | `false` |
| 1 | User types `"sam"` | `"sam"` | `mediator.onEmailChanged()` | `"sam".contains("@")` → `false` | `false` |
| 2 | User types `"sam@"` | `"sam@"` | `mediator.onEmailChanged()` | `"sam@".contains("@")` → `true` | `true` |

### 🔍 How Android really does it — `TabLayoutMediator` & `CoordinatorLayout`

`TabLayout` (from Material Components) and `ViewPager2` (from AndroidX) live in separate libraries and know nothing about each other. `TabLayoutMediator` sits between them, listening to page swipes on `ViewPager2` to move the selected tab indicator, and listening to tab taps on `TabLayout` to scroll the pager:

```kotlin
TabLayoutMediator(tabLayout, viewPager) { tab, position ->
    tab.text = "Tab ${position + 1}"
}.attach()
```

Similarly, `CoordinatorLayout` acts as a layout mediator: when a `Snackbar` slides in at the bottom of the screen, `CoordinatorLayout` notifies the `FloatingActionButton.Behavior` so the FAB translates upward to avoid being covered — without `Snackbar` ever holding a reference to `FloatingActionButton`.

### 🧩 How each Android example maps onto the pattern

| Android API | **Mediator** (the hub) | **Colleagues it coordinates** | What it prevents |
|---|---|---|---|
| `TabLayoutMediator` | the mediator itself | `TabLayout` ↔ `ViewPager2` | each widget knowing the other |
| `CoordinatorLayout` | the layout + `Behavior`s | FAB, AppBar, Snackbar, scrolling child | views hard‑coding each other's positions |
| `MotionLayout` | the `MotionScene` | all animated child views | per‑view animation wiring |
| `ViewModel` | the ViewModel | UI ↔ repositories/use cases | the View calling the data layer |
| `FragmentManager` | the manager | fragments + back stack | fragments talking directly |
| `NavController` | the controller | screens/destinations | screens knowing each other's classes |
| Shared `SharedFlow` bus | the flow | unrelated senders/receivers | direct references between features |

**The test for any row:** the colleagues **only know the hub**, never each other.
Remove the hub and they'd need direct references — that's the coupling it prevents.

> ⚠️ **The risk:** the hub knows *everything*, so a mediator can grow into a God
> object. Keep it to coordination, not business logic.

### ✅ When to use
- Many components interact in complex, tangled ways (esp. UI forms/widgets).
- You want to reuse components independently of each other.
- Interaction logic is scattered and hard to follow.

### 🚫 When to avoid
- Few components with simple interactions.
- The mediator can grow into a **God object** that knows too much.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Reduces many‑to‑many coupling | Mediator can become a God object |
| Centralises interaction logic | Single point of complexity |
| Components become reusable | |

### 📱 In Android / libraries
1. ≈ **`ViewModel`** mediates between UI and data layers (a practical mediator).
2. ✅ **`CoordinatorLayout` + `Behavior`** coordinates dependent child views
   (FAB moves when Snackbar appears).
3. ✅ **`MotionLayout`** coordinates multiple views' motion.
4. ✅ **`FragmentManager`** mediates fragment transactions/back stack.
5. ✅ **`NavController`** mediates navigation between destinations.
6. ✅ **`TabLayoutMediator`** links a `TabLayout` and `ViewPager2` (literally named!).
7. ≈ **EventBus / a shared `SharedFlow`** decoupling senders and receivers.
8. ≈ **Dagger/Hilt component** wiring the object graph.
9. ✅ **`ConstraintLayout`** mediating relative positions.
10. ✅ **`InputMethodManager`** coordinating keyboard and views.

### Mediator vs Observer / Facade
- **Observer** is one‑way broadcast (subject→observers).
- **Mediator** is multi‑directional coordination among peers.
- **Facade** simplifies a subsystem for *outside* callers; a mediator coordinates
  peers *within* the system (peers know the mediator; facade's subsystem doesn't
  know the facade).

### Kotlin shortcut
In Jetpack Compose, **state hoisting** makes the parent `@Composable` (or `ViewModel`) a natural Mediator: child composables emit events upward via lambdas and never hold references to sibling composables.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/mediator>
- TabLayoutMediator: <https://developer.android.com/reference/com/google/android/material/tabs/TabLayoutMediator>

> 🔗 **What's next?** `Mediator` coordinates live objects in memory. What happens when the Android OS **destroys your `Activity` on rotation or kills your entire app process in the background** to reclaim RAM? How do you snapshot and restore state without breaking encapsulation? That's **Memento**.

---

## Memento

### In one line
Capture an object's internal state so you can **save and restore** it later — without
exposing its internals.

### 🌍 Real‑world analogy
A **video game save point.** You save your progress (health, position, inventory)
into a save file, keep playing, and if you die you **restore** from the save. The
save file is the memento; it doesn't expose how the game engine works internally.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** Android can destroy your `Activity` on configuration change (screen rotation) or **kill your entire Linux process** while backgrounded when RAM is low — yet the user expects their half-typed search query and scroll position to still be there when they return.
- **What breaks without it:**
  - **`🔴 Naive way` (Keeping transient state only in `Activity` fields or plain `ViewModel` fields):** Plain `Activity` fields vanish on rotation; plain `ViewModel` fields survive rotation but **vanish completely on OS process death**!
  - **`🟢 Pattern way` (Opaque Memento snapshot via `Bundle` / `SavedStateHandle`):** The Originator (`Activity` / `ViewModel` / `View`) writes its minimal state into a `Bundle` Memento when backgrounded; the Caretaker (Android OS `ActivityTaskManagerService`) holds that `Bundle` outside your process and hands it back upon recreation.
- **The invariant:** **The Caretaker stores and returns the Memento snapshot opaquely without inspecting or mutating the Originator's private state structure.**

### UML

```mermaid
classDiagram
    class Editor {
        -text String
        +save() Memento
        +restore(Memento) void
    }
    class Memento {
        -state String
        +getState() String
    }
    class Caretaker {
        -history List~Memento~
    }
    Editor ..> Memento : creates
    Caretaker o--> Memento : stores
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Editor** (originator) | The object with state worth saving. |
| **Memento** | The frozen snapshot — a plain, immutable data holder. |
| **Caretaker** | Whoever *keeps* the snapshots (an undo stack, or Android itself). |

**The rule that makes it "clean":** the **Caretaker stores the memento but never
reads inside it.** Only the Editor knows what the fields mean. That's how you get
save/restore **without leaking the object's internals**.

**One sentence:** *the object hands out a sealed snapshot of itself, someone else
holds onto it, and later hands it back to be restored.*

### 💻 Kotlin example

```kotlin
data class Memento(val text: String, val cursor: Int)   // immutable snapshot

class Editor(var text: String = "", var cursor: Int = 0) {
    fun save() = Memento(text, cursor)
    fun restore(memento: Memento) { text = memento.text; cursor = memento.cursor }
}

val editor = Editor("Hello")
val checkpoint = editor.save()     // caretaker keeps this
editor.text = "Hello World"
editor.restore(checkpoint)         // back to "Hello"
```

*(Note: Making `Memento`'s state `private`/`internal` — or making `EditorMemento` a nested class of `TextEditor` with `private val text: String` — enforces strict encapsulation so the `Caretaker` (`UndoHistory`) cannot inspect or tamper with the snapshot.)*

### 🔍 Step-by-step dry run / state trace (Rotation vs. Process Death)

Trace what happens to a search screen's state (`query = "kotlin"`) across **Rotation** vs. **OS Process Death**:

| Step | Event | Plain `Activity` Field | Plain `ViewModel` Field | `SavedStateHandle` / `Bundle` (Memento) | Why |
|---:|---|---|---|---|---|
| 1 | User types `"kotlin"` | `"kotlin"` | `"kotlin"` | `"kotlin"` (in-memory map) | User is actively interacting (`RESUMED`). |
| 2 | User rotates phone | ❌ Reset to `""` | ✅ `"kotlin"` | ✅ `"kotlin"` | Old `Activity` destroyed; `ViewModel` stays in RAM; `Bundle` restored. |
| 3 | User presses Home (`onStop`) | `"kotlin"` | `"kotlin"` | ✅ Serialized to OS `Bundle` | Android snapshots `onSaveInstanceState` **when backgrounded**. |
| 4 | OS kills background process (`am kill`) | 💀 Process dead | 💀 **Wiped (`ViewModel` destroyed!)** | ✅ Held safely by Android `system_server` | Only the serialized `Bundle` Memento (and disk DB) survives outside your process. |
| 5 | User reopens app from Recents | ❌ `""` (unless read from `Bundle`) | ❌ `""` (fresh `ViewModel`) | ✅ **Restores `"kotlin"`!** | New process + new `ViewModel` receives restored `SavedStateHandle`. |

### 🔍 How Android really does it — saving state

Android can destroy your Activity (rotation) or your whole **process** (low memory)
and later rebuild the screen. Memento is how the user never notices — but the two
cases work differently:

**Case 1 — configuration change (rotation).** The Activity is destroyed and recreated
immediately, in the same process:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Activity
    participant B as Bundle (the memento)
    participant OS as System

    U->>A: types "hello", scrolls
    OS->>A: onSaveInstanceState(bundle)
    A->>B: put text, scroll position
    Note over A: ❌ Activity destroyed
    OS->>A: onCreate(savedInstanceState)
    B-->>A: read text, scroll position
    A->>U: screen looks untouched ✅
```

**Case 2 — process death.** ⚠️ The key thing beginners get wrong: **Android does not
call `onSaveInstanceState()` at the moment it kills you.** The snapshot was already
taken earlier — when your Activity became stoppable (roughly, when you backgrounded
the app). The kill itself happens **with no lifecycle callbacks at all**; the saved
`Bundle` is simply handed back if the user returns to a still‑restorable task.

**Which tool for which kind of death:**

| Tool | Survives rotation | Survives process death | Best for |
|------|:-----------------:|:----------------------:|----------|
| `ViewModel` | ✅ | ❌ | in‑memory UI state, ongoing work |
| `SavedStateHandle` | ✅ | ✅ * | small critical state (a search query, an ID) |
| `onSaveInstanceState` | ✅ | ✅ * | View‑system state (scroll, text) |
| `rememberSaveable` | ✅ | ✅ * | Compose local state |
| Room / DataStore | ✅ | ✅ | real user data |

\* **Conditions apply:** the task must still be restorable (not swiped away by the
user), and the values must be `Parcelable`/`Bundle`‑saveable and **small** — a
`Bundle` is not a database. Anything large or long‑lived belongs in Room/DataStore.

```kotlin
// The modern memento — survives BOTH rotation and process death:
class SearchViewModel(private val handle: SavedStateHandle) : ViewModel() {
    var query: String
        get() = handle["query"] ?: ""
        set(value) { handle["query"] = value }   // written to the memento
}
```

> 💡 **The classic bug:** a plain `ViewModel` field survives rotation but **not**
> process death — so it works on your dev device and silently loses data for a user
> who backgrounds the app while the system is low on memory.
> **How to test it properly:** background the app, then run
> `adb shell am kill <your.package>` and reopen it. *(Developer options →
> "Don't keep activities" only simulates Activity recreation, **not** process death.)*

### 🧩 How each Android example maps onto the pattern

| Android API | **Originator** (owns the state) | **Memento** (the snapshot) | **Caretaker** (holds it) |
|---|---|---|---|
| `onSaveInstanceState` | your `Activity`/`Fragment` | the `Bundle` | the Android system |
| `SavedStateHandle` | your `ViewModel` | the saved‑state `Bundle` | `SavedStateRegistry` |
| `rememberSaveable` | a composable | the saved value | Compose's saveable registry |
| `View.onSaveInstanceState()` | a `View` (e.g. `EditText`) | a `Parcelable` | the parent hierarchy |
| `LayoutManager.onSaveInstanceState()` | `RecyclerView`'s layout manager | scroll position state | the `RecyclerView` |
| Navigation results | a destination | the saved‑state map | `NavBackStackEntry` |
| Undo stack (yours) | your editor/model | a `data class` snapshot | your `ArrayDeque` |

**The test for any row:** the Caretaker **stores the snapshot without reading it**.
Android holds your `Bundle` while the task remains in Recents across background process death (until device reboot or user task swipe) without ever interpreting your keys — only your
code knows what they mean. That's the encapsulation Memento preserves.

### ✅ When to use
- You need **undo/redo**, snapshots, or checkpoints.
- You must save/restore state **without breaking encapsulation**.

### 🚫 When to avoid
- Saving lots of large snapshots → high memory use (and on Android, `TransactionTooLargeException` if the Binder `Bundle` buffer exceeds ~`500 KB–1 MB` shared across transactions).
- The state is trivial or easily recomputed.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Undo/redo & snapshots | Memory cost of many mementos |
| Preserves encapsulation | Caretaker must manage lifecycle |
| Simple to reason about | Deep state = expensive copies |

### 📱 In Android / libraries — *this is "save/restore instance state"*
1. ✅ **`onSaveInstanceState(Bundle)` / `onRestoreInstanceState`** — the canonical
   Android memento (survives rotation/process death).
2. ✅ **`SavedStateHandle`** in `ViewModel` — modern saved state.
3. ✅ **`Parcelable` / `Bundle`** — the snapshot containers.
4. ✅ **`View.onSaveInstanceState()`** returning `Parcelable` state.
5. ✅ **`Fragment` saved state / back stack state**.
6. ✅ **`rememberSaveable {}`** in Jetpack Compose.
7. ✅ **Navigation `SavedStateHandle` for results between screens**.
8. ✅ **`EditText` text/selection restoration**.
9. ✅ **`RecyclerView.LayoutManager.onSaveInstanceState()`** (scroll position).
10. ≈ **DataStore/SharedPreferences snapshots** of app state.

### Kotlin shortcut
Use `data class` `.copy()` to create immutable in-memory Memento snapshots in one expression, and `@Parcelize` (`kotlinx-parcelize`) to make them `Bundle`-saveable without boilerplate.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/memento>
- Saving UI state: <https://developer.android.com/topic/libraries/architecture/saving-states>

> 🔗 **What's next?** The last three patterns — **Visitor**, **Interpreter**, and **Null Object** — are specialized tools. First up: how do annotation processors (Room, Hilt) and Android Lint run dozens of new checks across a fixed set of syntax-tree types without editing those types? That's **Visitor**.

---

## Visitor

### In one line
**Add new operations to a group of object types without modifying those types** — by
moving the operation into a separate "visitor" object.

### 🌍 Real‑world analogy
A **tax auditor** visiting different businesses. A restaurant, a farm, and a bank
each get audited differently. Instead of teaching every business how to compute its
own taxes, one *auditor* (visitor) knows how to handle each type it visits.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** In compilers, annotation processors (KSP/KAPT), and bytecode tools (ASM), the **element types** (classes, functions, annotations, instructions) are fixed by the language specification, while **new operations** (Room DAO generation, Hilt DI validation, custom Lint rules) are added constantly by external plugins.
- **What breaks without it:**
  - **`🔴 Naive way` (Adding a method to every element class for every new tool):** You cannot edit Kotlin's `KSClassDeclaration` source code every time you write a new Room or Hilt code generator, and scattering `if (node is ...)` without exhaustiveness checks misses subtypes.
  - **`🟢 Pattern way` (Double-dispatch `Visitor` — or `sealed` + `when` in app code):** Each element exposes a single `accept(visitor)` method that dispatches back to `visitor.visitXxx(this)`.
- **The invariant:** **Adding a new Visitor operation requires zero edits to any Element class, and the compiler enforces that every Visitor handles every Element subtype.**

### UML

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +accept(ShapeVisitor) Double
    }
    class Circle
    class Rect
    class ShapeVisitor {
        <<interface>>
        +visitCircle(Circle) Double
        +visitRect(Rect) Double
    }
    class AreaVisitor
    class PerimeterVisitor
    Shape <|.. Circle
    Shape <|.. Rect
    ShapeVisitor <|.. AreaVisitor
    ShapeVisitor <|.. PerimeterVisitor
    Circle ..> ShapeVisitor : accept calls visitCircle
    Rect ..> ShapeVisitor : accept calls visitRect
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Shape** | The data types (`Circle`, `Rect` — stable, you rarely add new ones). |
| **ShapeVisitor** | An **operation** bundled as an object (`AreaVisitor`, `PerimeterVisitor`). |
| `accept(visitor)` | The handshake: *"here I am — call `visitCircle(this)` or `visitRect(this)` for my type."* |

**The double dispatch, step by step:**
1. You call `shape.accept(areaVisitor)` — but you don't know at the call site if `shape` is a `Circle` or `Rect`.
2. `Circle.accept()` runs and calls `visitor.visitCircle(this)` — **now the concrete type is known**.
3. `AreaVisitor.visitCircle(Circle)` executes. Two hops, no `if`/`is` checks.

**One sentence:** *add a new operation by writing one new Visitor class, without
editing any of the data classes.* The trade‑off: adding a new **type** means editing
**every** visitor — which is exactly why Kotlin's `sealed` + `when` usually wins.

### 💻 Kotlin example

```kotlin
interface ShapeVisitor {
    fun visitCircle(circle: Circle): Double
    fun visitRect(rect: Rect): Double
}
interface Shape { fun accept(visitor: ShapeVisitor): Double }

class Circle(val radius: Double) : Shape {
    override fun accept(visitor: ShapeVisitor) = visitor.visitCircle(this)
}
class Rect(val width: Double, val height: Double) : Shape {
    override fun accept(visitor: ShapeVisitor) = visitor.visitRect(this)
}

class AreaVisitor : ShapeVisitor {
    override fun visitCircle(circle: Circle) = Math.PI * circle.radius * circle.radius
    override fun visitRect(rect: Rect) = rect.width * rect.height
}
// Add a PerimeterVisitor later WITHOUT touching Circle/Rect.
```

### 🔍 Step-by-step dry run / state trace (Double Dispatch)

| Step | Call Site | Compile-Time Receiver Type | Runtime Dispatch Target | Result |
|---:|---|---|---|---|
| 1 | `val shape: Shape = Circle(2.0)` | `Shape` | — | Holds `Circle(radius = 2.0)` |
| 2 | `shape.accept(areaVisitor)` | `Shape.accept(ShapeVisitor)` | **1st dispatch:** `Circle.accept(areaVisitor)` | Inside `Circle`, `this` is statically typed as `Circle` |
| 3 | `visitor.visitCircle(this)` | `ShapeVisitor.visitCircle(Circle)` | **2nd dispatch:** `AreaVisitor.visitCircle(Circle)` | Computes `Math.PI * 2.0 * 2.0 = 12.566...` |

### 🔍 How Android really does it — KSP, Android Lint & ASM

When Room or Hilt processes your `@Dao` or `@HiltViewModel` annotations at build time, Kotlin Symbol Processing (KSP) exposes a **program symbol/declaration tree** (`KSClassDeclaration`, `KSFunctionDeclaration`, `KSPropertyDeclaration`). Processors like Room and Hilt traverse these declarations using KSP visitors (often via AndroidX `XProcessing` under the hood). Extending convenience base classes like `KSVisitorVoid` provides default no-op methods for every node type (trading away compile-time exhaustiveness for convenience so you only override the declarations you care about):

```kotlin
// How KSP processors inspect declaration symbols using KSVisitorVoid:
class DaoVisitor : KSVisitorVoid() {
    override fun visitClassDeclaration(classDeclaration: KSClassDeclaration, data: Unit) {
        // Inspect @Dao class declaration and visit all its declared functions:
        classDeclaration.getDeclaredFunctions().forEach { it.accept(this, Unit) }
    }
}
```

### 🧩 How each Android example maps onto the pattern

| Tool | **Element** (visited types) | **Visitor** | What it computes |
|---|---|---|---|
| KSP / annotation processing | `KSClassDeclaration`, `KSFunctionDeclaration` | `KSVisitor` | generated code (Room, Hilt, Moshi) |
| KAPT / `javax.lang.model` | `Element`, `TypeMirror` | `ElementVisitor`, `TypeVisitor` | generated code |
| Android Lint | UAST/PSI nodes | `UElementHandler` | lint warnings |
| Gradle/AGP transforms | bytecode | ASM `ClassVisitor`, `MethodVisitor` | instrumented classes |
| HTML/XML parsing | DOM nodes | Jsoup `NodeVisitor` | extracted data |
| Compose compiler | IR nodes | IR transformers | rewritten composables |

**The test for any row:** the **set of types is stable** (a language's AST rarely
changes) while **new operations keep arriving** (a new lint check, a new code
generator). That's exactly when Visitor pays off — and why it lives in tooling rather
than app code.

> 💡 **In app code, use `sealed` + `when` instead.** You get the same exhaustive
> dispatch with none of the double‑dispatch boilerplate.

### ✅ When to use
- A stable set of types needs **many unrelated operations** added over time.
- You want to keep the operations separate from the data classes.

### 🚫 When to avoid
- The set of types **changes often** — every new type forces editing every visitor
  (Visitor makes adding *operations* easy but adding *types* hard).
- In Kotlin, `sealed class` + `when` is usually simpler and safer.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Add operations without editing types | Adding a new type breaks all visitors |
| Gather related behavior in one place | Verbose double‑dispatch boilerplate |
| | Breaks type encapsulation somewhat |

### 📱 In Android / libraries
1. ✅ **Annotation processors** (Room, Hilt, Moshi) traverse the Java/Kotlin element
   tree using the `javax.lang.model` **`ElementVisitor`**.
2. ✅ **Kotlin compiler / KSP / KAPT** AST visitors (`KSVisitor`).
3. ✅ **Lint checks** (`UAST`/PSI visitors) walking the syntax tree.
4. ✅ **`TypeVisitor`** in the annotation processing API.
5. ✅ **XML/HTML DOM traversal visitors** (Jsoup `NodeVisitor`).
6. ✅ **Gradle/AGP bytecode transforms** (ASM `ClassVisitor`, `MethodVisitor`).
7. ✅ **Protobuf/JSON schema walkers**.
8. ✅ **Compose compiler IR transforms**.
9. ↔ **RecyclerView `DiffUtil`** (closer to Strategy; compares pairs rather than double-dispatching across a type hierarchy).
10. ≈ **`android.view.View` accessibility traversal** callbacks.

> Visitor is **rare in day‑to‑day app code** — it shows up mostly in
> compilers, code generators, and static‑analysis tools. In app code, prefer
> `sealed class` + `when`.

### Kotlin shortcut
`sealed class` + `when` gives you visitor‑like *exhaustive* dispatch with far less
code — the compiler forces you to handle every subtype:

```kotlin
sealed interface Shape
data class Circle(val radius: Double) : Shape
data class Square(val side: Double) : Shape

fun area(shape: Shape) = when (shape) {   // exhaustive — no else needed
    is Circle -> Math.PI * shape.radius * shape.radius
    is Square -> shape.side * shape.side
}
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/visitor>

> 🔗 **What's next?** `Visitor` walks an existing syntax tree. What if your app needs to **define and evaluate its own mini-language** (like search filter expressions, math formulas, or SQL queries)? That's **Interpreter**.

---

## Interpreter

### In one line
Define a **grammar** for a small language and an interpreter that evaluates
sentences written in it.

### 🌍 Real‑world analogy
**Sheet music.** The notes on the page are a language; a musician (the interpreter)
reads the symbols and turns them into sound according to fixed rules.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** Users or configuration files sometimes supply dynamic rules as strings or trees (`"(price < 50) AND (category == 'books')"`, regexes, SQL queries, date format patterns) that cannot be hard-coded at compile time.
- **What breaks without it:**
  - **`🔴 Naive way` (Ad-hoc `String.split()` with fragile nested `if/else`):** Splitting expressions by `" "` breaks as soon as parentheses or operator precedence appear (`(2 + 3) * 4`).
  - **`🟢 Pattern way` (Composable Grammar AST):** Each grammar rule (`Num`, `Add`, `Mul`) is an `Expression` node that recursively evaluates its children.
- **The invariant:** **Every `Expression` node — whether a leaf terminal (`Num`) or a composite non-terminal (`Add`, `Mul`) — evaluates to a value of the target type via the same `eval()` contract.**

### UML

```mermaid
classDiagram
    class Expr {
        <<interface>>
        +eval() Int
    }
    class Num {
        +number Int
        +eval() Int
    }
    class Add {
        +left Expr
        +right Expr
        +eval() Int
    }
    class Mul {
        +left Expr
        +right Expr
        +eval() Int
    }
    Expr <|.. Num
    Expr <|.. Add
    Expr <|.. Mul
    Add o--> Expr : left, right
    Mul o--> Expr : left, right
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Expr** | Anything that can be evaluated to an `Int` via `eval()`. |
| **Num** | A leaf terminal — just a number. |
| **Add / Mul** | Non‑terminal nodes that **hold two child `Expr`s** (`left`, `right`). |

**Look at the `o-->` arrows:** an `Add` or `Mul` contains `Expr`s, which may
themselves be `Add` or `Mul` nodes. That's a **tree** — so this is Composite applied to grammar
rules.

`(2 + 3) * 4` becomes:
```text
      Mul
     /   \
   Add    Num(4)
  /   \
Num(2) Num(3)
```
Calling `eval()` on the root recurses down and the answer bubbles up.

**One sentence:** *each grammar rule becomes a class that knows how to evaluate
itself, and nesting them forms the sentence.*

### 💻 Kotlin example

```kotlin
fun interface Expr { fun eval(): Int }

class Num(val number: Int) : Expr { override fun eval() = number }
class Add(val left: Expr, val right: Expr) : Expr { override fun eval() = left.eval() + right.eval() }
class Mul(val left: Expr, val right: Expr) : Expr { override fun eval() = left.eval() * right.eval() }

// (2 + 3) * 4
val tree = Mul(Add(Num(2), Num(3)), Num(4))
println(tree.eval())   // 20
```

### 🔍 Step-by-step dry run / state trace

| Step | Node Evaluated | Recursive Child Calls | Computed Value |
|---:|---|---|---:|
| 1 | `Mul(Add(Num(2), Num(3)), Num(4)).eval()` | Calls `left.eval()` (`Add`) and `right.eval()` (`Num(4)`) | Waits for children |
| 2 | `Add(Num(2), Num(3)).eval()` | Calls `Num(2).eval()` (`2`) + `Num(3).eval()` (`3`) | `5` |
| 3 | `Num(4).eval()` | Leaf terminal returns `number` | `4` |
| 4 | Root `Mul` combines results | `5 * 4` | `20` |

### 🔍 How Android really does it — SQLite, `Regex`, and `UriMatcher`

In Android, you rarely write a custom Interpreter from scratch, but you pass mini-language strings to SDK interpreters constantly:
- **Room + SQLite:** Room validates your `@Query("SELECT * FROM users WHERE age > :minAge")` SQL grammar at compile time, and SQLite's bytecode interpreter (`vdbe`) evaluates the parsed query plan at runtime.
- **`UriMatcher`:** Parses `content://authority/users/#` wildcards (`#` for numbers, `*` for text) into a trie of path tokens and evaluates incoming `Uri`s against it.

### 🧩 How each Android example maps onto the pattern

| Android API | **The language** | **Who interprets it** | Example |
|---|---|---|---|
| `Pattern` / `Regex` | regular expressions | the regex engine | `"\\d{4}-\\d{2}"` |
| Room / SQLite | SQL | the SQLite engine | `SELECT * FROM users WHERE age > :n` |
| `DateTimeFormatter` | date patterns | the formatter | `"yyyy-MM-dd"` |
| `String.format` | format specifiers | the formatter | `"%,.2f"` |
| `UriMatcher` | URI path patterns | the matcher | `content://authority/users/#` |
| `Html.fromHtml()` | a subset of HTML | the parser | `"<b>bold</b>"` |
| `MotionLayout` | XML motion scenes | the layout engine | keyframes/transitions |

**The test for any row:** there's a **mini‑language in a string** and something that
**evaluates it at runtime** by walking its grammar.

> 💡 **You'll almost always be a *consumer* of these, not an author.** Writing your own
> interpreter is rare — and past a simple grammar, reach for a parser generator.

### ✅ When to use
- You have a simple, well‑defined language/grammar to evaluate repeatedly
  (formulas, rules engines, query filters, search syntax).

### 🚫 When to avoid
- The grammar is complex → use a real **parser generator** (ANTLR) instead.
- You only need to parse once or twice → a hand‑written parser is simpler.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Easy to extend the grammar | Class per grammar rule → explodes |
| Grammar maps cleanly to classes | Poor performance for complex grammars |
| | Hard to maintain at scale |

### 📱 In Android / libraries
1. ✅ **`java.util.regex.Pattern`** — regular expressions are interpreted.
2. ✅ **Room / SQLite** interprets SQL query strings.
3. ≈ **`SpannableStringBuilder` + markup** interpretation.
4. ✅ **`Html.fromHtml()`** interprets a subset of HTML.
5. ✅ **`DateTimeFormatter` / `SimpleDateFormat`** patterns (`"yyyy-MM-dd"`).
6. ✅ **`String.format` / `MessageFormat`** format strings.
7. ✅ **ContentProvider URI matching (`UriMatcher`)**.
8. ✅ **JSONPath / query DSLs** in libraries.
9. ✅ **Search query parsers** (e.g., in‑app filter syntax).
10. ≈ **Expression evaluation in animation/`MotionLayout` keyframes**.

> Like Visitor, Interpreter is **uncommon in app code**. You *use* interpreters
> (regex, SQL, date patterns) far more than you *write* them.

### Kotlin shortcut
Model AST nodes as a `sealed interface Expr` with `infix` builder functions so expressions read like natural syntax (`(Num(2) plus Num(3)) times Num(4)`).
> ⚠️ **Precedence gotcha:** All Kotlin `infix` functions share the **exact same precedence** and evaluate strictly left‑to‑right (`Num(2) plus Num(3) times Num(4)` evaluates as `(2 + 3) * 4 = 20`), so always use explicit parentheses `Num(2) plus (Num(3) times Num(4))` when mixing operators!

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/interpreter>

> 🔗 **What's next?** Finally, what is the cleanest way to handle an **optional collaborator** (like disabling Firebase Analytics in debug builds or passing a default callback) without cluttering every file with `if (analytics != null)`? That's **Null Object**.

---

## Null Object

### In one line
Provide a **do‑nothing object** with the expected interface instead of returning
`null` — so callers never need null checks.

### 🌍 Real‑world analogy
A **substitute teacher who just supervises.** Class still "has a teacher," so the
schedule/code doesn't special‑case an empty slot — the stand‑in safely does nothing
meaningful.

### Why it exists (Forcing constraint & invariant)
- **The forcing constraint:** Optional cross-cutting collaborators (analytics, crash reporting, debug loggers, item animators) are called from hundreds of screens, and disabled in debug builds or unit tests.
- **What breaks without it:**
  - **`🔴 Naive way` (Nullable collaborator or `if (BuildConfig.DEBUG)` everywhere):** Every call site must write `if (!BuildConfig.DEBUG) analytics?.track(...)`. Forgetting the check in one place causes side effects in unit tests or litters 200 ViewModels with environment checks.
  - **`🟢 Pattern way` (Singleton `object NoOpAnalytics` bound via DI):** Callers receive a non-null `Analytics` interface and call `analytics.track("open")` unconditionally.
- **The invariant:** **The Null Object honors the full type contract of the interface as a safe, side-effect-free no-op so callers require zero conditional branches.**

### UML

```mermaid
classDiagram
    class Analytics {
        <<interface>>
        +track(event) void
    }
    class FirebaseAnalyticsTracker {
        +track(event) void
    }
    class NoOpAnalytics {
        +track(event) void
    }
    Analytics <|.. FirebaseAnalyticsTracker
    Analytics <|.. NoOpAnalytics
    Client ..> Analytics : never checks for null
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Analytics** | The contract both the real and the do‑nothing version implement. |
| **FirebaseAnalyticsTracker** | The real production implementation wrapping the analytics SDK. |
| **NoOpAnalytics** | Same interface, empty bodies — a **safe placeholder**. |
| **Client** | Calls `track()` and **never checks for null**. |

`NoOpAnalytics` implements the same interface but its methods are **intentionally
empty** — so the client can call it unconditionally.

**The point:** the client's code has **no `if` and no `?.`** — because there's always
*an* object there. "Nothing happens" becomes a legitimate behaviour rather than a
special case sprinkled through your codebase.

**One sentence:** *replace `null` with a real object that safely does nothing, and
every null check disappears.*

### 💻 Kotlin example

```kotlin
interface Analytics { fun track(event: String) }

class FirebaseAnalyticsTracker : Analytics {
    override fun track(event: String) { /* real logging */ }
}

// Null Object: same interface, does nothing — no null checks needed.
object NoOpAnalytics : Analytics {
    override fun track(event: String) { /* intentionally empty */ }
}

// In debug builds or tests, inject NoOpAnalytics instead of null:
val analytics: Analytics = if (isRelease) FirebaseAnalyticsTracker() else NoOpAnalytics
analytics.track("open")   // always safe — never NPEs, never `?.`
```

### 🔍 Step-by-step dry run / state trace

| Build Variant / Environment | DI Binding Provided for `Analytics` | Caller Executes | Runtime Action | Null Check Needed at Call Site? |
|---|---|---|---|---|
| Production (`isRelease = true`) | `FirebaseAnalyticsTracker()` | `analytics.track("open")` | Sends `"open"` packet to Firebase | ❌ No |
| Debug / Unit Test (`isRelease = false`) | `NoOpAnalytics` | `analytics.track("open")` | Returns immediately (no-op) | ❌ No |

### 🔍 How Android really does it — Timber, `emptyList()`, & Compose `{}`

In Android, `Timber.d("Loaded")` is safe to call even in a release build where zero `Tree`s are planted because Timber's root forest acts as a Null Object when empty. Likewise, Jetpack Compose uses Null Object defaults for **event callbacks** (`onDismiss: () -> Unit = {}`) so callers and internal modifiers never branch on `null` — whereas **optional UI slot parameters** (such as `label: (@Composable () -> Unit)? = null` on `TextField`) intentionally use `null` instead of an empty composable `{}` because the presence or absence of the slot changes layout padding and measurement!

### 🧩 How each Android example maps onto the pattern

| Android case | **Interface** | **Real implementation** | **Null Object** |
|---|---|---|---|
| Analytics in debug builds | `Analytics` | `FirebaseAnalyticsTracker` | `object NoOpAnalytics` |
| Logging | Timber | a planted `DebugTree` | **no trees planted** → calls no‑op |
| Empty lists | `List<T>` | a populated list | `emptyList()` |
| Disabling animation | `ItemAnimator` | `DefaultItemAnimator` | a custom no‑op animator |
| Callbacks you must supply | `TextWatcher` | your real logic | empty overrides / your own no‑op `TextWatcher` |
| Compose events | `() -> Unit` | your handler | `{}` (an empty lambda) |
| DI variants | any interface | prod binding | a `NoOp*` binding in debug/test |

**The test for any row:** you can call it **unconditionally** — no `null` check, no
`if (enabled)`. The "nothing happens" case is a real object honouring the contract.

> ⚠️ **The trade‑off:** a silent no‑op can hide a misconfiguration (you think analytics
> is on, it isn't). Reserve it for genuinely optional collaborators, and consider
> logging once at startup which implementation was bound.

### ✅ When to use / 🚫 When to avoid
- ✅ A collaborator is optional and you want to avoid scattering `?.`/`null` checks
  (loggers, analytics, callbacks, empty states).
- 🚫 When "absent" genuinely needs different handling — hiding it behind a no‑op can
  swallow real problems. In Kotlin, **nullable types + `?.`** are often clearer.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Removes null checks | Can hide bugs (silent no‑op) |
| Safer default behavior | Extra class per no‑op |
| Cleaner call sites | Not always clearer than `?.` |

### 📱 In Android / libraries
1. ✅ **`View.OnClickListener` set to a no‑op** / empty callbacks.
2. ✅ **`RecyclerView.Adapter` `EMPTY`‑style adapters** for empty states.
3. ✅ **No‑op `TextWatcher`** base with empty overrides.
4. ✅ **Timber with no planted trees** — logging calls safely do nothing.
5. ✅ **`Collections.emptyList()` / `emptyMap()`** — safe empty stand‑ins.
6. ≈ **Kotlin `?.` + no‑op lambdas `{}`** — the idiomatic equivalent.
7. ✅ **`ItemAnimator` no‑op implementations** to disable animations.
8. ✅ **Dagger/Hilt binding a `NoOp*` implementation** in debug/test variants.

### Kotlin shortcut
Use `object NoOp...` (a singleton declaration) for multi-method interfaces, or a default empty lambda `val onDismiss: () -> Unit = {}` for single-function callbacks.

### 📚 Learn more
- Overview: <https://en.wikipedia.org/wiki/Null_object_pattern>

> 🔗 **Curiosity Bridge — What happens when you combine these behavioral patterns into a whole screen?**
> Look at the building blocks you now have:
> - **[State](#state)** (`sealed interface UiState`) models *what the screen looks like right now*.
> - **[Observer](#observer)** (`StateFlow` + `collectAsStateWithLifecycle`) pushes every state change to Compose automatically.
> - **[Command](#command)** (`sealed interface UiIntent` / event functions) packages *what the user just did*.
> - **[Memento](#memento)** (`SavedStateHandle`) keeps critical state alive across OS process death.
>
> Put those four together in a single unidirectional loop (`Intent` → `ViewModel` → `StateFlow<UiState>` → `UI`), and you have just invented **MVVM** and **MVI**. Let's see how Android's full-screen architectures snap together in **[06 · Architectural Patterns](06-architectural-patterns.md)**.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [04 · Structural](04-structural-patterns.md) | [README](README.md) | [06 · Architectural](06-architectural-patterns.md) |
