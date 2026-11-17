# 00 · Introduction — Design Patterns for Android (Kotlin / Java)

> **Design patterns are not academic ceremonies you memorize for interviews — on Android, they are survival gear for an OS that kills your screens without asking.**
> When a user rotates their phone, Android destroys your running `Activity` object and builds a brand-new one from scratch; when your code touches the disk or network on the UI thread for more than 16.6 milliseconds, frames drop and the screen stutters. Design patterns are the proven blueprints that keep your state alive, your UI thread unblocked, and your codebase testable under these exact constraints.

**In this chapter:**
[How to use this guide](#how-to-use-this-guide-30-second-orientation) ·
[Plain-English Jargon Translator](#plain-english-jargon-translator) ·
[1. What is a design pattern?](#1-what-is-a-design-pattern-in-plain-words) ·
[2. The four families of patterns](#2-the-four-families-of-patterns) ·
[3. How to read the UML in this guide](#3-how-to-read-the-uml-in-this-guide) ·
[4. The design principles behind every pattern](#4-the-design-principles-behind-almost-every-pattern) ·
[5. How to choose a pattern](#5-how-to-choose-a-pattern-decision-flow) ·
[6. How each pattern chapter is structured](#6-how-each-pattern-chapter-is-structured) ·
[7. Suggested learning path](#7-suggested-learning-path)

---

## How to use this guide (30-second orientation)

| Who you are | Start here | Then jump to |
|---|---|---|
| **Complete beginner** (*"I know basic Kotlin syntax, but OOP and architecture feel fuzzy"*) | Read this file's [Jargon Translator](#plain-english-jargon-translator), then go through [01 · OOP Concepts](01-oop-concepts.md) and [02 · SOLID Principles](02-solid-principles.md) in order. | [03 · Creational](03-creational-patterns.md) (`Builder`, `Singleton`, `Factory`) and [06 · Architectural](06-architectural-patterns.md) (`MVVM`, `Repository`). |
| **Android developer preparing for interviews** (*"I use ViewModel and Retrofit daily, but need to explain the patterns and trade-offs crisply"*) | Skim [Section 3 (UML)](#3-how-to-read-the-uml-in-this-guide) and [Section 5 (Decision Flow)](#5-how-to-choose-a-pattern-decision-flow). | Use [08 · Cheatsheet](08-cheatsheet.md) for rapid drill cards, then deep-dive into the "🔍 How Android really does it" sections in Chapters 03–06. |
| **Developer debugging or refactoring a messy screen** (*"My Activity is 1,500 lines long and impossible to unit-test"*) | Read [The 3 Android Forcing Constraints](#why-android-specifically-forces-design-patterns-the-3-android-forcing-constraints) below and the refactoring trace in [02 · SOLID Principles](02-solid-principles.md#all-five-together-one-screen-refactored). | Match your specific pain in [Section 5](#5-how-to-choose-a-pattern-decision-flow) and check [07 · Kotlin Idioms](07-kotlin-idioms.md) before adding extra classes. |

---

## Plain-English Jargon Translator

Technical documentation often throws a dozen unfamiliar words at you before showing a single line of code. Pin these everyday meanings down first — every chapter in this repository builds on them:

| Term | Plain-English meaning | Concrete Android example |
|---|---|---|
| **Class vs Instance (Object)** | A **class** is the cookie cutter (the blueprint in your `.kt` file); an **instance** (or **object**) is an actual cookie sitting in memory at runtime. | `MainActivity` is the class; the live screen the user is tapping right now is the instance. |
| **Reference** | A sticky note holding the memory address of an object, not the object itself. Two variables can hold sticky notes pointing to the exact same object. | Passing a `User` object into a function copies the sticky note (reference), not the whole user. |
| **Lifecycle** | The birth-to-death stages an Android component goes through as the OS creates, pauses, hides, and destroys it. | `Activity.onCreate()` → `onStart()` → `onResume()` → `onPause()` → `onStop()` → `onDestroy()`. |
| **Configuration change** | A sudden device event — like rotating the screen, toggling dark mode, or changing system language — that causes Android to destroy your current `Activity` instance and create a fresh one. | Rotating a phone from portrait to landscape wipes out regular variables stored inside `MainActivity`. |
| **`ViewModel`** | A Jetpack state-holder class that survives screen rotation while your `Activity` is recreated. | `ProfileViewModel` keeps the loaded `User` in memory across portrait-to-landscape rotation. |
| **`Coroutine / suspend`** | Kotlin's lightweight way to pause background work (network/disk) without blocking the UI thread. | `suspend fun fetchUser(): User` pauses until the server replies while the main thread keeps drawing frames smoothly. |
| **`StateFlow` / `Flow`** | A live data stream that pushes updated values to the UI whenever state changes. | `val uiState: StateFlow<UiState>` emits a new screen state that the `Activity` or Compose UI collects automatically. |
| **Dependency Injection (DI / Hilt)** | Passing required helper objects into a class's constructor from outside instead of creating them inside. | `class ProfileViewModel @Inject constructor(val repo: UserRepository)` receives `repo` from Hilt (or a fake in tests). |
| **Contract / Interface** | A checklist of methods a class promises to provide, without saying *how* they work internally. | `View.OnClickListener` promises an `onClick(v: View)` method; any class that implements it fulfills the contract. |
| **Abstraction** | Showing **what** something can do while hiding **how** it does the work behind the scenes. | Calling `userDao.loadUser(id)` without caring how Room builds the SQL query or reads the SQLite cursor. |
| **Coupling** | How tightly two classes are glued together. **High coupling** means changing Class A forces you to edit Class B; **low coupling** means you can swap Class B without Class A noticing. | A `ViewModel` that creates `Retrofit` directly is tightly coupled to the network library. |
| **Cohesion** | How focused a single class is on one job. **High cohesion** means every method in the class works toward the same goal; **low cohesion** is a junk-drawer `Utils` class. | A `DateFormatter` class has high cohesion; an `AppHelper` that formats dates, uploads photos, and calculates tax has low cohesion. |
| **Boilerplate** | Repetitive ceremony code you have to write over and over just to satisfy a framework or language rule. | Writing 20 lines of `findViewById` or empty interface methods (`beforeTextChanged`, `onTextChanged`) when you only need one. |
| **Thread-safe** | Safe to call from multiple background threads at the exact same moment without corrupting shared data or crashing. | `StateFlow.update { ... }` and `ConcurrentHashMap` are thread-safe; a plain `ArrayList` or unsynchronized counter is not. |
| **Callback** | A function or object you hand to another system meaning: *"Do your work now, and call this function back when the event happens."* | Passing a lambda to `button.setOnClickListener { ... }` so Android runs your code when the user taps. |

> 🧠 **Reframe:** Whenever you read a fancy pattern name like *Strategy*, *Adapter*, or *Observer*, translate it back to these basics: *Which object holds the reference? What contract sits between them so coupling stays low? And whose lifecycle owns the state?*

---

## 1. What is a design pattern? (in plain words)

A **design pattern** is a *named, reusable solution* to a problem that shows up
again and again when writing software. It is **not** a library you install and
**not** copy‑paste code. It is a *recipe* — a description of how objects and
classes talk to each other to solve a specific problem cleanly.

Think of patterns like **cooking recipes**:

- The *problem* = "I want a fluffy omelette."
- The *pattern* = the recipe (steps, ingredients, technique).
- Your *code* = the actual omelette you cook in your kitchen with your ingredients.

Two developers can implement the same pattern with different code, just like two
cooks make the same recipe slightly differently.

### Why should an Android developer care?

1. **Shared vocabulary.** Saying *"use a Builder here"* or *"that's an Observer"*
   communicates a whole design in two words during code review.
2. **The Android framework is built on them.** `RecyclerView.Adapter`,
   `AlertDialog.Builder`, `LiveData`, `Room`, `Retrofit` — you already use dozens
   of patterns daily. Recognising them makes the SDK feel predictable.
3. **Testability & maintainability.** Patterns like MVVM, Repository, and
   Dependency Injection are the difference between a `1000‑line Activity` that
   nobody can test and a clean, modular app.
4. **Interviews.** Android interviews love "explain MVVM vs MVI" and "where is the
   Factory pattern in the SDK".

> ⚠️ **The #1 mistake:** forcing a pattern where plain code would do. Patterns add
> indirection. Use them to *remove* pain you actually feel — never "just because".

### Why Android specifically forces design patterns (The 3 Android Forcing Constraints)

On a desktop script that runs once and exits, you can get away with messy code. On Android, three hard operating-system constraints force your hand:

| Android Forcing Constraint | What happens if you ignore it | Which patterns this constraint forces |
|---|---|---|
| **1. The OS owns component lifecycles and kills/recreates `Activity` instances on configuration changes** | Rotating the screen or switching to dark mode destroys your `Activity` object. Any network call or UI state stored directly inside the `Activity` vanishes—or worse, leaks the dead `Activity` in memory. | **MVVM** (`ViewModel` survives rotation), **Observer** (`StateFlow`/`LiveData` re-subscribes safely), **Memento** (`SavedStateHandle` across process death). |
| **2. The 16.6 ms (60 Hz) / 8.3 ms (120 Hz) main-thread frame budget forbids slow I/O on the UI thread** | Every frame must be measured, laid out, and drawn inside that tiny window. Blocking the main thread with a database query or HTTP call causes dropped frames (jank) or an **Application Not Responding (ANR)** dialog (~5 seconds of blocked input dispatch); Room even throws `IllegalStateException` on the main thread by default to stop you. | **Repository** (coordinates main-safe `suspend` / `Flow` data operations dispatched to background threads via `Dispatchers.IO`), **Observer / Coroutine Flow** (delivers async results back to the UI), **Object Pool** (`RecyclerView` reuses `ViewHolder`s instead of inflating XML mid-scroll). |
| **3. Framework classes like `Activity` and `Fragment` cannot take custom constructor parameters from your code by default** | By default the Android system instantiates `MainActivity()` itself via a zero-argument constructor (`AppComponentFactory` on API 28+ and `FragmentFactory` are the advanced escape hatches). You cannot simply write `MainActivity(myRepository)` in your own `main()` function. | **Factory Method** (`ViewModelProvider.Factory`), **Dependency Injection** (Hilt/Dagger supplying dependencies after creation). |

> **Curiosity bridge:** Once you see that every pattern exists to solve a concrete constraint like object creation, awkward wiring, or async state updates, a natural question arises: *how do we organize dozens of patterns so we don't have to memorize a random list?* That brings us to the four pattern families.

---

## 2. The four families of patterns

The classic **"Gang of Four" (GoF)** book grouped 23 patterns into three families.
For Android we add a fourth, hugely important family: **architectural patterns**.

> **Note on taxonomy.** The first three families below are the classic GoF
> categories. **"Architectural"** is *this guide's* grouping (MVVM, Repository,
> Clean Architecture, …) — these are widely‑used Android patterns, **not** an
> official fourth GoF family. Likewise, a couple of entries (e.g. Dependency
> Injection, Object Pool) are industry patterns/techniques placed where they're
> most useful for Android rather than strict GoF members.

| Family | What it solves | Ask yourself… | Patterns in this guide |
|--------|----------------|---------------|------------------------|
| **Creational** | *How objects are created* | "Creating this object is messy / rigid." | Singleton, Simple/Static Factory, Factory Method, Abstract Factory, Builder, Prototype, Object Pool, Dependency Injection |
| **Structural** | *How objects are composed / connected* | "These classes don't fit together well." | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** | *How objects communicate & share responsibility* | "Who talks to whom, and when?" | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor, Interpreter, Null Object |
| **Architectural** | *How the whole app / screen is organised* | "Where does UI, logic, and data live?" | MVC, MVP, MVVM, MVI, Clean Architecture, Repository, Use Case, Mapper |

There is also a **Kotlin idioms** chapter — modern language features (`by`
delegation, sealed classes, higher‑order functions, scope functions) that *replace*
or *simplify* several classic patterns.

> **Curiosity bridge:** Knowing which family a pattern belongs to tells you *what* problem it solves, but to see *how* its classes snap together at a glance, we need a visual shorthand. Next, let's decode the six UML arrows used in every chapter.

---

## 3. How to read the UML in this guide

Every pattern has a **UML class diagram** written in
[Mermaid](https://mermaid.js.org/) so it renders on GitHub, in VS Code (with a
Mermaid extension), and in most Markdown viewers. Here is a 60‑second primer.

### A single class

```mermaid
classDiagram
    class UserViewModel {
        -cache Map
        +getUser(id) User
        #onCleared() void
    }
```

- `+` public, `-` private, `#` protected.
- `<<interface>>` / `<<abstract>>` are **stereotypes** (shown above the class name when a type is an interface or abstract class).
- Top compartment = name, middle = fields (`-cache Map`), bottom = methods (`+getUser(id) User`, `#onCleared() void`).

### Relationships between classes (the arrows matter!)

```mermaid
classDiagram
    ClassA --|> ClassB : inherits / extends
    ClassC ..|> IFace  : implements
    ClassD --> ClassE  : has a reference (association)
    ClassF o-- ClassG  : aggregation (has-a, shared)
    ClassH *-- ClassI  : composition (owns, lifecycle-bound)
    ClassJ ..> ClassK  : depends on (uses temporarily)
```

| Arrow | Name | Read it as | Android example |
|-------|------|-----------|-----------------|
| `--\|>` (solid, hollow triangle) | Inheritance | "is a" | `AppCompatActivity --\|> FragmentActivity` |
| `..\|>` (dashed, hollow triangle) | Realization | "implements" | `DefaultUserRepository ..\|> UserRepository` |
| `-->` (solid arrow) | Association | "has a" (holds a reference) | `Presenter --> View` |
| `o--` (hollow diamond) | Aggregation | "holds, but doesn't own" | `Playlist o-- Song` |
| `*--` (filled diamond) | Composition | "owns; dies together" | `Activity *-- Window` |
| `..>` (dashed arrow) | Dependency | "uses / creates briefly" | `ViewModelProvider ..> ViewModel` |

> Note the difference between **association** (`-->`, a stored reference like an
> injected field) and **dependency** (`..>`, a transient use such as *creates*, or a
> method parameter). Many "uses‑a" relationships you'll see are actually
> associations.

> You don't need to memorise UML. Skim the diagram to see **who points at whom**,
> then read the code — that's where the real understanding lives.

> **Curiosity bridge:** Notice how almost every UML diagram uses dashed "implements" arrows (`..|>`) and "has-a" association arrows (`-->`) or composition arrows (`*--`) instead of deep inheritance trees? That is not an accident — it comes directly from the core design principles in the next section.

---

## 4. The design principles behind (almost) every pattern

Patterns are just principles applied. If you understand these five **SOLID**
principles plus a couple of extras, patterns become obvious rather than magic.

| Principle | One‑liner | Example pattern(s) |
|-----------|-----------|--------------------|
| **S** — Single Responsibility | A class should have one reason to change. | MVVM, Repository |
| **O** — Open/Closed | Open for extension, closed for modification. | Strategy, Decorator |
| **L** — Liskov Substitution | Subtypes must be usable through the base type. | Template Method |
| **I** — Interface Segregation | Many small interfaces > one fat one. | Adapter, Facade |
| **D** — Dependency Inversion | Depend on abstractions, not concretions. | Dependency Injection, Repository |
| **Composition over inheritance** | Prefer "has‑a" wiring to deep class trees. | Strategy, Decorator, Bridge |
| **Program to an interface** | Callers depend on *what*, not *how*. | almost all of them |
| **DRY / KISS / YAGNI** | Don't repeat, keep it simple, you aren't gonna need it. | tells you when *not* to add a pattern |

> The right column lists **one representative** pattern, not the only one — most
> patterns apply several principles at once, and most principles show up in many
> patterns. Don't read this as a strict 1‑to‑1 mapping.

> **Curiosity bridge:** Principles tell you what "good" looks like, but when you're staring at a messy feature ticket at 4 PM, how do you actually pick the right pattern in under a minute? Use the decision flow below.

---

## 5. How to choose a pattern (decision flow)

```mermaid
flowchart TD
    A["Design pain on Android"] --> B1["Creational: Messy object creation"]
    A --> B2["Structural: Awkward class wiring"]
    A --> B3["Behavioral: Chaotic communication"]
    A --> B4["Architectural: Tangled UI & data"]

    B1 --> C1["1 shared instance → Singleton / DI"]
    B1 --> C2["Many optional params → Builder"]
    B1 --> C3["Pick subtype at runtime → Factory"]

    B2 --> S1["Incompatible API → Adapter"]
    B2 --> S2["Hide complex subsystem → Facade"]

    B3 --> E1["Broadcast state changes → Observer / Flow"]
    B3 --> E2["Swappable rule / mode → Strategy / State"]

    B4 --> F1["Testable screen & data → MVVM + Repository"]
```

### 🔍 Step-by-step decision dry run (how to use the chart)

Here is how you trace three everyday Android scenarios through the flowchart above:

| Step | Scenario / Symptom in your code | Branch taken in flowchart | Chosen solution & why |
|---:|---|---|---|
| 1 | You are building a custom notification helper with a required `title`, required `channelId`, and 6 optional flags (`icon`, `sound`, `vibration`, `autoCancel`, `priority`, `deepLink`). | `Design pain` → `Creational` → `Many optional params` | **Kotlin named & default arguments** first (or **Builder** if Java callers need it). Avoids telescoping 8-argument constructors. |
| 2 | Your `CheckoutViewModel` has a 60-line `when (paymentType)` block for Card, UPI, and Wallet that you have to edit every time a new payment method launches. | `Design pain` → `Behavioral` → `Swappable rule / mode` | **Strategy** (`interface PaymentMethod`). Each payment type gets its own focused class; adding Crypto requires zero edits to `CheckoutViewModel`. |
| 3 | Your `ProfileActivity` fetches JSON from Retrofit, saves it to Room, formats dates, and updates `TextView`s — and loses everything when the screen rotates. | `Design pain` → `Architectural` → `Testable screen & data` | **MVVM + Repository + Observer (`StateFlow`)**. `Repository` coordinates Room + Retrofit off the main thread; `ViewModel` survives rotation; `Activity` only renders. |

**Golden rules:**

1. **Start simple.** Plain function/class first. Introduce a pattern only when the
   pain (duplication, rigidity, untestability) is real.
2. **Name the pain, then match it** to the "When to use" section of a pattern.
3. **One pattern, one problem.** Don't stack five patterns on a login screen.
4. **Favor Kotlin idioms** where they do the job (a lambda often beats a
   `Strategy` class; `object` beats a hand‑written `Singleton`).

> **Curiosity bridge:** Once you use the decision flow to jump to a specific pattern in Chapters 03–06, you will notice every single pattern is laid out in the exact same order so you never get lost. Here is how to read any pattern entry.

---

## 6. How each pattern chapter is structured

Every pattern in Chapters 03–06 follows the **same 7-part beginner-to-staff progression** (matching the `README.md` roadmap) so you build intuition before reading code and can compare patterns effortlessly:

1. **In one line & 🌍 Real‑world analogy** — the elevator pitch and a non‑code physical metaphor so you grasp the intuition before a single line of code.
2. **Why it exists (Forcing constraint & invariant)** — the exact Android or engineering pain (`🔴 Naive / Before` vs. `🟢 Pattern / After`) and the rule that must stay true.
3. **UML diagram + 🤔 Plain‑English translator table** — a Mermaid class diagram paired immediately with a table naming every box in everyday terms and a one‑sentence reading of the arrows. *Read this if the UML looks abstract.*
4. **💻 Self‑documenting Kotlin example + 🔍 Step‑by‑step dry‑run trace** (with Java notes where language mechanics matter) — runnable, descriptive code paired with a concrete table tracing state transitions in memory step by step.
5. **🔍 How Android really does it + 🧩 Role mapping table** — a concrete Android SDK or Jetpack walkthrough (`RecyclerView` pool mechanics, `Retrofit` dynamic proxies, `Room` invalidation trackers, `StateFlow` lifecycle collection) with its own runtime diagram, plus a table mapping every Android API onto the pattern's roles and a one‑line test you can apply yourself.
6. **✅ When to use · 🚫 When to avoid · 👍 Pros / 👎 Cons** — the honest trade‑off ledger.
7. **📱 Tagged Android examples · Kotlin shortcut · 📚 Official references** — real usages (tagged with honesty markers below), the idiomatic modern Kotlin replacement if any, an authoritative link to go deeper, and a curiosity bridge connecting to the next pattern.

> 💡 **If a UML diagram looks intimidating, skip straight to
> "🤔 The diagram in plain English", "🧩 How each Android example maps onto the
> pattern", and "🔍 How Android really does it".** They explain the same thing with
> names you already know.

### 🏷️ How to read the "In Android / libraries" lists (important!)

Real framework classes rarely match a textbook pattern *perfectly* — libraries mix
patterns freely. To stay honest, examples are tagged:

- ✅ **Canonical** — a genuine, textbook implementation of this pattern.
- ≈ **Pattern‑like** — resembles it in spirit; close but not a strict implementation.
- ↔ **Actually _X_** — often cited under this pattern but really pattern *X*
  (called out so you learn the difference, not to pad a list).

> This guide is **Kotlin‑first**, with Java notes where the language mechanics
> differ meaningfully (e.g. Singleton thread‑safety, `Cloneable`, dynamic proxies).
> For full Java implementations of the 10 patterns that differ most, see
> **[09 · Java Reference](09-java-reference.md)**.

> **Curiosity bridge:** Ready to dive in? Don't try to read all 30+ patterns in one sitting — follow the prioritized roadmap below, starting with the four OOP building blocks that make every pattern work.

---

## 7. Suggested learning path

If you're new to this, don't read cover‑to‑cover. Follow this order:

1. **[OOP concepts](01-oop-concepts.md)** — encapsulation, abstraction, inheritance,
   polymorphism. Every pattern is built from these.
2. **[SOLID](02-solid-principles.md)** — the five rules that explain *why* patterns
   exist.
3. **Builder, Singleton, Factory** ([Creational](03-creational-patterns.md)) — you
   use these constantly.
4. **Observer, Strategy, Adapter** — the backbone of Android UI
   ([Behavioral](05-behavioral-patterns.md), [Structural](04-structural-patterns.md)).
5. **MVVM + Repository** ([Architectural](06-architectural-patterns.md)) — how modern
   apps are structured.
6. **[Dependency Injection](03-creational-patterns.md#dependency-injection)** — the
   glue that makes the above testable.
7. **[Kotlin Idioms](07-kotlin-idioms.md)** — the shortcuts that replace half of them.
8. Everything else, on demand, when you hit the problem it solves.

### The full map

| # | Chapter | Use it for |
|---|---------|-----------|
| 01 | [OOP Concepts](01-oop-concepts.md) | The four pillars + composition, coupling/cohesion |
| 02 | [SOLID Principles](02-solid-principles.md) | Five design rules with Android examples |
| 03 | [Creational](03-creational-patterns.md) | How objects are created |
| 04 | [Structural](04-structural-patterns.md) | How objects are composed |
| 05 | [Behavioral](05-behavioral-patterns.md) | How objects communicate |
| 06 | [Architectural](06-architectural-patterns.md) | MVVM, MVI, Repository, Clean Architecture |
| 07 | [Kotlin Idioms](07-kotlin-idioms.md) | Language features that replace patterns |
| 08 | [Cheatsheet](08-cheatsheet.md) | Quick lookup & decision guide |
| 09 | [Java Reference](09-java-reference.md) | The same patterns in Java |

➡️ Continue to **[01 · OOP Concepts](01-oop-concepts.md)** — where we unpack the four pillars (`Encapsulation`, `Abstraction`, `Inheritance`, `Polymorphism`) and `Composition over Inheritance`, the raw materials every pattern in this guide is built from.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| — | [README](README.md) | [01 · OOP Concepts](01-oop-concepts.md) |
