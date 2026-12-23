# Coffee Shop Ordering System

A Java multithreading demo that simulates customers placing coffee orders in a shared, bounded queue and baristas preparing those orders concurrently.

## How It Works

- `Main` creates a `CoffeeShop` with a queue capacity of 5 orders.
- Seven customer threads attempt to place one order each.
- Two barista threads continuously remove and prepare orders.
- `CoffeeShop` uses synchronized methods and `wait()` / `notifyAll()` to coordinate access:
  - Customers wait while the queue is full.
  - Baristas wait while the queue is empty.
  - Orders are processed in FIFO order by a `LinkedList`.

Interruptions are handled by restoring the thread's interrupted status and printing an error message.

## Project Structure

| File | Purpose |
| --- | --- |
| `src/main/java/Main.java` | Creates the shared coffee shop and starts customer/barista threads |
| `src/main/java/CoffeeShop.java` | Provides the synchronized bounded order queue |
| `src/main/java/Customer.java` | Places a single order as a `Runnable` thread |
| `src/main/java/Barista.java` | Continuously prepares queued orders |
| `pom.xml` | Maven project configuration |

## Requirements

- JDK 23 or newer
- Maven

The compiler level is configured by `pom.xml`:

```xml
<maven.compiler.source>23</maven.compiler.source>
<maven.compiler.target>23</maven.compiler.target>
```

## Build and Run

Compile and run with Maven:

```bash
mvn compile
mvn exec:java -Dexec.mainClass=Main
```

Alternatively, compile and run the Java sources directly:

```bash
javac -d out src/main/java/*.java
java -cp out Main
```

## Sample Output

Output may vary because thread scheduling is nondeterministic:

```text
Order placed: 1
Order placed: 2
Queue is empty.
Order prepared: 1
Order placed: 3
Order prepared: 2
```

The barista threads run indefinitely, so the application continues until it is stopped manually.
