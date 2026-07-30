# 04 · Architectural Patterns (Android‑specific)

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
> **UI / Domain / Data layers**. Start there.
> <https://developer.android.com/topic/architecture>

---

## MVC: Model-View-Controller

### In one line
The original UI split: **Controller** handles input, updates the **Model**, which
updates the **View**.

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

### ✅ When to use / 🚫 When to avoid
- ✅ Tiny apps, or learning the concept. Fine for simple screens.
- 🚫 Real Android apps — the Controller/View split is muddy; testing is hard.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Simple, well‑known | View & Controller blur on Android |
| Separates data from UI | Activity becomes bloated |
| | Hard to unit‑test |

### 📱 In Android
- The **default "just use the Activity" approach** is de‑facto MVC (Activity as
  controller). Older apps and many tutorials.
- Web frameworks (Spring MVC) are truer MVC; Android isn't a natural fit.

### 📚 Learn more
- <https://developer.android.com/topic/architecture>

---

## MVP: Model-View-Presenter

### In one line
The **Presenter** holds all UI logic and talks to a **passive View** through an
interface — making logic unit‑testable without a device.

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

### Kotlin example

```kotlin
interface UserView {
    fun showLoading()
    fun showUsers(users: List<User>)
}

class UserPresenter(
    private val view: UserView,
    private val repo: UserRepository,
) {
    fun loadUsers() {
        view.showLoading()
        val users = repo.getUsers()
        view.showUsers(users)          // 100% testable with a fake UserView
    }
}

class UserActivity : AppCompatActivity(), UserView {
    private val presenter by lazy { UserPresenter(this, UserRepository()) }
    override fun showLoading() { /* progressBar.isVisible = true */ }
    override fun showUsers(users: List<User>) { /* adapter.submit(users) */ }
}
```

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

### 📱 In Android
- Extremely common **2015–2019**; you'll still see it in older codebases.
- Some libraries: **Moxy**, **Mosby** MVP.

### 📚 Learn more
- <https://refactoring.guru/design-patterns> (MVP is an architectural variant, not GoF)

---

## MVVM: Model-View-ViewModel

> **The Google‑recommended pattern.** Learn this one well.

### In one line
The **ViewModel exposes observable state**; the **View observes it** and re‑renders.
The ViewModel never references the View — it just publishes data.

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
        +observe(state)
        +onClick()
    }
    class UserViewModel {
        -_state MutableStateFlow
        +state StateFlow
        +loadUsers()
    }
    class UserRepository
    View --> UserViewModel : calls events
    UserViewModel --> View : exposes observable state
    UserViewModel --> UserRepository : fetches
```

*(The arrow ViewModel→View is **not** a direct reference — it's the observable
stream the View subscribes to.)*

### Kotlin example (StateFlow + Jetpack ViewModel)

```kotlin
data class UsersUiState(
    val loading: Boolean = false,
    val users: List<User> = emptyList(),
    val error: String? = null,
)

class UsersViewModel(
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
fun UsersScreen(viewModel: UsersViewModel = viewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    when {
        state.loading -> CircularProgressIndicator()
        state.error != null -> Text("Error: ${state.error}")
        else -> UserList(state.users)
    }
}
```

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

### How it works (the unidirectional loop)

```mermaid
flowchart LR
    U[User action] -->|Intent/Event| VM[ViewModel/Reducer]
    VM -->|produces new| S[Immutable State]
    S -->|render| V[View]
    V -->|next action| U
```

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

### How it works
The ViewModel asks the Repository for data. The Repository decides: return cached
data? fetch from network and save to DB? The rest of the app **doesn't care** — it's
a Facade over your data sources, and the backbone of the **Data layer**.

### UML

```mermaid
classDiagram
    class UserRepository {
        <<interface>>
        +getUsers() Flow~List~User~~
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

### 📚 Learn more
- Domain layer: <https://developer.android.com/topic/architecture/domain-layer>

---

## Mapper (Data Mapper)

### In one line
A small, dedicated function/class that **converts a model from one layer's shape to
another** (e.g. network DTO → domain model → UI model), keeping layers independent.

### Why bother with 2–3 models for "the same" thing?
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

### The dependency rule (the whole idea)

```mermaid
flowchart TD
    subgraph Presentation["🟦 Presentation (UI)"]
        UI[Activity / Compose / ViewModel]
    end
    subgraph Domain["🟩 Domain (pure Kotlin, no Android)"]
        UC[Use Cases]
        E[Entities / Models]
    end
    subgraph Data["🟨 Data"]
        Repo[Repository Impl]
        DS[Room / Retrofit / DataStore]
    end
    UI --> UC
    UC --> E
    Repo -.implements.-> UC
    Repo --> DS
```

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

**TL;DR for 90% of apps:** **MVVM + Repository**, split into **UI / Domain / Data**
layers, wired with **Hilt**, using **StateFlow/Compose**. Add **Use Cases** and go
full **Clean Architecture / MVI** only when complexity demands it.

### 📚 Learn more
- Official architecture guide (read this): <https://developer.android.com/topic/architecture>
- Recommendations: <https://developer.android.com/topic/architecture/recommendations>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [03 · Behavioral](03-behavioral-patterns.md) | [README](README.md) | [05 · Kotlin Idioms](05-kotlin-idioms.md) |