# 09 · Java Reference — The Same Patterns in Java

> The rest of this guide is **Kotlin‑first**, because that's the modern Android
> default. But plenty of Android code is still Java, interviews still ask in Java,
> and **seeing the Java version teaches you what Kotlin is doing for you.**
>
> This chapter shows the **10 patterns where Java and Kotlin differ most**, side by
> side. If a pattern isn't here, its Java version is a near‑mechanical translation
> of the Kotlin one.

**In this chapter:**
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

## Singleton in Java

Kotlin gives you `object Foo { }`. Java makes you do it by hand — and there are
**three correct ways**, each with trade‑offs.

### 1. Enum singleton (safest — Effective Java's recommendation)

```java
public enum AnalyticsTracker {
    INSTANCE;

    private final AtomicInteger eventCount = new AtomicInteger();

    public void track(String event) {
        int n = eventCount.incrementAndGet();
        Log.d("Analytics", event + " (" + n + ")");
    }
}

// Usage:
AnalyticsTracker.INSTANCE.track("screen_view");
```

✅ Thread‑safe, lazy‑ish, and **immune to reflection and serialization attacks** —
the only form that can't be broken into creating a second instance.

### 2. Double‑checked locking (when you need a runtime argument, e.g. `Context`)

```java
public final class AppDatabase {
    // `volatile` is REQUIRED — without it another thread can see a
    // partially-constructed object due to instruction reordering.
    private static volatile AppDatabase instance;

    private AppDatabase(Context context) { /* ... */ }

    public static AppDatabase getInstance(Context context) {
        AppDatabase local = instance;              // local read = fewer volatile reads
        if (local == null) {
            synchronized (AppDatabase.class) {
                local = instance;
                if (local == null) {
                    // ALWAYS applicationContext — never an Activity (leak!)
                    instance = local = new AppDatabase(context.getApplicationContext());
                }
            }
        }
        return local;
    }
}
```

### 3. Initialization‑on‑demand holder (lazy, no synchronization cost)

```java
public final class Config {
    private Config() {}

    private static class Holder {           // loaded only on first access
        static final Config INSTANCE = new Config();
    }

    public static Config getInstance() { return Holder.INSTANCE; }
}
```

The JVM guarantees class initialization is thread‑safe, so this is lazy **and**
lock‑free. Use it when there's no constructor argument.

> **Kotlin equivalent:** `object Config` (≈ #3) or `companion object` with
> `@Volatile` + `synchronized` (≈ #2). Kotlin has no direct enum‑singleton idiom,
> but `object` is not reflection‑proof either.

---

## Builder in Java

Java has **no named or default arguments**, which is exactly why the Builder pattern
is so common in the Android SDK — the SDK is Java‑first.

```java
public final class Pizza {
    private final String size;
    private final boolean cheese;
    private final List<String> toppings;

    private Pizza(Builder b) {
        this.size = b.size;
        this.cheese = b.cheese;
        this.toppings = Collections.unmodifiableList(new ArrayList<>(b.toppings)); // defensive copy
    }

    public static final class Builder {
        private final String size;                 // required
        private boolean cheese = true;             // optional w/ default
        private final List<String> toppings = new ArrayList<>();

        public Builder(String size) { this.size = size; }

        public Builder cheese(boolean on)    { this.cheese = on; return this; }
        public Builder addTopping(String t)  { this.toppings.add(t); return this; }

        public Pizza build() { return new Pizza(this); }   // validate here if needed
    }
}

// Usage — reads like named arguments:
Pizza pizza = new Pizza.Builder("L")
        .addTopping("mushroom")
        .cheese(false)
        .build();
```

Note `return this;` on every setter — that's what Kotlin's `apply { }` gives you for
free, and the defensive copy that prevents a reused Builder from mutating a built
Pizza.

> **Why Kotlin often skips this:** `Pizza(size = "L", cheese = false)` with default
> arguments does the same job in one line. But **keep the Builder if Java callers
> use your API** — they can't see Kotlin's named/default args.

---

## Factory Method in Java

```java
interface Button { String render(); }

class TextButton  implements Button { public String render() { return "[ OK ]"; } }
class ImageButton implements Button { public String render() { return "[img]"; } }

abstract class Screen {
    protected abstract Button createButton();      // the factory method

    public void show() {                           // never changes
        System.out.println("Rendering " + createButton().render());
    }
}

class AccessibleScreen extends Screen {
    @Override protected Button createButton() { return new TextButton(); }
}
```

Nearly identical to Kotlin — inheritance‑based creation translates directly.

---

## Observer in Java

Before `LiveData`/`Flow`, this was hand‑written everywhere. Note the **explicit
unsubscribe**, which is where the classic Android leak comes from.

```java
public interface Observer { void onUpdate(int value); }

public class Counter {
    // CopyOnWriteArrayList avoids ConcurrentModificationException when an
    // observer unsubscribes from inside onUpdate().
    private final List<Observer> observers = new CopyOnWriteArrayList<>();
    private int count;

    public void subscribe(Observer o)   { observers.add(o); }
    public void unsubscribe(Observer o) { observers.remove(o); }   // MUST be called!

    public void increment() {
        count++;
        for (Observer o : observers) o.onUpdate(count);
    }
}

// Java 8 lambda (interface has one method):
counter.subscribe(value -> textView.setText(String.valueOf(value)));
```

⚠️ **The leak:** an anonymous inner class / lambda capturing `this` (your Activity)
keeps the Activity alive as long as the `Counter` holds it. Jetpack's `LiveData` and
`repeatOnLifecycle` exist precisely to automate this unsubscribe.

> **Kotlin equivalent:** `LiveData`, `StateFlow`, or `fun interface Observer` +
> lambda (see [Observer](05-behavioral-patterns.md#observer)).

---

## Strategy in Java

```java
public interface SortStrategy {
    List<Integer> sort(List<Integer> input);
}

public class DataProcessor {
    private SortStrategy strategy;

    public DataProcessor(SortStrategy strategy) { this.strategy = strategy; }
    public void setStrategy(SortStrategy s)     { this.strategy = s; }

    public List<Integer> process(List<Integer> data) { return strategy.sort(data); }
}

// Java 8+: a lambda satisfies the single-method interface
DataProcessor p = new DataProcessor(list -> {
    List<Integer> copy = new ArrayList<>(list);
    Collections.sort(copy);
    return copy;
});
```

Pre‑Java‑8 you needed a full class per strategy — which is why old codebases have
`QuickSortStrategy`, `BubbleSortStrategy`, etc. Kotlin collapses this to a
`(List<Int>) -> List<Int>` function type.

---

## Decorator in Java

Java has **no `by` delegation**, so you must forward every method by hand — this is
the boilerplate Kotlin removes.

```java
public interface Coffee {
    double cost();
    String desc();
}

public class SimpleCoffee implements Coffee {
    public double cost() { return 2.0; }
    public String desc() { return "Coffee"; }
}

// Base decorator: forwards EVERY method manually
public abstract class CoffeeDecorator implements Coffee {
    protected final Coffee wrapped;
    protected CoffeeDecorator(Coffee wrapped) { this.wrapped = wrapped; }

    public double cost() { return wrapped.cost(); }   // manual forwarding
    public String desc() { return wrapped.desc(); }   // manual forwarding
}

public class Milk extends CoffeeDecorator {
    public Milk(Coffee c) { super(c); }
    @Override public double cost() { return super.cost() + 0.5; }
    @Override public String desc() { return super.desc() + " + Milk"; }
}

Coffee order = new Milk(new SimpleCoffee());
```

With 20 interface methods you'd write 20 forwarding methods. Kotlin:
`class Milk(private val c: Coffee) : Coffee by c` — done.

> This is why `java.io` (`BufferedInputStream(new FileInputStream(...))`) looks the
> way it does — it's the canonical Java decorator chain.

---

## Adapter in Java

```java
// What our code wants:
public interface JsonSource { String toJson(); }

// Third-party class we can't change:
public class LegacyXmlData {
    private final String xml;
    public LegacyXmlData(String xml) { this.xml = xml; }
    public String asXmlString() { return xml; }
}

// Adapter translates one into the other:
public class XmlToJsonAdapter implements JsonSource {
    private final LegacyXmlData legacy;
    public XmlToJsonAdapter(LegacyXmlData legacy) { this.legacy = legacy; }

    @Override public String toJson() {
        return "{ \"raw\": \"" + legacy.asXmlString() + "\" }";
    }
}
```

Structurally identical to Kotlin — Adapter needs a real class in both languages
(Kotlin extension functions cover only the *stateless* conversion case).

---

## Prototype in Java

Java's `Cloneable` is famously broken; this shows why Kotlin's `copy()` is a relief.

```java
public class Enemy implements Cloneable {
    private int hp;
    private List<String> items;      // mutable reference!

    @Override
    public Enemy clone() {
        try {
            Enemy copy = (Enemy) super.clone();   // SHALLOW: shares `items`
            copy.items = new ArrayList<>(this.items);  // deep-copy manually
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);          // can't happen: we implement Cloneable
        }
    }
}
```

Problems: `Cloneable` is a **marker interface with no `clone()` method**,
`Object.clone()` is `protected`, it **bypasses constructors**, it throws a checked
exception, and it's shallow by default. **Prefer a copy constructor:**

```java
public Enemy(Enemy other) {
    this.hp = other.hp;
    this.items = new ArrayList<>(other.items);
}
```

> **Kotlin equivalent:** `data class Enemy(...)` → `enemy.copy(hp = 500)`. Still
> shallow, but with none of the `Cloneable` footguns.

---

## Command in Java

```java
public interface Command {
    void execute();
    void undo();
}

public class AddTextCommand implements Command {
    private final StringBuilder doc;
    private final String text;

    public AddTextCommand(StringBuilder doc, String text) {
        this.doc = doc; this.text = text;
    }

    @Override public void execute() { doc.append(text); }
    @Override public void undo()    { doc.setLength(doc.length() - text.length()); }
}

public class Invoker {
    private final Deque<Command> history = new ArrayDeque<>();

    public void run(Command c) { c.execute(); history.push(c); }
    public void undoLast()     { if (!history.isEmpty()) history.pop().undo(); }
}
```

`Runnable` is Java's built‑in single‑method Command — which is why
`handler.post(runnable)` and `executor.execute(runnable)` are Command in disguise.

---

## State in Java

Java has no `sealed interface` before Java 17 (and Android support lags), so state is
usually an interface + classes, or an `enum` with abstract methods.

```java
// Enum-with-behavior: a compact Java state machine
public enum PlayerState {
    STOPPED { @Override public PlayerState onPlay() { return PLAYING; } },
    PLAYING { @Override public PlayerState onPlay() { return PAUSED;  } },
    PAUSED  { @Override public PlayerState onPlay() { return PLAYING; } };

    public abstract PlayerState onPlay();
}

public class Player {
    private PlayerState state = PlayerState.STOPPED;
    public void clickPlay() { state = state.onPlay(); }
}
```

> **Kotlin equivalent:** `sealed interface` + exhaustive `when` — the compiler then
> *forces* you to handle every state, which the Java version can't guarantee for
> class‑based states.

---

## Java vs Kotlin at a glance

| Pattern | Java effort | Kotlin shortcut | Lines saved |
|---------|-------------|-----------------|-------------|
| **Singleton** | enum / DCL + `volatile` / holder class | `object Foo` | ~10 |
| **Builder** | full static nested Builder class | named + default args | ~25 |
| **Prototype** | `Cloneable` pitfalls / copy ctor | `data class` + `copy()` | ~15 |
| **Strategy** | interface + classes (or Java‑8 lambda) | function type `(T) -> R` | ~10 |
| **Decorator** | manual forwarding of every method | `: Iface by delegate` | ~1 per method |
| **Observer** | listener list + manual unsubscribe | `StateFlow` / `LiveData` | ~20 |
| **Command** | interface + class per command | lambda `() -> Unit` | ~10 |
| **State** | interface classes / enum w/ methods | `sealed interface` + `when` | ~10 + exhaustiveness |
| **Null Object** | no‑op implementation class | `object NoOp : Iface` or `?.` | ~5 |
| **Adapter / Factory / Composite** | ≈ same in both | — | ~0 |

### The takeaway
**The patterns don't change — only the ceremony does.** Java needs explicit classes
for things Kotlin expresses with a keyword or a function type. So:

- Reading Java SDK source? Expect Builders, listener interfaces, and manual wrappers.
- Writing Kotlin? Use the shortcut — but know it **is** the pattern, so you can name
  it in a design discussion or interview.
- Writing a Kotlin library **consumed from Java**? Keep the Builder and the explicit
  interfaces; Java callers can't use named args, default args, or `by` delegation.

### 📚 Learn more
- Java interop from Kotlin: <https://kotlinlang.org/docs/java-interop.html>
- Calling Kotlin from Java: <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- Kotlin for Java developers (Android): <https://developer.android.com/kotlin/learn>

---

### Navigation

| ← Prev | Home | Next → |
|--------|------|--------|
| [08 · Cheatsheet](08-cheatsheet.md) | [README](README.md) | — |
