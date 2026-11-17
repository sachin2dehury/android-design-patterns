# 04 · Structural Patterns

> **Structural patterns are not "seven different ways to wrap a class" — they are how you *translate, layer, simplify, share, or guard* boundaries between objects when you cannot modify their source code or afford a subclass explosion.**
> Four of these patterns (**Adapter, Decorator, Facade, Proxy**) literally wrap one object inside another, which is why beginners mix them up constantly. Once you stop looking at their class diagrams and start asking **"What happens to the interface, and why is the wrapper standing there?"**, every single Android SDK wrapper — from `ContextThemeWrapper` to Retrofit's dynamic proxy — becomes unmistakable.

**In this chapter:**
[Adapter](#adapter) ·
[Bridge](#bridge) ·
[Composite](#composite) ·
[Decorator](#decorator) ·
[Facade](#facade) ·
[Flyweight](#flyweight) ·
[Proxy](#proxy)

---

### 🗣️ Plain-English Jargon Translator

Pin down the vocabulary that makes structural patterns click on the first read:

| Term | Plain-English meaning | Not the same as / Why the distinction matters |
|---|---|---|
| **Target vs. Adaptee** | **Target** is the interface your code *wants* to call; **Adaptee** is the incompatible legacy/third-party class you already have. | **Adapter** sits in between: it implements `Target` on the outside and calls `Adaptee` on the inside. |
| **Wrapper Intent (The Big 4)** | Wrapping an object to **translate** its interface (`Adapter`), **add stackable behavior** on the same interface (`Decorator`), **simplify** many classes behind one new door (`Facade`), or **control/delay access** on the same interface (`Proxy`). | Two wrappers can look identical in code (`class Foo(private val inner: Bar)`); only **what changes across the boundary** tells you which pattern it is. |
| **Combinatorial Class Explosion (`m × n`)** | When a class varies along two independent dimensions (e.g., 3 `Shape`s (`Circle`, `Square`, `Triangle`) × 3 `Renderer`s (`OpenGL`, `Vulkan`, `Skia`)) and inheritance forces you to write `3 × 3 = 9` subclasses. | **Bridge** replaces inheritance with composition (`Shape` *has-a* `Renderer`), shrinking `m × n` classes to `m + n` (`3 + 3 = 6`). |
| **Leaf vs. Composite Node** | In a tree (`View` hierarchy), a **Leaf** (`TextView`) has no children, while a **Composite** (`LinearLayout`) holds children *and* implements the exact same base `View` contract. | A container that does **not** share its children's interface (e.g., `Menu` vs `MenuItem`) is just a container, not the **Composite** pattern. |
| **Intrinsic vs. Extrinsic State** | **Intrinsic** state is heavy, immutable data shared across all users (`Drawable.ConstantState` bitmap); **Extrinsic** state is lightweight, per-instance data passed in from outside (`bounds`, `(x, y)` coordinates). | **Flyweight** shares **immutable** intrinsic state across many callers at once; **Object Pool** (Ch. 03) lends out **mutable** instances to one caller at a time. |
| **Dynamic Proxy vs. Stub** | In Android IPC / networking, a **Proxy** (`Stub.Proxy`, Retrofit's proxy) lives on the **caller/client side** and packages method calls into network/Binder requests; a **Stub** lives on the **server/service side** and unpacks them. | Tutorials routinely reverse "Proxy" and "Stub" in AIDL — remember: **your client holds the Proxy; the remote Service extends the Stub**. |

> 🧠 **Reframe:** Whenever you see a class holding a reference to another object, ask two questions: **1. Does the outer interface change or stay the same?** **2. Is it connecting incompatible APIs, stacking features, hiding a messy subsystem, or gating access?**

### 🧭 Quick Pattern Picker — Which Structural Pattern Is This?

| Pattern | Outer Interface vs. Inner | Number of Wrapped Objects | Primary Intent (Why it exists) | Canonical Android Example |
|---|---|---|---|---|
| **[Adapter](#adapter)** | **Changes** (`Target` ≠ `Adaptee`) | 1 (or 1 data source) | **Translate** an incompatible API so existing client code can call it | `InputStreamReader` (`InputStream` → `Reader`), `RecyclerView.Adapter` (≈) |
| **[Bridge](#bridge)** | **Splits** into Abstraction + Implementor | 1 implementor reference | **Decouple two hierarchies** so `m × n` subclasses become `m + n` | JDBC API vs Driver, `WorkManager` API vs `JobScheduler`/`AlarmManager` (≈) |
| **[Composite](#composite)** | **Same** (`Composite` *is-a* `Component`) | `0..N` children (`List<Component>`) | **Treat a single item and a recursive tree of items uniformly** | `View` (leaf) & `ViewGroup` (composite), `AnimatorSet` |
| **[Decorator](#decorator)** | **Same** (`Decorator` *is-a* `Component`) | 1 (stackable like onion layers) | **Add behavior dynamically** at runtime without subclassing | `ContextWrapper` / `ContextThemeWrapper`, `BufferedInputStream` |
| **[Facade](#facade)** | **Brand-new, simpler** interface | Many subsystem classes | **Hide a complex subsystem** behind one friendly entry point | `Glide.with(ctx).load(url).into(view)`, `*Compat` helpers |
| **[Flyweight](#flyweight)** | Shared immutable object | Pool of shared instances | **Save RAM** by sharing immutable intrinsic state across thousands of callers | `Drawable.ConstantState`, `Integer.valueOf()` (−128..127) |
| **[Proxy](#proxy)** | **Same** (`Proxy` *is-a* `Subject`) | 1 (often created lazily or remotely) | **Control access** (lazy init, IPC marshalling, HTTP generation, permissions) | Retrofit `create()` dynamic proxy, AIDL `Stub.Proxy`, Kotlin `by lazy` |

---

## Adapter

### In one line
Make two **incompatible interfaces work together** by wrapping one in an adapter
that speaks the other's language.

### 🌍 Real‑world analogy
> A **travel power plug adapter.** Your laptop's plug doesn't fit the wall socket in
> another country. The adapter sits in between and translates one shape into the
> other. Neither the laptop nor the socket changes.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Your domain/UI code expects a clean **Target** interface (`JsonSource`, `Reader`, or bindable `ViewHolder` rows), but the data lives inside a third-party SDK, legacy class, or raw byte stream (**Adaptee**) whose source code you cannot edit. If you put conversion `if/else` or XML/byte parsing directly inside your `ViewModel` or `Activity`, every screen gets polluted with third-party specifics.
- **The invariant:** **The client interacts exclusively with the `Target` interface; the `Adapter` implements `Target` and translates every call into the equivalent operation(s) on the wrapped `Adaptee` without modifying either side.**

```kotlin
// fragment
// 🔴 Naive: caller is forced to know about LegacyXmlData and parse XML inline everywhere
val rawXml = legacyXmlData.asXmlString()
val jsonText = "{ \"raw\": \"$rawXml\" }" // leaked into business logic!

// 🟢 Adapter: caller only knows JsonSource; XmlToJsonAdapter translates behind the scenes
val source: JsonSource = XmlToJsonAdapter(legacyXmlData)
val jsonText = source.toJson()
```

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

### 💻 Kotlin example

```kotlin
// The interface our app expects (Target):
interface JsonSource { fun toJson(): String }

// A third-party class we can't modify, with a different API (Adaptee):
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

### 🔍 Step-by-step dry run / state trace (`XmlToJsonAdapter`)

| Step | Caller Action | Who Receives the Call (`Target`) | What the `Adapter` Does Internally | Call Forwarded to `Adaptee` | Output Returned to Caller |
|---:|---|---|---|---|---|
| 1 | `val source: JsonSource = XmlToJsonAdapter(LegacyXmlData("<user/>"))` | `XmlToJsonAdapter` | Stores reference to `LegacyXmlData("<user/>")` | *(none yet)* | `JsonSource` reference |
| 2 | `source.toJson()` | `XmlToJsonAdapter.toJson()` | Calls `legacy.asXmlString()`, then runs `convert("<user/>")` | `legacy.asXmlString()` → `"<user/>"` | `"{ \"raw\": \"<user/>\" }"` |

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
2. `InputStreamReader` (the **Adapter**) receives that call and delegates to its internal `StreamDecoder`.
3. Internally `StreamDecoder` refills an ~8 KB byte buffer from the wrapped `FileInputStream` (the **Adaptee**).
4. It decodes those UTF‑8 bytes into UTF‑16 `char`s via `CharsetDecoder` — **this decoding is
   the actual "adaptation"**.
5. It hands your code back a decoded UTF‑16 character code unit (as an `int`).

| Step | Caller Action | Target (`Reader`) | Inside `InputStreamReader` (`StreamDecoder`) | Adaptee (`FileInputStream`) | Output Returned |
|---:|---|---|---|---|---|
| 1 | `reader.read()` on `InputStreamReader(fileStream, UTF_8)` | `Reader.read()` (wants a UTF-16 `char`) | `StreamDecoder` refills its ~8 KB byte buffer from `fileStream` and decodes UTF-8 bytes into UTF-16 `char`s | `fileStream.read(byteBuffer)` (reads raw bytes) | Decoded UTF-16 character code unit (`int`) |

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

### 🧩 How each Android example maps onto the pattern

This is the table to read if you're wondering *"why is that an Adapter?"* — every row
fills in the same three roles from the UML:

| Android API | **Target** (what the client wants) | **Adaptee** (what already exists) | The actual translation |
|---|---|---|---|
| `InputStreamReader` | `Reader` — characters | `InputStream` — bytes | charset decoding (UTF‑8 → chars) |
| `Arrays.asList(arr)` | `List<T>` | `T[]` array | index lookups → array slots |
| `RecyclerView.Adapter` | "rows RecyclerView can show" | your `List<User>` | position → bound `ViewHolder` |
| Retrofit `CallAdapter.Factory` | `Call<T>` / `CompletableFuture<T>` / `Observable<T>` | Retrofit's `Call<T>` | callback → target async type *(Kotlin `suspend` functions are handled natively by Retrofit; `Flow` requires a custom adapter)* |
| Room `@TypeConverter` | a DB primitive (`Long`) | your `LocalDate` | object ↔ storable value |
| `WindowInsetsCompat` | one modern inset API | different per‑API‑level insets | version branching hidden |

**The test for any row:** if you can name a *Target* and an *Adaptee* that existed
**independently** and something in the middle translating between them, it's an
Adapter.

### 🔀 Commonly confused with
Adapter (change an interface to what a client expects) vs **Decorator** (same
interface, add behavior) vs **Facade** (a new, simpler interface over a subsystem).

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

### Kotlin shortcut
For a one-method adaptation or data transformation, a **Kotlin extension function** (`fun LegacyXmlData.toJsonSource(): JsonSource`) or `map { }` eliminates the need for a dedicated wrapper class when only data conversion is needed.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/adapter>
- RecyclerView.Adapter: <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter>

> ➡️ **Curiosity Bridge:** Adapter fixes a mismatch *after* two incompatible interfaces already exist. What if you are designing a system *upfront* that varies across **two independent axes** (e.g., `Shape` × `Renderer`, or `WorkRequest` × OS background scheduler) and you want to prevent an `m × n` subclass explosion before it starts? That is **Bridge**.

---

## Bridge

### In one line
**Split a big class into two independent hierarchies** — an *abstraction* and its
*implementation* — so they can vary separately.

### 🌍 Real‑world analogy
> A **TV and its remote.** The remote (abstraction) has buttons: on/off, volume. The
> TV (implementation) does the actual work. You can pair *any* remote with *any* TV
> brand. Neither hierarchy explodes because you don't need a "SonyRemote",
> "SamsungRemote", "SonyAdvancedRemote"… combinatorial mess.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Without Bridge, every combination of **3 Shapes (`Circle`, `Square`, `Triangle`) × 3 Renderers (`OpenGL`, `Vulkan`, `Skia`)** becomes its own subclass: `OpenGLCircle`, `VulkanCircle`, `SkiaCircle`, `OpenGLSquare`… = **`3 × 3 = 9` combination classes**. Adding a 4th renderer costs **3 new classes** without Bridge vs. **1 new class** with Bridge.
- **The invariant:** **The `Abstraction` hierarchy (`Shape`) holds a reference (`o-->`) to the `Implementor` interface (`Renderer`); adding a new `Shape` requires `1` class and `0` changes to `Renderer`, and adding a new `Renderer` requires `1` class and `0` changes to `Shape` (`3 + 3 = 6` total classes instead of `3 × 3 = 9`).**

| Approach | Classes needed for `3` Shapes (`Circle`, `Square`, `Triangle`) × `3` Renderers (`OpenGL`, `Vulkan`, `Skia`) | Cost of adding a `4th` Renderer |
|---|---|---|
| 🔴 **Naive single hierarchy (`OpenGLCircle`, `VulkanCircle`…)** | `3 × 3 = 9` combination classes | Must write **3 new classes** (one per shape) |
| 🟢 **Bridge (`Shape` *has-a* `Renderer`)** | `3 + 3 = 6` classes | Write **1 new `Renderer` class**; works with all 3 shapes immediately |

### UML

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        #renderer Renderer
        +draw()* String
    }
    class Circle {
        +draw() String
    }
    class Square {
        +draw() String
    }
    class Renderer {
        <<interface>>
        +renderCircle(radius Float) String
        +renderSquare(side Float) String
    }
    class OpenGLRenderer {
        +renderCircle(radius Float) String
        +renderSquare(side Float) String
    }
    class VulkanRenderer {
        +renderCircle(radius Float) String
        +renderSquare(side Float) String
    }

    Shape <|-- Circle
    Shape <|-- Square
    Shape o--> Renderer : bridge (has-a)
    Renderer <|.. OpenGLRenderer
    Renderer <|.. VulkanRenderer
```

The `o-->` line is **the bridge**: `Shape` *has a* `Renderer` rather than inheriting it.

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Shape** (abstraction) | *What* you're drawing — `Circle`, `Square`, `Triangle`. |
| **Renderer** (implementation) | *How* it gets rendered — `OpenGLRenderer`, `VulkanRenderer`, `SkiaRenderer`. |
| The `o-->` bridge | The one link joining the two hierarchies. |

**The point is what you *don't* see:** there is no `OpenGLCircle` or `VulkanSquare` class.
3 shapes + 3 renderers = **6 classes**, not 9 combination classes — and adding a
4th renderer adds **1** class, not 3.

**One sentence:** *two things vary independently, so give each its own family tree and
connect them with a single reference.*

### 💻 Kotlin example

```kotlin
// Implementation hierarchy
interface Renderer {
    fun renderCircle(radius: Float): String
    fun renderSquare(side: Float): String
}
class OpenGLRenderer : Renderer {
    override fun renderCircle(radius: Float) = "OpenGL circle r=$radius"
    override fun renderSquare(side: Float) = "OpenGL square s=$side"
}
class VulkanRenderer : Renderer {
    override fun renderCircle(radius: Float) = "Vulkan circle r=$radius"
    override fun renderSquare(side: Float) = "Vulkan square s=$side"
}

// Abstraction hierarchy — bridges to a Renderer
abstract class Shape(protected val renderer: Renderer) {
    abstract fun draw(): String
}
class Circle(renderer: Renderer, private val radius: Float) : Shape(renderer) {
    override fun draw() = renderer.renderCircle(radius)
}
class Square(renderer: Renderer, private val side: Float) : Shape(renderer) {
    override fun draw() = renderer.renderSquare(side)
}

// Mix and match freely:
println(Circle(OpenGLRenderer(), 5f).draw())
println(Circle(VulkanRenderer(), 5f).draw())
```

### 🔍 Step-by-step dry run / state trace (`Circle` bridging to `Renderer`)

| Step | Caller Expression | `Abstraction` Instance (`Shape`) | Bridged `Implementor` (`renderer`) | Delegated Call Across the Bridge | Output |
|---:|---|---|---|---|---|
| 1 | `Circle(OpenGLRenderer(), 5f).draw()` | `Circle(radius = 5f)` | `OpenGLRenderer` | `renderer.renderCircle(5f)` | `"OpenGL circle r=5.0"` |
| 2 | `Circle(VulkanRenderer(), 5f).draw()` | `Circle(radius = 5f)` (same `Circle` class!) | `VulkanRenderer` (swapped implementor) | `renderer.renderCircle(5f)` | `"Vulkan circle r=5.0"` |

### 🔍 How Android really does it — `WorkManager`, `ExoPlayer`, and JDBC-style Drivers

In Android architecture and libraries, Bridge appears at **subsystem boundaries** where a high-level abstraction and low-level platform engine evolve on separate schedules:
1. **`WorkManager` (`WorkRequest` / `OneTimeWorkRequest`, `PeriodicWorkRequest`) vs. OS Backends (`SystemJobScheduler` on API 23+, `GreedyScheduler` for in-process execution, `AlarmManager` fallback on legacy APIs):** You can add new work request types on the left without touching the OS scheduler backends on the right.
2. **Media3 / `ExoPlayer` (`Player` / `BasePlayer` hierarchy) vs. `Renderer`s (`MediaCodecVideoRenderer`, `MediaCodecAudioRenderer`, `TextRenderer`):** Playback controls evolve independently from hardware/software codec renderers.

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

### Bridge vs Strategy?
They look similar (both compose an interface). **Bridge** is *structural* — it's
about splitting a big abstraction into two hierarchies that evolve separately, wired
once. **Strategy** is *behavioral* — the client *swaps* one algorithm at runtime.
Intent differs.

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

### Kotlin shortcut
Compose the implementor interface as a constructor parameter (`class Circle(private val renderer: Renderer)`) — or use Kotlin **class delegation (`by`)** when the abstraction exposes part of the implementor's contract directly.

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/bridge>

> ➡️ **Curiosity Bridge:** Bridge connects *two separate hierarchies* side by side. What if your objects don't form two parallel lists, but nest inside each other infinitely — like a `LinearLayout` holding a `TextView` and a `ConstraintLayout` that holds another `ImageView` — and you want one `draw(canvas)` call at the root to render the entire tree without a single `if (node is ViewGroup)` check? That is **Composite**.

---

## Composite

### In one line
Treat **individual objects and groups of objects uniformly** by arranging them in a
tree where "a group" and "a leaf" share the same interface.

### 🌍 Real‑world analogy
> Folders and files. A **folder** can contain files *and other folders*. When you ask
> "what's your total size?", a file returns its size; a folder sums its children. You
> call the same method on both.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** An Android screen is an arbitrarily deep tree of widgets and containers. If `Button` (`Leaf`) and `LinearLayout` (`Container`) did not share a single `View` base class, a container could only hold leaves (never nested containers!), and the rendering engine would have to write messy `if (item is Container) ... else if (item is Leaf)` checks at every level.
- **The invariant:** **Both `Leaf` (`TextView`) and `Composite` (`ViewGroup`) implement the exact same `Component` (`View`) interface; calling an operation (`measure()`, `layout()`, `draw()`) on any node either executes directly (if a leaf) or recursively delegates to all child `Component`s (if a composite).**

```kotlin
// fragment
// 🔴 Naive (no shared interface): caller must inspect types and cannot nest containers arbitrarily
fun drawScreen(items: List<Any>) {
    for (item in items) {
        if (item is TextLeaf) item.drawText()
        else if (item is RowGroup) item.children.forEach { /* another type check! */ }
    }
}

// 🟢 Composite: Leaf and Container both implement UiNode — one call renders any depth
screenRoot.render()
```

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

### 💻 Kotlin example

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

### 🔍 Step-by-step dry run / state trace (`screen.render()` recursive traversal)

| Step | Active Node & Method Call | Node Role | `indent` Argument | Printed Line | Recursive Delegation |
|---:|---|---|---|---|---|
| 1 | `Container("Screen").render("")` | **Composite** | `""` | `[Screen]` | Loops over `children`: `Text("Title")`, `Container("Row")` |
| 2 | `Text("Title").render("  ")` | **Leaf** | `"  "` | `  - Title` | None (leaf stops recursion) |
| 3 | `Container("Row").render("  ")` | **Composite** | `"  "` | `  [Row]` | Loops over `children`: `Text("A")`, `Text("B")` |
| 4 | `Text("A").render("    ")` | **Leaf** | `"    "` | `    - A` | None (leaf stops recursion) |
| 5 | `Text("B").render("    ")` | **Leaf** | `"    "` | `    - B` | None — traversal complete! |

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

```text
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

### ⚠️ Android‑specific gotchas (double measurement in deep View trees)
- **Nested `LinearLayout`s with `android:layout_weight` trigger `O(2^depth)` measurement passes:** While `draw()` visits each `View` once, a `LinearLayout` with weights measures its children **twice** per pass. Nesting three weighted `LinearLayout`s inside each other causes `2³ = 8` measure passes on the leaf views, easily blowing the 16.6 ms / 8.3 ms frame budget. Flatten deep `ViewGroup` trees with `ConstraintLayout` or Jetpack Compose (which enforces single-pass measurement by rule!).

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

> ➡️ **Curiosity Bridge:** Composite arranges *many* objects into a branching tree (`1`-to-`N`). What if you have just **one** object (`ContextImpl` or `FileInputStream`) and you want to stack optional layers around it (`Buffered`, `GZIP`, `Themed`) like an onion (`1`-to-`1` chain) while keeping the exact same outer interface? That is **Decorator**.

---

## Decorator

### In one line
**Add responsibilities to an object dynamically** by wrapping it in another object
with the same interface — layer by layer.

### 🌍 Real‑world analogy
> Dressing for cold weather. You (the base) put on a t‑shirt, then a sweater, then a
> coat. Each layer *wraps* the previous and adds warmth, but you're still "a person
> wearing clothes" — same interface. You can add/remove layers at runtime.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Inheritance adds behavior at **compile time** and multiplies subclasses for every combination (`BufferedFileInputStream`, `GzipFileInputStream`, `BufferedGzipCipherFileInputStream`…). Similarly, an Android `Activity` needs to be a `Context` (for `getString()`, `startActivity()`), hold a custom `Theme` (`ContextThemeWrapper`), and allow per-screen overrides (like dark mode or custom locale) without copying the 100+ methods of `ContextImpl`.
- **The invariant:** **Every `Decorator` implements the exact same `Component` interface (`Coffee`, `Context`, `InputStream`) AND holds a reference to an inner `Component`; it forwards all calls to the inner object while intercepting only the specific methods where it adds behavior before or after delegation.**

```kotlin
// fragment
// 🔴 Naive (subclass explosion): every combination of features needs a dedicated class
class CoffeeWithMilkAndSugar : SimpleCoffee() { /* hardcoded combination */ }

// 🟢 Decorator: stack any combination of single-responsibility wrappers at runtime
val customOrder: Coffee = Sugar(Milk(SimpleCoffee()))
```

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

### 💻 Kotlin example

```kotlin
interface Coffee { fun cost(): Double; fun desc(): String }

class SimpleCoffee : Coffee {
    override fun cost() = 2.0
    override fun desc() = "Coffee"
}

// Base decorator delegates to the wrapped object:
abstract class CoffeeDecorator(private val wrappedCoffee: Coffee) : Coffee {
    override fun cost() = wrappedCoffee.cost()
    override fun desc() = wrappedCoffee.desc()
}

class Milk(wrappedCoffee: Coffee) : CoffeeDecorator(wrappedCoffee) {
    override fun cost() = super.cost() + 0.5
    override fun desc() = super.desc() + " + Milk"
}
class Sugar(wrappedCoffee: Coffee) : CoffeeDecorator(wrappedCoffee) {
    override fun cost() = super.cost() + 0.2
    override fun desc() = super.desc() + " + Sugar"
}

val order = Sugar(Milk(SimpleCoffee()))
println("${order.desc()} = \$${order.cost()}")   // Coffee + Milk + Sugar = $2.7
```

### 🔍 Step-by-step dry run / state trace (`order.cost()` & `ContextWrapper` chain)

Trace how a call enters the outermost wrapper, travels inward to the core, and accumulates results on the way back out:

| Step | Active Layer | Action Taken | Inner Call / Return Value | Accumulated Result |
|---:|---|---|---|---|
| 1 | `Sugar` (outermost) | `order.cost()` invoked → `Sugar.cost()` calls `super.cost()` (`CoffeeDecorator.cost()`), which forwards to `wrappedCoffee.cost()` (`Milk.cost()`) | Waits for `Milk.cost()` | `+ 0.2` pending |
| 2 | `Milk` (middle) | `Milk.cost()` calls `super.cost()` (`CoffeeDecorator.cost()`), which forwards to `wrappedCoffee.cost()` (`SimpleCoffee.cost()`) | Waits for `SimpleCoffee.cost()` | `+ 0.5` pending |
| 3 | `SimpleCoffee` (core) | `SimpleCoffee.cost()` returns base price | Returns `2.0` to `Milk` | `2.0` |
| 4 | Unwind to `Milk` | Adds `0.5` to `2.0` | Returns `2.5` to `Sugar` | `2.5` |
| 5 | Unwind to `Sugar` | Adds `0.2` to `2.5` | Returns `2.7` to caller | **`2.7`** (`"Coffee + Milk + Sugar"`) |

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

### 🔀 Commonly confused with
Decorator (same interface, **adds** behavior) vs **Proxy** (same interface, **controls
access**) vs **Adapter** (**changes** the interface). All three wrap an object — the
*intent* is what differs.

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

### Kotlin shortcut — **class delegation (`by`)** kills the boilerplate

```kotlin
// `wrappedCoffee` is a constructor property so it's usable inside overrides:
class Milk(private val wrappedCoffee: Coffee) : Coffee by wrappedCoffee {   // auto-delegates every method to wrappedCoffee
    override fun cost() = wrappedCoffee.cost() + 0.5                        // override only what changes
    override fun desc() = wrappedCoffee.desc() + " + Milk"
}
```

### 📚 Learn more
- refactoring.guru: <https://refactoring.guru/design-patterns/decorator>
- Kotlin delegation: <https://kotlinlang.org/docs/delegation.html>

> ➡️ **Curiosity Bridge:** Decorator keeps the **exact same interface** so callers can stack layers around a single object. What if you don't have one clean interface to preserve — instead, you have **six messy subsystem classes** (`HttpFetcher`, `DiskCache`, `MemoryCache`, `BitmapDecoder`, `LifecycleListener`, `BitmapPool`) and you want to hide all of them behind **one brand-new, dead-simple call** (`Glide.with(ctx).load(url).into(imageView)`)? That is **Facade**.

---

## Facade

### In one line
Provide **one simple front‑door interface** to a complicated subsystem, hiding its
many moving parts.

### 🌍 Real‑world analogy
> Ordering online. You click **"Buy."** Behind that one button: inventory checks,
> payment processing, fraud detection, warehouse dispatch, email confirmation. The
> "Buy" button is a **facade** over a complex subsystem — you don't touch each part.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Displaying a single remote image safely on Android requires coordinating 6+ subsystems: checking an in-memory LRU cache, checking a disk cache on a background thread, opening an HTTP stream, decoding and downsampling the `Bitmap` to match the `ImageView` dimensions, and registering a lifecycle observer so an in-flight download is cancelled if the `Activity` is destroyed. Writing ~80 lines (illustrative) at every call site guarantees subtle memory leaks and duplicated bugs.
- **The invariant:** **The `Facade` exposes a minimal, high-level entry point tailored to the common playback case (or common caller workflow) and orchestrates the underlying subsystem classes internally, while leaving the subsystem classes decoupled from the facade.**

```kotlin
// fragment
// 🔴 Naive: caller manually branches on OS version or orchestrates multiple subsystem classes
val color = if (Build.VERSION.SDK_INT >= 23) context.getColor(R.color.red)
            else context.resources.getColor(R.color.red)

// 🟢 Facade: one clean front door hides the underlying subsystem/branching
val color = ContextCompat.getColor(context, R.color.red)
```

### UML

```mermaid
classDiagram
    class MediaPlayerFacade {
        +play(file) void
    }
    class AudioDecoder {
        +decode(file) String
    }
    class VideoRenderer {
        +render(stream) String
    }
    class DrmSessionManager {
        +acquireLicense(file) String
    }

    MediaPlayerFacade ..> AudioDecoder
    MediaPlayerFacade ..> VideoRenderer
    MediaPlayerFacade ..> DrmSessionManager
    Client ..> MediaPlayerFacade : one simple call
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **Client** | Your code — it draws **one** arrow. |
| **MediaPlayerFacade** | The front door with one friendly `play(file)` method. |
| **AudioDecoder / VideoRenderer / DrmSessionManager** | The messy 3-subsystem playback pipeline behind it. |

**Count the arrows** — that's the pattern in a picture: the Client has **1**
dependency instead of **3**. If the subsystem grows to 10 classes, the Client still
has 1.

**One sentence:** *one simple method in front, arbitrary complexity behind, and the
caller never learns the subsystem's names.*

### 💻 Kotlin example

```kotlin
// Complex subsystem:
class DrmSessionManager { fun acquireLicense(fileName: String) = "license($fileName)" }
class AudioDecoder      { fun decode(licensedStream: String) = "pcm($licensedStream)" }
class VideoRenderer     { fun render(decodedStream: String) = println("🎬🔊 $decodedStream") }

// Facade hides all three behind one method for the common playback case:
class MediaPlayerFacade {
    private val drm      = DrmSessionManager()
    private val decoder  = AudioDecoder()
    private val renderer = VideoRenderer()

    fun play(file: String) {
        val license = drm.acquireLicense(file)
        val pcm     = decoder.decode(license)
        renderer.render(pcm)
    }
}

MediaPlayerFacade().play("movie.mp4")   // client complexity: one line
```

### 🔍 Step-by-step dry run / state trace (`MediaPlayerFacade().play("movie.mp4")`)

| Step | Actor | Method Invoked | Intermediate Data | Subsystem Classes Known to Caller |
|---:|---|---|---|---|
| 1 | **Caller** | `MediaPlayerFacade().play("movie.mp4")` | `file = "movie.mp4"` | **0** (only knows `MediaPlayerFacade`) |
| 2 | `MediaPlayerFacade` | `drm.acquireLicense("movie.mp4")` | `license = "license(movie.mp4)"` | Hidden from caller |
| 3 | `MediaPlayerFacade` | `decoder.decode("license(movie.mp4)")` | `pcm = "pcm(license(movie.mp4))"` | Hidden from caller |
| 4 | `MediaPlayerFacade` | `renderer.render("pcm(license(movie.mp4))")` | Prints `🎬🔊 pcm(license(movie.mp4))` | Hidden from caller |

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

> ➡️ **Curiosity Bridge:** Adapter, Bridge, Composite, Decorator, and Facade organize *interfaces and relationships*. What if your structural bottleneck is **RAM** — e.g., rendering 50 rows that all show the same `R.drawable.ic_star` icon, or holding 1,000,000 objects that duplicate the exact same heavy bitmap/font data? Instead of duplicating the heavy data, you split and share it with **Flyweight**.

---

## Flyweight

### In one line
**Share** heavy, common data across many objects to save memory, instead of storing
a copy in each object.

### 🌍 Real‑world analogy
> A text editor with 10,000 letter "a"s. You don't store the *font, glyph shape, and
> bitmap* 10,000 times. You store it **once** (the shared "intrinsic" state) and each
> character only remembers its **position** (the unique "extrinsic" state).

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Mobile heap memory is tightly capped. If a 50 KB icon bitmap or texture (`TreeType`) is duplicated inside 10,000 instances, your app allocates `10,000 × 50 KB ≈ 500 MB` and crashes immediately with `OutOfMemoryError`.
- **The invariant:** **Object state is partitioned into immutable *intrinsic* state (stored once inside a cached Flyweight keyed on all intrinsic fields) and per-instance *extrinsic* state (stored outside or passed into methods at call time); callers share the same Flyweight reference concurrently without ever mutating it.**
  - **Intrinsic** = shared, unchanging, stored in the flyweight (the glyph, texture, `Drawable.ConstantState`).
  - **Extrinsic** = unique per use, passed in from outside (position `(x, y)`, bounds, color).

| Approach | Memory for `1,000,000` trees using `1` `50 KB` texture |
|---|---|
| 🔴 **Naive (each `Tree` owns its own `50 KB` texture copy)** | `1,000,000 × 50 KB ≈ 50 GB` → instant `OutOfMemoryError` |
| 🟢 **Flyweight (`TreeFactory` caches `1` shared `TreeType` + `1,000,000` `(x, y)` pairs)** | `1 × 50 KB + 1,000,000 × ~24 bytes ≈ 24 MB` (~2,000× memory reduction) |

### UML

```mermaid
classDiagram
    class TreeType {
        +name String
        +texture String
    }
    class TreeFactory {
        -pool Map~TreeTypeKey_TreeType~
        +get(name, texture) TreeType
    }
    class Tree {
        +x Int
        +y Int
        +type TreeType
    }
    TreeFactory o--> TreeType : caches & reuses
    Tree --> TreeType : shares intrinsic state
    Client ..> TreeFactory : get(name, texture)
    Client ..> Tree : stores extrinsic (x, y)
```

### 🤔 The diagram in plain English
| Box | Who it is |
|-----|-----------|
| **TreeType** | The heavy shared flyweight (`name`, `texture`). **One per tree species, ever.** |
| **TreeFactory** | The cache (`Map<TreeTypeKey, TreeType>`) that guarantees you get the *same* `TreeType` object back. |
| **Tree** | Holds lightweight **extrinsic** state (`x`, `y` coordinates) plus a reference to the shared `TreeType`. |

**The whole trick is the split:** anything *identical* across instances (`name`, `texture`) lives inside
the `TreeType` flyweight; anything *unique* (`x`, `y`) lives outside on each `Tree`. 1,000,000 trees in a forest →
**1 `TreeType` object** and 1,000,000 cheap `(x, y)` pairs.

**One sentence:** *don't store the same heavy data a million times — store it once
and keep only what differs per instance.*

### 💻 Kotlin example

```kotlin
// Heavy, shared, IMMUTABLE object (intrinsic state):
class TreeType(val name: String, val texture: String)   // imagine a big texture
data class TreeTypeKey(val name: String, val texture: String)

// Factory returns shared instances instead of new ones:
object TreeFactory {
    private val pool = mutableMapOf<TreeTypeKey, TreeType>()
    // Key on ALL intrinsic state via a structured key (thread-safe via @Synchronized):
    @Synchronized
    fun get(name: String, texture: String): TreeType =
        pool.getOrPut(TreeTypeKey(name, texture)) { TreeType(name, texture) }   // reuse!
}

// Millions of trees, but only a few TreeType objects in memory:
class Tree(val x: Int, val y: Int, val type: TreeType)   // x,y = extrinsic

val forest = List(1_000_000) {
    Tree(it % 100, it / 100, TreeFactory.get("Oak", "oak.png"))
}
```

### 🔍 Step-by-step dry run / state trace (`TreeFactory.get` across 1,000,000 trees)

| Step | Caller Action | `TreeFactory.pool` Cache State | Allocation Performed? | Returned `TreeType` Reference | Extrinsic State Stored in `Tree` |
|---:|---|---|---|---|---|
| 1 | Iteration `0`: `TreeFactory.get("Oak", "oak.png")` | Miss! `TreeTypeKey("Oak", "oak.png")` not in map | ✅ **Yes** — allocates `TreeType@55a` | `TreeType@55a` | `x = 0, y = 0` |
| 2 | Iteration `1`: `TreeFactory.get("Oak", "oak.png")` | Hit! Found `TreeTypeKey("Oak", "oak.png") -> TreeType@55a` | ❌ **No** — returns cached instance | `TreeType@55a` (identical reference!) | `x = 1, y = 0` |
| 3 | Iteration `999,999`: `TreeFactory.get("Oak", "oak.png")` | Hit! Found `TreeTypeKey("Oak", "oak.png") -> TreeType@55a` | ❌ **No** — returns cached instance | `TreeType@55a` (still only 1 `TreeType` in RAM) | `x = 99, y = 9999` |

### 🔍 How Android really does it — `Drawable.ConstantState` and `Integer.valueOf()`

1. **`Drawable.ConstantState`:** When you inflate 20 `ImageView`s pointing to `@drawable/ic_heart`, Android does **not** decode 20 copies of the bitmap or vector path tree. Instead, all 20 `Drawable` wrappers point to a single shared `ConstantState` (intrinsic state), while each `Drawable` wrapper holds its own `bounds` and `state` (such as pressed/focused) per instance (extrinsic state). Crucially, properties like `tint` and `alpha` (stored on `BitmapDrawable`/`VectorDrawable`'s internal paint/state) live inside that **shared state** until you call `drawable.mutate()` — which clones the state so tinting or fading one icon doesn't tint or fade the other 19!
2. **`Integer.valueOf(5)`:** The JVM caches boxed `Integer` instances from `-128` to `127` inclusive in `IntegerCache.cache[]`, returning the exact same immutable reference whenever autoboxing occurs in that range.

### 🧩 How each Android example maps onto the pattern

| Android API | **Intrinsic** (shared, stored once) | **Extrinsic** (passed in / per‑instance) | Who does the sharing |
|---|---|---|---|
| `Integer.valueOf(5)` | the boxed value −128..127 | which variable points at it | a static cache array |
| `String.intern()` | the character data | where it's referenced | the JVM string pool |
| `Drawable.ConstantState` | bitmap/vector path tree, plus `tint` & `alpha` on internal paint/state (shared until `mutate()`) | per-`Drawable` wrapper `bounds` and `state` (pressed/focused) | `ConstantState` shared by all instances (cloned on `mutate()`) |
| `Typeface` cache | the parsed font | the text being drawn | an internal font cache |
| Resource cache | decoded drawables/strings | which View shows them | `Resources` |

**The test for any row:** find the **immutable data stored once** and the **unique
data passed in per use**. If instead the object is *borrowed, mutated, and returned*,
you're looking at an **Object Pool** — the single most common mislabelling of this
pattern.

### ⚠️ Flyweight vs Object Pool (the #1 confusion)
Flyweight **shares one immutable instance** among many users *at the same time*.
Object Pool **lends a mutable instance** to one user, who returns it for reuse. Most
"Android Flyweight" examples online are actually **Object Pool** (see Ch. 03).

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

> ➡️ **Curiosity Bridge:** What if the target object is too expensive to create upfront (`by lazy`), lives in **another OS process** across the Android Binder driver (`AIDL`), or doesn't even exist as a local class because it's an **HTTP endpoint** (`Retrofit`) — yet you want your Kotlin code to call it like an ordinary local interface method? You put a stand-in in front of it: **Proxy**.

---

## Proxy

### In one line
Provide a **stand‑in / placeholder** for another object to control access to it —
add lazy loading, caching, security, or remote access without changing the real one.

### 🌍 Real‑world analogy
> A **debit card** is a proxy for your bank account. It looks and acts like access to
> your money, but adds checks (PIN, balance limits) and you never touch the physical
> cash. The card controls access to the real thing.

### Why it exists (The Android forcing constraint & problem)
- **The forcing constraint:** Sometimes the real object cannot or should not be called directly: it might cost 50 ms of disk I/O at app startup when the user never opens that tab (**Virtual/Lazy Proxy**), live in a separate Linux process across Android's `Binder` IPC boundary (**Remote Proxy** in AIDL), or exist only as a remote HTTP endpoint described by `@GET` annotations (**Dynamic Proxy** in Retrofit).
- **The invariant:** **The `Proxy` implements the exact same `Subject` interface as the target, intercepting every method call to control *when*, *whether*, or *how* the work reaches the underlying target — transparently to the caller.**

#### Common proxy types
- **Virtual proxy** — delays creating a heavy object until needed (lazy).
- **Protection proxy** — enforces access rights.
- **Remote proxy** — local stand‑in for an object in another process/server.
- **Caching proxy** — stores results to avoid repeat work.

```kotlin
// fragment
// 🔴 Naive: loads a 20 MB image from disk immediately on construction, even if never shown
val eagerImage: Image = RealImage("huge.png") // blocks startup!

// 🟢 Virtual Proxy: zero disk I/O until display() is actually called (or use Kotlin's `by lazy`)
val lazyImage: Image = ProxyImage("huge.png") // instant!
```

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

### 💻 Kotlin example (virtual/lazy proxy)

```kotlin
interface Image { fun display() }

class RealImage(private val file: String) : Image {
    init { println("Loading $file from disk…") }   // expensive!
    override fun display() = println("Showing $file")
}

class ProxyImage(private val file: String) : Image {
    private var realImage: RealImage? = null
    override fun display() {
        if (realImage == null) realImage = RealImage(file)   // load only on first use
        realImage!!.display()
    }
}

val image = ProxyImage("huge.png")   // nothing loaded yet
image.display()                      // now it loads, then displays
image.display()                      // reuses — no reload
```

> ⚠️ This hand‑rolled proxy is **not thread‑safe** — two threads could both see
> `realImage == null` and load twice. Guard with a lock, or just use `by lazy { }` (the
> Kotlin shortcut below), which is thread‑safe by default.

### 🔍 Step-by-step dry run / state trace (`ProxyImage`)

| Step | Caller Action | `ProxyImage.realImage` State | What Happens Inside the Proxy | Output / Side Effect |
|---:|---|---|---|---|
| 1 | `val image = ProxyImage("huge.png")` | `null` | Stores `"huge.png"` string only — **`RealImage` is NOT constructed** | *(nothing printed; 0 disk I/O)* |
| 2 | First `image.display()` | `null` → `RealImage@77b` | Sees `realImage == null` → constructs `RealImage("huge.png")`, then calls `display()` | Prints `Loading huge.png from disk…` then `Showing huge.png` |
| 3 | Second `image.display()` | `RealImage@77b` (cached) | Sees `realImage != null` → skips construction, forwards `display()` directly | Prints `Showing huge.png` (no reload!) |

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

| Step | Caller Action | Proxy Handler (`InvocationHandler`) | What Happens Inside Retrofit's Dynamic Proxy | Output / Side Effect |
|---:|---|---|---|---|
| 1 | `val api = retrofit.create(UserApi::class.java)` | `Proxy.newProxyInstance(...)` | Allocates a lightweight runtime proxy implementing `UserApi` | Returns `UserApi` proxy reference |
| 2 | `api.getUser("42")` | `InvocationHandler.invoke(proxy, method, ["42"])` | Looks up cached `ServiceMethod` for `@GET("users/{id}")`, binds `"42"`, and dispatches `OkHttpCall` | Returns deserialized `UserDto` |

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
| Retrofit (✅) | your `interface UserApi` | an HTTP call | runtime `Proxy` from `Proxy.newProxyInstance` | **remote** — turns a call into a request |
| AIDL / Binder (✅) | `IMyService` | `MyServiceImpl` (other process) | generated `Stub.Proxy` (client side) | **remote** — marshals across processes |
| `ContentResolver` (≈) | CRUD over a `Uri` | another app's `ContentProvider` | `ContentResolver` / `ContentProviderClient` | **remote + protection (≈)** — wraps Binder `IContentProvider` proxy with a higher‑level API |
| `by lazy { }` (✅) | the property's type | the expensive object | the generated `Lazy` delegate | **virtual** — delays creation transparently on property access |
| Dagger `Lazy<T>` (≈) | `T` (via `.get()`) | the graph‑built instance | `Lazy<T>` wrapper | **virtual (≈)** — defers creation until `.get()`, though it exposes `Lazy<T>` rather than implementing `T` directly |
| `ViewStub` (≈) | (a placeholder `View`) | the heavy inflated layout | `ViewStub` itself | **virtual‑ish (≈)** — defers inflation |

**The test for any row:** the proxy exposes the **same interface** as the real thing —
so the caller can't tell them apart — and its job is to **control access** (delay it,
send it elsewhere, check permission), *not* to add features (that's Decorator).

### Proxy vs Decorator vs Facade
- **Proxy** — *same* interface, controls **access** (you don't add new behavior for
  the client; you gate/optimize it).
- **Decorator** — *same* interface, **adds** behavior/features.
- **Facade** — *new, simpler* interface over many classes.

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
3. ≈ **`ContentResolver` / `ContentProviderClient`** — the client‑side wrapper around the Binder `IContentProvider` **proxy** to a
   `ContentProvider` in another app/process (tagged `≈` because `ContentResolver` exposes a higher‑level API rather than implementing `IContentProvider` directly). *(The `ContentProvider` itself is the
   server component, not the proxy.)*
4. ✅ **`by lazy { }`** and ≈ Dagger **`Lazy<T>`** — virtual proxies that defer creating
   a heavy object until first property access / `.get()` (Dagger `Lazy<T>` is tagged `≈` because callers invoke `.get()` rather than calling `T`'s interface directly).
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
10. ≈ **Mockito mocks** — on Android (`mockito-android`) and modern JVM Mockito, Mockito generates dynamic subclass/Byte Buddy proxies at runtime to intercept method calls.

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
