# 05 · Behavioral Patterns

> **Behavioral patterns** are about **how objects communicate and divide
> responsibility** — who talks to whom, who reacts to what, and how work flows
> between objects.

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

## Observer

### In one line
When one object changes, **all its dependents are notified automatically** —
a publish/subscribe relationship.

### Real‑world analogy
A **YouTube channel.** Subscribers don't keep refreshing the page asking "new
video yet?" They **subscribe once**, and the channel **pushes** a notification to
everyone when it uploads. Subscribe/unsubscribe any time.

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
    Subject o--> Observer : notifies 0..*
```

### Kotlin example (hand‑rolled)

```kotlin
fun interface Observer { fun onUpdate(value: Int) }

class Counter {
    private val observers = mutableListOf<Observer>()
    fun subscribe(o: Observer)   { observers += o }
    fun unsubscribe(o: Observer) { observers -= o }

    var count = 0
        private set

    fun increment() {
        count++
        observers.forEach { it.onUpdate(count) }   // push to all
    }
}

val counter = Counter()
counter.subscribe { println("UI shows: $it") }
counter.increment()   // UI shows: 1
```

### The modern Android way (you rarely hand‑roll it)

```kotlin
// LiveData — lifecycle-aware observer
val name = MutableLiveData("Sam")
name.observe(lifecycleOwner) { updated -> textView.text = updated }

// Kotlin Flow / StateFlow — coroutine-based observer stream
val uiState = MutableStateFlow(UiState.Loading)
lifecycleScope.launch {
    // ⚠️ repeatOnLifecycle stops collecting when the screen is STOPPED.
    // A bare lifecycleScope.launch { collect { } } keeps running in the background.
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        uiState.collect { state -> render(state) }
    }
}
```

### The observable types in Android (which one when?)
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
- **One‑shot events** that must fire exactly once → a buffered `Channel` (or a
  `SharedFlow`), **not**
  `StateFlow` (a re‑subscribing collector would replay the last state).
  Prefer `Channel` when losing an event is unacceptable: a `SharedFlow` with
  `replay = 0` silently **drops** emissions made while nothing is collecting.
- **A stream of data** from Room/Retrofit → cold `Flow`, converted to `StateFlow`
  with `.stateIn(...)` at the ViewModel boundary.
- Always collect with **`repeatOnLifecycle(STARTED)`** or
  **`collectAsStateWithLifecycle()`** so collection stops in the background.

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

### 🔍 How Android really does it — Room → ViewModel → UI

This is the flow behind every modern Android app. **One database write repaints the
screen automatically:**

```mermaid
flowchart TD
    A[(Room table)] -->|"table invalidation →<br/>re-runs query → emits"| B[UserRepository]
    B -->|.map / .stateIn| C["UserViewModel<br/>StateFlow&lt;UiState&gt;"]
    C -->|collectAsStateWithLifecycle| D[Compose UI]
    C -->|repeatOnLifecycle + collect| E[Fragment / XML UI]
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
> `collectAsStateWithLifecycle`) automate it; older ones (`BroadcastReceiver`,
> `TextWatcher`) leak your Activity if you forget.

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
1. **`LiveData`** — lifecycle‑aware observable holder.
2. **Kotlin `Flow` / `StateFlow` / `SharedFlow`** — coroutine streams.
3. **RxJava `Observable` / `Flowable`** — the reactive granddaddy.
4. **`View.OnClickListener`, `OnTouchListener`** — UI event observers.
5. **`TextWatcher`** on `EditText`.
6. **`BroadcastReceiver`** — system/app event observer.
7. **`ContentObserver`** — observes `ContentProvider` data changes.
8. **`ViewTreeObserver`** — layout/scroll/draw callbacks.
9. **`DataSetObserver`** / `RecyclerView.AdapterDataObserver`.
10. **`LifecycleObserver` / `DefaultLifecycleObserver`**, `SensorEventListener`.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/observer>
- LiveData: <https://developer.android.com/topic/libraries/architecture/livedata>
- StateFlow/Flow: <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>

---

## Strategy

### In one line
Define a **family of interchangeable algorithms**, put each in its own class, and
**swap them at runtime** without changing the code that uses them.

### Real‑world analogy
Google Maps **route options.** The destination is fixed; you pick a *strategy*:
drive, walk, cycle, or transit. Each computes the route differently, but the map
UI calls the same "get directions" method regardless.

### UML

```mermaid
classDiagram
    class Navigator {
        -strategy RouteStrategy
        +setStrategy(RouteStrategy) void
        +route(a, b) Route
    }
    class RouteStrategy {
        <<interface>>
        +build(a, b) Route
    }
    class DrivingStrategy
    class WalkingStrategy
    class TransitStrategy
    RouteStrategy <|.. DrivingStrategy
    RouteStrategy <|.. WalkingStrategy
    RouteStrategy <|.. TransitStrategy
    Navigator o--> RouteStrategy : delegates to
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Navigator** | The context — it has a job to do but not the *how*. |
| **RouteStrategy** | The contract: *"whoever you are, you can build a route."* |
| **Driving / Walking / Transit** | Interchangeable algorithms. |
| `o-->` | Navigator **holds** one strategy and can swap it at any time. |

**Notice `Navigator` has no `if`/`when`.** It just calls `strategy.build()`. Adding a
cycling route means adding **one class** and changing nothing else.

**One sentence:** *the object keeps a plug‑in algorithm and delegates to it, so
behaviour can change at runtime without touching the object.*

### Kotlin example

```kotlin
fun interface SortStrategy { fun sort(list: List<Int>): List<Int> }

val quickSort   = SortStrategy { it.sorted() }
val reverseSort = SortStrategy { it.sortedDescending() }

class DataProcessor(private var strategy: SortStrategy) {
    fun use(strategy: SortStrategy) { this.strategy = strategy }
    fun process(data: List<Int>) = strategy.sort(data)
}

val p = DataProcessor(quickSort)
println(p.process(listOf(3, 1, 2)))   // [1, 2, 3]
p.use(reverseSort)
println(p.process(listOf(3, 1, 2)))   // [3, 2, 1]
```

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
| Background work | `WorkRequest` | `BackoffPolicy` | `LINEAR`, `EXPONENTIAL` | retry timing |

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
1. **`RecyclerView.LayoutManager`** — `LinearLayoutManager`, `GridLayoutManager`,
   `StaggeredGridLayoutManager` are interchangeable layout *strategies*.
2. **Animation `Interpolator`** — `Linear`, `Accelerate`, `Bounce`, `Overshoot`.
3. **`RecyclerView.ItemAnimator`** — pluggable animation strategy.
4. **`DiffUtil.ItemCallback`** — strategy for computing list diffs.
5. **`Comparator`** passed to `sortedWith` / `Collections.sort`.
6. **Glide/Coil `Transformation`s** — resize/crop/blur strategies.
7. **OkHttp `Authenticator` / `CookieJar`** — pluggable strategies.
8. **`TimeInterpolator` / `TypeEvaluator`** in `ValueAnimator`.
9. **`SpanSizeLookup`** in `GridLayoutManager`.
10. **WorkManager `BackoffPolicy`**, retry strategies.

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

---

## State

### In one line
Let an object **change its behavior when its internal state changes** — as if it
switched to a different class.

### Real‑world analogy
A **traffic light.** In the *Red* state it behaves one way (stop), then transitions
to *Green* (go), then *Yellow* (slow). The same light object behaves completely
differently depending on its current state, and each state knows what comes next.

### UML

```mermaid
classDiagram
    class MediaPlayer {
        -state PlayerState
        +setState(PlayerState) void
        +clickPlay() void
    }
    class PlayerState {
        <<interface>>
        +clickPlay(player) void
    }
    class PlayingState
    class PausedState
    class StoppedState
    PlayerState <|.. PlayingState
    PlayerState <|.. PausedState
    PlayerState <|.. StoppedState
    MediaPlayer o--> PlayerState : current state
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **MediaPlayer** | The object whose behaviour changes. It holds **one** current state. |
| **PlayerState** | The contract every state implements. |
| **Playing / Paused / Stopped** | The states — each knows what `clickPlay()` means *for it*, **and what comes next**. |

**The difference from Strategy** (identical diagram, different intent): with Strategy
*you* pick the algorithm and it stays put. With State, **the states switch
themselves** — `Playing.onPlay()` returns `Paused`. The object rewires its own
behaviour as it runs.

**One sentence:** *the same button does different things depending on which state
object is currently plugged in — and that state decides which state comes next.*

### Kotlin example (sealed classes are perfect for this)

```kotlin
sealed interface PlayerState {
    fun onPlay(player: Player): PlayerState
}

object Stopped : PlayerState {
    override fun onPlay(player: Player) = Playing.also { println("▶ start") }
}
object Playing : PlayerState {
    override fun onPlay(player: Player) = Paused.also { println("⏸ pause") }
}
object Paused : PlayerState {
    override fun onPlay(player: Player) = Playing.also { println("▶ resume") }
}

class Player {
    private var state: PlayerState = Stopped
    fun clickPlay() { state = state.onPlay(this) }  // behavior depends on state
}
```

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
    [*] --> ENQUEUED
    ENQUEUED --> RUNNING: constraints met
    RUNNING --> SUCCEEDED
    RUNNING --> FAILED
    RUNNING --> ENQUEUED: retry / backoff
    ENQUEUED --> BLOCKED: waiting on prerequisite
    BLOCKED --> ENQUEUED
    ENQUEUED --> CANCELLED
    RUNNING --> CANCELLED
    BLOCKED --> CANCELLED
    SUCCEEDED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```
`WorkManager` exposes this as an observable state, and what your worker is *allowed*
to do depends entirely on which state it's in — State pattern at framework scale.

**Three terminal states**, not one: `SUCCEEDED`, `FAILED` and `CANCELLED`. Once work
reaches any of them it never runs again. And `cancelWorkById()` works from **any**
non‑terminal state — `ENQUEUED`, `RUNNING` or `BLOCKED` — not just `ENQUEUED`.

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
1. **`Lifecycle.State`** (`CREATED`, `STARTED`, `RESUMED`…) drives behavior.
2. **`StateListDrawable`** — different drawable per view state (pressed/focused).
3. **UI state modeled as a `sealed class`** (`Loading`/`Success`/`Error`) in MVVM/MVI.
4. **`WorkManager` `WorkInfo.State`** (ENQUEUED, RUNNING, SUCCEEDED, FAILED, BLOCKED, CANCELLED).
5. **`MotionLayout`** transitions between constraint states.
6. **`MediaPlayer` playback states** (Idle, Prepared, Started, Paused, Stopped).
7. **`BottomSheetBehavior` states** (COLLAPSED, EXPANDED, HIDDEN).
8. **`ConnectivityManager`/`NetworkCallback`** available/lost states.
9. **`Camera2` session states**.
10. **`Fragment`/`View` attached/detached** behavioral states.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/state>
- Sealed classes (Kotlin): <https://kotlinlang.org/docs/sealed-classes.html>

---

## Command

### In one line
**Turn a request into a standalone object** — so you can store it, queue it, log it,
pass it around, and undo it.

### Real‑world analogy
A **restaurant order ticket.** The waiter writes your request on a ticket (a command
object). The ticket can be queued, passed to the kitchen, logged, or cancelled. The
waiter (invoker) doesn't cook; the chef (receiver) does. The ticket decouples them.

### UML

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute() void
        +undo() void
    }
    class Invoker {
        -history List~Command~
        +run(Command) void
        +undoLast() void
    }
    class Receiver {
        +action() void
    }
    class LightOnCommand
    Command <|.. LightOnCommand
    Invoker o--> Command : holds & triggers
    LightOnCommand --> Receiver : acts on
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Command** | The contract: *"I am a stored action you can run later."* |
| **LightOnCommand** | One specific action, packaged as an object. |
| **Invoker** | Whoever triggers it (a button, a queue, a scheduler). |
| **Receiver** | The object that does the real work. |
| `-history` | The list that makes **undo** possible. |

**The key move:** the Invoker holds `Command` objects, **not** references to the
Receiver. It can store them, delay them, log them, or undo them — none of which you
can do with a plain method call.

**One sentence:** *turn "do this" into an object, and suddenly you can queue it,
schedule it, retry it, and undo it.*

### Kotlin example (with undo)

```kotlin
fun interface Command { fun execute() }

class TextEditor {
    var text = ""
    private val history = ArrayDeque<String>()

    fun run(command: Command) {
        history.addLast(text)   // snapshot for undo
        command.execute()
    }
    fun undo() { text = history.removeLastOrNull() ?: text }
}

val editor = TextEditor()
editor.run { editor.text += "Hello" }
editor.run { editor.text += " World" }
editor.undo()                 // back to "Hello"
```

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
1. **`Runnable`** posted to a `Handler`/`View.post{}`/`Executor` — a command.
2. **`WorkManager` `WorkRequest`** — a queued, persisted, retryable command.
3. **`Message` + `Handler`** — messages are commands sent to a handler.
4. **RxJava/Coroutine jobs** encapsulating deferred work.
5. **`MenuItem` actions / `OnMenuItemClickListener`**.
6. **`android.content.Intent`** — a request object dispatched to a component.
7. **Room `@Transaction`** groups operations to run/rollback as a unit.
8. **`NavController.navigate()`** actions.
9. **Undo via `Snackbar` "UNDO"** action on delete.
10. **Compose `remember { }` event lambdas** hoisted as callbacks.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/command>
- WorkManager: <https://developer.android.com/topic/libraries/architecture/workmanager>

---

## Chain of Responsibility

### In one line
Pass a request along a **chain of handlers** until one of them handles it — each
handler decides to process it and/or pass it on.

### Real‑world analogy
**Customer support tiers.** Your issue goes to Tier‑1. If they can't solve it, they
escalate to Tier‑2, then Tier‑3. Each level either handles your request or passes
it up the chain.

### UML

```mermaid
classDiagram
    class Handler {
        <<abstract>>
        -next Handler
        +setNext(Handler) Handler
        +handle(request) void
    }
    class AuthHandler
    class LoggingHandler
    class CacheHandler
    Handler <|-- AuthHandler
    Handler <|-- LoggingHandler
    Handler <|-- CacheHandler
    Handler --> Handler : next
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Handler** | The base link. Each one holds the **`next`** link. |
| `Handler --> Handler` | The self‑arrow that builds the chain — this is the pattern. |
| **Auth / Logging / Cache** | Individual links, each with one job. |

**Each handler makes one decision:** *handle it, or pass it to `next`* — and it may do
both, or **stop the chain entirely** by not calling `next`.

**One sentence:** *a request walks down a line of handlers until one deals with it —
and you can reorder, insert, or remove links without touching the others.*

### Kotlin example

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

### 🧩 How each Android example maps onto the pattern

| Android API | **The chain** | **Handlers** | How a handler "stops" the chain |
|---|---|---|---|
| OkHttp | `Interceptor.Chain` | your app/network interceptors + internal ones | return a response without calling `proceed()` |
| Touch input | the view tree | each `ViewGroup` / `View` | `onInterceptTouchEvent` → true, or consume in `onTouchEvent` |
| Key events | the view tree | `dispatchKeyEvent` implementations | return `true` |
| Window insets | the view tree | `OnApplyWindowInsetsListener`s | return consumed insets |
| Compose | `Modifier` chain | each modifier node | consume the pointer event |
| Coroutines | the `Job` hierarchy | `CoroutineExceptionHandler`s | handle instead of rethrowing |
| Retrofit/Gson | the factory list | each `Converter.Factory` | return non‑null (first match wins) |
| Logging | Timber's tree list | each planted `Tree` | *(no stopping — all trees run)* |

**The test for any row:** a request visits handlers **one at a time in order**, and
each can **either handle it or pass it along**. Note the last row: if *every* handler
always runs, that's a broadcast/Observer, not a chain.

### 🔍 How Android really does it — OkHttp interceptors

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
    J -.response unwinds back through<br/>whichever interceptors were entered.-> A
```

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

> 💡 **Application vs network interceptor:** an *application* interceptor runs **once**
> per call and doesn't see redirects/retries or cache hits served without the network.
> A *network* interceptor sits closer to the wire and runs for **each** actual network
> request — including every redirect.

> 💡 **Why this is CoR and not Decorator:** a decorator *always* adds to the result.
> A CoR handler may **stop the chain entirely** (the cache hit above) — that ability
> to not call `proceed()` is the defining difference.

### 🔍 How Android really does it — touch event dispatch

Every gesture recurses **down** the view tree through `dispatchTouchEvent()`, and any
unconsumed event bubbles **back up**:

```mermaid
flowchart TD
    A[Finger touches screen] --> B["Activity.dispatchTouchEvent()"]
    B --> C["ViewGroup.dispatchTouchEvent()"]
    C --> D{"onInterceptTouchEvent()?"}
    D -->|"true — I'll take the gesture"| E["parent's onTouchEvent()<br/>child gets ACTION_CANCEL"]
    D -->|false| F["child.dispatchTouchEvent()"]
    F --> G{"OnTouchListener consumed?"}
    G -->|true| H[✅ done]
    G -->|false| I["child.onTouchEvent()<br/>(OnClickListener fires here)"]
    I -->|true| H
    I -->|"false — not mine"| J[bubbles back UP to the parent]
    J --> E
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
1. **OkHttp `Interceptor` chain** — the textbook Android example; each interceptor
   handles or forwards the request/response.
2. **Touch event dispatch** — `dispatchTouchEvent` → `onInterceptTouchEvent` →
   `onTouchEvent` bubbles through the `View` hierarchy.
3. **`WindowInsets` dispatch** down the view tree.
4. **`KeyEvent` dispatch** (`dispatchKeyEvent`).
5. **Compose `Modifier` chains** (pointer input, etc.).
6. **Servlet‑style filters** in server frameworks (Ktor pipelines).
7. **`ViewGroup` event interception** decisions.
8. **Coroutine `CoroutineExceptionHandler`** propagation up the job hierarchy.
9. **Retrofit `CallAdapter`/`Converter` factory lists** (first that matches wins).
10. **Logging trees in Timber** (each planted `Tree` gets the log).

### Note
OkHttp interceptors combine **Chain of Responsibility** (passing along the chain)
with **Decorator** (each wraps the next). Real libraries blend patterns.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/chain-of-responsibility>
- OkHttp interceptors: <https://square.github.io/okhttp/features/interceptors/>

---

## Template Method

### In one line
Define the **skeleton of an algorithm** in a base class, but let subclasses fill in
**specific steps** without changing the overall structure.

### Real‑world analogy
A **recipe framework** for hot drinks: *boil water → add main ingredient → pour into
cup → add condiments*. Coffee and tea follow the **same skeleton**; only the "add
main ingredient" and "add condiments" steps differ per drink.

### UML

```mermaid
classDiagram
    class DataParser {
        <<abstract>>
        +parseFile() void
        #openFile()* void
        #extractData()* void
        #closeFile()* void
    }
    class CsvParser
    class JsonParser
    DataParser <|-- CsvParser
    DataParser <|-- JsonParser
```

`parseFile()` is the **template method** — concrete and fixed (mark it `final` in
Java, or leave it non‑`open` in Kotlin). Only the `*`‑marked steps are abstract hooks
subclasses fill in.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **DataParser** | The base class owning the **fixed recipe**. |
| `parseFile()` | The **template method** — the sequence, which nobody may change. |
| `openFile()* / extractData()*` | The blanks (abstract), filled by subclasses. |
| **CsvParser / JsonParser** | Same recipe, different ingredients. |

**Inversion of control in one picture:** the base class calls **your** methods, not
the other way round. You never call `parseFile()`'s steps yourself — you supply them
and the parent decides when each runs.

**One sentence:** *the parent fixes the order of steps; the child fills in what each
step does.*

### Kotlin example

```kotlin
abstract class Game {
    // Template method — fixed skeleton, marked final so it can't change:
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

### 🧩 How each Android example maps onto the pattern

| Android API | **Template** (the fixed sequence) | **Hooks you override** | Who calls them |
|---|---|---|---|
| `Activity` | the lifecycle | `onCreate`, `onStart`, `onResume`, `onPause`… | the system (`ActivityThread`) |
| `Fragment` | the fragment lifecycle | `onCreateView`, `onViewCreated`… | `FragmentManager` |
| `View` | measure → layout → draw | `onMeasure`, `onLayout`, `onDraw` | the view hierarchy |
| `RecyclerView.Adapter` | the binding cycle | `onCreateViewHolder`, `onBindViewHolder` | `RecyclerView` |
| `Service` | the service lifecycle | `onStartCommand`, `onBind`, `onDestroy` | the system |
| `Application` | process startup | `onCreate` | the system |
| `CoroutineWorker` | the work execution flow | `suspend doWork()` | `WorkManager` |
| `ContentProvider` | the CRUD contract | `query`, `insert`, `update`, `delete` | any client app |

**The test for any row:** you write methods you **never call yourself** — the
framework calls them, in an order you can't change. That's "don't call us, we'll call
you", the hallmark of Template Method.

> 💡 This is also why **`super.` calls matter**: the base class step often does real
> work, and skipping it breaks the template (see `SuperNotCalledException`).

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
    A["measure()"] --> B["onMeasure()<br/>👈 you override"]
    B --> C["layout()"]
    C --> D["onLayout()<br/>👈 you override"]
    D --> E["draw()"]
    E --> F["onDraw(canvas)<br/>👈 you override"]
```
The **order is fixed and non‑negotiable** — a view must know its size before its
position, and its position before it can paint. You customise the three hooks; the
framework guarantees the sequence.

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
1. **`Activity` lifecycle** — you override `onCreate`, `onStart`, `onResume`; the
   framework calls them in a fixed order (the template).
2. **`Fragment` lifecycle** hooks (`onCreateView`, `onViewCreated`…).
3. **`RecyclerView.Adapter`** — override `onCreateViewHolder`/`onBindViewHolder`;
   RecyclerView orchestrates when they're called.
4. **`View.onMeasure` / `onLayout` / `onDraw`** — override steps of the draw pipeline.
5. **`AsyncTask`** (deprecated) — override `doInBackground`, `onPostExecute`.
6. **`Application.onCreate`**.
7. **`ContentProvider.onCreate/query/insert`**.
8. **`Thread.run` / `Runnable.run`**.
9. **`BroadcastReceiver.onReceive`**.
10. **`Service.onStartCommand`**, `JobService.onStartJob`.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/template-method>
- Activity lifecycle: <https://developer.android.com/guide/components/activities/activity-lifecycle>

---

## Iterator

### In one line
Access the elements of a collection **one by one** without exposing how the
collection stores them internally.

### Real‑world analogy
A **TV remote's channel‑up button.** You step through channels one at a time. You
don't need to know whether channels are stored in an array, a list, or over cable —
"next" just works.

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

### Kotlin example

```kotlin
class Playlist(private val songs: List<String>) : Iterable<String> {
    override fun iterator(): Iterator<String> = object : Iterator<String> {
        private var index = 0
        override fun hasNext() = index < songs.size
        override fun next() = songs[index++]
    }
}

for (song in Playlist(listOf("A", "B", "C"))) println(song)  // uses the iterator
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
1. **`Iterator` / `Iterable`** — the entire Kotlin/Java collections framework.
2. **`Cursor`** — iterate DB query rows (`moveToNext()`).
3. **Kotlin `Sequence`** — lazy iteration.
4. **`RecyclerView`** internally traverses adapter positions.
5. **`ViewGroup.iterator()`** (KTX) to loop child views.
6. **`JSONArray` / `XmlPullParser`** token iteration.
7. **`ListIterator`** for bidirectional traversal.
8. **`Flow`/`Channel`** — asynchronous iteration (`collect`).
9. **`Bundle.keySet()` / `SparseArray` traversal**.
10. **`File.walk()`** / `walkTopDown()` directory traversal.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/iterator>
- Kotlin sequences: <https://kotlinlang.org/docs/sequences.html>

---

## Mediator

### In one line
Put a **central "hub" object** in charge of how a set of components interact, so they
don't all reference each other directly.

### Real‑world analogy
An **air traffic control tower.** Planes don't negotiate directly with each other —
that would be chaos. They all talk to the tower (mediator), which coordinates
takeoffs and landings. Removes the tangled many‑to‑many web.

### UML

```mermaid
classDiagram
    class Mediator {
        <<interface>>
        +notify(sender, event) void
    }
    class DialogMediator
    class Component {
        -mediator Mediator
    }
    class Button
    class TextBox
    class Checkbox
    Mediator <|.. DialogMediator
    Component <|-- Button
    Component <|-- TextBox
    Component <|-- Checkbox
    Button --> Mediator
    TextBox --> Mediator
    Checkbox --> Mediator
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Mediator** | The control tower — the only thing that knows the interaction rules. |
| **Button / TextBox / Checkbox** | Components that know **only** the mediator. |

**Look at the arrows:** every component points at the **mediator**, and **none point
at each other**. That's the payoff — 5 components need 5 arrows instead of 20.

```mermaid
flowchart LR
    subgraph Without["❌ Without a mediator"]
        A1[A] <--> B1[B]
        A1 <--> C1[C]
        B1 <--> C1
        A1 <--> D1[D]
        B1 <--> D1
        C1 <--> D1
    end
    subgraph With["✅ With a mediator"]
        A2[A] --> M[Mediator]
        B2[B] --> M
        C2[C] --> M
        D2[D] --> M
    end
```

**One sentence:** *components stop talking to each other and talk to one hub instead,
turning a tangled web into a simple star.*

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

### Kotlin example

```kotlin
class SignupMediator {
    lateinit var email: EmailField
    lateinit var submit: SubmitButton

    fun onEmailChanged() {
        submit.enabled = email.text.contains("@")   // coordinates components
    }
}

class EmailField(private val m: SignupMediator) {
    var text = ""
        set(v) { field = v; m.onEmailChanged() }
}
class SubmitButton { var enabled = false }
```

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
1. **`ViewModel`** mediates between UI and data layers (a practical mediator).
2. **`CoordinatorLayout` + `Behavior`** coordinates dependent child views
   (FAB moves when Snackbar appears).
3. **`MotionLayout`** coordinates multiple views' motion.
4. **`FragmentManager`** mediates fragment transactions/back stack.
5. **`NavController`** mediates navigation between destinations.
6. **`TabLayoutMediator`** links a `TabLayout` and `ViewPager2` (literally named!).
7. **EventBus / a shared `SharedFlow`** decoupling senders and receivers.
8. **Dagger/Hilt component** wiring the object graph.
9. **`ConstraintLayout`** mediating relative positions.
10. **`InputMethodManager`** coordinating keyboard and views.

### Mediator vs Observer / Facade
- **Observer** is one‑way broadcast (subject→observers).
- **Mediator** is multi‑directional coordination among peers.
- **Facade** simplifies a subsystem for *outside* callers; a mediator coordinates
  peers *within* the system (peers know the mediator; facade's subsystem doesn't
  know the facade).

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/mediator>
- TabLayoutMediator: <https://developer.android.com/reference/com/google/android/material/tabs/TabLayoutMediator>

---

## Memento

### In one line
Capture an object's internal state so you can **save and restore** it later — without
exposing its internals.

### Real‑world analogy
A **video game save point.** You save your progress (health, position, inventory)
into a save file, keep playing, and if you die you **restore** from the save. The
save file is the memento; it doesn't expose how the game engine works internally.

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

### Kotlin example

```kotlin
data class Memento(val text: String, val cursor: Int)   // immutable snapshot

class Editor(var text: String = "", var cursor: Int = 0) {
    fun save() = Memento(text, cursor)
    fun restore(m: Memento) { text = m.text; cursor = m.cursor }
}

val editor = Editor("Hello")
val checkpoint = editor.save()     // caretaker keeps this
editor.text = "Hello World"
editor.restore(checkpoint)         // back to "Hello"
```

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
Android holds your `Bundle` for months without ever interpreting your keys — only your
code knows what they mean. That's the encapsulation Memento preserves.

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

### ✅ When to use
- You need **undo/redo**, snapshots, or checkpoints.
- You must save/restore state **without breaking encapsulation**.

### 🚫 When to avoid
- Saving lots of large snapshots → high memory use.
- The state is trivial or easily recomputed.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Undo/redo & snapshots | Memory cost of many mementos |
| Preserves encapsulation | Caretaker must manage lifecycle |
| Simple to reason about | Deep state = expensive copies |

### 📱 In Android / libraries — *this is "save/restore instance state"*
1. **`onSaveInstanceState(Bundle)` / `onRestoreInstanceState`** — the canonical
   Android memento (survives rotation/process death).
2. **`SavedStateHandle`** in `ViewModel` — modern saved state.
3. **`Parcelable` / `Bundle`** — the snapshot containers.
4. **`View.onSaveInstanceState()`** returning `Parcelable` state.
5. **`Fragment` saved state / back stack state**.
6. **`rememberSaveable {}`** in Jetpack Compose.
7. **Navigation `SavedStateHandle` for results between screens**.
8. **`EditText` text/selection restoration**.
9. **`RecyclerView.LayoutManager.onSaveInstanceState()`** (scroll position).
10. **DataStore/SharedPreferences snapshots** of app state.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/memento>
- Saving UI state: <https://developer.android.com/topic/libraries/architecture/saving-states>

---

## Visitor

### In one line
**Add new operations to a group of object types without modifying those types** — by
moving the operation into a separate "visitor" object.

### Real‑world analogy
A **tax auditor** visiting different businesses. A restaurant, a farm, and a bank
each get audited differently. Instead of teaching every business how to compute its
own taxes, one *auditor* (visitor) knows how to handle each type it visits.

### UML

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +accept(Visitor) void
    }
    class Circle
    class Square
    class Visitor {
        <<interface>>
        +visitCircle(Circle) void
        +visitSquare(Square) void
    }
    class AreaVisitor
    class ExportVisitor
    Shape <|.. Circle
    Shape <|.. Square
    Visitor <|.. AreaVisitor
    Visitor <|.. ExportVisitor
    Circle ..> Visitor : accept calls visitCircle
    Square ..> Visitor : accept calls visitSquare
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Shape** | The data types (stable — you rarely add new ones). |
| **Visitor** | An **operation** bundled as an object (area, export, validate). |
| `accept(v)` | The handshake: *"here I am — call the method for my type."* |

**The double dispatch, step by step:**
1. You call `shape.accept(areaVisitor)` — but you don't know if it's a circle.
2. `Circle.accept()` runs and calls `v.visit(this)` — **now the type is known**.
3. Kotlin picks the `visit(Circle)` overload. Two hops, no `if`/`is` checks.

**One sentence:** *add a new operation by writing one new Visitor class, without
editing any of the data classes.* The trade‑off: adding a new **type** means editing
**every** visitor — which is exactly why Kotlin's `sealed` + `when` usually wins.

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

### Kotlin example

```kotlin
interface Visitor {
    fun visit(circle: Circle): Double
    fun visit(square: Square): Double
}
interface Shape { fun accept(v: Visitor): Double }

class Circle(val r: Double) : Shape { override fun accept(v: Visitor) = v.visit(this) }
class Square(val side: Double) : Shape { override fun accept(v: Visitor) = v.visit(this) }

class AreaVisitor : Visitor {
    override fun visit(circle: Circle) = Math.PI * circle.r * circle.r
    override fun visit(square: Square) = square.side * square.side
}
// Add a PerimeterVisitor later WITHOUT touching Circle/Square.
```

### Kotlin shortcut
`sealed class` + `when` gives you visitor‑like *exhaustive* dispatch with far less
code — the compiler forces you to handle every subtype:

```kotlin
sealed interface Shape
data class Circle(val r: Double) : Shape
data class Square(val side: Double) : Shape

fun area(s: Shape) = when (s) {           // exhaustive — no else needed
    is Circle -> Math.PI * s.r * s.r
    is Square -> s.side * s.side
}
```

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
1. **Annotation processors** (Room, Hilt, Moshi) traverse the Java/Kotlin element
   tree using the `javax.lang.model` **`ElementVisitor`**.
2. **Kotlin compiler / KSP / KAPT** AST visitors.
3. **Lint checks** (`UAST`/PSI visitors) walking the syntax tree.
4. **`TypeVisitor`** in the annotation processing API.
5. **XML/HTML DOM traversal visitors** (Jsoup `NodeVisitor`).
6. **Gradle/AGP bytecode transforms** (ASM `ClassVisitor`, `MethodVisitor`).
7. **Protobuf/JSON schema walkers**.
8. **Compose compiler IR transforms**.
9. **RecyclerView `DiffUtil`** conceptually visits items to compare.
10. **`android.view.View` accessibility traversal** callbacks.

> Visitor is **rare in day‑to‑day app code** — it shows up mostly in
> compilers, code generators, and static‑analysis tools. In app code, prefer
> `sealed class` + `when`.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/visitor>

---

## Interpreter

### In one line
Define a **grammar** for a small language and an interpreter that evaluates
sentences written in it.

### Real‑world analogy
**Sheet music.** The notes on the page are a language; a musician (the interpreter)
reads the symbols and turns them into sound according to fixed rules.

### UML

```mermaid
classDiagram
    class Expression {
        <<interface>>
        +interpret(context) Int
    }
    class NumberExpr
    class AddExpr
    class SubtractExpr
    Expression <|.. NumberExpr
    Expression <|.. AddExpr
    Expression <|.. SubtractExpr
    AddExpr o--> Expression : left, right
    SubtractExpr o--> Expression : left, right
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Expression** | Anything that can be evaluated to a value. |
| **NumberExpr** | A leaf — just a number. |
| **AddExpr / SubtractExpr** | Nodes that **hold two more Expressions**. |

**Look at the `o-->` arrows:** an `AddExpr` contains `Expression`s, which may
themselves be `AddExpr`s. That's a **tree** — so this is Composite applied to grammar
rules.

`(2 + 3) * 4` becomes:
```
      Mul
     /   \
   Add    Num(4)
  /   \
Num(2) Num(3)
```
Calling `eval()` on the root recurses down and the answer bubbles up.

**One sentence:** *each grammar rule becomes a class that knows how to evaluate
itself, and nesting them forms the sentence.*

### Kotlin example

```kotlin
fun interface Expr { fun eval(): Int }

class Num(val v: Int) : Expr { override fun eval() = v }
class Add(val l: Expr, val r: Expr) : Expr { override fun eval() = l.eval() + r.eval() }
class Mul(val l: Expr, val r: Expr) : Expr { override fun eval() = l.eval() * r.eval() }

// (2 + 3) * 4
val tree = Mul(Add(Num(2), Num(3)), Num(4))
println(tree.eval())   // 20
```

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
1. **`java.util.regex.Pattern`** — regular expressions are interpreted.
2. **Room / SQLite** interprets SQL query strings.
3. **`SpannableStringBuilder` + markup** interpretation.
4. **`Html.fromHtml()`** interprets a subset of HTML.
5. **`DateTimeFormatter` / `SimpleDateFormat`** patterns (`"yyyy-MM-dd"`).
6. **`String.format` / `MessageFormat`** format strings.
7. **ContentProvider URI matching (`UriMatcher`)**.
8. **JSONPath / query DSLs** in libraries.
9. **Search query parsers** (e.g., in‑app filter syntax).
10. **Expression evaluation in animation/`MotionLayout` keyframes**.

> Like Visitor, Interpreter is **uncommon in app code**. You *use* interpreters
> (regex, SQL, date patterns) far more than you *write* them.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/interpreter>

---

## Null Object

### In one line
Provide a **do‑nothing object** with the expected interface instead of returning
`null` — so callers never need null checks.

### Real‑world analogy
A **substitute teacher who just supervises.** Class still "has a teacher," so the
schedule/code doesn't special‑case an empty slot — the stand‑in safely does nothing
meaningful.

### UML

```mermaid
classDiagram
    class Analytics {
        <<interface>>
        +track(event) void
    }
    class FirebaseAnalytics {
        +track(event) void
    }
    class NoOpAnalytics {
        +track(event) void
    }
    Analytics <|.. FirebaseAnalytics
    Analytics <|.. NoOpAnalytics
    Client ..> Analytics : never checks for null
```

`NoOpAnalytics` implements the same interface but its methods are **intentionally
empty** — so the client can call it unconditionally.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Analytics** | The contract both the real and the do‑nothing version implement. |
| **FirebaseAnalytics** | The real implementation. |
| **NoOpAnalytics** | Same interface, empty bodies — a **safe placeholder**. |
| **Client** | Calls `track()` and **never checks for null**. |

**The point:** the client's code has **no `if` and no `?.`** — because there's always
*an* object there. "Nothing happens" becomes a legitimate behaviour rather than a
special case sprinkled through your codebase.

**One sentence:** *replace `null` with a real object that safely does nothing, and
every null check disappears.*

### Kotlin example

```kotlin
interface Analytics { fun track(event: String) }

class FirebaseAnalytics : Analytics {
    override fun track(event: String) { /* real logging */ }
}

// Null Object: same interface, does nothing — no null checks needed.
object NoOpAnalytics : Analytics {
    override fun track(event: String) { /* intentionally empty */ }
}

// In debug builds or tests, inject NoOpAnalytics instead of null:
val analytics: Analytics = if (isRelease) FirebaseAnalytics() else NoOpAnalytics
analytics.track("open")   // always safe — never NPEs, never `?.`
```

### 🧩 How each Android example maps onto the pattern

| Android case | **Interface** | **Real implementation** | **Null Object** |
|---|---|---|---|
| Analytics in debug builds | `Analytics` | `FirebaseAnalytics` | `object NoOpAnalytics` |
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

### 📚 Learn more
- Overview: <https://en.wikipedia.org/wiki/Null_object_pattern>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [04 · Structural](04-structural-patterns.md) | [README](README.md) | [06 · Architectural](06-architectural-patterns.md) |
