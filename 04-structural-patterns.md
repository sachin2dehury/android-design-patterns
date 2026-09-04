# 04 · Structural Patterns

> **Structural patterns** are about **how objects are composed and connected** —
> fitting classes and objects together into larger structures while keeping them
> flexible and efficient.

**In this chapter:**
[Adapter](#adapter) ·
[Bridge](#bridge) ·
[Composite](#composite) ·
[Decorator](#decorator) ·
[Facade](#facade) ·
[Flyweight](#flyweight) ·
[Proxy](#proxy)

---

## Adapter

### In one line
Make two **incompatible interfaces work together** by wrapping one in an adapter
that speaks the other's language.

### Real‑world analogy
A **travel power plug adapter.** Your laptop's plug doesn't fit the wall socket in
another country. The adapter sits in between and translates one shape into the
other. Neither the laptop nor the socket changes.

### UML

```mermaid
classDiagram
    class Target {
        <<interface>>
        +request()
    }
    class Adapter {
        -adaptee
        +request()
    }
    class Adaptee {
        +specificRequest()
    }
    Target <|.. Adapter : promises what client wants
    Adapter --> Adaptee : secretly calls the old API
    Client ..> Target : only ever sees this
```

### 🤔 The diagram in plain English
| Box | Who it is in real life |
|-----|------------------------|
| **Client** | Your code. Wants one shape of API. |
| **Target** | The interface your code *wants* to call. |
| **Adaptee** | The awkward/legacy class you're stuck with. |
| **Adapter** | The translator in the middle. |

**Read it as one sentence:** *the Client calls `request()` on the Target; the Adapter
implements Target, and inside, it converts that into `specificRequest()` on the
Adaptee.* The Client never learns the Adaptee exists.

### 🔍 How Android really does it — `InputStreamReader`

Reading a text file gives you **bytes**, but you want **characters**.
`InputStreamReader` is the adapter that bridges the two worlds:

```mermaid
classDiagram
    class Reader {
        <<abstract>>
        +read() int
    }
    class InputStreamReader {
        -in InputStream
        -decoder CharsetDecoder
        +read() int
    }
    class InputStream {
        <<abstract>>
        +read() int
    }
    class FileInputStream

    Reader <|-- InputStreamReader : IS the char API
    InputStream <|-- FileInputStream
    InputStreamReader --> InputStream : HAS the byte source
```

*(Both `read()` methods return `int`, not `char`/`byte` — the extra range is needed so
`-1` can signal end‑of‑stream. A `Reader` returns a UTF‑16 code unit.)*

**The flow, step by step:**
1. Your code wants characters → it calls `reader.read()` (the **Target** API).
2. `InputStreamReader` (the **Adapter**) receives that call.
3. Internally it reads **bytes** from the wrapped `FileInputStream` (the **Adaptee**),
   buffering as needed.
4. It feeds those bytes through a `CharsetDecoder` (e.g. UTF‑8) — **this decoding is
   the actual "adaptation"**. One character may need several bytes, so the decoder
   works incrementally.
5. It hands your code back a character (as an `int`).

```kotlin
val reader = InputStreamReader(FileInputStream("a.txt"), Charsets.UTF_8)
//           └── Adapter ────┘ └── Adaptee ──────────┘
reader.readText()   // you think in characters; bytes are somebody else's problem
```

### 🔍 How Android really does it — `RecyclerView.Adapter` (the ≈ case)

This is the one everybody names, so it's worth seeing precisely *what* it adapts:

```mermaid
classDiagram
    class RecyclerView {
        +setAdapter(Adapter)
    }
    class Adapter~VH~ {
        <<abstract>>
        +getItemCount() int
        +onCreateViewHolder(parent ViewGroup, viewType int) VH
        +onBindViewHolder(VH, pos)
    }
    class UserAdapter {
        -users List~User~
    }
    class ViewHolder {
        +itemView View
    }

    Adapter <|-- UserAdapter : you implement
    RecyclerView --> Adapter : asks 3 questions
    UserAdapter --> ViewHolder : fills with data
```

**The flow:** `RecyclerView` knows nothing about `User`. It only asks three
questions — *"how many?"*, *"make me a row"*, *"put item 5 into this row"*. Your
`UserAdapter` translates `List<User>` into answers.

> ⚠️ **Why it's tagged ≈ and not ✅:** a textbook GoF adapter wraps *one* existing
> object to match *one* interface. `RecyclerView.Adapter` also **creates and binds
> views**, so it's really "adapter + factory + binder". The *spirit* matches (data →
> views), the strict structure doesn't.

### Kotlin example

```kotlin
// The interface our app expects:
interface JsonSource { fun toJson(): String }

// A third-party class we can't modify, with a different API:
class LegacyXmlData(val xml: String) {
    fun asXmlString(): String = xml
}

// Adapter bridges the two:
class XmlToJsonAdapter(private val legacy: LegacyXmlData) : JsonSource {
    override fun toJson(): String = convert(legacy.asXmlString())
    private fun convert(xml: String) = "{ \"raw\": \"$xml\" }"  // pretend conversion
}

val source: JsonSource = XmlToJsonAdapter(LegacyXmlData("<user/>"))
println(source.toJson())
```

### ✅ When to use
- You want to use an existing class but its interface doesn't match what you need.
- Integrating a **third‑party / legacy** library you can't change.
- Reusing several existing subclasses that lack a common interface.

### 🚫 When to avoid
- You control both sides — just change the interface directly.
- The mismatch is trivial (a one‑off `map { }` is simpler than an adapter class).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Reuse incompatible code | Extra layer / class |
| Separates conversion from business logic | Too many adapters = confusing |
| Single Responsibility & Open/Closed | Slight indirection cost |

### 🧩 How each Android example maps onto the pattern

This is the table to read if you're wondering *"why is that an Adapter?"* — every row
fills in the same three roles from the UML:

| Android API | **Target** (what the client wants) | **Adaptee** (what already exists) | The actual translation |
|---|---|---|---|
| `InputStreamReader` | `Reader` — characters | `InputStream` — bytes | charset decoding (UTF‑8 → chars) |
| `Arrays.asList(arr)` | `List<T>` | `T[]` array | index lookups → array slots |
| `RecyclerView.Adapter` | "rows RecyclerView can show" | your `List<User>` | position → bound `ViewHolder` |
| Retrofit `CallAdapter` | `Single` / `CompletableFuture` / `Flow` | Retrofit's `Call<T>` | callback → your async type *(coroutines need no adapter — just `suspend fun`)* |
| Room `@TypeConverter` | a DB primitive (`Long`) | your `LocalDate` | object ↔ storable value |
| `WindowInsetsCompat` | one modern inset API | different per‑API‑level insets | version branching hidden |

**The test for any row:** if you can name a *Target* and an *Adaptee* that existed
**independently** and something in the middle translating between them, it's an
Adapter.

### 📱 In Android / libraries — *another everyday pattern*
1. ✅ **`java.io.InputStreamReader`** — adapts a byte `InputStream` to a char
   `Reader`. Textbook object adapter.
2. ✅ **`Arrays.asList(array)`** — adapts an array to a fixed‑size `List` view.
3. ≈ **`RecyclerView.Adapter` / `ArrayAdapter` / `BaseAdapter` / `CursorAdapter`** —
   Android's "data adapter" abstraction (data → bindable views). Spiritually
   Adapter, but it also creates & binds views (not a pure GoF wrapper). ViewHolder
   reuse is **Object Pool**, not Flyweight.
4. ≈ **`FragmentStateAdapter` / `PagerAdapter`** for `ViewPager2`.
5. ✅ **Retrofit `CallAdapter`** — adapts `Call<T>` to another return type. Built‑in
   artifacts exist for **RxJava, `CompletableFuture`, Guava**; **`Flow`/`LiveData`
   are *not* official** — they need a community/custom `CallAdapter.Factory`.
   *(For coroutines you usually need no `CallAdapter` at all: since Retrofit 2.6 you
   just declare `suspend fun`, and wrap it in `flow { }` in your repository if you
   want a `Flow`.)*
6. ≈ **Gson `TypeAdapter`**, **Room `@TypeConverter`** — converters/serialization
   strategies (adapter *in the broad sense*, not a canonical object adapter).
7. ≈ **`WindowInsetsCompat` / `*Compat` wrappers** — compatibility adapters across
   API levels.
8. ↔ **`android.database.CursorWrapper`** — often called an Adapter, but it
   **implements `Cursor` while wrapping a `Cursor`** — the same interface on both
   sides. That's a **Decorator/Proxy**, not an Adapter (an Adapter must bridge *two
   different* interfaces).

### 🔀 Commonly confused with
Adapter (change an interface to what a client expects) vs **Decorator** (same
interface, add behavior) vs **Facade** (a new, simpler interface over a subsystem).

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/adapter>
- RecyclerView.Adapter: <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter>

---

## Bridge

### In one line
**Split a big class into two independent hierarchies** — an *abstraction* and its
*implementation* — so they can vary separately.

### Real‑world analogy
A **TV and its remote.** The remote (abstraction) has buttons: on/off, volume. The
TV (implementation) does the actual work. You can pair *any* remote with *any* TV
brand. Neither hierarchy explodes because you don't need a "SonyRemote",
"SamsungRemote", "SonyAdvancedRemote"… combinatorial mess.

### The problem it fixes (class explosion)
Without Bridge, every combination of **shape × color** is its own class:
`RedCircle, BlueCircle, RedSquare, BlueSquare` = **m×n classes**. With Bridge,
`Shape` *has a* `Color`, so you write `2 shapes + 2 colors` = **m+n classes** and
combine them at runtime. Fewer classes, more combinations.

### UML

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        #color Color
        +draw() void
    }
    class Circle
    class Square
    class Color {
        <<interface>>
        +apply() String
    }
    class Red
    class Blue

    Shape <|-- Circle
    Shape <|-- Square
    Shape o--> Color : bridge (has-a)
    Color <|.. Red
    Color <|.. Blue
```

The `o-->` line is **the bridge**: `Shape` *has a* `Color` rather than inheriting it.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Shape** (abstraction) | *What* you're drawing — circle, square. |
| **Color** (implementation) | *How* it gets painted — red, blue. |
| The `o-->` bridge | The one link joining the two hierarchies. |

**The point is what you *don't* see:** there is no `RedCircle` or `BlueSquare` class.
Two shapes + two colours = **4 classes**, not 4 combination classes — and adding a
third colour adds **one** class, not three.

**One sentence:** *two things vary independently, so give each its own family tree and
connect them with a single reference.*

### Kotlin example

```kotlin
// Implementation hierarchy
interface Renderer { fun renderCircle(radius: Float): String }
class VectorRenderer : Renderer {
    override fun renderCircle(r: Float) = "Vector circle r=$r"
}
class RasterRenderer : Renderer {
    override fun renderCircle(r: Float) = "Pixels for circle r=$r"
}

// Abstraction hierarchy — bridges to a Renderer
abstract class Shape(protected val renderer: Renderer) {
    abstract fun draw(): String
}
class Circle(renderer: Renderer, private val radius: Float) : Shape(renderer) {
    override fun draw() = renderer.renderCircle(radius)
}

// Mix and match freely:
println(Circle(VectorRenderer(), 5f).draw())
println(Circle(RasterRenderer(), 5f).draw())
```

### 🧩 How each Android example maps onto the pattern

| Example | **Abstraction** (the stable *what*) | **Implementor** (the swappable *how*) | Why they must vary separately |
|---|---|---|---|
| JDBC‑style APIs | `Connection`, `Statement` | vendor driver (MySQL, Postgres) | apps and DB vendors ship independently |
| `WorkManager` | `WorkRequest` / `Worker` API | `JobScheduler` vs `AlarmManager` backend | one API, many OS versions |
| Media playback | `Player` interface | `ExoPlayer` renderers / decoders | same controls, different codecs |
| Your own code | `Shape` | `Renderer` (vector vs raster) | shapes ×renderers would explode |

**The test for any row:** you must have **two dimensions that both grow**. If only one
side ever varies, you want plain inheritance or Strategy — not Bridge.

> ⚠️ Bridge is genuinely **rare** in app code; most "Bridge" examples online are
> really Strategy. Don't force it.

### ✅ When to use
- Two dimensions vary independently (shape×renderer, message×transport,
  UI×platform) and you want to avoid a combinatorial class explosion.
- You want to switch implementations at runtime.

### 🚫 When to avoid
- You only have one dimension of variation → plain inheritance is simpler.
- Over‑applied, it adds indirection with no payoff.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Abstraction & impl evolve independently | More upfront complexity |
| Avoids class explosion | Harder to grasp than inheritance |
| Runtime implementation swap | Indirection overhead |

### 📱 In Android / libraries
> ⚠️ **Bridge is one of the most over‑claimed patterns.** Many "examples" online are
> really Strategy, Facade, or plain pluggable implementations. Honest picture:
1. ✅ **JDBC‑style API vs driver implementations** — a stable abstraction over
   swappable back‑end implementations. The clearest real‑world Bridge.
2. ≈ **`WorkManager` API vs its `JobScheduler` / `AlarmManager`+`BroadcastReceiver`
   backends** — the public API is decoupled from the implementation chosen per API
   level. Bridge‑*like* at the framework boundary (it's also a Facade). *(Support for
   `GcmNetworkManager` / `FirebaseJobDispatcher` was removed back in WorkManager
   2.1–2.2, so don't expect to find it.)*
3. ≈ **`MediaPlayer` / `ExoPlayer` `Player` interface vs underlying decoders/renderers**
   — a stable playback abstraction over pluggable implementations.
4. ≈ **`SensorManager` API vs device HAL** — a system‑architecture boundary that
   *resembles* Bridge (needs source to prove object‑level structure).
5. ✅ **Your own `Shape`/`Renderer` split** (the example above) — the pattern applied
   deliberately in app code.

> ↔ **Not Bridge (commonly miscited):** Glide/Coil `Transformation`s and Timber
> `Tree`s are **Strategy**; `Drawable` receives a `Canvas` as a *parameter* to
> `draw()` — it doesn't hold a `Canvas` implementor as its bridge.

### Bridge vs Strategy?
They look similar (both compose an interface). **Bridge** is *structural* — it's
about splitting a big abstraction into two hierarchies that evolve separately, wired
once. **Strategy** is *behavioral* — the client *swaps* one algorithm at runtime.
Intent differs.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/bridge>

---

## Composite

### In one line
Treat **individual objects and groups of objects uniformly** by arranging them in a
tree where "a group" and "a leaf" share the same interface.

### Real‑world analogy
Folders and files. A **folder** can contain files *and other folders*. When you ask
"what's your total size?", a file returns its size; a folder sums its children. You
call the same method on both.

### UML

```mermaid
classDiagram
    class Component {
        <<interface>>
        +render() void
    }
    class Leaf {
        +render() void
    }
    class Composite {
        -children List~Component~
        +render() void
        +add(Component) void
    }
    Component <|.. Leaf
    Component <|.. Composite
    Composite o--> Component : contains 0..*
```

The key trick: `Composite` **both implements and contains** `Component`.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Component** | The shared contract — *"I can render myself."* |
| **Leaf** | A single item with no children (a `TextView`). |
| **Composite** | A container — **and itself a Component** (a `LinearLayout`). |

**Look at the two arrows leaving Composite:** one points *up* to `Component`
("I am one") and one points *down* to `Component` ("I hold them"). That double role is
the entire pattern — it's what lets a container hold other containers, nested as deep
as you like.

**One sentence:** *the client calls `render()` and never has to ask "is this one thing
or a group?"*

> **Two variants** (pick one): **Safe Composite** (shown here & in the code below)
> puts child‑management methods like `add()` **only on `Composite`** — leaves can't
> pretend to hold children. **Transparent Composite** puts `add()` on `Component`
> so *everything* is uniform, at the cost of leaves having a `add()` that throws or
> no‑ops. This guide uses the **Safe** variant.

### Kotlin example

```kotlin
interface UiNode { fun render(indent: String = ""): Unit }

class Text(val value: String) : UiNode {
    override fun render(indent: String) = println("$indent- $value")
}

class Container(val name: String) : UiNode {
    private val children = mutableListOf<UiNode>()
    fun add(node: UiNode) = apply { children += node }
    override fun render(indent: String) {
        println("$indent[$name]")
        children.forEach { it.render("$indent  ") }
    }
}

val screen = Container("Screen")
    .add(Text("Title"))
    .add(Container("Row").add(Text("A")).add(Text("B")))
screen.render()
```

### 🔍 How Android really does it — `View` / `ViewGroup`

The entire Android UI is one giant Composite. This is the clearest example in the
whole SDK:

```mermaid
classDiagram
    class View {
        +measure()
        +layout()
        +draw(Canvas)
    }
    class TextView
    class Button
    class ViewGroup {
        <<abstract>>
        -children View[]
        +addView(View)
        +draw(Canvas)
    }
    class LinearLayout
    class ConstraintLayout

    View <|-- TextView : LEAF
    View <|-- Button : LEAF
    View <|-- ViewGroup : IS a View...
    ViewGroup --> View : ...and HAS Views
    ViewGroup <|-- LinearLayout
    ViewGroup <|-- ConstraintLayout
```

**The double role is everything:** `ViewGroup` **extends** `View` *and* **contains**
`View`s. That's why a `LinearLayout` can sit inside another `LinearLayout` — a
container is itself a valid child.

**The flow when a frame is drawn:**
1. The system calls `draw()` on the **root** view — one call.
2. If it's a **leaf** (`TextView`), it paints itself and stops.
3. If it's a **`ViewGroup`**, it paints its own background, then `dispatchDraw()`
   calls `drawChild()` for each child — **recursion down the tree**.
4. The whole tree renders without anyone writing a type check.

```
DecorView                    ← ViewGroup
└── LinearLayout             ← ViewGroup (a child that is also a parent)
    ├── TextView             ← leaf
    ├── Button               ← leaf
    └── ConstraintLayout     ← ViewGroup
        └── ImageView        ← leaf
```

> 💡 **Each node is visited once per pass, so drawing is roughly linear in the number
> of views** — but every extra nesting level adds work to `measure`/`layout` too, and
> some layouts (like nested weighted `LinearLayout`s) measure their children **more
> than once**. That's where "flatten your hierarchy" advice comes from.

### 🔍 How Android really does it — `AnimatorSet`

```kotlin
AnimatorSet().apply {
    playTogether(
        ObjectAnimator.ofFloat(view, "alpha", 0f, 1f),   // leaf
        AnimatorSet().apply { /* nested set */ },        // composite inside composite
    )
    start()   // ONE call starts the whole tree
}
```
`AnimatorSet` *is an* `Animator` and *holds* `Animator`s — same double role, so
`start()` cascades down the tree exactly like `draw()` does.

### ✅ When to use
- You have a **part‑whole hierarchy** (trees): UI views, menus, file systems,
  org charts, scene graphs.
- You want clients to ignore the difference between one object and a group.

### 🚫 When to avoid
- Your data isn't naturally a tree.
- Making everything share one interface forces awkward "do‑nothing" methods on
  leaves (e.g. `Leaf.add()` throwing).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Uniform treatment of leaf & group | Interface can get too general |
| Easy to add new node types | Type safety of children is looser |
| Natural recursion | Can hide costly deep traversals |

### 🧩 How each Android example maps onto the pattern

| Android API | **Component** (shared contract) | **Leaf** | **Composite** (is‑a *and* has‑a) |
|---|---|---|---|
| Android UI | `View` | `TextView`, `Button`, `ImageView` | `ViewGroup` → `LinearLayout`, `ConstraintLayout` |
| Drawables | `Drawable` | `BitmapDrawable`, `ColorDrawable` | `LayerDrawable`, `DrawableContainer` |
| Animations | `Animator` | `ObjectAnimator` | `AnimatorSet` |
| Transitions | `Transition` | `Fade`, `Slide` | `TransitionSet` |
| Preferences | `Preference` | `SwitchPreference` | `PreferenceGroup`, `PreferenceScreen` |

**The test for any row:** the Composite column must **extend the Component column**
*and* **contain a list of it**. If a container doesn't share the same base type as its
children (like `Menu` vs `MenuItem`), it's a hierarchy but **not** a true Composite.

### 📱 In Android / libraries
1. ✅ **`View` (leaf) and `ViewGroup` (composite)** — the Android UI tree.
   `ViewGroup` *is a* `View` and *contains* `View`s. The textbook Composite.
2. ✅ **`Drawable` — `LayerDrawable` / `DrawableContainer`** contains child drawables
   and treats them uniformly.
3. ✅ **`AnimatorSet` / `AnimationSet`** — an animation composed of child animations,
   played as one.
4. ✅ **`PreferenceGroup` / `PreferenceScreen`** containing `Preference`s (a
   `PreferenceGroup` *is a* `Preference`).
5. ✅ **`TransitionSet`** — a `Transition` made of child `Transition`s.
6. ≈ **Jetpack Compose** — composables nest to form a UI tree (tree composition,
   though not via a single shared `Component` object interface).
7. ≈ **Accessibility node tree** (`AccessibilityNodeInfo`) — a traversable tree.
8. ↔ **`Menu` / `MenuItem`** — submenus form a hierarchy, but `Menu` and `MenuItem`
   **don't share one component interface**, so it's only loosely Composite.
9. ↔ **`Fragment` nesting** (child `FragmentManager`) — a hierarchy, but not the
   canonical shared‑interface Composite.
10. ↔ **Nested navigation graphs** — tree‑shaped, loosely Composite‑like.

### Kotlin shortcut
`sealed interface` + a `List` child field models a type‑safe tree cleanly (and pairs
with exhaustive `when` — see Visitor/sealed classes).

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/composite>

---

## Decorator

### In one line
**Add responsibilities to an object dynamically** by wrapping it in another object
with the same interface — layer by layer.

### Real‑world analogy
Dressing for cold weather. You (the base) put on a t‑shirt, then a sweater, then a
coat. Each layer *wraps* the previous and adds warmth, but you're still "a person
wearing clothes" — same interface. You can add/remove layers at runtime.

### Decorator vs Inheritance
Inheritance adds behavior at **compile time** and multiplies subclasses. Decorator
adds behavior at **runtime** by stacking wrappers — far more flexible.

### UML

```mermaid
classDiagram
    class Coffee {
        <<interface>>
        +cost() Double
        +desc() String
    }
    class SimpleCoffee
    class CoffeeDecorator {
        <<abstract>>
        #wrapped Coffee
    }
    class MilkDecorator
    class SugarDecorator

    Coffee <|.. SimpleCoffee
    Coffee <|.. CoffeeDecorator
    CoffeeDecorator <|-- MilkDecorator
    CoffeeDecorator <|-- SugarDecorator
    CoffeeDecorator o--> Coffee : wraps
```

### Kotlin example

```kotlin
interface Coffee { fun cost(): Double; fun desc(): String }

class SimpleCoffee : Coffee {
    override fun cost() = 2.0
    override fun desc() = "Coffee"
}

// Base decorator delegates to the wrapped object:
abstract class CoffeeDecorator(private val c: Coffee) : Coffee {
    override fun cost() = c.cost()
    override fun desc() = c.desc()
}

class Milk(c: Coffee) : CoffeeDecorator(c) {
    override fun cost() = super.cost() + 0.5
    override fun desc() = super.desc() + " + Milk"
}
class Sugar(c: Coffee) : CoffeeDecorator(c) {
    override fun cost() = super.cost() + 0.2
    override fun desc() = super.desc() + " + Sugar"
}

val order = Sugar(Milk(SimpleCoffee()))
println("${order.desc()} = \$${order.cost()}")   // Coffee + Milk + Sugar = $2.7
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Coffee** | The interface everyone speaks — plain *and* decorated coffee both. |
| **SimpleCoffee** | The plain thing at the centre of the onion. |
| **CoffeeDecorator** | The base wrapper: "I **am** a Coffee **and** I **hold** a Coffee." |
| **Milk / Sugar** | Individual layers, each adding a little behaviour. |

**The key trick:** `CoffeeDecorator` both **implements** `Coffee` *and* **holds** one
(note the two arrows). That's what lets you stack wrappers forever —
`Sugar(Milk(SimpleCoffee()))` — and still pass the result anywhere a `Coffee` is
expected.

### 🔍 How Android really does it — `ContextWrapper`

Ever wondered why an `Activity` *is a* `Context`? It's a decorator chain:

```mermaid
classDiagram
    class Context {
        <<abstract>>
        +getResources()
        +getTheme()
    }
    class ContextWrapper {
        -mBase Context
        +getResources()
    }
    class ContextThemeWrapper {
        -mTheme Theme
        +getTheme()
    }
    class Activity

    Context <|-- ContextWrapper : IS a Context
    ContextWrapper --> Context : HAS a Context (mBase)
    ContextWrapper <|-- ContextThemeWrapper : adds theming
    ContextThemeWrapper <|-- Activity : adds lifecycle + UI
```

**The flow, step by step:**
1. You call `activity.getResources()`.
2. `Activity` doesn't implement most `Context` methods itself.
3. The call reaches `ContextWrapper`, which **forwards it to `mBase`** — the real
   `ContextImpl` the system created.
4. But `getTheme()` is **intercepted** by `ContextThemeWrapper`, which returns the
   *Activity's* theme instead of the app's.

That interception is the whole point: **same `Context` API, extra behaviour layered
on** — and it's why an Activity context resolves your *Activity's* theme while the
application context has no Activity‑specific UI theme to give you. Different
decorators in the chain.

### 🔍 How Android really does it — `java.io` streams

The classic stack, and it reads just like the coffee code:

```mermaid
classDiagram
    class InputStream {
        <<abstract>>
        +read() int
    }
    class FileInputStream
    class BufferedInputStream {
        -in InputStream
        -buf byte[]
    }
    class GZIPInputStream {
        -in InputStream
    }
    InputStream <|-- FileInputStream : the real source
    InputStream <|-- FilterInputStream : abstract decorator base
    FilterInputStream <|-- BufferedInputStream : adds buffering
    FilterInputStream <|-- InflaterInputStream
    InflaterInputStream <|-- GZIPInputStream : adds decompression
    FilterInputStream --> InputStream : wraps
```

> 🔑 **`FilterInputStream` is the actual Decorator base class in `java.io`.** It *is* an
> `InputStream` **and** holds one, forwarding every call to the wrapped stream.
> `BufferedInputStream` extends it directly; `GZIPInputStream` reaches it via
> `InflaterInputStream`. Neither extends `InputStream` directly — if you look them up
> in Android Studio you'll see `FilterInputStream` in the middle.

```kotlin
val stream = GZIPInputStream(BufferedInputStream(FileInputStream("data.gz")))
//           └─ decompress ─┘└─ buffer ─────────┘└─ raw bytes ─────────────┘
```

**Read one byte and it travels right‑to‑left:** file → buffered in chunks →
decompressed → handed to you. Each layer does exactly one job, and *you* pick the
layers — that's Decorator.

### 🧩 How each Android example maps onto the pattern

| Android API | **Component** (shared interface) | **Concrete** (the core) | **Decorator** (wraps + adds) | What it adds |
|---|---|---|---|---|
| `ContextWrapper` | `Context` | `ContextImpl` | `ContextWrapper` → `ContextThemeWrapper` → `Activity` | theming, then lifecycle |
| Buffered I/O | `InputStream` | `FileInputStream` | `BufferedInputStream` | in‑memory buffering |
| Compression | `InputStream` | any stream | `GZIPInputStream` | decompression |
| Encryption | `InputStream` | any stream | `CipherInputStream` | decryption |
| Okio | `Source` / `Sink` | any source | `ForwardingSource` | logging, counting, throttling |
| Media3 | `Player` | `ExoPlayer` | `ForwardingPlayer` | analytics, custom controls |

**The test for any row:** the Decorator column must implement the **same interface**
as the thing it wraps (so it's droppable anywhere the original was) **and add
behaviour**. If it changes the interface it's an *Adapter*; if it only gates access
it's a *Proxy*.

### ✅ When to use
- You want to add features to *individual objects* at runtime, not to a whole class.
- Subclassing would explode into many combinations.
- You want to combine behaviors freely (stackable).

### 🚫 When to avoid
- Only one fixed extra behavior → just subclass or add a param.
- Deep decorator stacks are hard to debug (many tiny wrappers).

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Add/remove behavior at runtime | Many small wrapper classes |
| Combine behaviors flexibly | Hard to debug deep stacks |
| Alternative to subclass explosion | Order of decorators can matter |

### 📱 In Android / libraries
1. ✅ **`ContextWrapper` / `ContextThemeWrapper`** — decorate a `Context` (this is
   why `Activity` *is a* `Context` with extra behavior). Textbook Decorator.
2. ✅ **`java.io` streams** — `BufferedInputStream(FileInputStream(...))`,
   `DataInputStream(...)`, `GZIPInputStream`, `CipherInputStream` — the classic
   decorator chain (each wraps a stream, same interface, adds behavior).
3. ✅ **`InsetDrawable` / `ScaleDrawable` / `ClipDrawable`** — wrap another `Drawable`
   and add behavior while keeping the `Drawable` interface.
4. ✅ **Okio `ForwardingSource` / `ForwardingSink`**, **Media3 `ForwardingPlayer`** —
   purpose‑built decorator base classes that forward to a wrapped instance.
5. ✅ **`Window.Callback` wrapping** — wrap the callback to intercept window events.
6. ↔ **OkHttp `Interceptor` chain** — usually classified as **Chain of
   Responsibility** (middleware passing along a chain), not Decorator.
7. ↔ **Glide/Coil `Transformation`s** — a **Strategy** pipeline, not wrappers of the
   image's interface.
8. ↔ **`SpannableString` spans** — text **metadata/composition**, not objects
   implementing the `CharSequence` interface.
9. ↔ **`ViewOutlineProvider`** — a **Strategy** for producing an outline.
10. ↔ **`WindowInsetsCompat` wrappers** — compatibility **Adapters**, not decorators.

### 🔀 Commonly confused with
Decorator (same interface, **adds** behavior) vs **Proxy** (same interface, **controls
access**) vs **Adapter** (**changes** the interface). All three wrap an object — the
*intent* is what differs.

### Kotlin shortcut — **class delegation (`by`)** kills the boilerplate

```kotlin
// `c` is a constructor property so it's usable inside overrides:
class Milk(private val c: Coffee) : Coffee by c {   // auto-delegates every method to c
    override fun cost() = c.cost() + 0.5            // override only what changes
    override fun desc() = c.desc() + " + Milk"
}
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/decorator>
- Kotlin delegation: <https://kotlinlang.org/docs/delegation.html>

---

## Facade

### In one line
Provide **one simple front‑door interface** to a complicated subsystem, hiding its
many moving parts.

### Real‑world analogy
Ordering online. You click **"Buy."** Behind that one button: inventory checks,
payment processing, fraud detection, warehouse dispatch, email confirmation. The
"Buy" button is a **facade** over a complex subsystem — you don't touch each part.

### UML

```mermaid
classDiagram
    class MediaFacade {
        +play(file) void
    }
    class AudioDecoder
    class Codec
    class AudioBuffer
    class SpeakerOutput

    MediaFacade ..> AudioDecoder
    MediaFacade ..> Codec
    MediaFacade ..> AudioBuffer
    MediaFacade ..> SpeakerOutput
    Client ..> MediaFacade : one simple call
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Client** | Your code — it draws **one** arrow. |
| **MediaFacade** | The front door with one friendly method. |
| **AudioDecoder / Codec / Buffer / Speaker** | The messy subsystem behind it. |

**Count the arrows** — that's the pattern in a picture: the Client has **1**
dependency instead of **4**. If the subsystem grows to 10 classes, the Client still
has 1.

**One sentence:** *one simple method in front, arbitrary complexity behind, and the
caller never learns the subsystem's names.*

### Kotlin example

```kotlin
// Complex subsystem:
class AudioDecoder  { fun decode(f: String) = "pcm($f)" }
class VolumeMixer   { fun mix(data: String, level: Int) = "$data@$level" }
class SpeakerOutput { fun play(data: String) = println("🔊 $data") }

// Facade hides all three behind one method:
class MediaPlayerFacade {
    private val decoder = AudioDecoder()
    private val mixer   = VolumeMixer()
    private val output  = SpeakerOutput()

    fun play(file: String, volume: Int = 5) {
        val pcm = decoder.decode(file)
        val mixed = mixer.mix(pcm, volume)
        output.play(mixed)
    }
}

MediaPlayerFacade().play("song.mp3")   // client complexity: one line
```

### 🔍 How Android really does it — Glide

`Glide.with(ctx).load(url).into(imageView)` is one line hiding an enormous subsystem:

```mermaid
classDiagram
    class Glide {
        +with(context)$ RequestManager
    }
    class RequestManager {
        +load(url) RequestBuilder
    }
    class Engine
    class HttpFetcher
    class MemoryCache
    class DiskCache
    class BitmapDecoder
    class LifecycleListener

    YourCode ..> Glide : ONE call
    Glide --> RequestManager
    RequestManager --> Engine
    Engine --> MemoryCache : 1. already in RAM?
    Engine --> DiskCache : 2. on disk?
    Engine --> HttpFetcher : 3. download
    Engine --> BitmapDecoder : 4. decode + resize
    Engine --> LifecycleListener : 5. cancel if screen dies
```

**What that one line actually triggers:**
1. `Glide.with(context)` obtains a `RequestManager`; **if that context resolves to an
   Activity/Fragment scope**, Glide ties requests to that lifecycle so they pause /
   clear automatically if the screen dies. (With the application context, there's no
   screen lifecycle to bind to.)
2. Check the **active resources / memory cache** — hit? show instantly, done.
3. Check the **disk cache** (which can hold decoded resources and/or original source
   data, depending on the disk cache strategy) — hit? decode and show.
4. Otherwise **fetch the source** on a background thread — usually HTTP, but it could
   be a file, a content URI, or an asset.
5. **Decode and resize** to fit the target `ImageView`, then display it.

You touch **none** of those internals. That's a facade: a new, simpler front door
over a subsystem you'd otherwise have to orchestrate by hand.

### 🔍 How Android really does it — `ContextCompat`

A tiny facade, but one you use constantly — it hides **API‑level branching**:

```kotlin
// Without the facade you'd write this everywhere:
val color = if (Build.VERSION.SDK_INT >= 23) context.getColor(R.color.red)
            else context.resources.getColor(R.color.red)

// With the facade:
val color = ContextCompat.getColor(context, R.color.red)
```

Same idea, smaller scale: **one clean call in front of messy conditional logic.**

### Facade vs Adapter?
- **Adapter** changes an interface to match what a client *expects* (translation).
- **Facade** invents a *new, simpler* interface over many classes (simplification).

### ✅ When to use
- A subsystem is complex and most clients need only a common subset.
- You want to decouple your app from a messy or third‑party library.
- You're layering an app (e.g. a `data` layer facade over DB + network + cache).

### 🚫 When to avoid
- The subsystem is already simple — a facade just adds a useless layer.
- Beware the facade becoming a **God object** that does everything.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Simplifies client code | Risk of a bloated God object |
| Decouples client from subsystem | Can hide useful lower-level control |
| Easy entry point for newcomers | Extra layer to maintain |

### 🧩 How each Android example maps onto the pattern

| Android API | **Facade** (the one door) | **Subsystem it hides** | What you'd write without it |
|---|---|---|---|
| Glide / Coil | `Glide.with().load().into()` | HTTP fetch, memory + disk cache, decode, resize, lifecycle-aware request cleanup | ~100 lines and a leak |
| Retrofit | your `interface UserApi` | OkHttp, serialization, request building, error mapping | manual `HttpURLConnection` + JSON parsing |
| Room | your `@Dao` | SQLite, cursors, statement compilation, object mapping | `rawQuery` + `while (cursor.moveToNext())` |
| `ContextCompat` | `getColor()`, `getDrawable()` | per‑API‑level branching | `if (SDK_INT >= …) … else …` everywhere |
| `WorkManager` | `enqueue(request)` | `JobScheduler` / `AlarmManager`, persistence, retries | 3 backends + a boot receiver |
| `MediaPlayer` | `setDataSource().prepare().start()` | codecs, buffering, audio focus/routing | a media stack |
| `DownloadManager` | `enqueue(request)` | connection, resume, retries, storage, notification | a download service |

**The test for any row:** the Facade offers a **new, simpler API** that didn't exist
before, and the subsystem **doesn't know the facade exists**. (If it *converts* an
existing interface instead of inventing one, it's an Adapter.)

### 📱 In Android / libraries — *facades are everywhere*
1. ✅ **Retrofit** — hides OkHttp, serialization, and request/response plumbing behind
   a clean interface. *(It exposes **both** sync `execute()` and async `enqueue()`/
   `suspend` — so it doesn't universally "hide" threading; you choose.)*
2. ✅ **Glide / Picasso / Coil** — `Glide.with(ctx).load(url).into(iv)` hides
   decoding, caching, threading, and lifecycle-aware request cleanup behind one call.
3. ✅ **Room** — a DAO hides SQLite cursors, statement compilation, and mapping.
   *(It does **not** hide threading: synchronous DAO calls run on the caller's
   thread, and Room **rejects main‑thread** access by default — you opt into
   `suspend`/`Flow`/RxJava.)*
4. ✅ **`*Compat`** classes (`ContextCompat`, `NotificationManagerCompat`,
   `AppCompat*`) — hide API‑level branching behind one API.
5. ✅ **`MediaPlayer`** — one class over decoders, codecs, and audio routing.
6. ✅ **`LocationServices.getFusedLocationProviderClient()`** — hides GPS/network/
   sensor fusion.
7. ✅ **`WorkManager`** — hides `JobScheduler`/`AlarmManager`/`BroadcastReceiver`.
8. ✅ **`DownloadManager`** — over connection, retries, and storage.
9. ≈ A custom **`Repository`** is *facade‑like* over network + DB + cache (see
   Ch. 06) — but Repository is its own architectural pattern, not a synonym for
   Facade.
10. ✅ **`Volley` `RequestQueue`**, **Firebase SDK entry points**.

### Kotlin shortcut
A single class (or even a set of top‑level functions / an `object`) exposing a few
clean functions is a lightweight facade.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/facade>

---

## Flyweight

### In one line
**Share** heavy, common data across many objects to save memory, instead of storing
a copy in each object.

### Real‑world analogy
A text editor with 10,000 letter "a"s. You don't store the *font, glyph shape, and
bitmap* 10,000 times. You store it **once** (the shared "intrinsic" state) and each
character only remembers its **position** (the unique "extrinsic" state).

### Key idea: intrinsic vs extrinsic state
- **Intrinsic** = shared, unchanging, stored in the flyweight (the glyph, texture).
- **Extrinsic** = unique per use, passed in from outside (position, color).

### UML

```mermaid
classDiagram
    class Glyph {
        -char code
        -bitmap Bitmap
        +draw(x, y) void
    }
    class GlyphFactory {
        -pool Map~Char, Glyph~
        +get(code) Glyph
    }
    GlyphFactory o--> Glyph : caches & reuses
    Client ..> GlyphFactory : get(code)
    Client ..> Glyph : draw(x, y) extrinsic
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Glyph** | The heavy shared thing (a font bitmap). **One per letter, ever.** |
| `-bitmap` | **Intrinsic** state — identical for every "a", so store it once. |
| **GlyphFactory** | The cache that guarantees you get the *same* object back. |
| `draw(x, y)` | **Extrinsic** state — passed in per call, never stored. |

**The whole trick is the split:** anything *identical* across instances lives inside
the flyweight; anything *unique* is passed as an argument. 10,000 letters on screen →
**26 Glyph objects** and 10,000 cheap `(x, y)` pairs.

**One sentence:** *don't store the same heavy data a thousand times — store it once
and pass in only what differs.*

### 🧩 How each Android example maps onto the pattern

| Android API | **Intrinsic** (shared, stored once) | **Extrinsic** (passed in / per‑instance) | Who does the sharing |
|---|---|---|---|
| `Integer.valueOf(5)` | the boxed value −128..127 | which variable points at it | a static cache array |
| `String.intern()` | the character data | where it's referenced | the JVM string pool |
| `Drawable.ConstantState` | bitmap, padding, tint metadata | current bounds, alpha, state | `ConstantState` shared by all instances |
| `Typeface` cache | the parsed font | the text being drawn | an internal font cache |
| Resource cache | decoded drawables/strings | which View shows them | `Resources` |

**The test for any row:** find the **immutable data stored once** and the **unique
data passed in per use**. If instead the object is *borrowed, mutated, and returned*,
you're looking at an **Object Pool** — the single most common mislabelling of this
pattern.

### Kotlin example

```kotlin
// Heavy, shared, IMMUTABLE object (intrinsic state):
class TreeType(val name: String, val texture: String)   // imagine a big texture

// Factory returns shared instances instead of new ones:
object TreeFactory {
    private val pool = mutableMapOf<String, TreeType>()
    // Key on ALL intrinsic state, or you'd return a wrong-textured tree:
    fun get(name: String, texture: String): TreeType =
        pool.getOrPut("$name|$texture") { TreeType(name, texture) }   // reuse!
}

// Millions of trees, but only a few TreeType objects in memory:
class Tree(val x: Int, val y: Int, val type: TreeType)   // x,y = extrinsic

val forest = List(1_000_000) {
    Tree(it % 100, it / 100, TreeFactory.get("Oak", "oak.png"))
}
```

### ✅ When to use
- You must create a **huge number** of similar objects and memory is a concern.
- Objects share large chunks of identical, **immutable** data.

### 🚫 When to avoid
- You have few objects, or little shared state → the sharing logic isn't worth it.
- The "shared" state is actually mutable per‑object.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Big memory savings at scale | Code complexity (factory + cache) |
| Fewer allocations of shared data | Splitting intrinsic/extrinsic is fiddly |
| | Can trade CPU (lookup) for memory |

### ⚠️ Flyweight vs Object Pool (the #1 confusion)
Flyweight **shares one immutable instance** among many users *at the same time*.
Object Pool **lends a mutable instance** to one user, who returns it for reuse. Most
"Android Flyweight" examples online are actually **Object Pool** (see Ch. 03).

### 📱 In Android / libraries
1. ✅ **`Integer.valueOf()`** — caches boxed integers **−128..127 inclusive**
   (guaranteed; JVMs may cache more). Same instance shared for equal small ints.
2. ✅ **`String` interning** (`String.intern()`) — returns one canonical `String` per
   *equal* interned value (not "per literal"; equal computed strings map to the same
   canonical instance).
3. ✅ **`Drawable.ConstantState`** — many `Drawable` instances share one immutable
   `ConstantState` (call `mutate()` to stop sharing before changing).
4. ✅ **`Typeface` / resource caches** — a font/resource loaded once and shared.
5. ≈ **Compose `remember` / slot table** — memoization/state retention, Flyweight‑ish
   in spirit.
6. ↔ **`RecyclerView` view recycling**, **`Message.obtain()`**, **Glide/Fresco
   `BitmapPool`**, **`ThreadPoolExecutor`** — these are **Object Pool** (reuse of
   *mutable* instances), **not** Flyweight. (There is no public `MessagePool` class;
   `Message` owns a private static pool.)
7. ↔ **`Paint`/`Path` reuse in `onDraw`** — allocation avoidance, not true Flyweight.

### Kotlin shortcut
`getOrPut` on a map (as above), or a `companion object` cache keyed on the full
intrinsic state. (Note: `const val` is typically **inlined** by the compiler, so it's
not really "one shared instance" — it's a compile‑time constant.)

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/flyweight>

---

## Proxy

### In one line
Provide a **stand‑in / placeholder** for another object to control access to it —
add lazy loading, caching, security, or remote access without changing the real one.

### Real‑world analogy
A **debit card** is a proxy for your bank account. It looks and acts like access to
your money, but adds checks (PIN, balance limits) and you never touch the physical
cash. The card controls access to the real thing.

### Common proxy types
- **Virtual proxy** — delays creating a heavy object until needed (lazy).
- **Protection proxy** — enforces access rights.
- **Remote proxy** — local stand‑in for an object in another process/server.
- **Caching proxy** — stores results to avoid repeat work.

### UML

```mermaid
classDiagram
    class Image {
        <<interface>>
        +display() void
    }
    class RealImage {
        +display() void
    }
    class ProxyImage {
        -real RealImage
        +display() void
    }
    Image <|.. RealImage
    Image <|.. ProxyImage
    ProxyImage --> RealImage : creates lazily & forwards
    Client ..> Image
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Image** | The interface. **Both** the real thing and the stand‑in implement it. |
| **RealImage** | The expensive object you want to avoid creating too early. |
| **ProxyImage** | The lightweight stand‑in the client actually holds. |
| **Client** | Points at `Image` — it cannot tell which one it has. |

**The key detail:** `ProxyImage` implements the **same interface** *and* holds a
`RealImage`. Because the signatures are identical, you can drop a proxy in anywhere
the real object was used — no caller changes.

**One sentence:** *the client thinks it's talking to the real object, but a stand‑in
intercepts the call and decides when (or whether) to involve the real one.*

> 🔍 **Proxy vs Decorator — same shape, different intent:** both wrap an object with
> the same interface. A **Decorator adds** behaviour; a **Proxy controls access**
> (delays it, caches it, checks permissions, sends it over the network).

### Kotlin example (virtual/lazy proxy)

```kotlin
interface Image { fun display() }

class RealImage(private val file: String) : Image {
    init { println("Loading $file from disk…") }   // expensive!
    override fun display() = println("Showing $file")
}

class ProxyImage(private val file: String) : Image {
    private var real: RealImage? = null
    override fun display() {
        if (real == null) real = RealImage(file)   // load only on first use
        real!!.display()
    }
}

val img = ProxyImage("huge.png")   // nothing loaded yet
img.display()                      // now it loads, then displays
img.display()                      // reuses — no reload
```

> ⚠️ This hand‑rolled proxy is **not thread‑safe** — two threads could both see
> `real == null` and load twice. Guard with a lock, or just use `by lazy { }` (the
> Kotlin shortcut below), which is thread‑safe by default.

### 🔍 How Android really does it — Retrofit's dynamic proxy

This is the most impressive proxy in Android. You write an **interface with no
implementation**, and calling it performs HTTP:

```kotlin
interface UserApi {
    @GET("users/{id}")
    suspend fun getUser(@Path("id") id: String): UserDto
}

val api = retrofit.create(UserApi::class.java)   // ← who implements this?!
api.getUser("42")
```

```mermaid
classDiagram
    class UserApi {
        <<interface>>
        +getUser(id) UserDto
    }
    class DynamicProxy {
        +invoke(method, args)
    }
    class ServiceMethod {
        +parse annotations
    }
    class OkHttpClient

    UserApi <|.. DynamicProxy : generated at RUNTIME
    DynamicProxy --> ServiceMethod : what does @GET say?
    ServiceMethod --> OkHttpClient : builds + sends request
```

**The flow, step by step:**
1. `retrofit.create()` calls `java.lang.reflect.Proxy.newProxyInstance()` — the JVM
   **manufactures a class at runtime** that implements `UserApi`.
2. You call `api.getUser("42")`. There's no real method body, so the call lands in
   the proxy's single `invoke(method, args)` hook.
3. Retrofit reads the **annotations** on that method (`@GET("users/{id}")`).
4. It builds an HTTP request, substituting `{id}` with `"42"`.
5. OkHttp sends it; the response is converted to `UserDto` and returned.

**Why this is a Proxy and not a Facade:** the object you hold has *exactly* the
`UserApi` interface — same methods, same signatures. It simply **controls what
happens** when you call them.

### 🔍 How Android really does it — AIDL across processes

```mermaid
classDiagram
    class IMyService {
        <<interface>>
        +doWork()
    }
    class Stub_Proxy {
        -mRemote IBinder
        +doWork()
    }
    class Stub {
        <<abstract>>
        +onTransact()
    }
    class MyServiceImpl {
        +doWork()
    }

    IMyService <|.. Stub_Proxy : lives in CLIENT process
    IMyService <|.. Stub
    Stub <|-- MyServiceImpl : lives in SERVICE process
    Stub_Proxy --> Stub : marshals across the Binder
```

**The flow:** for a **remote** service the client calls `doWork()` on a local
**`Stub.Proxy`**. It packs the arguments into a `Parcel`, sends them across the Binder
driver, and the **`Stub`** in the other process unpacks them (`onTransact`) and calls
the real implementation. The client's code looks like an ordinary local method call —
that's the proxy doing its job.

> 🔑 **Remember the direction:** the client holds the **Proxy**; the service
> implements the **Stub**. Many tutorials state this backwards.
>
> ℹ️ **Same‑process shortcut:** `Stub.asInterface(binder)` checks whether the binder is
> local. If it is, you get the **real implementation directly** — no proxy, no
> marshalling. The proxy only appears when the call genuinely crosses a process.

### 🧩 How each Android example maps onto the pattern

| Android API | **Subject** (shared interface) | **Real subject** | **Proxy** (the stand‑in) | Proxy type & what it controls |
|---|---|---|---|---|
| Retrofit | your `interface UserApi` | an HTTP call | runtime `Proxy` from `Proxy.newProxyInstance` | **remote** — turns a call into a request |
| AIDL / Binder | `IMyService` | `MyServiceImpl` (other process) | generated `Stub.Proxy` (client side) | **remote** — marshals across processes |
| `ContentResolver` | CRUD over a `Uri` | another app's `ContentProvider` | `ContentResolver` / `ContentProviderClient` | **remote + protection** — permissions |
| `by lazy { }` | the property's type | the expensive object | the generated `Lazy` delegate | **virtual** — delays creation |
| Dagger `Lazy<T>` | `T` | the graph‑built instance | `Lazy` wrapper | **virtual** — defers until `get()` |
| `ViewStub` | (a placeholder `View`) | the heavy inflated layout | `ViewStub` itself | **virtual‑ish** — defers inflation |

**The test for any row:** the proxy exposes the **same interface** as the real thing —
so the caller can't tell them apart — and its job is to **control access** (delay it,
send it elsewhere, check permission), *not* to add features (that's Decorator).

### ✅ When to use
- **Lazy‑load** a heavy resource (image, connection) only when needed.
- Add **caching, logging, access control, or rate‑limiting** transparently.
- Talk to a **remote** object as if it were local (RPC/IPC).

### 🚫 When to avoid
- You don't need any access control/laziness → direct calls are simpler.
- Proxy adds a response delay that surprises callers.

### 👍 Pros / 👎 Cons
| 👍 Pros | 👎 Cons |
|--------|--------|
| Control access transparently | Extra indirection / class |
| Lazy loading & caching | Possible latency surprises |
| Same interface as real object | More moving parts to reason about |

### 📱 In Android / libraries
1. ✅ **Retrofit** — `retrofit.create(Api::class.java)` returns a **JDK dynamic
   proxy** (`java.lang.reflect.Proxy`) that turns each interface call into an HTTP
   request. The clearest Android proxy.
2. ✅ **AIDL / `Binder` IPC** — the generated **`Stub.Proxy`** runs on the **client**
   and forwards calls across processes; the **service implements the `Stub`**. (Many
   guides get this backwards — client = Proxy, server = Stub.)
3. ✅ **`ContentResolver` / `ContentProviderClient`** — the client‑side **proxy** to a
   `ContentProvider` in another app/process. *(The `ContentProvider` itself is the
   server component, not the proxy.)*
4. ✅ **`by lazy { }`** and Dagger **`Lazy<T>`** — virtual proxies that defer creating
   a heavy object until first `get()`/access.
5. ≈ **`ViewStub`** — a lightweight placeholder that lazily inflates a heavy layout
   on demand. Proxy‑*like* (lazy), but it replaces itself rather than transparently
   forwarding the inflated view's interface.
6. ≈ **Image placeholders (Glide/Coil)** — a stand‑in shown while loading; it doesn't
   forward to / control the final image, so only loosely proxy‑like.
7. ↔ **Room's generated `*_Impl` DAO** — the **real implementation** of your DAO
   interface, not a proxy to another DAO.
8. ↔ **`getSystemService()`** — a **Service Locator** returning managers; individual
   managers may themselves talk to system services via `Binder` proxies.
9. ↔ **`WeakReference`/`SoftReference`** — reference containers, not proxies.
10. ↔ **Mockito mocks** — modern Mockito generates subclasses via **Byte Buddy**, not
    primarily `Proxy.newProxyInstance` (only JDK‑proxy for interfaces in some paths).

### Proxy vs Decorator vs Facade
- **Proxy** — *same* interface, controls **access** (you don't add new behavior for
  the client; you gate/optimize it).
- **Decorator** — *same* interface, **adds** behavior/features.
- **Facade** — *new, simpler* interface over many classes.

### Kotlin shortcut
`by lazy { }` is a built‑in, thread‑safe virtual proxy for a single property:

```kotlin
private val heavy: RealImage by lazy { RealImage("huge.png") }
```

*(Default `lazy` mode is `SYNCHRONIZED`. Use `lazy(LazyThreadSafetyMode.NONE) { }`
only when the property is accessed from a single thread.)*

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/proxy>
- AIDL / Binder: <https://developer.android.com/develop/background-work/services/aidl>
- `ViewStub`: <https://developer.android.com/reference/android/view/ViewStub>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [03 · Creational](03-creational-patterns.md) | [README](README.md) | [05 · Behavioral](05-behavioral-patterns.md) |
