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
    uiState.collect { state -> render(state) }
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
- **One‑shot events** that must fire exactly once → `SharedFlow`/`Channel`, **not**
  `StateFlow` (a re‑subscribing collector would replay the last state).
- **A stream of data** from Room/Retrofit → cold `Flow`, converted to `StateFlow`
  with `.stateIn(...)` at the ViewModel boundary.
- Always collect with **`repeatOnLifecycle(STARTED)`** or
  **`collectAsStateWithLifecycle()`** so collection stops in the background.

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
class DataProcessor(private val sort: (List<Int>) -> List<Int>)
DataProcessor { it.sorted() }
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
4. **`WorkManager` `WorkInfo.State`** (ENQUEUED, RUNNING, SUCCEEDED, FAILED).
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
        +parseFile()* void
        +openFile()* void
        +extractData()* void
        +closeFile()* void
    }
    class CsvParser
    class JsonParser
    DataParser <|-- CsvParser
    DataParser <|-- JsonParser
```

`parseFile()` is the **template method** (final skeleton); the `*` steps are the
hooks subclasses override.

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
3. ✅ **No‑op `TextWatcher`** base (`SimpleTextWatcher`) with empty overrides.
4. ✅ **Timber with no planted trees** — logging calls safely do nothing.
5. ✅ **`Collections.emptyList()` / `emptyMap()`** — safe empty stand‑ins.
6. ≈ **Kotlin `?.` + no‑op lambdas `{}`** — the idiomatic equivalent.
7. ✅ **`Interpolator`/`ItemAnimator` no‑op implementations** to disable animation.
8. ✅ **Dagger/Hilt binding a `NoOp*` implementation** in debug/test variants.

### 📚 Learn more
- Overview: <https://en.wikipedia.org/wiki/Null_object_pattern>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [04 · Structural](04-structural-patterns.md) | [README](README.md) | [06 · Architectural](06-architectural-patterns.md) |

