# 00 · Introduction — Design Patterns for Android (Kotlin / Java)

> **Read this first.** It explains what design patterns are, why they matter on
> Android, how to read the UML diagrams in this guide, and — most importantly —
> how to *choose* a pattern without over‑engineering.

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

---

## 3. How to read the UML in this guide

Every pattern has a **UML class diagram** written in
[Mermaid](https://mermaid.js.org/) so it renders on GitHub, in VS Code (with a
Mermaid extension), and in most Markdown viewers. Here is a 60‑second primer.

### A single class

```mermaid
classDiagram
    class UserRepository {
        <<interface>>
        +getUser(id) User
        -cache Map
        #onCleared() void
    }
```

- `+` public, `-` private, `#` protected.
- `<<interface>>` / `<<abstract>>` are **stereotypes** (the kind of type).
- Top compartment = name, middle = fields, bottom = methods.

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

---

## 5. How to choose a pattern (decision flow)

```mermaid
flowchart TD
    A[I have a design problem] --> B{What kind?}
    B -->|Creating objects is messy| C[Creational]
    B -->|Wiring classes together is awkward| D[Structural]
    B -->|Objects need to talk / react| E[Behavioral]
    B -->|Where does UI vs logic vs data go?| F[Architectural]

    C --> C1{One shared instance?}
    C1 -->|Yes| C2[Singleton / DI-scoped]
    C1 -->|No, many optional params| C3[Builder]
    C1 -->|Pick concrete type at runtime| C4[Factory Method / Abstract Factory]

    E --> E1{Notify many when state changes?}
    E1 -->|Yes| E2[Observer / LiveData / Flow]
    E --> E3{Swap an algorithm at runtime?}
    E3 -->|Yes| E4[Strategy]
    E --> E5{Behaviour depends on internal state?}
    E5 -->|Yes| E6[State]

    F --> F1{Need testable UI logic?}
    F1 -->|Yes| F2[MVVM / MVI]
    F --> F3{Abstract the data source?}
    F3 -->|Yes| F4[Repository]
```

**Golden rules:**

1. **Start simple.** Plain function/class first. Introduce a pattern only when the
   pain (duplication, rigidity, untestability) is real.
2. **Name the pain, then match it** to the "When to use" section of a pattern.
3. **One pattern, one problem.** Don't stack five patterns on a login screen.
4. **Favor Kotlin idioms** where they do the job (a lambda often beats a
   `Strategy` class; `object` beats a hand‑written `Singleton`).

---

## 6. How each pattern chapter is structured

Every pattern in Chapters 03–07 follows the **same template** so you can compare
them easily:

1. **In one line** — the elevator pitch.
2. **Real‑world analogy** — a non‑code metaphor.
3. **UML** — Mermaid class diagram.
4. **🤔 The diagram in plain English** — a table naming every box in real‑world
   terms, plus a one‑sentence reading of the arrows. *Read this if the UML looks
   abstract.*
5. **How it works** — the moving parts.
6. **Kotlin example** (Java notes where the language mechanics matter).
7. **🧩 How each Android example maps onto the pattern** — a table that takes *every*
   Android API listed further down and fills in the pattern's roles for it (who is the
   Adapter, who is the Product, who is the Observer…), ending with a one‑line test you
   can apply to any row yourself. *Read this if you're wondering "why is that an
   example of this pattern?"*
8. **🔍 How Android really does it** — a concrete SDK implementation with its own
   diagram and a step‑by‑step runtime flow (e.g. how `RecyclerView` actually recycles
   views, how Retrofit's proxy turns an interface call into HTTP).
9. **✅ When to use.**
10. **🚫 When to avoid.**
11. **👍 Pros / 👎 Cons.**
12. **📱 In Android / libraries** — real usages (see the honesty tags below).
13. **Kotlin shortcut** — the idiomatic modern way, if any.
14. **📚 Learn more** — an authoritative link to go deeper.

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

➡️ Continue to **[01 · OOP Concepts](01-oop-concepts.md)**.

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| — | [README](README.md) | [01 · OOP Concepts](01-oop-concepts.md) |
