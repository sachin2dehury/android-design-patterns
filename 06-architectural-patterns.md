# 06 · Architectural Patterns (Android‑specific)

> **Architecture is not about adding folders, interfaces, and layers to satisfy a diagram—it is about controlling *who holds references to whom* and *who survives when Android kills your screen*.**
> These patterns aren't in the original "Gang of Four" book, yet they are **the most important patterns for real Android apps.** Every time you rotate a phone, Android destroys your `Activity`; every time your app goes to the background under memory pressure, Android can kill your entire OS process. Architectural patterns answer the survival question: *"Where do I put my UI code, my logic, and my data so rotation doesn't wipe the screen, background kills don't lose user input, and unit tests run in milliseconds on a laptop JVM instead of a slow emulator?"*
>
> The goal of every one of them is the same: **keep the UI thin, make logic testable, and stop the 2000‑line `Activity`.**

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

### 🗣️ Plain-English Jargon Translator

Architecture discussions throw around eight terms as if everyone is born knowing them. Loose definitions here are the direct cause of production bugs—pin them down before reading a single pattern:

| Term | Plain-English meaning | What it is NOT / Why the distinction matters |
|---|---|---|
| **UI State** | A snapshot of **everything the screen needs to draw right now** (`isLoading = false`, `users = [...]`, `errorMessage = null`). | **Not** the UI widgets themselves (`TextView.text`). **Screen UI = $f(\text{State})$**: given the exact same state object, the screen always draws the exact same pixels. |
| **Unidirectional Data Flow (UDF)** | A strict one-way traffic circle: **Events flow UP** (from the UI to the ViewModel), and **State flows DOWN** (from the ViewModel to the UI). | **Not** two-way binding where a text field mutates a model while the model simultaneously mutates the text field—a loop that causes infinite update cycles and mystery bugs. |
| **Single Source of Truth (SSOT)** | Exactly **one owner** holds the canonical copy of any piece of data (e.g., Room DB owns persistent user rows; `_state` in ViewModel owns screen state). Everyone else reads a stream derived from that owner. | **Not** keeping a `users` list inside the Adapter, a second copy in the Fragment, and a third in the ViewModel—which guarantees they will disagree after the first delete or refresh. |
| **Configuration Change vs. Process Death** | **Configuration change** (screen rotation, dark-mode toggle, foldable posture change) destroys and recreates the `Activity` inside the *same* live OS process (`ViewModel` survives in RAM). **System process death** happens when your app is in the background and Android's Low Memory Killer terminates the *entire Linux process* (`ViewModel` and all RAM die; only `SavedStateHandle` and disk survive). | Beginners routinely think `ViewModel` "persists data." It does **not**—it only survives configuration changes in memory. If the user switches to the camera app and comes back 10 minutes later, a `ViewModel` without `SavedStateHandle` or a database starts from scratch. |
| **DTO / Entity / Domain Model / UI Model** | Four shapes for the same concept at four borders: **DTO** (Data Transfer Object) matches raw JSON (`snake_case`, nullable); **Entity** matches a Room SQLite table (`@PrimaryKey`); **Domain Model** is clean, framework-free Kotlin for business rules; **UI Model** holds pre-formatted display strings (`"₹1,299"`). | **Not** ceremony for its own sake. Using one class for all four means a backend field rename (`full_name` → `display_name`) or a database migration breaks your Compose UI directly. |
| **Side Effect / One-shot Event** | An action that must happen **once** (navigating to a detail screen, showing a Snackbar, opening the system share sheet) rather than persistent screen state that should be redrawn after every rotation. | **Not** a permanent boolean in `StateFlow` left set to `true`—because `StateFlow` replays its latest value on rotation, which would fire the navigation or toast a second time when the user rotates the phone. |
| **Reducer** | A pure function `(currentState, event) -> newState` that takes what the screen looks like now plus what just happened, and returns a brand-new immutable state object without mutating variables in place. | **Not** five separate coroutines flipping `isLoading`, `error`, and `data` independently at different moments—which is how a screen ends up showing a loading spinner and an error banner at the same time. |
| **Intent (MVI)** | A data object representing a **user's intention or UI action** (` CounterIntent.Increment`, `SearchIntent.SubmitQuery("kotlin")`) sent into a ViewModel's single entry point. | **Not** `android.content.Intent` (the Android OS messaging object used to start an `Activity` or `Service`). Same English word, completely unrelated class. |

> 🧠 **Reframe:** You don't memorize MVC, MVP, MVVM, MVI, Repository, Use Case, Mapper, and Clean Architecture as eight separate topics. They are **one continuous evolutionary story** where each pattern was invented to fix the exact production bug of the one before it.

---

## The problem they all solve

A beginner puts **everything** in the `Activity`/`Fragment`: network calls, JSON
parsing, business rules, and UI updates. This "**God Activity**" is:

- ❌ **Untestable** — logic is tangled with the Android framework (needs a device).
- ❌ **Fragile** — a rotation destroys the Activity and loses state.
- ❌ **Unmaintainable** — thousands of lines, everything coupled.

### 🧬 The Evolutionary Arc: Why Each Pattern Was Invented

Every pattern in this chapter exists because the previous one hit a hard wall on Android:

```mermaid
flowchart TD
    GOD["Stage 0: God Activity<br/>UI + Network + DB in one 2,000-line class"] -->|"❌ Pain: Untestable & rotation wipes state"| MVC["Stage 1: MVC<br/>Split Model from View/Controller"]
    MVC -->|"❌ Pain: Activity IS both View & Controller on Android"| MVP["Stage 2: MVP<br/>Extract Presenter + UserView interface"]
    MVP -->|"❌ Pain: Presenter holds View ref (leaks + manual attach/detach + rotation loss)"| MVVM["Stage 3: MVVM<br/>Delete View ref! View observes StateFlow; ViewModel survives rotation"]
    MVVM -->|"❌ Pain: Multiple MutableStateFlows desync (loading=true AND error!=null)"| MVI["Stage 4: MVI<br/>Single immutable UiState + unidirectional Intent → Reducer loop"]
    MVVM -->|"❌ Pain: Where do network, cache & business rules live underneath?"| LAYERS["Stage 5: Repository / Use Case / Mapper / Clean Architecture<br/>Organize Data & Domain layers below the ViewModel"]
    MVI --> LAYERS
```

| Stage | What it introduced | The exact pain it fixed | The flaw that forced the next evolution |
|---|---|---|---|
| **Stage 0: God Activity** | Everything inside `onCreate()` and click listeners | None — fastest first hour of coding | Impossible to unit-test on JVM; screen rotation destroys in-flight network data |
| **Stage 1: MVC** | Separate `Model` classes from UI code | Data structures no longer live inside `TextView` tags | On Android, `Activity` is both `View` and `Controller`, collapsing right back into a God Activity |
| **Stage 2: MVP** | Passive `UserView` interface + pure-Kotlin `Presenter` | **JVM unit testing!** Swap `Activity` for a `FakeView` in JUnit | Presenter holds a direct reference to `View` (memory leaks unless manually detached) and dies on rotation |
| **Stage 3: MVVM** | Observable `StateFlow`/`LiveData` + Jetpack `ViewModel` | **Deletes the `View` reference** and **survives rotation automatically** via `ViewModelStore` | A ViewModel with 5 separate `MutableStateFlow` properties can emit impossible combinations (`loading = true` while `error != null`) |
| **Stage 4: MVI** | Single immutable `UiState` + sealed `Intent` + `Reducer` | **Eliminates state desynchronization**; one state object makes state transitions deterministic and easy to reproduce in unit tests | Only organizes the Presentation layer—doesn't answer how Room, Retrofit, and shared business rules fit underneath |
| **Stage 5: Repository / Use Case / Mapper / Clean Architecture** | Single-source-of-truth data facade, reusable domain actions, boundary mappers, inward dependency rule | Decouples ViewModels from Retrofit/Room, shares business rules across screens, and isolates server/DB schema changes | Adds file/mapping ceremony that must be matched to app complexity |

### 🔒 The Two Forcing Constraints of Android UI

Why can't Android apps just use plain object-oriented code like a command-line program? Because Android enforces **two ruthless OS constraints**:

1. **The Main-Thread Frame Budget (`16.6 ms` at 60 Hz / `8.3 ms` at 120 Hz):** All UI drawing and touch handling happen on one thread. Any blocking disk read or network call on the main thread drops frames (jank), throws `NetworkOnMainThreadException`, or triggers an **Application Not Responding (ANR) dialog (~5 seconds of blocked input dispatch)**. Architecture must push I/O off the main thread while delivering results back safely.
2. **The Ephemeral Lifecycle & Process Model:** You do **not** own the lifecycle of your `Activity` or your OS process. The system destroys and recreates `Activity` instances on every configuration change, and kills your entire process when backgrounded under memory pressure.

### ⚡ Configuration Change (Rotation) vs. System Process Death

Beginners struggle with the difference between **screen rotation** and **system process death** more than almost anything else in Android. Memorize this survival trace:

| Scenario | What triggers it | `Activity` / `Fragment` / Compose Tree | Jetpack `ViewModel` (in RAM) | Singletons / In-Memory Cache (in RAM) | `SavedStateHandle` / `onSaveInstanceState` (`Bundle`) | `Room` / `DataStore` (Disk) |
|---|---|---|---|---|---|---|
| **1. Configuration Change** | User rotates phone, toggles dark mode, changes system language, or unfolds a foldable | 💀 **Destroyed & recreated** (new `Activity` instance; `onDestroy()` runs) | ✅ **Survives untouched** (exact same `ViewModel` object instance retained in `ViewModelStore`; `onCleared()` does **not** run) | ✅ **Survives untouched** (same Linux process) | ✅ **Survives in-memory** (`ViewModel` and its in-memory `SavedStateHandle` are the **exact same object instance** across recreation, while the new `Activity` also receives the saved `Bundle` in `onCreate(savedInstanceState)`) | ✅ **Survives** (on flash storage) |
| **2. System Process Death** | User presses Home, opens Camera/games, OS runs low on RAM and kills your backgrounded app; user returns via Recents | 💀 **Killed without `onDestroy()`** (entire OS process killed; new `Activity` created when user returns) | 💀 **Destroyed without `onCleared()`!** (RAM wiped; a brand-new `ViewModel` is created on return) | 💀 **Destroyed!** (all static/Hilt singletons re-initialized from zero) | ✅ **Survives!** (`onSaveInstanceState()` and `SavedStateHandle` serialization run when the `Activity` stops—**after `onStop()` on API 28+**; the small `< 1 MB` Binder-limited `Bundle` [keep under ~50 KB in practice to avoid `TransactionTooLargeException`] is held in `system_server` memory while the task stays in Recents) | ✅ **Survives!** (persisted on disk) |
| **3a. User Presses Back Out of Screen** | User explicitly presses Back or UI calls `finish()` / `popBackStack()` | 💀 **Finished intentionally** (`onDestroy()` **does** run) | 💀 **Cleared** (`ViewModel.onCleared()` **does** run) | ✅ **Survives in RAM** (as long as the app process stays alive) | ❌ **Discarded** (user asked to close the screen/destination) | ✅ **Survives** (until app uninstall / clear data) |
| **3b. User Swipes App Away from Recents / Force Stop** | User swipes task card from Recents or Force Stops in Settings | 💀 **Process terminated** (`onDestroy()` is **not** guaranteed to run) | 💀 **Killed with process** (`onCleared()` is **not** guaranteed to run) | 💀 **Destroyed** (process exits) | ❌ **Discarded** (task removed; transient `SavedStateHandle` state for that task is dropped) | ✅ **Survives** (until app uninstall / clear data) |

> ⚠️ **The #1 Beginner Trap:** Storing the user's unsaved form draft or selected filter ID *only* in a plain `ViewModel` property (`var selectedUserId: String`) and thinking *"ViewModel survives lifecycle, so I'm safe!"* It survives **rotation**, not **process death**. Keep transient scroll/filter keys and unsaved inputs in **`SavedStateHandle`**, and keep real application data in **`Room` or `DataStore`**.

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

> **Stage 1: MVC (from Stage 0: God Activity):** MVC tries to rescue the God Activity by pulling data and business rules out into a separate `Model`. It works on the web—and immediately collapses on Android because `Activity` is both the `View` and the `Controller`.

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

- **The forcing constraint:** Android's `Activity` owns the window, inflates the XML layout (`setContentView`), *and* receives touch/click callbacks (`setOnClickListener`).
- **The broken invariant:** Classic MVC requires `View` and `Controller` to be separate objects with separate lifecycles; Android fuses both responsibilities into a single `Activity` subclass.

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

> **Stage 2: MVP (from Stage 1: MVC):** Since Android fused `View` and `Controller` inside `Activity`, MVP gives up on making `Activity` the Controller. Instead, MVP declares the `Activity` to be **100% dumb View**, hides it behind a `UserView` Kotlin interface, and moves all presentation logic into a pure-Kotlin `Presenter` that can be tested in milliseconds with plain JUnit.

### In one line
The **Presenter** holds all UI logic and talks to a **passive View** through an
interface — making logic unit‑testable without a device.

### Real‑world analogy
A **puppet and puppeteer.** The puppet (View) has no brain — it only moves when
strings are pulled. The puppeteer (Presenter) decides every movement. Swap the puppet
for another one with the same strings and the show is identical — which is exactly
why you can swap in a *fake* View for testing.

### How it works
- **View** (Activity/Fragment) implements a `UserView` interface with dumb methods like
  `showLoading()`, `showUsers(list)`. It forwards user actions to the Presenter.
- **Presenter** contains the logic, calls the Model, and tells the View what to show.
  It has **no Android imports** → testable with plain JUnit.
- **The forcing constraint & invariant:** JUnit tests on a developer's laptop run against a standard JVM where `android.app.Activity` methods throw `RuntimeException("Method ... not mocked")`. **Invariant:** *The `Presenter` must contain zero `android.*` imports and communicate with the screen exclusively through the `UserView` interface.*

### UML

```mermaid
classDiagram
    class UserView {
        <<interface>>
        +showLoading() void
        +showUsers(list) void
        +showError(e) void
    }
    class UserActivity
    class UserPresenter {
        -view UserView?
        +attachView(view) void
        +detachView() void
        +loadUsers() void
    }
    class UserRepository
    UserView <|.. UserActivity
    UserPresenter --> UserView : updates via interface
    UserPresenter --> UserRepository : fetches
    UserActivity --> UserPresenter : forwards actions
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **UserView** | An interface of dumb commands: `showLoading()`, `showUsers()`, `showError()`. |
| **UserActivity** | Implements `UserView`. Contains **no logic** — it just draws. |
| **UserPresenter** | All the logic. **Zero Android imports** → plain JUnit testable. |
| **UserRepository** | Where data comes from. |

**Why the interface exists:** the Presenter talks to `UserView`, not to
`UserActivity`. In a test you pass a `FakeUserView` and assert `showUsers()` was called —
no emulator required. That testability was MVP's whole selling point.

⚠️ **And its cost:** the Presenter **holds a reference** to `UserView`, so you must
call `detachView()` when the screen stops or you leak the Activity.

### Kotlin example

```kotlin
interface UserView {
    fun showLoading()
    fun showUsers(users: List<User>)
    fun showError(e: Throwable)
}

class UserPresenter(
    private val repo: UserRepository,
    private val scope: CoroutineScope,   // ← MVP has no viewModelScope; you supply one
) {
    private var view: UserView? = null
    private var loadJob: Job? = null

    fun attachView(view: UserView) {
        this.view = view
    }

    fun detachView() {
        loadJob?.cancel()
        this.view = null                 // ← critical: breaks reference to Activity/Fragment
    }

    fun loadUsers() {
        view?.showLoading()
        loadJob = scope.launch {
            runCatching { repo.getUsers() }
                .onSuccess { users -> view?.showUsers(users) }
                .onFailure { e ->
                    if (e is CancellationException) throw e
                    view?.showError(e)
                }
        }
    }
}

class UserActivity : AppCompatActivity(), UserView {
    private val repo: UserRepository = TODO("Provide a concrete implementation via DI")
    private val presenter by lazy { UserPresenter(repo, lifecycleScope) }

    override fun onStart() {
        super.onStart()
        presenter.attachView(this)
        presenter.loadUsers()
    }

    override fun onStop() {
        presenter.detachView()           // ← forget this and UserPresenter leaks UserActivity!
        super.onStop()
    }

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
   lifecycle handling MVP requires (and a common leak source). In Fragments, the
   **View hierarchy** (`onCreateView` → `onDestroyView`) has a shorter lifecycle than
   the **Fragment instance** (`onCreate` → `onDestroy`). When a Fragment is placed on
   the back stack, `onDestroyView()` runs while the Fragment instance stays alive in
   memory — holding a View or ViewBinding reference past `onDestroyView()` leaks the
   entire view tree.
6. ↔ **Modern equivalent** — Jetpack **`ViewModel`** removes the View interface and
   the manual attach/detach entirely. Prefer MVVM for new code.

### 📚 Learn more
- Architecture guide (why MVVM superseded MVP): <https://developer.android.com/topic/architecture>

---

## MVVM: Model-View-ViewModel

> **The Google‑recommended pattern.** Learn this one well.
>
> **Stage 3: MVVM (from Stage 2: MVP):** MVP solved unit testing, but the Presenter's direct `view: UserView` reference forced manual `attachView()`/`detachView()` lifecycle ceremony and lost state on rotation. MVVM **flips the dependency arrow**: the `ViewModel` holds **zero reference to the View**, exposes an observable `StateFlow`, and lives inside a system-retained `ViewModelStore` that automatically survives screen rotation.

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
- **The forcing constraint & invariant:** Because `ViewModel` outlives individual `Activity` and `Fragment` instances across rotations, holding any reference to a `View`, `Activity`, or `Fragment` inside a `ViewModel` pins the entire destroyed UI hierarchy in RAM (a severe memory leak). **Invariant:** *`ViewModel` never knows who is observing it; it only mutates private `_state` and exposes read-only `state: StateFlow<UiState>`.*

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

**Unidirectional loop (events up, state down):**
- **Up:** the View sends events by calling plain functions (`viewModel.loadUsers()`).
- **Down:** the View *observes* `state` and re‑renders whenever it changes.
- *(Note: Modern MVVM in Jetpack uses unidirectional data flow—events up, state down; legacy XML Data Binding's `@={}` two-way binding syntax is an older exception.)*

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

    init {
        loadUsers() // Triggered once per ViewModel lifetime, NOT re-run on screen rotation
    }

    fun loadUsers() {
        viewModelScope.launch {
            _state.update { it.copy(loading = true, error = null) }
            runCatching { repo.getUsers() }
                .onSuccess { users ->
                    _state.update { it.copy(loading = false, users = users, error = null) }
                }
                .onFailure { e ->
                    if (e is CancellationException) throw e // Never swallow coroutine cancellation!
                    _state.update { it.copy(loading = false, error = e.message) }
                }
        }
    }
}

// View (Activity/Fragment) — just observes and renders:
@AndroidEntryPoint
class UsersFragment : Fragment() {
    private val viewModel: UsersViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.state.collect { render(it) }
            }
        }
        // Note: Do NOT call viewModel.loadUsers() unconditionally here — onViewCreated()
        // runs again on every screen rotation! Initial load belongs in ViewModel.init (or stateIn).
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

In the simple snippet above, `UsersViewModel` called a one-shot `suspend fun getUsers()`. In a production offline-first app, we upgrade `UsersViewModel` to observe a reactive database stream (`repo.observeUsers(): Flow<List<User>>`) while triggering network syncs via `repo.refresh()`. That upgrade produces the two-emission flow below (instant cached data from Room first, followed by fresh network data written through Room):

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
    A1["Activity #1 (destroyed on rotate)"] --> S["ViewModelStore (retained in-process via onRetainNonConfigurationInstance)"]
    A2["Activity #2 (new instance)"] --> S
    S --> VM["UsersViewModel (same instance, holds loaded data)"]
```

**The flow:** the old `Activity` object is destroyed and a brand‑new one created — but
`ComponentActivity` retains the **`ViewModelStore` in-process across recreation via
`onRetainNonConfigurationInstance()`** (held in the app's own `ActivityThread`
`ActivityClientRecord`). Because that object reference stays inside your app's own
process heap and **never crosses Binder to `system_server`**, retention is instant,
can hold arbitrary objects or active coroutines, and **does not survive system process
death**. When the new `Activity` starts, asking for `UsersViewModel` returns **the
exact same instance**, with the data it already had.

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
2. **`StateFlow`** and **`LiveData`** observable state holders.
3. **`collectAsStateWithLifecycle()`** in Compose.
4. **`SavedStateHandle`** for state that survives process death.
5. **Legacy XML Data Binding** (`<layout>` / `@={}` two‑way binding to VM).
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

> **Stage 4: MVI (from Stage 3: MVVM):** In loosely structured MVVM, developers often expose three or four separate streams (`isLoading: StateFlow<Boolean>`, `error: StateFlow<String?>`, `users: StateFlow<List<User>>`). When one coroutine forgets to clear `error` or set `isLoading = false`, the screen renders an impossible combination (a spinner *on top of* an error banner). MVI eliminates multi-property state desynchronization by enforcing **one immutable `UiState` object**, **one `onIntent(...)` entry point**, and a **pure reducer loop**.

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

### 🔬 Why MVI Exists: The Multi-Property State Desync Bug

Before looking at the MVI class diagram, look at the exact production bug that pushes teams from multi-stream MVVM to a single immutable `UiState` with a reducer:

```kotlin
// partial snippet
// 🔴 Buggy 3-Flow ViewModel: 3 separate MutableStateFlows that easily get out of sync
class BuggyUsersViewModel(private val repo: UserRepository) : ViewModel() {
    val isLoading = MutableStateFlow(false)
    val users = MutableStateFlow<List<User>>(emptyList())
    val error = MutableStateFlow<String?>(null)

    fun refresh() {
        viewModelScope.launch {
            isLoading.value = true
            // ❌ BUG 1: Forgot to reset `error.value = null` when starting a retry!
            // While retry is in flight, UI shows BOTH a loading spinner AND the old error banner.
            runCatching { repo.getUsers() }
                .onSuccess { fetchedUsers ->
                    users.value = fetchedUsers
                    isLoading.value = false
                    // ❌ BUG 2: Still forgot `error.value = null`!
                }
                .onFailure { throwable ->
                    if (throwable is CancellationException) throw throwable
                    error.value = throwable.message
                    // ❌ BUG 3: Forgot `isLoading.value = false` on failure path!
                    // Spinner spins forever on top of the error message.
                }
        }
    }
}
```

```kotlin
// partial snippet
// 🟢 Single Immutable UiState: one atomic emission and one centralized reducer place
// to inspect every field transition (rather than scattered _loading, _error, _items mutations)
data class UsersScreenState(
    val isLoading: Boolean = false,
    val users: List<User> = emptyList(),
    val errorMessage: String? = null,
)

fun reduceRefreshStart(current: UsersScreenState): UsersScreenState =
    current.copy(isLoading = true, errorMessage = null)

fun reduceRefreshSuccess(current: UsersScreenState, users: List<User>): UsersScreenState =
    current.copy(isLoading = false, users = users, errorMessage = null)

fun reduceRefreshFailure(current: UsersScreenState, error: String): UsersScreenState =
    current.copy(isLoading = false, errorMessage = error)
```

#### Step-by-Step State Transition Trace (Multi-Flow Desync vs. Single Immutable `UiState`)

Follow a user who taps **Refresh** offline (Step 2 fails), turns Wi-Fi back on, and taps **Retry** (Steps 3–4):

| Step | Event / Trigger | 🔴 Buggy Separate Flows (`isLoading`, `users`, `error`) | 🟢 Single Immutable `UiState` (Reducer Transition) | What the User Sees on Screen |
|---:|---|---|---|---|
| **0** | Initial screen open | `isLoading = false`<br>`users = []`<br>`error = null` | `UsersScreenState(isLoading = false, users = [], errorMessage = null)` | Empty state screen |
| **1** | User taps **Refresh** | `isLoading = true`<br>`users = []`<br>`error = null` | `reduceRefreshStart(current)` → `current.copy(isLoading = true, errorMessage = null)` | Loading spinner centered |
| **2** | Network fails (`IOException: Offline`) | `isLoading = true` *(forgot to reset!)*<br>`users = []`<br>`error = "Offline"` | `reduceRefreshFailure(current, "Offline")` → `current.copy(isLoading = false, errorMessage = "Offline")` | 🔴 **Buggy:** Spinner *and* `"Offline"` banner overlap<br>🟢 **Clean:** Only `"Offline"` + **Retry** button |
| **3** | User enables Wi-Fi & taps **Retry** | `isLoading = true`<br>`users = []`<br>`error = "Offline"` *(stale error never cleared!)* | `reduceRefreshStart(current)` → `current.copy(isLoading = true, errorMessage = null)` | 🔴 **Buggy:** Still shows `"Offline"` during retry<br>🟢 **Clean:** Error clears; clean loading spinner |
| **4** | Network returns `[User("Ada")]` | `isLoading = false`<br>`users = [Ada]`<br>`error = "Offline"` *(still stuck!)* | `reduceRefreshSuccess(current, [Ada])` → `current.copy(isLoading = false, users = [Ada], errorMessage = null)` | 🔴 **Buggy:** Shows Ada's row *plus* stale `"Offline"` banner<br>🟢 **Clean:** Renders `[Ada]` cleanly |

- **The forcing constraint & invariant:** Compose recomposes on any state emission. If screen state is split across $N$ independent mutable properties, $N$ updates happen non-atomically and any forgotten reset leaves a zombie state on screen. A single `UiState` gives you **one atomic emission and one centralized reducer place** to inspect every field transition. **Invariant:** *Every event produces a single atomic `UiState` transition via `_state.update { current -> ... }` where `isLoading`, `users`, and `errorMessage` are updated together.*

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

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Intent** | A user action, modelled as an object (`Increment`, `Decrement`, `Submit`). |
| **Reducer (`CounterViewModel`)** | Takes `(oldState, intent) → newState` through the single `onIntent()` entry point. |
| **State (`CounterState`)** | **One immutable object** describing the *entire* screen. |
| **View** | Renders that state. Sends intents. Nothing else. |

Note the **single** `onIntent()` entry point and the **single** `state` output —
that's the whole pattern. As in MVVM, there is **no `ViewModel --> View` arrow**: the
ViewModel publishes state and the View subscribes to it.

### How it works (the unidirectional loop)

```mermaid
flowchart LR
    U["User action"] -->|"Intent / Event"| VM["ViewModel / Reducer"]
    VM -->|produces new| S[Immutable State]
    S -->|render| V[View]
    V -->|next action| U
```

**It's a circle, and it only turns one way.** There is no path from View back to State
except by sending an Intent — which is precisely what makes MVI predictable: to know
why the screen looks like it does, you only need the last state and the intent that
produced it.

- Everything the screen needs is in **one `State` data class** (single source of truth).
- The View sends **Intents** (events) up; the ViewModel **reduces** them into a new
  State; the View renders that State. Data flows **one way**, always.
- Optional **side effects** (one‑shot events like navigation/toasts) are either modeled
  as consumable fields in `UiState` or sent through a buffered `Channel` so they aren't
  re‑triggered on rotation.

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
| **Side effect** | State-modeled event (`userMessage: Message?`) or buffered `Channel` | Orbit `postSideEffect` |

**The test:** can you describe the whole screen with **one value**, and reproduce any
state transition by replaying a list of intents? If state is spread across several
independent flows, you're doing multi-stream MVVM — which is fine, just not MVI.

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
// Uses a JUnit 4 MainDispatcherRule (or StandardTestDispatcher) for viewModelScope
@Test
fun `submitting a query shows results`() = runTest {
    val viewModel = SearchViewModel(FakeSearchRepository())

    viewModel.onIntent(SearchIntent.QueryChanged("kotlin"))
    viewModel.onIntent(SearchIntent.Submit)
    advanceUntilIdle()

    assertEquals(expectedResults, viewModel.state.value.results) // one object to assert on
}
```

### ⚠️ One‑Shot Side Effects (and the Rotation Trap)

Navigation and snackbars must fire **exactly once** — but `StateFlow` replays its
latest value to every new collector, so leaving an unconsumed flag inside `StateFlow`
re‑triggers the action on rotation:

```mermaid
flowchart LR
    subgraph Wrong["❌ Unconsumed event left in State"]
        A["State(navigateTo = 'detail')"] --> B["Screen rotates"]
        B --> C["StateFlow replays<br/>→ navigates AGAIN"]
    end
    subgraph Right["✅ Consumed state or buffered Channel"]
        D["StateFlow → screen state<br/>(or userMessage + onMessageShown())"] --> E["Safe across rotation"]
        F["Channel(BUFFERED).receiveAsFlow()"] --> G["Buffered across rotation,<br/>consumed once"]
    end
```

Choose carefully between the three common ways teams handle one-shot events:

1. **State-modeled events (`val userMessage: Message?` + `viewModel.onMessageShown()`):** **Google's recommended pattern** whenever an event must **never** be lost across coroutine cancellation or configuration change. The UI displays the message (or triggers navigation) and immediately calls `viewModel.onMessageShown()` to clear the field (`_state.update { it.copy(userMessage = null) }`).
2. **Buffered `Channel` (`Channel<Effect>(Channel.BUFFERED).receiveAsFlow()`):** Buffers emissions while no collector is attached during the brief rotation gap and delivers each effect to a single collector once the new UI starts.
3. **`MutableSharedFlow(replay = 0)`:** **Drops** any event emitted while no collector is active (for example, mid-rotation when the old `Fragment`/`Activity` has stopped collecting and the new one hasn't started yet). Only use `replay = 0` for ephemeral effects you are okay losing if the screen is stopped.

```kotlin
class SearchViewModel : ViewModel() {
    val state: StateFlow<SearchState> = _state.asStateFlow() // replayable screen state
    private val _effects = Channel<Effect>(Channel.BUFFERED)
    val effects = _effects.receiveAsFlow()                   // buffered one-shot effects
}
```

### MVVM vs MVI (the key differences)
| | **MVVM** | **MVI** |
|--|----------|---------|
| State shape | Often several `LiveData`/flows (or one `UiState`) | **One** immutable state object |
| Data flow | Unidirectional in modern Jetpack (legacy `@={}` could be bidirectional) | Strictly **unidirectional** |
| Events in | Direct VM method calls | Modeled **Intents** (often sealed) |
| Predictability | Good | **Excellent** (state transitions are deterministic) |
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

> **Stage 5a — Repository (Stage 5: Repository / Use Case / Mapper / Clean Architecture):** Once your `ViewModel` manages UI state cleanly, where does the actual data come from? If the `ViewModel` calls Retrofit and Room directly, every screen must reinvent caching, retry logic, and offline fallback. The **Repository** sits directly below the `ViewModel` (or Use Case) and establishes a **Single Source of Truth (SSOT)** for each data domain.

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

- **The forcing constraint & invariant:** Mobile networks are high-latency and drop packets when users enter elevators or subways; meanwhile, multiple screens may display the same user profile simultaneously. **Invariant (Offline-First SSOT):** *The UI never displays raw network responses directly; `refresh()` maps network DTOs into `Room` entities, and the UI observes `Room`'s `Flow<List<User>>` as the single source of truth.*

### UML

```mermaid
classDiagram
    class UserRepository {
        <<interface>>
        +observeUsers() Flow~UserList~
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
    private val api: UserApi,        // Retrofit (returns List<UserDto>)
    private val dao: UserDao,        // Room (stores UserEntity)
) : UserRepository {

    // UI always reads from the DB — mapped to clean Domain models:
    override fun observeUsers(): Flow<List<User>> =
        dao.observeAll().map { entities -> entities.map { it.toDomain() } }

    override suspend fun refresh() {
        val freshDtos = api.getUsers()                       // 1. fetch network DTOs
        dao.upsertAll(freshDtos.map { it.toEntity() })       // 2. map + upsert → Room Flow re-emits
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
    UI["ViewModel / UI"] -->|"observes ONLY this"| DB[("Room — single source of truth")]
    DB -->|"Flow emits on every change"| UI
    R["Repository.refresh"] -->|"1. fetch"| NET[("Retrofit / server")]
    NET -->|"2. fresh DTOs"| R
    R -->|"3. map + upsert"| DB
    DB -.->|"4. Flow auto-emits"| UI
```

**The flow, step by step:**
1. The screen opens and observes `dao.observeAll()` → shows **cached data instantly**,
   even with no network.
2. In parallel, `refresh()` calls the API.
3. Fresh DTOs are mapped to entities (`toEntity()`) and **written to Room** (`upsertAll`).
4. Room's `Flow` emits automatically → mapped via `toDomain()` → the UI updates. **Nobody called the UI.**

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

> **Stage 5b — Use Case (Stage 5: Repository / Use Case / Mapper / Clean Architecture):** Repositories hide *where* data comes from, but what happens when two different screens (`HomeViewModel` and `SearchViewModel`) both need the same business rule—such as *"fetch articles from `NewsRepository`, filter out topics blocked in `SettingsRepository`, and sort pinned items first"*? Putting that rule inside `HomeViewModel` forces you to copy-paste it into `SearchViewModel`. A **Use Case** extracts that single business rule into a reusable, pure-Kotlin class between the ViewModels and Repositories.

### In one line
A class that encapsulates **one specific piece of business logic** (one action), sitting
between the ViewModel and Repositories — the heart of the **Domain layer**.

### Real‑world analogy
A **single recipe card.** "Make an omelette" is one card with one job. Multiple cooks
(ViewModels) can follow the same card, and the card doesn't care which shop the eggs
came from (Repository). One card = one action = easy to test and reuse.

### How it works
When logic is complex or **reused across ViewModels**, extract it into a Use Case like
`GetVisibleNewsUseCase`. It's optional — add it only when a ViewModel gets too busy or
logic is shared. Often exposes a single `operator fun invoke()`.

### UML

```mermaid
classDiagram
    class NewsViewModel {
        -getNews GetVisibleNewsUseCase
    }
    class GetVisibleNewsUseCase {
        -newsRepo NewsRepository
        -settingsRepo SettingsRepository
        +invoke() Flow~NewsList~
    }
    class NewsRepository {
        <<interface>>
    }
    class SettingsRepository {
        <<interface>>
    }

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
| **GetVisibleNewsUseCase** | One business rule: *"news, minus blocked topics, pinned first."* |
| **NewsRepository / SettingsRepository** | Two data sources it combines. |

**Why not put this in the ViewModel?** Because the moment a *second* screen needs
"visible news", you'd copy the filtering and sorting logic — and the two copies would
drift. The use case is the single home for that rule.

**One sentence:** *one class, one business action, reusable by any ViewModel.*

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
                .sortedByDescending { it.isPinned }
        }
}

// Called like a function:
class NewsViewModel(getNews: GetVisibleNewsUseCase) : ViewModel() {
    val news: StateFlow<List<News>> = getNews()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}
```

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

### 📱 In Android / libraries
1. ✅ **Google's optional Domain layer** — `GetXUseCase` (or `...Interactor`) classes
   with a single `operator fun invoke()`, injected into ViewModels via Hilt.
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

> **Stage 5c — Mapper (Stage 5: Repository / Use Case / Mapper / Clean Architecture):** Now that you have Data (`Room`/`Retrofit`), Domain (`UseCases`), and UI (`ViewModel`/`Compose`), what data class passes between them? If you pass the Retrofit `UserDto` all the way to Compose, a backend engineer renaming a JSON field from `full_name` to `display_name` breaks 15 UI files, and nullable server quirks (`age: Int? = null`) pollute every screen. **Mappers** stand at each border and translate between layer-specific shapes.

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

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **UserDto** | The **network** shape — `snake_case`, everything nullable. |
| **User** | The **domain** shape — clean, non‑null, what your logic wants. |
| **UserUiModel** | The **display** shape — pre‑formatted strings. |
| **Mappers** | The small functions converting between them at each border. |

**The mappers are the seams.** Without them, a backend renaming `full_name` would
break your Compose code. With them, exactly **one function** changes.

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

Because each layer has different needs:
- **DTO** (data layer) matches the JSON/DB exactly — nullable fields, snake_case,
  server quirks.
- **Domain model** is clean Kotlin your business logic loves.
- **UI model** is pre‑formatted for display (e.g. `"₹1,299"`, not `1299.0`).

Coupling them means a server rename breaks your UI. **Mappers** are the seams.

### 🔍 Concrete Data-Shape Trace: One Record Across All Four Borders

Follow a single customer record from the raw server JSON payload all the way to the Compose screen:

| Stage / Layer | Model Class & Annotations | Exact Field Values for Record `#42` | Mapper Function Executed | Why This Shape Exists (Forcing Constraint) |
|---|---|---|---|---|
| **1 · Network Wire (JSON → DTO)** | `UserDto`<br>`@Serializable` / `@JsonClass` | `user_id = "u_42"`<br>`full_name = "  Ada Lovelace  "`<br>`age = null`<br>`balance_paise = 129_900L` | `UserDto.toEntity()` *(inside `Repository.refresh()`)* | Must match backend JSON contract 1:1 (`snake_case`, nullable fields when server omits keys) so deserialization never crashes. |
| **2 · Local Database (Room Entity)** | `UserEntity`<br>`@Entity(tableName = "users")` | `@PrimaryKey id = "u_42"`<br>`name = "Ada Lovelace"` *(trimmed)*<br>`age = 0` *(defaulted)*<br>`balancePaise = 129_900L`<br>`syncedAtEpochMs = 1763392000000L` | `UserEntity.toDomain()` *(inside `dao.observeAll().map { ... }`)* | Needs SQLite primary keys, indices, column types, and local cache metadata (`syncedAtEpochMs`) that business logic shouldn't care about. |
| **3 · Domain Layer (Business Model)** | `User`<br>*(pure Kotlin — zero annotations)* | `id = "u_42"`<br>`name = "Ada Lovelace"`<br>`age = 0`<br>`balancePaise = 129_900L` | `User.toUiModel()` *(inside `ViewModel`)* | Pure, non-null domain invariants (money kept in integer minor units `balancePaise: Long` — never `Double` for currency!) so Use Cases can run exact math and filtering rules without Android imports. |
| **4 · UI Layer (Screen Model)** | `UserUiModel`<br>`@Immutable` (Compose-stable) | `id = "u_42"`<br>`displayName = "Ada Lovelace"`<br>`formattedBalance = "₹1,299.00"` | Rendered directly by `@Composable fun UserRow(model: UserUiModel)` | Pre-formatted, locale-aware strings so Compose never runs heavy currency formatting on every frame recomposition. |

### Kotlin example

```kotlin
// 1. Network Wire (matches JSON):
data class UserDto(
    val user_id: String?,
    val full_name: String?,
    val age: Int?,
    val balance_paise: Long?,
)

// 2. Local Database (Room table):
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey val id: String,
    val name: String,
    val age: Int,
    val balancePaise: Long,
    val syncedAtEpochMs: Long,
)

// 3. Domain Layer (pure Kotlin; money in integer minor units, NEVER Double!):
data class User(
    val id: String,
    val name: String,
    val age: Int,
    val balancePaise: Long,
)

// 4. UI Layer (pre-formatted display strings):
@Immutable
data class UserUiModel(
    val id: String,
    val displayName: String,
    val formattedBalance: String,
)

// Boundary mappers — one explicit function per border:
fun UserDto.toEntity(syncedAtEpochMs: Long = System.currentTimeMillis()): UserEntity {
    val validId = requireNotNull(user_id).also { require(it.isNotBlank()) { "Missing primary key user_id" } }
    return UserEntity(
        id = validId,
        name = full_name?.trim().orEmpty(),
        age = age ?: 0,
        balancePaise = balance_paise ?: 0L,
        syncedAtEpochMs = syncedAtEpochMs,
    )
}

fun UserEntity.toDomain(): User = User(
    id = id,
    name = name,
    age = age,
    balancePaise = balancePaise,
)

fun User.toUiModel(): UserUiModel {
    val rupees = balancePaise / 100
    val paise = (balancePaise % 100).let { if (it < 0) -it else it }
    return UserUiModel(
        id = id,
        displayName = name,
        formattedBalance = "₹%,d.%02d".format(java.util.Locale("en", "IN"), rupees, paise),
    )
}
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

> **Stage 5d — Clean Architecture (Stage 5: Repository / Use Case / Mapper / Clean Architecture):** Once you have ViewModels (MVVM/MVI), Use Cases, Repositories, and Mappers, how do you stop a rushed developer from importing a Room `@Entity` directly inside a Compose screen or importing `android.content.Context` inside a Use Case? **Clean Architecture** arranges all of these patterns into concentric rings governed by a single compiler-enforced law: **all source-code dependencies point inward toward the Domain layer.**

### In one line
Organize the whole app into **concentric layers** where dependencies point **inward** —
inner layers (business rules) know nothing about outer layers (UI, frameworks, DB).

### Real‑world analogy
An **onion** (or a castle with rings of walls). The **core** holds what truly matters
— your business rules. Outer rings (UI, database, network) are **replaceable shells**.
You can swap the outer wall (switch Room → SQLDelight, XML → Compose) without touching
the core. Crucially, the core doesn't know the shells exist.

### The dependency rule (the whole idea)

Source-code dependencies may only point **inward**: outer layers (`Presentation` and `Data`) are allowed to depend on inner layers (`Domain`), but the `Domain` layer must never import or know anything about outer layers (no Android SDK, no Room, no Retrofit). Whenever `Domain` needs data from the outside world, it defines a Kotlin `interface` (a **Port**) inside `Domain`, and the outer `Data` layer provides the concrete class that implements it (Dependency Inversion).

### UML

```mermaid
flowchart TD
    subgraph Presentation["🟦 Presentation (UI) — knows Android"]
        UI["Activity / Compose / ViewModel"]
    end
    subgraph Domain["🟩 Domain (pure Kotlin — NO Android imports)"]
        UC["Use Cases"]
        E["Domain Models (Uncle Bob's 'Entities' — NOT Room @Entity!)"]
        PORT["UserRepository<br/>(interface = the PORT)"]
    end
    subgraph Data["🟨 Data — knows Room, Retrofit"]
        IMPL["DefaultUserRepository"]
        DS["Room / Retrofit / DataStore"]
    end
    UI --> UC
    UC --> E
    UC --> PORT
    IMPL -.implements.-> PORT
    IMPL --> DS
```

### 🤔 The diagram in plain English
| Layer | Who it is | Allowed to know |
|-------|-----------|-----------------|
| 🟦 **Presentation** | Activities, Composables, ViewModels | Domain only |
| 🟩 **Domain** | Domain Models (Uncle Bob's "Entities" — pure Kotlin business objects, **not** Room `@Entity` database rows!), use cases, **repository interfaces** | **nothing** — pure Kotlin |
| 🟨 **Data** | Room `@Entity` rows, Retrofit DTOs, repository *implementations* | Domain only |

**Read every arrow — they all point inward (toward Domain), never outward.** That one
rule is the whole architecture:
- Presentation → Domain ✅
- Data → Domain ✅
- Domain → *anything* ❌ **never**

**The payoff in one sentence:** *your business rules don't know Android exists, so
they can't break when Android changes* — and they test in milliseconds with plain
JUnit.

> 🔑 **The trick that makes it "clean":** the interface (`UserRepository`) lives in
> **Domain**, but the class that implements it lives in **Data**. So the arrow from
> Data points **inward**, even though data flows outward. That inversion is
> [DIP](02-solid-principles.md#d--dependency-inversion-principle-dip) doing the work.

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
2. **Swapping Retrofit for Ktor** touches only `:core:network` (and `:core:data` if network types weren't abstracted behind a `RemoteDataSource`) — Domain and Presentation don't even recompile against a changed HTTP client.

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
    A["Building an Android app"] --> B{"App size / complexity?"}
    B -->|"Tiny demo / learning"| C["MVVM - keep it simple"]
    B -->|"Typical production app"| D["MVVM + Repository ✅ recommended"]
    B -->|"Complex screens, big team"| E["MVI + Repository + Use Cases"]
    B -->|"Very large, multi-module"| F["Clean Architecture + MVVM/MVI"]
    G["Legacy View-based code"] --> H["MVP if already there — migrate to MVVM"]
```

**TL;DR for most production apps:** **MVVM + Repository**, split into **UI / Data** layers,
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
