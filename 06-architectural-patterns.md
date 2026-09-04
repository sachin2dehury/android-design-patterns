# 06 · Architectural Patterns (Android‑specific)

> These aren't in the original "Gang of Four" book, but they are **the most
> important patterns for real Android apps.** They answer the big question:
> *"Where do I put my UI code, my logic, and my data?"*
>
> The goal of every one of them is the same: **keep the UI thin, make logic
> testable, and stop the 2000‑line `Activity`.**

**In this chapter:**
[The problem](#the-problem-they-all-solve) ·
[MVC](#mvc-model-view-controller) ·
[MVP](#mvp-model-view-presenter) ·
[MVVM](#mvvm-model-view-viewmodel) ·
[MVI](#mvi-model-view-intent) ·
[Repository](#repository) ·
[Use Case / Interactor](#use-case-interactor) ·
[Mapper](#mapper-data-mapper) ·
[Clean Architecture](#clean-architecture) ·
[Which one?](#which-one-should-i-use)

---

## The problem they all solve

A beginner puts **everything** in the `Activity`/`Fragment`: network calls, JSON
parsing, business rules, and UI updates. This "**God Activity**" is:

- ❌ **Untestable** — logic is tangled with the Android framework (needs a device).
- ❌ **Fragile** — a rotation destroys the Activity and loses state.
- ❌ **Unmaintainable** — thousands of lines, everything coupled.

Architectural patterns split responsibilities into layers. The common vocabulary:

- **Model** — data + business logic (the "what"). Knows nothing about the UI.
- **View** — what the user sees (`Activity`, `Fragment`, Compose UI). Dumb.
- **A middle layer** — Controller / Presenter / ViewModel — connects the two.

> **Google's official recommendation** is **MVVM + a Repository**, organized into
> **UI / Data layers** with an **optional Domain layer** when business logic is
> reused or complex. Start there.
> <https://developer.android.com/topic/architecture>

---

## MVC: Model-View-Controller

### In one line
The original UI split: **Controller** handles input, updates the **Model**, which
updates the **View**.

### Real‑world analogy
A **restaurant with a waiter.** You (user) tell the **waiter** (Controller) your
order. The waiter passes it to the **kitchen** (Model), which prepares the food. The
**plate on your table** (View) shows the result. The waiter never cooks; the kitchen
never talks to you directly.

### How it maps to Android (awkwardly)
Classic MVC assumes the View observes the Model directly. On Android there's no clean
place for the Controller, so it usually degrades into: **Activity = Controller + View
mixed together**, with a separate Model. This is why "MVC on Android" often just means
the God Activity — and why the community moved to MVP/MVVM.

### UML

```mermaid
classDiagram
    class Model {
        +data
        +businessLogic()
    }
    class View {
        +render()
    }
    class Controller {
        +onUserAction()
    }
    Controller --> Model : updates
    Model --> View : notifies
    View --> Controller : user input
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Model** | The data + business rules. Knows nothing about screens. |
| **View** | What's drawn. Ideally passive. |
| **Controller** | Takes user input and updates the Model. |

**Follow the loop:** input → Controller → Model → View → input again.

⚠️ **Why this breaks on Android:** the triangle assumes the View can observe the Model
directly and that the Controller is separate. But an `Activity` **is** the view *and*
receives the input — so it collapses into two roles at once. That collapse is exactly
how the God Activity is born, and why MVP and MVVM were invented.

### 🧩 How this maps onto Android

| MVC role | Classic MVC | What it collapses into on Android |
|---|---|---|
| **Model** | data + rules | a data class / manager — this part works fine |
| **View** | passive display | the XML layout **and** the Activity that binds it |
| **Controller** | handles input | **also the Activity** (it receives clicks) |

**The problem in one row:** View and Controller land in the *same class*. That's why
"MVC on Android" usually means a God Activity, and why the community moved on.

### ✅ When to use / 🚫 When to avoid
- ✅ Tiny apps, or learning the concept. Fine for simple screens.
- 🚫 Real Android apps — the Controller/View split is muddy; testing is hard.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Simple, well‑known | View & Controller blur on Android |
| Separates data from UI | Activity becomes bloated |
| | Hard to unit‑test |

### 📱 In Android / libraries
1. ≈ **The "just use the Activity" approach** — `Activity` acts as Controller *and*
   View. This is de‑facto Android MVC and the origin of the God Activity.
2. ≈ **`Activity`/`Fragment` + a plain model class**, with `findViewById` updates
   done directly in click listeners.
3. ≈ **`ListView` + `ArrayAdapter` + a data list** — classic pre‑Jetpack structure.
4. ↔ **Spring MVC / Rails** — *true* MVC on the web (View observes Model); Android's
   framework never fit this cleanly.
5. ↔ **Modern Android** — Google recommends **MVVM** instead; MVC survives mostly in
   legacy code and old tutorials.

> There is no official Android "MVC API" — that's precisely the problem the pattern
> has on this platform, and why MVP/MVVM emerged.

### 📚 Learn more
- <https://developer.android.com/topic/architecture>

---

## MVP: Model-View-Presenter

### In one line
The **Presenter** holds all UI logic and talks to a **passive View** through an
interface — making logic unit‑testable without a device.

### Real‑world analogy
A **puppet and puppeteer.** The puppet (View) has no brain — it only moves when
strings are pulled. The puppeteer (Presenter) decides every movement. Swap the puppet
for another one with the same strings and the show is identical — which is exactly
why you can swap in a *fake* View for testing.

### How it works
- **View** (Activity/Fragment) implements a `View` interface with dumb methods like
  `showLoading()`, `showUsers(list)`. It forwards user actions to the Presenter.
- **Presenter** contains the logic, calls the Model, and tells the View what to show.
  It has **no Android imports** → testable with plain JUnit.

### UML

```mermaid
classDiagram
    class ContractView {
        <<interface>>
        +showUsers(list) void
        +showError() void
    }
    class UserActivity
    class UserPresenter {
        -view ContractView
        +loadUsers() void
    }
    class UserRepository
    ContractView <|.. UserActivity
    UserPresenter --> ContractView : updates via interface
    UserPresenter --> UserRepository : fetches
    UserActivity --> UserPresenter : forwards actions
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **ContractView** | An interface of dumb commands: `showUsers()`, `showError()`. |
| **UserActivity** | Implements that interface. Contains **no logic** — it just draws. |
| **UserPresenter** | All the logic. **Zero Android imports** → plain JUnit testable. |
| **UserRepository** | Where data comes from. |

**Why the interface exists:** the Presenter talks to `ContractView`, not to
`UserActivity`. In a test you pass a `FakeView` and assert `showUsers()` was called —
no emulator required. That testability was MVP's whole selling point.

⚠️ **And its cost:** the Presenter **holds a reference** to the View, so you must
`detachView()` when the screen stops or you leak the Activity.

### Kotlin example

```kotlin
interface UserView {
    fun showLoading()
    fun showUsers(users: List<User>)
    fun showError(e: Throwable)
}

class UserPresenter(
    private val view: UserView,
    private val repo: UserRepository,
    private val scope: CoroutineScope,   // e.g. viewLifecycleOwner.lifecycleScope
) {
    fun loadUsers() {
        view.showLoading()
        scope.launch {                   // ← MVP has no viewModelScope; you supply one
            runCatching { repo.getUsers() }
                .onSuccess { view.showUsers(it) }
                .onFailure { view.showError(it) }
        }
    }
}

class UserActivity : AppCompatActivity(), UserView {
    private val repo: UserRepository = TODO("Provide a concrete implementation via DI")
    private val presenter by lazy { UserPresenter(this, repo, lifecycleScope) }
    override fun showLoading() { /* progressBar.isVisible = true */ }
    override fun showUsers(users: List<User>) { /* adapter.submit(users) */ }
    override fun showError(e: Throwable) { /* show a snackbar */ }
}
```

> ⚠️ **Don't call `repo.getUsers()` directly on the main thread.** A blocking network
> call there throws `NetworkOnMainThreadException`, and a blocking DB call freezes the
> UI. Note that the Presenter must be **handed** a `CoroutineScope` — it has no
> `viewModelScope`. That extra wiring is one of the reasons MVVM won.

### 🧩 How each Android piece maps onto the pattern

| MVP role | What it is in an Android app | Testable without a device? |
|---|---|---|
| **View interface** | `interface UserView { fun showUsers(...) }` — a "Contract" | n/a (it's the seam) |
| **View impl** | `Activity`/`Fragment` implementing it | ❌ needs a device |
| **Presenter** | `UserPresenter` — all logic, **no Android imports** | ✅ plain JUnit |
| **Model** | repository / data source | ✅ |
| **Library variants** | Mosby (`MvpView`/`MvpPresenter`), Moxy (adds view‑state) | ✅ |

**The test:** if your "Presenter" imports `android.view` or `Context`, it isn't one —
the whole point is that it's a plain Kotlin class you can unit‑test.

### 🔍 Why MVP lost to MVVM (see it in the diagram)

```mermaid
flowchart LR
    subgraph MVP["MVP — Presenter PUSHES to the View"]
        P[Presenter] -->|"holds a reference ⚠️"| V1[View interface]
        V1 -->|forwards clicks| P
    end
    subgraph MVVM["MVVM — View PULLS from state"]
        VM[ViewModel] -.->|"emits state (no reference)"| V2[View]
        V2 -->|calls functions| VM
    end
```

**The difference is that one solid arrow.** The Presenter *holds* the View, so you
must remember to `detachView()` in `onStop()` — forget it and you leak an Activity.
The ViewModel holds **nothing**; the View subscribes and unsubscribes itself. Add the
fact that a Jetpack `ViewModel` survives rotation for free, and MVP's extra
`Contract` interfaces stop paying for themselves.

### ✅ When to use / 🚫 When to avoid
- ✅ You're on a legacy `View`‑based codebase and want testable logic.
- 🚫 New apps — **MVVM/MVI are now preferred**; MVP has lots of interface
  boilerplate and the Presenter must manually handle lifecycle/rotation.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Highly testable Presenter | Lots of View‑interface boilerplate |
| Clear separation | Presenter↔View can leak (memory) |
| No Android deps in logic | Manual lifecycle/rotation handling |

### 📱 In Android / libraries
1. ✅ **A `XyzContract` interface** (`interface View { fun showLoading() }` +
   `interface Presenter`) — the hallmark MVP file you'll find in legacy codebases.
2. ✅ **Mosby** (`MvpView`, `MvpPresenter`) — the best‑known Android MVP library.
3. ✅ **Moxy** — MVP with view‑state restoration across rotation.
4. ≈ **Google's old `todo-mvp` architecture sample** — the reference MVP app that
   popularised the pattern (2015–2019 era).
5. ≈ **`Presenter.attachView()` / `detachView()`** in `onStart`/`onStop` — the manual
   lifecycle handling MVP requires (and a common leak source). For a **Fragment** you
   must *also* release the view in `onDestroyView()`, which fires before `onDestroy()`
   and can happen without `onStop()` during back‑stack transactions — detaching only
   in `onStop()` is exactly how the leak happens.
6. ↔ **Modern equivalent** — Jetpack **`ViewModel`** removes the View interface and
   the manual attach/detach entirely. Prefer MVVM for new code.

### 📚 Learn more
- Architecture guide (why MVVM superseded MVP): <https://developer.android.com/topic/architecture>

---

## MVVM: Model-View-ViewModel

> **The Google‑recommended pattern.** Learn this one well.

### In one line
The **ViewModel exposes observable state**; the **View observes it** and re‑renders.
The ViewModel never references the View — it just publishes data.

### Real‑world analogy
An **airport departures board.** The board (ViewModel) publishes flight status. Any
number of travellers (Views) look at it and react. The board doesn't know who's
watching, doesn't hold a list of travellers, and keeps working when someone walks
away — which is exactly why the ViewModel can't leak your Activity.

### How it works
- **View** observes state (`LiveData`/`StateFlow`) and forwards events by calling
  ViewModel functions.
- **ViewModel** (a Jetpack `ViewModel`) holds UI state, survives configuration
  changes, and calls the Repository. **No View reference** → no leaks, easy tests.
- **Model / Repository** provides data.

The magic vs MVP: the View **observes** state instead of the middle layer pushing to
a View interface. Fewer interfaces, and the Jetpack `ViewModel` survives rotation.

### UML

```mermaid
classDiagram
    class View {
        +collect(state)
        +onClick()
    }
    class StateFlow~UiState~ {
        <<observable>>
    }
    class UserViewModel {
        -_state MutableStateFlow
        +state StateFlow
        +loadUsers()
    }
    class UserRepository
    View --> UserViewModel : calls functions (events up)
    UserViewModel --> StateFlow~UiState~ : publishes into
    View ..> StateFlow~UiState~ : subscribes to (state down)
    UserViewModel --> UserRepository : fetches
```

*(Note there is **no** `ViewModel --> View` arrow. The ViewModel publishes to a
`StateFlow`; the View subscribes to it. Neither knows the other's type — that's the
whole point.)*

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **View** | Activity / Fragment / Composable. **Dumb**: observe state, draw it. |
| **UserViewModel** | Holds UI state, survives rotation, calls the repository. |
| `_state` (private) | The **mutable** state — only the ViewModel can change it. |
| `state` (public) | The **read‑only** stream the View subscribes to. |
| **UserRepository** | Where the data comes from. |

**The one arrow that matters:** MVP's Presenter *holds* the View; the ViewModel
**holds nothing**. Data reaches the UI by being *emitted*, not pushed. That single
change removes leaks, removes the `Contract` interfaces, and lets the ViewModel
outlive the screen.

**The two‑way loop:**
- **Up:** the View calls plain functions (`viewModel.loadUsers()`).
- **Down:** the View *observes* `state` and re‑renders whenever it changes.

### Kotlin example (StateFlow + Jetpack ViewModel)

```kotlin
data class UsersUiState(
    val loading: Boolean = false,
    val users: List<User> = emptyList(),
    val error: String? = null,
)

@HiltViewModel
class UsersViewModel @Inject constructor(
    private val repo: UserRepository,
) : ViewModel() {

    private val _state = MutableStateFlow(UsersUiState())
    val state: StateFlow<UsersUiState> = _state.asStateFlow()

    fun loadUsers() {
        viewModelScope.launch {
            _state.update { it.copy(loading = true) }
            runCatching { repo.getUsers() }
                .onSuccess { users -> _state.update { it.copy(loading = false, users = users) } }
                .onFailure { e -> _state.update { it.copy(loading = false, error = e.message) } }
        }
    }
}

// View (Activity/Fragment) — just observes and renders:
@AndroidEntryPoint
class UsersFragment : Fragment() {
    private val viewModel: UsersViewModel by viewModels()

    override fun onViewCreated(v: View, s: Bundle?) {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.state.collect { render(it) }
            }
        }
        viewModel.loadUsers()
    }
    private fun render(state: UsersUiState) { /* update views */ }
}
```

### In Jetpack Compose it's even cleaner

```kotlin
@Composable
fun UsersScreen(viewModel: UsersViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    when {
        state.loading -> CircularProgressIndicator()
        state.error != null -> Text("Error: ${state.error}")
        else -> UserList(state.users)
    }
}
```

### 🧩 How each Android piece maps onto the pattern

| MVVM role | Views‑based app | Compose app |
|---|---|---|
| **View** | `Activity` / `Fragment` + XML | `@Composable` function |
| **Observing** | `observe(viewLifecycleOwner)` or `repeatOnLifecycle` + `collect` | `collectAsStateWithLifecycle()` |
| **ViewModel** | Jetpack `ViewModel` (`by viewModels()`) | same (`hiltViewModel()`) |
| **Observable state** | `LiveData<UiState>` | `StateFlow<UiState>` |
| **Events up** | `viewModel.onRefresh()` | the same function call |
| **Model** | `Repository` → Room / Retrofit | identical |
| **Survives rotation** | ✅ the ViewModel | ✅ |
| **Survives process death** | `SavedStateHandle` | `SavedStateHandle` / `rememberSaveable` |

**The test:** search your ViewModel for `View`, `Context`, `Activity` or `findViewById`.
If you find any, it isn't MVVM yet — the ViewModel must be ignorant of the UI.

### 🔍 The full picture — one user tap, end to end

This is what "MVVM + Repository" actually looks like at runtime:

```mermaid
sequenceDiagram
    participant U as User
    participant V as Fragment / Composable
    participant VM as UsersViewModel
    participant R as UserRepository
    participant DB as Room
    participant N as Retrofit

    Note over VM,DB: on init: VM collects repo.observeUsers() (a Flow)
    DB-->>R: current cached list
    R-->>VM: cached list
    VM-->>V: 🔄 state emitted → list renders (instantly, offline-safe)
    U->>V: taps "Refresh"
    V->>VM: refresh()
    VM-->>V: 🔄 state(loading = true) → spinner
    VM->>R: refresh()
    R->>N: GET /users
    N-->>R: fresh list
    R->>DB: upsert
    DB-->>R: Flow re-emits (table invalidated)
    R-->>VM: fresh list
    VM-->>V: 🔄 state(loading = false, users = …) → list updates
```

**Notice three things this diagram makes obvious:**
1. **The arrows back to the View are dashed** — the ViewModel *emits state*, it never
   holds a reference to the View. That's why rotation can't leak or crash it.
2. **The ViewModel never touches Retrofit or Room** — every arrow goes through the
   Repository, including the Flow re‑emission.
3. **The UI updates twice** (cached first, then fresh) because the ViewModel
   **observes a stream** rather than requesting a one‑off snapshot. That requires the
   repository to expose a `Flow` (`observeUsers()`) *and* a separate `refresh()` —
   a plain `suspend getUsers()` would only ever update once.

### 🔍 Why the ViewModel survives rotation

```mermaid
flowchart TD
    subgraph Before["Before rotation"]
        A1[Activity #1] --> S[ViewModelStore]
        S --> VM[UsersViewModel<br/>holds loaded data]
    end
    subgraph After["After rotation"]
        A2[Activity #2 - NEW object] --> S
    end
    S -.retained by ComponentActivity<br/>as non-configuration state.-> S
```

**The flow:** the Activity object is destroyed and a brand‑new one created — but
`ComponentActivity` hands the **`ViewModelStore` to the system as non‑configuration
instance state**, and the new Activity picks it back up. Asking for a
`UsersViewModel` returns **the same instance**, with the data it already had.

> ⚠️ Two caveats worth knowing: this does **not** survive *process death* (use
> `SavedStateHandle` — see [Memento](05-behavioral-patterns.md#memento)), and whether
> the user sees zero flicker still depends on your collection logic — e.g. using
> `stateIn(..., WhileSubscribed(5_000))` so the flow isn't torn down and re‑queried
> during the rotation gap.

### ✅ When to use / 🚫 When to avoid
- ✅ **Almost every modern Android app.** Default choice, works great with Compose.
- 🚫 Trivial one‑screen throwaway apps (though it's still fine there).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Survives config changes (Jetpack VM) | State can sprawl without discipline |
| No View reference → no leaks, testable | Multiple `LiveData`/flows can desync |
| First‑class Jetpack + Compose support | Learning curve for beginners |
| Less boilerplate than MVP | |

### 📱 In Android / libraries
1. **Jetpack `ViewModel` + `viewModels()`/`hiltViewModel()`**.
2. **`LiveData`**, **`StateFlow`**, **Data Binding** (`@={}` two‑way binding).
3. **`collectAsStateWithLifecycle()`** in Compose.
4. **`SavedStateHandle`** for state that survives process death.
5. **Databinding library** `<layout>`/`<data>` binding to VM.
6. **Room + ViewModel** exposing DB `Flow`s.
7. **Paging 3** `Pager().flow.cachedIn(viewModelScope)`.
8. **Hilt `@HiltViewModel`** injection.
9. **Navigation `by navGraphViewModels`** scoped state.
10. Nearly every Google architecture sample (e.g. *Now in Android*).

### 📚 Learn more
- ViewModel: <https://developer.android.com/topic/libraries/architecture/viewmodel>
- UI layer guide: <https://developer.android.com/topic/architecture/ui-layer>
- *Now in Android* sample: <https://github.com/android/nowinandroid>

---

## MVI: Model-View-Intent

### In one line
An evolution of MVVM with **one single immutable state object** and a **one‑way data
flow**: user *Intents* → reducer → new *State* → View renders.

*(Here "Intent" means user intention/event — **not** `android.content.Intent`.)*

### Real‑world analogy
A **vending machine.** You can only interact through a fixed set of **buttons**
(Intents). Each press moves the machine to exactly one new, fully‑described
**state** (idle → coin accepted → dispensing), and the display always shows that
one state. You can never put it into a half‑valid condition, and knowing the state
tells you everything.

### UML

```mermaid
classDiagram
    class CounterState {
        <<data class>>
        +count Int
        +loading Boolean
    }
    class CounterIntent {
        <<sealed>>
    }
    class Increment
    class Decrement
    class CounterViewModel {
        -_state MutableStateFlow~CounterState~
        +state StateFlow~CounterState~
        +onIntent(CounterIntent) void
    }
    class View

    CounterIntent <|.. Increment
    CounterIntent <|.. Decrement
    View ..> CounterIntent : sends
    CounterViewModel --> CounterState : reduces to new
    View ..> CounterState : collects
```

Note the **single** `onIntent()` entry point and the **single** `state` output —
that's the whole pattern. As in MVVM, there is **no `ViewModel --> View` arrow**: the
ViewModel publishes state and the View subscribes to it.

### How it works (the unidirectional loop)

```mermaid
flowchart LR
    U[User action] -->|Intent/Event| VM[ViewModel/Reducer]
    VM -->|produces new| S[Immutable State]
    S -->|render| V[View]
    V -->|next action| U
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Intent** | A user action, modelled as an object (`Increment`, `Submit`). |
| **Reducer** | A pure function: `(oldState, intent) → newState`. |
| **State** | **One immutable object** describing the *entire* screen. |
| **View** | Renders that state. Sends intents. Nothing else. |

**It's a circle, and it only turns one way.** There is no path from View back to State
except by sending an Intent — which is precisely what makes MVI predictable: to know
why the screen looks like it does, you only need the last state and the intent that
produced it.

- Everything the screen needs is in **one `State` data class** (single source of truth).
- The View sends **Intents** (events) up; the ViewModel **reduces** them into a new
  State; the View renders that State. Data flows **one way**, always.
- Optional **side effects** (one‑shot events like navigation/toasts) go through a
  separate channel (`SharedFlow`/`Channel`) so they aren't re‑emitted on rotation.

### Kotlin example

```kotlin
// State: one immutable object describing the whole screen
data class CounterState(val count: Int = 0, val loading: Boolean = false)

// Intents: everything the user can do
sealed interface CounterIntent {
    data object Increment : CounterIntent
    data object Decrement : CounterIntent
}

class CounterViewModel : ViewModel() {
    private val _state = MutableStateFlow(CounterState())
    val state: StateFlow<CounterState> = _state.asStateFlow()

    fun onIntent(intent: CounterIntent) {           // single entry point
        _state.update { current ->                  // reducer: State -> State
            when (intent) {
                CounterIntent.Increment -> current.copy(count = current.count + 1)
                CounterIntent.Decrement -> current.copy(count = current.count - 1)
            }
        }
    }
}
```

### 🧩 How each Android piece maps onto the pattern

| MVI role | Typical Android implementation | Library equivalents |
|---|---|---|
| **Intent** (user action) | `sealed interface UiEvent` + `onEvent(e)` | Orbit `intent {}`, Mavericks actions |
| **Reducer** | `_state.update { it.copy(...) }` | Orbit `reduce {}`, a Redux reducer |
| **State** | one `data class UiState` in a `StateFlow` | Mavericks `MavericksState`, Orbit `Container` |
| **View** | Compose reading `collectAsStateWithLifecycle()` | same |
| **Side effect** | `Channel`/`SharedFlow` for nav & snackbars | Orbit `postSideEffect` |

**The test:** can you describe the whole screen with **one value**, and reproduce any
bug by replaying a list of intents? If state is spread across several fields, you're
doing MVVM — which is fine, just not MVI.

### 🔍 The MVI loop in practice — a search screen

Watch how **every** interaction becomes an Intent, and **every** result is one new
State object:

```mermaid
sequenceDiagram
    participant U as User
    participant V as Compose UI
    participant VM as ViewModel (reducer)
    participant R as Repository

    U->>V: types "kotlin"
    V->>VM: onIntent(QueryChanged("kotlin"))
    VM->>VM: state.copy(query = "kotlin")
    VM-->>V: State(query="kotlin", loading=false)
    U->>V: taps Search
    V->>VM: onIntent(Submit)
    VM->>VM: state.copy(loading = true)
    VM-->>V: State(loading=true) → spinner
    VM->>R: search("kotlin")
    R-->>VM: results
    VM->>VM: state.copy(loading=false, results=…)
    VM-->>V: State(results=[…]) → list renders
```

**Why teams adopt this:** at any moment the screen is described by **one value**. To
reproduce a bug, you log that one object. To test, you assert on it:

```kotlin
@Test fun `submitting a query shows results`() = runTest {
    vm.onIntent(QueryChanged("kotlin"))
    vm.onIntent(Submit)
    assertEquals(expectedResults, vm.state.value.results)   // one object to assert on
}
```

### ⚠️ The one‑shot event trap (and its fix)

Navigation and snackbars must fire **exactly once** — but `StateFlow` replays its
last value to every new collector, so a rotation would re‑trigger them:

```mermaid
flowchart LR
    subgraph Wrong["❌ event inside State"]
        A["State(navigateTo = 'detail')"] --> B[rotate]
        B --> C["state replayed<br/>→ navigates AGAIN"]
    end
    subgraph Right["✅ separate effect channel"]
        D["StateFlow → screen state"] --> E[safe to replay]
        F["SharedFlow/Channel → effects"] --> G[consumed once]
    end
```

```kotlin
class SearchViewModel : ViewModel() {
    val state: StateFlow<SearchState> = …            // replayable screen state
    private val _effects = Channel<Effect>(Channel.BUFFERED)
    val effects = _effects.receiveAsFlow()            // one-shot: navigate, toast
}
```

> ⚠️ **Know the official position before you reach for a `Channel`.** Google's
> [UI events guide](https://developer.android.com/topic/architecture/ui-layer/events)
> recommends that ViewModel‑originated events **result in a state update** — e.g. a
> `userMessage: String?` field you clear once shown, or a boolean the UI consumes in a
> `LaunchedEffect`. A `Channel` is the widely used community alternative; buffer it,
> and remember an unbuffered one can suspend or drop if nothing is collecting.
> `SingleLiveEvent` is the older workaround and is no longer recommended.

### MVVM vs MVI (the key differences)
| | **MVVM** | **MVI** |
|--|----------|---------|
| State shape | Often several `LiveData`/flows | **One** immutable state object |
| Data flow | Can be bidirectional/ad‑hoc | Strictly **unidirectional** |
| Events in | Direct VM method calls | Modeled **Intents** (often sealed) |
| Predictability | Good | **Excellent** (state is reproducible) |
| Boilerplate | Less | More (intents, reducer, effects) |
| Best with | Views or Compose | Compose, complex screens |

### ✅ When to use / 🚫 When to avoid
- ✅ Complex screens with lots of interacting state; teams wanting predictability;
  Compose apps. Great for reproducing bugs (state is a single value).
- 🚫 Simple screens — the intent/reducer/effect ceremony is overkill.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Single source of truth | More boilerplate |
| Predictable, reproducible state | Can feel heavy for small screens |
| Great for time‑travel debugging | Everything‑is‑a‑state can be verbose |
| Pairs perfectly with Compose | One‑off events need special handling |

### 📱 In Android / libraries
1. **Jetpack Compose** naturally embraces unidirectional data flow (**UDF**).
2. **Orbit MVI**, **Mavericks (Airbnb)**, **MVICore (Badoo)**, **Ballast**.
3. **Redux/Flux‑style** stores ported to Android.
4. **Molecule** (Cash App) — Compose runtime for building state flows.
5. **`sealed class` state + `StateFlow`** — the DIY MVI most apps use.
6. **Circuit (Slack)** — Compose‑driven UDF architecture.
7. **`Channel`/`SharedFlow` for side‑effects** (nav, snackbars).
8. **Paging 3** exposes a single `LoadState`.
9. **`Reducer` patterns** in many KMP apps.
10. **Compose `State` hoisting** is MVI in miniature.

### 📚 Learn more
- UDF / UI events: <https://developer.android.com/topic/architecture/ui-layer>
- Orbit MVI: <https://orbit-mvi.org/>

---

## Repository

### In one line
A class that is the **single source of truth for a type of data**, hiding *where* the
data comes from (network, database, cache) behind a clean interface.

### Real‑world analogy
A **librarian.** You ask for a book; you don't care whether she pulls it off the
shelf (cache), fetches it from the basement archive (local DB), or orders it from
another branch (network). You get the book. If the process changes, your request
doesn't.

### How it works
The ViewModel asks the Repository for data. The Repository decides: return cached
data? fetch from network and save to DB? The rest of the app **doesn't care** — it's
a Facade over your data sources, and the backbone of the **Data layer**.

### UML

```mermaid
classDiagram
    class UserRepository {
        <<interface>>
        +observeUsers() Flow~List~User~~
        +refresh() void
    }
    class UserRepositoryImpl
    class RemoteDataSource {
        +fetchUsers()
    }
    class LocalDataSource {
        +queryUsers()
        +saveUsers()
    }
    UserRepository <|.. UserRepositoryImpl
    UserRepositoryImpl --> RemoteDataSource : network
    UserRepositoryImpl --> LocalDataSource : cache / DB
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **UserRepository** | The **interface** — all the ViewModel ever sees. |
| **UserRepositoryImpl** | The one class that knows about network *and* database. |
| **RemoteDataSource** | Retrofit — the internet. |
| **LocalDataSource** | Room — the cache. |

**The value is the boundary:** everything above the interface is blissfully ignorant
of *where* data comes from. Switch Retrofit→Ktor, add a memory cache, or go
offline‑first, and **not one ViewModel changes**.

**One sentence:** *one class owns the answer to "where does this data come from?", so
nobody else has to ask.*

### Kotlin example (offline‑first: DB is the source of truth)

```kotlin
interface UserRepository {
    fun observeUsers(): Flow<List<User>>
    suspend fun refresh()
}

class DefaultUserRepository(
    private val api: UserApi,        // Retrofit
    private val dao: UserDao,        // Room
) : UserRepository {

    // UI always reads from the DB — the single source of truth:
    override fun observeUsers(): Flow<List<User>> = dao.observeAll()

    override suspend fun refresh() {
        val fresh = api.getUsers()   // network
        dao.upsertAll(fresh)         // write-through cache → Flow re-emits to UI
    }
}
```

### 🧩 How each Android piece maps onto the pattern

| Repository role | Typical Android implementation |
|---|---|
| **The interface** | `interface UserRepository` (ideally in the domain layer) |
| **The implementation** | `DefaultUserRepository @Inject constructor(api, dao)` |
| **Remote data source** | Retrofit service, Firebase, gRPC |
| **Local data source** | Room DAO, DataStore, an in‑memory cache |
| **Source of truth** | usually the **DAO's `Flow`** (offline‑first) |
| **Sync trigger** | `refresh()`, `WorkManager`, pull‑to‑refresh |
| **Paged data** | Paging 3 `RemoteMediator` (network + DB together) |
| **In tests** | `FakeUserRepository` implementing the same interface |

**The test:** your ViewModel must not know **where** data comes from. If it imports
Retrofit or Room, the repository boundary has leaked.

### 🔍 How Android really does it — offline‑first with Room + Retrofit

The rule that makes offline‑first work: **the UI only ever reads from the database.**
The network's only job is to *update* that database.

```mermaid
flowchart TD
    UI[ViewModel / UI] -->|"observes ONLY this"| DB[(Room — single source of truth)]
    DB -->|"Flow emits on every change"| UI
    R[Repository.refresh] -->|1. fetch| NET[(Retrofit / server)]
    NET -->|2. fresh DTOs| R
    R -->|3. map + upsert| DB
    DB -.->|4. Flow auto-emits| UI
```

**The flow, step by step:**
1. The screen opens and observes `dao.observeAll()` → shows **cached data instantly**,
   even with no network.
2. In parallel, `refresh()` calls the API.
3. Fresh data is mapped and **written to Room**.
4. Room's `Flow` emits automatically → the UI updates. **Nobody called the UI.**

**Why "the DB is the source of truth" matters:**

| | UI reads from network | UI reads from DB ✅ |
|--|----------------------|---------------------|
| Offline | ❌ blank screen | ✅ shows whatever is cached |
| Slow network | ❌ spinner | ✅ cached data first, then updates |
| Two screens open | ❌ can disagree | ✅ eventually consistent (same source) |
| Source of truth | ambiguous | exactly one |

> ⚠️ **Two honest caveats:** the cache can be **empty on first launch** (so still
> design an empty state), and `refresh()` **doesn't call itself** — something has to
> launch it (screen start, pull‑to‑refresh, or a WorkManager sync).

```kotlin
class DefaultUserRepository(private val api: UserApi, private val dao: UserDao) {
    fun observeUsers(): Flow<List<User>> = dao.observeAll()   // UI reads HERE only

    suspend fun refresh() {
        val fresh = api.getUsers()   // network
        dao.upsertAll(fresh)         // write-through → Flow re-emits → UI updates
    }
}
```

### ✅ When to use / 🚫 When to avoid
- ✅ **Any app that touches network or a database** (i.e. most apps). Essential for
  offline‑first, caching, and testable ViewModels.
- 🚫 A tiny app with a single hard‑coded data source and no caching.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Swap/mock data sources easily | Extra layer for trivial apps |
| Single source of truth, caching | Can become a dumping ground |
| Testable ViewModels (inject fake repo) | Boilerplate interfaces |
| Offline‑first support | |

### 📱 In Android / libraries
1. **Google's official Data layer** = repositories + data sources.
2. **Room `Dao` + Retrofit `Api`** combined behind a repository.
3. **Paging 3 `RemoteMediator`** — repository‑level network+DB paging.
4. **`DataStore`** wrapped by a settings repository.
5. **Firebase repositories** wrapping Firestore/RTDB.
6. **`NetworkBoundResource`** pattern (Google sample).
7. **WorkManager sync** writing through a repository.
8. **`Store` library (Dropbox/Mobile Native Foundation)**.
9. ** Apollo GraphQL** normalized cache behind a repo.
10. *Now in Android* uses repositories per data type.

### 📚 Learn more
- Data layer: <https://developer.android.com/topic/architecture/data-layer>
- Offline‑first: <https://developer.android.com/topic/architecture/data-layer/offline-first>

---

## Use Case (Interactor)

### In one line
A class that encapsulates **one specific piece of business logic** (one action), sitting
between the ViewModel and Repositories — the heart of the **Domain layer**.

### Real‑world analogy
A **single recipe card.** "Make an omelette" is one card with one job. Multiple cooks
(ViewModels) can follow the same card, and the card doesn't care which shop the eggs
came from (Repository). One card = one action = easy to test and reuse.

### UML

```mermaid
classDiagram
    class NewsViewModel {
        -getNews GetVisibleNewsUseCase
    }
    class GetVisibleNewsUseCase {
        -newsRepo NewsRepository
        -settingsRepo SettingsRepository
        +invoke() Flow~List~News~~
    }
    class NewsRepository { <<interface>> }
    class SettingsRepository { <<interface>> }

    NewsViewModel --> GetVisibleNewsUseCase : invokes
    GetVisibleNewsUseCase --> NewsRepository
    GetVisibleNewsUseCase --> SettingsRepository
```

The use case combines **two** repositories — logic that would otherwise bloat the
ViewModel and be duplicated in every screen that needs it.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **NewsViewModel** | UI state only — it just *invokes* the use case. |
| **GetVisibleNewsUseCase** | One business rule: *"news, minus blocked topics."* |
| **NewsRepository / SettingsRepository** | Two data sources it combines. |

**Why not put this in the ViewModel?** Because the moment a *second* screen needs
"visible news", you'd copy the filtering logic — and the two copies would drift. The
use case is the single home for that rule.

**One sentence:** *one class, one business action, reusable by any ViewModel.*

### 🧩 How each Android piece maps onto the pattern

| Use Case role | Typical Android implementation |
|---|---|
| **Naming** | `GetVisibleNewsUseCase`, `RefreshFeedUseCase` (verb + noun) |
| **Entry point** | a single `operator fun invoke()` → callers write `getNews()` |
| **Returns a stream** | `Flow<T>` when the UI should keep observing |
| **One‑shot action** | `suspend operator fun invoke(): Result<T>` |
| **Dependencies** | one or more **repository interfaces**, injected |
| **Where it lives** | `:core:domain` — pure Kotlin, no Android imports |
| **Used by** | ViewModels (often several — that's the point) |
| **In tests** | plain JUnit with fake repositories |

**The test:** a use case earns its place when it either **combines multiple sources**
or is **reused by more than one ViewModel**. One that just forwards a single
repository call is pure ceremony — skip it.

### How it works
When logic is complex or **reused across ViewModels**, extract it into a Use Case like
`GetTrendingNewsUseCase`. It's optional — add it only when a ViewModel gets too busy or
logic is shared. Often exposes a single `operator fun invoke()`.

### Kotlin example

```kotlin
class GetVisibleNewsUseCase(
    private val newsRepo: NewsRepository,
    private val settingsRepo: SettingsRepository,
) {
    // Combine two repositories' business logic in one reusable place:
    operator fun invoke(): Flow<List<News>> =
        combine(newsRepo.observe(), settingsRepo.blockedTopics()) { news, blocked ->
            news.filterNot { it.topic in blocked }
        }
}

// Called like a function:
class NewsViewModel(private val getNews: GetVisibleNewsUseCase) : ViewModel() {
    val news = getNews().stateIn(viewModelScope, SharingStarted.Lazily, emptyList())
}
```

### ✅ When to use / 🚫 When to avoid
- ✅ Logic is **reused** by multiple ViewModels, or a ViewModel is doing too much.
- 🚫 Simple apps — a ViewModel calling a Repository directly is fine. Don't add a
  Use Case that just forwards one call (a pointless pass‑through).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Reusable, single‑responsibility logic | Can create many tiny classes |
| Thin, focused ViewModels | Pass‑through use cases add noise |
| Very easy to unit‑test | Extra layer for simple apps |

### 📱 In Android
- Google's optional **Domain layer**. Common in large, multi‑module apps and Clean
  Architecture codebases. Named `...UseCase` or `...Interactor`.

### 📱 In Android / libraries
1. ✅ **Google's Domain layer** — `GetXUseCase` classes with a single
   `operator fun invoke()`, injected into ViewModels via Hilt.
2. ✅ ***Now in Android*** — e.g. `GetFollowableTopicsUseCase`, combining several
   repositories into one stream.
3. ✅ **Combining repositories** — `combine(newsRepo.observe(), settingsRepo.x())`
   inside a use case rather than in the ViewModel.
4. ✅ **`:core:domain` module** in multi‑module apps — a pure Kotlin/JVM module with
   no `android.*` imports, making use cases trivially unit‑testable.
5. ✅ **Interactor naming** in Clean Architecture codebases (`LoginInteractor`).
6. ≈ **`suspend operator fun invoke()`** for one‑shot actions
   (`RefreshNewsUseCase()`), vs returning a `Flow` for streams.
7. ⚠️ **Anti‑pattern to avoid** — a use case that just forwards a single repository
   call adds a layer with no benefit; skip it until logic is real or shared.

### 📚 Learn more
- Domain layer: <https://developer.android.com/topic/architecture/domain-layer>

---

## Mapper (Data Mapper)

### In one line
A small, dedicated function/class that **converts a model from one layer's shape to
another** (e.g. network DTO → domain model → UI model), keeping layers independent.

### Real‑world analogy
A **currency exchange counter.** Your money is worth the same, but each country needs
its own notes. The counter converts at the border so nobody inside has to deal with
foreign currency. Mappers sit at your layer borders doing exactly that.

### UML

```mermaid
classDiagram
    class UserDto {
        +user_id String
        +full_name String
    }
    class User {
        +id String
        +name String
    }
    class UserUiModel {
        +displayName String
    }
    class Mappers {
        +toDomain(UserDto)$ User
        +toUi(User)$ UserUiModel
    }
    Mappers ..> UserDto : reads
    Mappers ..> User : produces
    Mappers ..> UserUiModel : produces
```

### 🧩 How each Android piece maps onto the pattern

| Boundary | From → To | Typical implementation |
|---|---|---|
| Network → domain | `UserDto` → `User` | `fun UserDto.toDomain()` extension |
| Domain → database | `User` → `UserEntity` | `fun User.toEntity()` |
| Database → domain | `UserEntity` → `User` | `fun UserEntity.toDomain()` |
| Domain → UI | `User` → `UserUiModel` | `fun User.toUi()` (formats strings) |
| Custom column types | `LocalDate` ↔ `Long` | Room `@TypeConverter` |
| JSON ↔ objects | JSON → `UserDto` | Moshi/Gson adapters (generated) |
| Streams | `Flow<Entity>` → `Flow<Domain>` | `.map { it.toDomain() }` |
| Paged data | `PagingData<Entity>` | `pagingData.map { it.toDomain() }` |

**The test:** each mapper sits at **exactly one layer boundary** and knows both sides.
If a Compose function reads `user.full_name`, a DTO has escaped into the UI — you're
missing a mapper.

### Why bother with 2–3 models for "the same" thing?

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **UserDto** | The **network** shape — `snake_case`, everything nullable. |
| **User** | The **domain** shape — clean, non‑null, what your logic wants. |
| **UserUiModel** | The **display** shape — pre‑formatted strings. |
| **Mappers** | The small functions converting between them at each border. |

**The mappers are the seams.** Without them, a backend renaming `full_name` would
break your Compose code. With them, exactly **one function** changes.

Because each layer has different needs:
- **DTO** (data layer) matches the JSON/DB exactly — nullable fields, snake_case,
  server quirks.
- **Domain model** is clean Kotlin your business logic loves.
- **UI model** is pre‑formatted for display (e.g. `"₹1,299"`, not `1299.0`).

Coupling them means a server rename breaks your UI. **Mappers** are the seams.

### Kotlin example

```kotlin
// Data layer (matches JSON):
data class UserDto(val user_id: String?, val full_name: String?, val age: Int?)

// Domain layer (clean):
data class User(val id: String, val name: String, val age: Int)

// Mapper: one obvious place for the conversion + null handling:
fun UserDto.toDomain() = User(
    id = user_id.orEmpty(),
    name = full_name?.trim().orEmpty(),
    age = age ?: 0,
)
```

### ✅ When to use / 🚫 When to avoid
- ✅ Multi‑layer/Clean apps where the network/DB shape shouldn't leak into UI or
  domain. Anywhere a DTO's quirks would otherwise infect the whole app.
- 🚫 Tiny apps where one model is genuinely fine everywhere — don't create three
  identical classes and mappers just for ceremony.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Layers evolve independently | Boilerplate (extra classes + mappers) |
| One place for null/format handling | Can feel repetitive |
| Domain stays framework‑free | Mapping cost at scale |

### 📱 In Android / libraries
1. ✅ **Extension functions `toDomain()` / `toUi()` / `toEntity()`** — the idiomatic
   Android mapper.
2. ✅ **Room `@TypeConverter`** — maps custom types ↔ DB columns.
3. ✅ **Moshi/Gson adapters** — map JSON ↔ Kotlin objects.
4. ✅ **Paging 3 `pagingData.map { }`** — maps items for the UI.
5. ✅ **`Flow.map { it.toUiModel() }`** in ViewModels.
6. ≈ **MapStruct / KMapper** libraries auto‑generate mappers.
7. ✅ **Per‑layer models** (`*Dto` / domain / `*UiState`) in *Now in Android*.

### 📚 Learn more
- Data layer & models: <https://developer.android.com/topic/architecture/data-layer>

---

## Clean Architecture

### In one line
Organize the whole app into **concentric layers** where dependencies point **inward** —
inner layers (business rules) know nothing about outer layers (UI, frameworks, DB).

### Real‑world analogy
An **onion** (or a castle with rings of walls). The **core** holds what truly matters
— your business rules. Outer rings (UI, database, network) are **replaceable shells**.
You can swap the outer wall (switch Room → SQLDelight, XML → Compose) without touching
the core. Crucially, the core doesn't know the shells exist.

### The dependency rule (the whole idea)

```mermaid
flowchart TD
    subgraph Presentation["🟦 Presentation (UI) — knows Android"]
        UI[Activity / Compose / ViewModel]
    end
    subgraph Domain["🟩 Domain (pure Kotlin — NO Android imports)"]
        UC[Use Cases]
        E[Entities / Models]
        PORT["UserRepository<br/>(interface = the PORT)"]
    end
    subgraph Data["🟨 Data — knows Room, Retrofit"]
        IMPL[DefaultUserRepository]
        DS[Room / Retrofit / DataStore]
    end
    UI --> UC
    UC --> E
    UC --> PORT
    IMPL -.implements.-> PORT
    IMPL --> DS
```

> 🔑 **The trick that makes it "clean":** the interface (`UserRepository`) lives in
> **Domain**, but the class that implements it lives in **Data**. So the arrow from
> Data points **inward**, even though data flows outward. That inversion is
> [DIP](02-solid-principles.md#d--dependency-inversion-principle-dip) doing the work.

### 🤔 The diagram in plain English
| Layer | Who it is | Allowed to know |
|-------|-----------|-----------------|
| 🟦 **Presentation** | Activities, Composables, ViewModels | Domain only |
| 🟩 **Domain** | Entities, use cases, **repository interfaces** | **nothing** — pure Kotlin |
| 🟨 **Data** | Room, Retrofit, repository *implementations* | Domain only |

**Read every arrow — they all point inward (toward Domain), never outward.** That one
rule is the whole architecture:
- Presentation → Domain ✅
- Data → Domain ✅
- Domain → *anything* ❌ **never**

**The payoff in one sentence:** *your business rules don't know Android exists, so
they can't break when Android changes* — and they test in milliseconds with plain
JUnit.

### 🧩 How each Android piece maps onto the pattern

| Clean layer | Gradle module | What lives there | Android SDK allowed? |
|---|---|---|---|
| **Entities / domain models** | `:core:domain` | `data class User`, business rules | ❌ never |
| **Use cases** | `:core:domain` | `GetUserUseCase` | ❌ never |
| **Ports (interfaces)** | `:core:domain` | `interface UserRepository` | ❌ never |
| **Interface adapters** | `:core:data` | `DefaultUserRepository`, mappers | ✅ |
| **Frameworks / drivers** | `:core:network`, `:core:database` | Retrofit, Room | ✅ |
| **Presentation** | `:feature:*` | ViewModels, Compose screens | ✅ |
| **Composition root** | `:app` | Hilt modules binding ports → impls | ✅ |

**The test:** open `:core:domain`'s `build.gradle.kts`. If it applies
`com.android.library` or depends on Room/Retrofit, the architecture isn't clean —
Gradle should make the violation **impossible to compile**, not just discouraged.

### 🔍 How Android really does it — a multi‑module app

Here Gradle **enforces** the dependency rule: `:core:domain` simply cannot import
Room, because it doesn't depend on it.

```mermaid
flowchart TD
    APP[":app<br/>composition root"] --> FA[":feature:users"]
    APP --> FB[":feature:orders"]
    FA --> D[":core:domain<br/>pure Kotlin library"]
    FB --> D
    FA --> DATA[":core:data"]
    FB --> DATA
    DATA --> D
    DATA --> NET[":core:network"]
    DATA --> DBM[":core:database"]
```

> 🔑 **Two legitimate placements for `:core:data` — know both.**
>
> | | **Google's documented default** | **Strict Clean Architecture** |
> |---|---|---|
> | Who depends on `:core:data`? | feature modules **and** `:app` | **only** `:app`, the composition root |
> | What a feature imports | the repository **interface** from `:core:data` | only `:core:domain` |
> | Trade‑off | fewer modules, less DI ceremony | a feature *literally cannot* import a Room entity or Retrofit DTO |
>
> The Android modularization guide states plainly that **"Feature modules depend on
> data modules"**, and *Now in Android* follows it — its feature modules declare
> `implementation(projects.core.data)`. The stricter variant is a deliberate extra
> step some large teams take. **Either is fine; what is never fine is the domain
> layer depending on data.** The diagram above shows the documented default.

```kotlin
// core/domain/build.gradle.kts — note what's MISSING
plugins { kotlin("jvm") }        // ← not com.android.library!
dependencies {
    implementation(libs.kotlinx.coroutines.core)
    // no Room, no Retrofit, no Android SDK — the compiler enforces purity
}
```

**What each layer may know:**

| Layer | May depend on | Must NEVER know about |
|-------|---------------|------------------------|
| **Presentation** | Domain | Room, Retrofit, DTOs |
| **Domain** | only platform‑independent libraries (e.g. coroutines) | Android, UI, DB, network |
| **Data** | Domain | Compose, Activities, ViewModels |

**Two concrete wins this buys you:**
1. **Domain tests are plain JUnit** — milliseconds, no emulator, no Robolectric.
2. **Swapping Retrofit for Ktor** touches only `:core:network` — Domain and
   Presentation don't even recompile against a changed API.

- **Domain** is pure Kotlin — no Android imports, no Room/Retrofit. It defines
  entities, use cases, and **repository interfaces**.
- **Data** *implements* those interfaces (Room/Retrofit live here).
- **Presentation** (UI) depends on Domain, never the other way around.
- Dependencies always point **inward** → the core business logic is framework‑free
  and trivially unit‑testable.

### ✅ When to use / 🚫 When to avoid
- ✅ **Large, long‑lived, multi‑module** apps with several developers and complex
  business rules.
- 🚫 **Small/medium apps** — the layering, mapping between models per layer, and
  interface count is real overhead. Plain MVVM + Repository is usually enough.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Framework‑independent, testable core | Lots of boilerplate & mapping |
| Highly modular & scalable | Overkill for small apps |
| Easy to swap frameworks/DB | Steeper learning curve |
| Clear team boundaries | More files/indirection |

### 📱 In Android / libraries
1. **Google's recommended layering** (UI / Domain / Data) is a pragmatic Clean
   Architecture.
2. ***Now in Android*** (official sample) — modularized Clean‑ish architecture.
3. **Multi‑module apps** with `:core:domain`, `:core:data`, `:feature:*`.
4. **Kotlin Multiplatform** — shared Domain layer across Android/iOS.
5. **Uncle Bob's Clean Architecture** adapted by many teams (buffer/Fernando Cejas
   samples).
6. Combined with **Hilt** for dependency inversion across layers.
7. **Per‑layer models** (`Entity` ↔ `DTO` ↔ `UiModel`) with mappers.
8. **`:domain` as a pure Kotlin/JVM module** (no `android.*`).
9. **Feature modules** wired via DI.
10. Large apps like many banking/e‑commerce apps use this.

### 📚 Learn more
- Architecture guide: <https://developer.android.com/topic/architecture>
- Modularization: <https://developer.android.com/topic/modularization>
- *Now in Android*: <https://github.com/android/nowinandroid>

---

## Which one should I use?

```mermaid
flowchart TD
    A[Building an Android app] --> B{App size / complexity?}
    B -->|Tiny demo / learning| C[MVVM - keep it simple]
    B -->|Typical production app| D[MVVM + Repository ✅ recommended]
    B -->|Complex screens, big team| E[MVI + Repository + Use Cases]
    B -->|Very large, multi-module| F[Clean Architecture + MVVM/MVI]
    G[Legacy View-based code] --> H[MVP if already there; migrate to MVVM]
```

**TL;DR for 90% of apps:** **MVVM + Repository**, split into **UI / Data** layers,
wired with **Hilt**, using **StateFlow/Compose**. Add an optional **Domain** layer,
**Use Cases**, and full **Clean Architecture / MVI** only when complexity demands it.

### 📚 Learn more
- Official architecture guide (read this): <https://developer.android.com/topic/architecture>
- Recommendations: <https://developer.android.com/topic/architecture/recommendations>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [05 · Behavioral](05-behavioral-patterns.md) | [README](README.md) | [07 · Kotlin Idioms](07-kotlin-idioms.md) |
