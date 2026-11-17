# 09 · Java Reference — The Same Patterns in Java

> **Even if your app codebase is 100% Kotlin, you still read and interact with Java design patterns every single day — because the foundational Android SDK (`View`, `Activity`, `RecyclerView`, `AlertDialog`, `Handler`, and `java.io.InputStream`) is written in Java.**
> Whenever you Ctrl+Click into an Android framework class, maintain a brownfield module, design a Kotlin library consumed by Java callers, or sit in a whiteboard interview, you are looking at explicit Java pattern ceremony. Seeing the exact same 10 patterns in Java reveals *why* the Android SDK looks the way it does and what the Kotlin compiler writes behind the scenes for you.

**In this chapter:**
[Java-to-Kotlin Jargon Translator](#plain-english-java-to-kotlin-jargon-translator) ·
[Singleton](#singleton-in-java) ·
[Builder](#builder-in-java) ·
[Factory Method](#factory-method-in-java) ·
[Observer](#observer-in-java) ·
[Strategy](#strategy-in-java) ·
[Decorator](#decorator-in-java) ·
[Adapter](#adapter-in-java) ·
[Prototype](#prototype-in-java) ·
[Command](#command-in-java) ·
[State](#state-in-java) ·
[Java vs Kotlin table](#java-vs-kotlin-at-a-glance)

---

## Plain-English Java-to-Kotlin Jargon Translator

When reading Android SDK source code or legacy Java modules, you will encounter these seven Java-specific terms constantly:

| Java Term | Plain-English Meaning | Kotlin Equivalent / How It Translates |
|---|---|---|
| **`volatile`** | A field modifier telling the CPU and JVM: *"Establish a happens-before memory barrier: every constructor write initializing the object must complete **before** its reference is published to `volatile`, and readers always see the latest value."* | **`@Volatile`** annotation on a property (`@Volatile private var instance: AppDatabase? = null`). |
| **`synchronized`** | A mutual-exclusion lock ensuring only one thread at a time can enter a block or method guarding shared state. | **`synchronized(lock) { ... }`** inline function or `@Synchronized` method annotation (or coroutines `Mutex`). |
| **Checked exception** | An exception (`IOException`, `CloneNotSupportedException`) that the Java compiler forces callers to either `catch` or declare with `throws` in the method signature. | Kotlin has **no checked exceptions**; use `@Throws(IOException::class)` on Kotlin functions only when Java callers need to `catch` them. |
| **Raw type** | Using a generic class without its type parameter (`List` instead of `List<String>`), sacrificing compile-time type safety for Java 1.4 backward compatibility. | Forbidden in Kotlin — you must specify `List<Any?>` or star-projection `List<*>`. |
| **SAM / Functional interface** | An interface with a **Single Abstract Method** (`Runnable`, `View.OnClickListener`, `Callable<T>`) that Java 8+ and Kotlin can instantiate using a concise lambda `{ ... }`. | Java SAM interfaces convert to lambdas automatically in Kotlin; for Kotlin-defined interfaces, declare **`fun interface`**. |
| **Defensive copy** | Cloning a mutable collection passed into or out of a constructor (`new ArrayList<>(input)`) so the caller cannot mutate your internal list after construction. | In Kotlin, `toList()` creates a defensive read-only copy; Java requires `List.copyOf(input)` or `Collections.unmodifiableList(new ArrayList<>(input))`. |
| **Marker interface** | An empty interface with zero methods (`Serializable`, `Cloneable`, `RandomAccess`) used solely as a runtime `instanceof` tag for the JVM. | Same concept when interoperating with the JVM, though modern Kotlin prefers annotations (`@Serializable`) or `sealed` hierarchies. |

> 🧠 **Reframe:** When you read Java SDK classes like `AlertDialog.Builder` or `BufferedInputStream`, you are looking at the **manual source-code expansion** of features Kotlin baked into its compiler (`named arguments`, `by` delegation, `data class.copy()`, and `object`).

---

## Singleton in Java

Kotlin gives you `object Analytics { }` in one line. In Java, writing a thread-safe [Singleton](03-creational-patterns.md#singleton) by hand requires understanding how the JVM initializes classes and how CPU instruction reordering affects multi-threaded memory visibility. There are **three correct ways** in Java, each with distinct trade-offs.

### 1. Enum singleton (safest when no runtime parameters are needed)

```java
public enum AnalyticsTracker {
    INSTANCE;

    private final AtomicInteger eventCount = new AtomicInteger();

    public void track(String eventName) {
        int currentCount = eventCount.incrementAndGet();
        Log.d("Analytics", eventName + " (#" + currentCount + ")");
    }
}

// Usage:
AnalyticsTracker.INSTANCE.track("screen_view");
```

✅ **Why Joshua Bloch (*Effective Java* Item 3) recommends it:** Guaranteed thread-safe by JVM enum initialization, and it is the **only** singleton form that is immune to both **reflection attacks** (`Constructor.newInstance()` throws `IllegalArgumentException` on enums) and **serialization duplication**.

### 2. Double‑checked locking (when initialization requires a runtime parameter like `Context`)

```java
public final class AppDatabase {
    // `volatile` is REQUIRED — establishes a happens-before memory barrier so
    // no thread ever observes a non-null reference to a half-constructed object.
    private static volatile AppDatabase instance;

    private AppDatabase(Context appContext) { /* initialize SQLite tables */ }

    public static AppDatabase getInstance(Context context) {
        AppDatabase localRef = instance;           // single volatile read on the fast path
        if (localRef == null) {
            synchronized (AppDatabase.class) {
                localRef = instance;
                if (localRef == null) {
                    // ALWAYS extract applicationContext — holding an Activity leaks the screen!
                    instance = localRef = new AppDatabase(context.getApplicationContext());
                }
            }
        }
        return localRef;
    }
}
```

> 💡 **Why copy `instance` into `AppDatabase localRef`?** Reading a `volatile` field forces a CPU memory-barrier read every time. Caching `instance` in a local stack variable `localRef` reduces the fast path (when the singleton is already initialized) from two volatile reads (`if (instance != null) return instance;`) down to **one**.

### 🔍 Step-by-Step Thread Race Trace: Why Naive Singleton Fails and Why `volatile` Is Mandatory

Why can't you just write `if (instance == null) instance = new AppDatabase(ctx);` or omit `volatile` from `AppDatabase` above? Because two things go wrong across threads:
1. **Race condition (without `synchronized`):** Thread A and Thread B both read `instance == null` at the same microsecond and construct **two separate databases**.
2. **Half-constructed object visibility (with `synchronized`, but WITHOUT `volatile`):** Even inside a `synchronized` block, `instance = localRef = new AppDatabase(ctx)` is **not atomic** at the CPU/JIT level — it compiles into three steps:
   - `Step A`: Allocate raw memory for `AppDatabase` at heap address `@5f0`.
   - `Step B`: Run `AppDatabase` constructor to initialize fields (`sqliteOpenHelper = ...`).
   - `Step C`: Write address `@5f0` into the static `instance` field.
   Without `volatile`, the JIT compiler and CPU are legally allowed to **reorder `Step C` before `Step B`**!

| Time | Thread A (Initializer) | Thread B (Concurrent Reader) | Value of `instance` | What Goes Wrong Without `volatile` |
|---:|---|---|---|---|
| `T1` | Enters `getInstance()`, reads `localRef = instance` (`null`), acquires `synchronized` lock | — | `null` | Thread A is inside the lock constructing the singleton. |
| `T2` | Allocates `@5f0` (**Step A**) and **reorders Step C before Step B**: writes `@5f0` to `instance` *before* constructor finishes! | — | **`@5f0` (fields still `null`!)** | Memory pointer is published before internal fields are initialized. |
| `T3` | *(Still running `AppDatabase` constructor on `@5f0`...)* | Calls `getInstance()`, reads `localRef = instance` and checks outer `if (localRef == null)` **outside the lock** → sees `@5f0 != null`! | `@5f0` (half-built) | **💥 Crash!** Thread B returns `localRef` (`@5f0`) immediately and calls `db.query()`, crashing with `NullPointerException` on an uninitialized internal field. |
| `T4` | **🟢 Fix with `volatile`:** Hardware write barrier forbids reordering Step C before Step B. | Sees `localRef == null` until Step B is 100% complete, then blocks on `synchronized` or reads fully constructed `@5f0`. | `@5f0` (fully built) | Safe publication guaranteed by the Java Memory Model (JMM happens-before edge). |

### 3. Initialization‑on‑demand holder idiom (lazy + zero lock overhead when no args are needed)

```java
public final class AppConfig {
    private AppConfig() {}

    private static final class Holder {            // NOT initialized until getInstance() is called!
        static final AppConfig INSTANCE = new AppConfig();
    }

    public static AppConfig getInstance() {
        return Holder.INSTANCE;
    }
}
```

Because the JVM defers **initializing** the inner `Holder` class until `getInstance()` is called (`Holder.INSTANCE`), you get lazy initialization **and** lock-free reads after the first call.

> **Kotlin equivalent:** `object AppConfig` compiles to the static initializer pattern; for parameterized singletons like `Room.databaseBuilder(context)`, prefer Hilt `@Singleton` or a `companion object` with `@Volatile` + `synchronized`.

---

## Builder in Java

Java has **no named arguments and no default parameter values**. Without [Builder](03-creational-patterns.md#builder), with 6 optional parameters, covering every combination via overloaded constructors would require $2^6 = 64$ signatures (or a 7-constructor telescoping chain where callers pass meaningless `null`/`false` placeholders), or mutating setters that leave the object in an inconsistent half-built state. That forcing constraint is why `AlertDialog.Builder`, `NotificationCompat.Builder`, and `OkHttpClient.Builder` are everywhere in the Android SDK.

```java
public final class PizzaOrder {
    private final String size;
    private final boolean extraCheese;
    private final List<String> toppings;

    private PizzaOrder(Builder builder) {
        this.size = builder.size;
        this.extraCheese = builder.extraCheese;
        // Defensive copy + unmodifiable wrapper: mutating the Builder later cannot mutate this PizzaOrder!
        this.toppings = Collections.unmodifiableList(new ArrayList<>(builder.toppings));
    }

    public static final class Builder {
        private final String size;                 // required parameter in Builder constructor
        private boolean extraCheese = true;        // optional parameter with sensible default
        private final List<String> toppings = new ArrayList<>();

        public Builder(String size) {
            this.size = Objects.requireNonNull(size, "size must not be null");
        }

        public Builder extraCheese(boolean enabled) {
            this.extraCheese = enabled;
            return this;                           // returns `this` for fluent chaining
        }

        public Builder addTopping(String topping) {
            this.toppings.add(Objects.requireNonNull(topping));
            return this;
        }

        public PizzaOrder build() {
            return new PizzaOrder(this);           // validate cross-field invariants here
        }
    }
}

// Usage — reads like named arguments in Java:
PizzaOrder dinnerOrder = new PizzaOrder.Builder("Large")
        .addTopping("mushroom")
        .extraCheese(false)
        .build();
```

> **Why Kotlin often skips this:** `PizzaOrder(size = "Large", extraCheese = false, toppings = listOf("mushroom"))` with default arguments achieves the exact same readability and immutability in 4 lines. *(Note: in Kotlin, if a `data class` takes a collection like `val toppings: List<String>`, calling `toppings.toList()` creates a defensive copy if callers might pass a `MutableList`.)*
> **Interop tip:** If you write a Kotlin class that **Java callers** also construct, either annotate your constructor with `@JvmOverloads` (for simple defaults) or keep an explicit `Builder` / `@JvmStatic` factory — Java code cannot use Kotlin's `name = value` syntax.

---

## Factory Method in Java

[Factory Method](03-creational-patterns.md#factory-method) lets a base class define a workflow (`show()`) while deferring *which concrete object gets instantiated* to subclasses (`createButton()`). In Android, `RecyclerView.Adapter.onCreateViewHolder()` and `FragmentFactory.instantiate()` follow this exact structure.

```java
public interface DialogButton {
    String render();
}

public final class TextDialogButton implements DialogButton {
    @Override public String render() { return "[ Confirm ]"; }
}

public final class IconDialogButton implements DialogButton {
    @Override public String render() { return "[ ✔️ ]"; }
}

public abstract class BaseDialogScreen {
    // The Factory Method: subclasses decide which concrete product to instantiate
    protected abstract DialogButton createPrimaryButton();

    public final void renderScreen() {
        DialogButton actionButton = createPrimaryButton();
        System.out.println("Rendering dialog with: " + actionButton.render());
    }
}

public final class AccessibleDialogScreen extends BaseDialogScreen {
    @Override
    protected DialogButton createPrimaryButton() {
        return new TextDialogButton();
    }
}
```

> **Kotlin equivalent:** Identical when using subclassing, or simplified by passing a factory lambda `val createButton: () -> DialogButton` into `BaseDialogScreen`'s constructor ([Composition over Inheritance](01-oop-concepts.md#composition-over-inheritance)).

---

## Observer in Java

Before `LiveData` and Kotlin `StateFlow`, every Android data source wrote the [Observer pattern](05-behavioral-patterns.md#observer) by hand (`addOnScrollListener`, `Context.registerReceiver(...)`, `addTextChangedListener`). Pay close attention to **thread safety during iteration** and the **mandatory `unsubscribe()` call**.

```java
@FunctionalInterface
public interface StockPriceObserver {
    void onPriceChanged(int priceCents);
}

public final class StockTicker {
    // CopyOnWriteArrayList prevents ConcurrentModificationException if an observer
    // calls unsubscribe() from inside its own onPriceChanged() callback!
    private final List<StockPriceObserver> observers = new CopyOnWriteArrayList<>();
    private int latestPriceCents;

    public void subscribe(StockPriceObserver observer) {
        observers.add(Objects.requireNonNull(observer));
    }

    public void unsubscribe(StockPriceObserver observer) {
        observers.remove(observer);                // MUST be called in onStop() / onDestroy()!
    }

    public void updatePrice(int newPriceCents) {
        this.latestPriceCents = newPriceCents;
        for (StockPriceObserver observer : observers) {
            observer.onPriceChanged(newPriceCents);
        }
    }
}

// Java 8+ SAM lambda subscription:
StockPriceObserver priceListener = priceCents -> priceView.setText(priceCents + "¢");
ticker.subscribe(priceListener);
// Later in Activity.onStop():
ticker.unsubscribe(priceListener);
```

> ⚠️ **The classic Android memory leak:** An anonymous inner class or lambda `priceCents -> priceView.setText(...)` implicitly captures `this` (the enclosing `Activity`). If you pass an inline lambda to `subscribe(...)` without saving it in a field to pass to `unsubscribe(...)` in `onStop()`, the `StockTicker` holds your destroyed `Activity` in memory forever. Jetpack's `LiveData` and `Lifecycle.repeatOnLifecycle` were created specifically to automate this unsubscription.

---

## Strategy in Java

[Strategy](05-behavioral-patterns.md#strategy) defines a family of interchangeable algorithms behind a common interface so the caller can swap behavior at runtime (like `RecyclerView.LayoutManager` or `TimeInterpolator`).

```java
@FunctionalInterface
public interface CompressionStrategy {
    byte[] compress(byte[] rawPayload);
}

public final class BackupUploader {
    private CompressionStrategy strategy;

    public BackupUploader(CompressionStrategy initialStrategy) {
        this.strategy = Objects.requireNonNull(initialStrategy);
    }

    public void setStrategy(CompressionStrategy updatedStrategy) {
        this.strategy = Objects.requireNonNull(updatedStrategy);
    }

    public byte[] preparePayload(byte[] rawData) {
        return strategy.compress(rawData);
    }
}

// Pre-Java 8 required a separate named class per strategy (GzipStrategy, ZipStrategy).
// In Java 8+, any interface with a single abstract method (SAM) can be implemented with a
// lambda or method reference; @FunctionalInterface is an optional compiler check that
// prevents someone from accidentally adding a second abstract method later:
BackupUploader uploader = new BackupUploader(rawBytes -> GzipCodec.encode(rawBytes));
```

> **Kotlin equivalent:** A function parameter `val compress: (ByteArray) -> ByteArray` or a `fun interface CompressionStrategy` when a named domain type aids readability.

---

## Decorator in Java

Java has **no class delegation (`by`) keyword**, so writing a [Decorator](04-structural-patterns.md#decorator) in Java requires creating an abstract wrapper class that manually forwards every single interface method to the wrapped instance.

```java
public interface CoffeeOrder {
    int costCents();
    String description();
}

public final class Espresso implements CoffeeOrder {
    @Override public int costCents()   { return 250; }
    @Override public String description() { return "Espresso"; }
}

// Base decorator: must manually forward EVERY method of CoffeeOrder
public abstract class CoffeeDecorator implements CoffeeOrder {
    protected final CoffeeOrder wrappedOrder;

    protected CoffeeDecorator(CoffeeOrder wrappedOrder) {
        this.wrappedOrder = Objects.requireNonNull(wrappedOrder);
    }

    @Override public int costCents()      { return wrappedOrder.costCents(); }
    @Override public String description() { return wrappedOrder.description(); }
}

public final class OatMilkDecorator extends CoffeeDecorator {
    public OatMilkDecorator(CoffeeOrder wrappedOrder) { super(wrappedOrder); }

    @Override public int costCents()      { return super.costCents() + 75; }
    @Override public String description() { return super.description() + " + Oat Milk"; }
}

CoffeeOrder morningCoffee = new OatMilkDecorator(new Espresso());
```

Now consider Android's `Context`, which is an **abstract class** with **100+ methods**: in the Android SDK, `ContextWrapper` had to manually write 100+ forwarding methods (`mBase.getResources()`, `mBase.startActivity()`, etc.) so subclasses like `Activity` can override just one or two. Because Kotlin's `by` delegation works on **interfaces** (such as `Window.Callback` or your own `Repository` interface) rather than abstract classes, designing extensible contracts as interfaces lets Kotlin (`class OatMilkDecorator(private val wrapped: CoffeeOrder) : CoffeeOrder by wrapped`) delete that wrapper boilerplate completely.

---

## Adapter in Java

[Adapter](04-structural-patterns.md#adapter) wraps an existing class with an incompatible interface (`LegacyXmlTelemetry`) so it satisfies the target interface your client code expects (`JsonTelemetrySource`).

```java
// Target interface our modern analytics pipeline expects:
public interface JsonTelemetrySource {
    String readJsonPayload();
}

// Adaptee: third-party or legacy SDK class we cannot modify:
public final class LegacyXmlTelemetry {
    private final String rawXml;
    public LegacyXmlTelemetry(String rawXml) { this.rawXml = rawXml; }
    public String exportXml() { return rawXml; }
}

// Adapter: bridges LegacyXmlTelemetry -> JsonTelemetrySource
public final class XmlToJsonTelemetryAdapter implements JsonTelemetrySource {
    private final LegacyXmlTelemetry legacySource;

    public XmlToJsonTelemetryAdapter(LegacyXmlTelemetry legacySource) {
        this.legacySource = Objects.requireNonNull(legacySource);
    }

    @Override
    public String readJsonPayload() {
        // Illustrative escaping; use org.json.JSONObject.quote(xml) in production
        return "{ \"legacyXml\": " + org.json.JSONObject.quote(legacySource.exportXml()) + " }";
    }
}
```

> **Kotlin equivalent:** Structurally identical when stateful or implementing an interface (`class XmlToJsonTelemetryAdapter(private val legacySource: LegacyXmlTelemetry) : JsonTelemetrySource`), or a 1-line extension function `fun LegacyXmlTelemetry.toJsonPayload(): String` when only a stateless conversion is needed.

---

## Prototype in Java

Java's built-in `Cloneable` mechanism for the [Prototype pattern](03-creational-patterns.md#prototype) is a notorious design mistake from Java 1.0 — seeing its flaws explains why Effective Java (Item 13) tells Java developers to avoid `Cloneable` and why Kotlin replaced it with `data class.copy()`.

```java
// 🔴 Legacy Java Cloneable — brittle and error-prone:
public final class EnemyPrototype implements Cloneable {
    private int hitPoints;
    private List<String> inventory;                // mutable reference!

    public EnemyPrototype(int hitPoints, List<String> inventory) {
        this.hitPoints = hitPoints;
        this.inventory = new ArrayList<>(inventory);
    }

    @Override
    public EnemyPrototype clone() {
        try {
            EnemyPrototype cloned = (EnemyPrototype) super.clone(); // shallow field-by-field copy
            cloned.inventory = new ArrayList<>(this.inventory);     // MUST deep-copy mutable fields manually!
            return cloned;
        } catch (CloneNotSupportedException impossible) {
            throw new AssertionError(impossible);
        }
    }

    // 🟢 Idiomatic Java alternative: an explicit Copy Constructor (or static copyOf factory)
    public EnemyPrototype(EnemyPrototype source) {
        this.hitPoints = source.hitPoints;
        this.inventory = new ArrayList<>(source.inventory);
    }
}
```

**Why `Cloneable` is broken in Java:**
1. `Cloneable` is an empty **marker interface** — it doesn't even declare a `clone()` method!
2. `Object.clone()` is `protected` and returns `Object`, forcing an unchecked cast and a `try/catch (CloneNotSupportedException)` block.
3. `super.clone()` allocates memory **without calling any constructor**, breaking `final` field invariants if you need deep copies.

> **Kotlin equivalent:** `data class Enemy(val hitPoints: Int, val inventory: List<String>)` with `enemy.copy(hitPoints = 200)` — uses normal constructors, preserves immutability, and requires zero casts or checked exceptions.

---

## Command in Java

[Command](05-behavioral-patterns.md#command) packages an action and its receiver parameters into a standalone object that can be queued, logged, serialized, or undone (like Android's `Handler.post(Runnable)` or `WorkManager` jobs).

```java
public interface EditorCommand {
    void execute();
    void undo();
}

public final class AppendTextCommand implements EditorCommand {
    private final StringBuilder documentBuffer;
    private final String insertedText;

    public AppendTextCommand(StringBuilder documentBuffer, String insertedText) {
        this.documentBuffer = Objects.requireNonNull(documentBuffer);
        this.insertedText = Objects.requireNonNull(insertedText);
    }

    @Override
    public void execute() {
        documentBuffer.append(insertedText);
    }

    @Override
    public void undo() {
        int startIndex = documentBuffer.length() - insertedText.length();
        documentBuffer.delete(startIndex, documentBuffer.length());
    }
}

public final class CommandHistoryInvoker {
    private final Deque<EditorCommand> undoStack = new ArrayDeque<>();

    public void runCommand(EditorCommand command) {
        command.execute();
        undoStack.push(command);
    }

    public void undoLast() {
        if (!undoStack.isEmpty()) {
            undoStack.pop().undo();
        }
    }
}
```

> **Kotlin equivalent:** For one-way commands (`execute()` only), pass a `() -> Unit` lambda or `Runnable`. When you need paired `execute()` + `undo()` or serializable MVI intents, use an interface or `sealed interface EditorCommand`.

---

## State in Java

Before Java 17 introduced `sealed interface` (and on older Android minSdk targets), Java modeled the [State pattern](05-behavioral-patterns.md#state) using either an interface hierarchy or an **`enum` with constant-specific method implementations** (**Effective Java Item 34 (*Use enums instead of int constants — constant-specific method implementations*)**):

```java
// Enum-with-behavior: immutable, thread-safe enum constants for a Java state machine
public enum PlaybackState {
    STOPPED {
        @Override public PlaybackState onPlayPressed() { return PLAYING; }
        @Override public PlaybackState onStopPressed() { return STOPPED; }
    },
    PLAYING {
        @Override public PlaybackState onPlayPressed() { return PAUSED;  }
        @Override public PlaybackState onStopPressed() { return STOPPED; }
    },
    PAUSED {
        @Override public PlaybackState onPlayPressed() { return PLAYING; }
        @Override public PlaybackState onStopPressed() { return STOPPED; }
    };

    public abstract PlaybackState onPlayPressed();
    public abstract PlaybackState onStopPressed();
}

public final class AudioPlayerController {
    private PlaybackState currentState = PlaybackState.STOPPED;

    public void pressPlayOrPause() { currentState = currentState.onPlayPressed(); }
    public void pressStop()        { currentState = currentState.onStopPressed(); }
    public PlaybackState getState() { return currentState; }
}
```

> **Thread-safety note:** While the `PlaybackState` enum constants themselves are immutable and thread-safe, `AudioPlayerController.currentState` would still need `synchronized` or `AtomicReference<PlaybackState>` if mutated across multiple threads.
> **Why Java `enum` State has a limit:** Every `enum` constant is a **singleton**, so `PLAYING` cannot hold per-instance data like `val currentTrackUrl: String` or `val bufferedPercent: Int`. In Kotlin, a **`sealed interface PlaybackState`** lets `data object Stopped` be a singleton while `data class Playing(val trackUrl: String)` carries state-specific data — with full compiler-checked `when` exhaustiveness.

---

## Java vs Kotlin at a glance

| Pattern | Java Implementation Ceremony | Kotlin Idiomatic Replacement | Boilerplate Removed |
|---------|------------------------------|------------------------------|---------------------|
| **[Singleton](03-creational-patterns.md#singleton)** | `enum INSTANCE` / DCL + `volatile` + `synchronized` / holder class | `object Analytics` | ~15 lines |
| **[Builder](03-creational-patterns.md#builder)** | Static nested `Builder` class + fluent setters + defensive copies | Primary constructor with named + default arguments (or `@DslMarker` DSL) | ~30 lines |
| **[Prototype](03-creational-patterns.md#prototype)** | Copy constructor (or broken `Cloneable` + checked exception) | `data class` + `.copy()` | ~15 lines |
| **[Strategy](05-behavioral-patterns.md#strategy)** | `@FunctionalInterface` + implementing classes or Java 8 lambda | Function type `(T) -> R` or `fun interface` | ~10 lines |
| **[Decorator](04-structural-patterns.md#decorator)** | Abstract wrapper class forwarding every interface method by hand | Class delegation `: Interface by delegate` | ~2 lines *per method* |
| **[Observer](05-behavioral-patterns.md#observer)** | `CopyOnWriteArrayList<Listener>` + manual `unsubscribe()` | `StateFlow` / `Flow` + lifecycle-aware collection | ~25 lines + leak safety |
| **[Command](05-behavioral-patterns.md#command)** | `Command` interface + concrete class per action | Lambda `() -> Unit` or `sealed interface` intent | ~10 lines |
| **[State](05-behavioral-patterns.md#state)** | State interface + classes (or `enum` without per-state data) | `sealed interface` + `data class` + exhaustive `when` | ~15 lines + exhaustiveness |
| **[Null Object](05-behavioral-patterns.md#null-object)** | Concrete no-op implementation class | `object NoOp : Interface` or null-safe `?.` / `?:` Elvis operator | ~10 lines |
| **[Adapter](04-structural-patterns.md#adapter) / [Factory](03-creational-patterns.md#factory-method) / [Composite](04-structural-patterns.md#composite)** | Structural wrapper / inheritance hook / recursive tree | Same class structure (or stateless `fun Adaptee.toTarget()` extension) | ~0–5 lines |

### The takeaway
**The underlying design patterns never change — only the surface ceremony changes.** Java requires explicit structural scaffolding for mechanisms Kotlin expresses with a single keyword or function type:

- **Reading Android SDK source (`View.java`, `Activity.java`, `RecyclerView.java`)?** Expect static `Builder` classes, `On*Listener` interfaces, `ContextWrapper` manual forwarding, and bitmask flags.
- **Writing modern Kotlin app code?** Reach for the lightweight Kotlin idiom (`object`, `by`, `data class.copy()`, `sealed interface`, `(T) -> R`), while knowing which GoF pattern it embodies so you can communicate clearly in design reviews and interviews.
- **Publishing a Kotlin library or SDK consumed by Java callers?** Add `@JvmStatic`, `@JvmOverloads`, `@Throws`, or an explicit `Builder` so Java consumers get an ergonomic API too.

### 📚 Learn more
- Calling Java from Kotlin: <https://kotlinlang.org/docs/java-interop.html>
- Calling Kotlin from Java (`@JvmStatic`, `@JvmOverloads`, `@Throws`): <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- Kotlin for Java developers (Android official guide): <https://developer.android.com/kotlin/learn>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [08 · Cheatsheet](08-cheatsheet.md) | [README](README.md) | — |
