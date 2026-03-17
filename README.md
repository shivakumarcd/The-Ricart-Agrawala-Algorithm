# The Ricart–Agrawala Algorithm

> Computer Science Masters academic project

The Ricart–Agrawala algorithm is an algorithm for mutual exclusion on a distributed system. This algorithm is an extension and optimization of Lamport's Distributed Mutual Exclusion Algorithm — [Wikipedia](https://en.wikipedia.org/wiki/Ricart%E2%80%93Agrawala_algorithm).

---

## Repository Quality Review

**Score: 40 / 100**

| Category | Score | Max |
|---|---|---|
| Algorithm correctness | 18 | 20 |
| Code organisation | 8 | 15 |
| Code quality & style | 7 | 25 |
| Documentation | 2 | 15 |
| Testing | 0 | 10 |
| Build tooling | 2 | 10 |
| Robustness & resource management | 3 | 5 |

---

## Architecture

Each of the 10 VMs runs one Java process (`PleaseGodHelpMe.main()`). The process bootstraps a full-mesh TCP network and then runs three kinds of threads simultaneously.

```
RICART–AGRAWALA — per-VM architecture
======================================================================

  Config / Bootstrap  (PleaseGodHelpMe.java)
  ─────────────────────────────────────────────
  1. Read configTry file  →  hostCounts, port, already-started hosts
  2. Client role: Socket(ipHost, port) for each known peer
  3. Server role: ServerSocket(port).accept() until N-1 peers connected
  4. Start threads


  Shared state (in-process, accessed under synchronized methods)
  ───────────────────────────────────────────────────────────────
  HostStatus          RequestList          DeferredRequestList
  ├─ hostId           (pending ACKs        (deferred while in / competing
  ├─ hostClock         to send)             for CS)
  ├─ isCompetingForCS
  ├─ isInCS
  ├─ clockOfRecentCSRequest
  └─ responseCount


  Threads
  ───────────────────────────────────────────────────────────────
  MessageListenerThread × N   (one per peer socket)
    loop: DataInputStream.readUTF()
      → parse Message(type, lamportTs, senderId)
      → HostStatus.incrementAccordingToLamport(ts)
      → REQUEST → add to RequestList or DeferredRequestList
        (decision by: isInCS, clock comparison, sender-id tiebreak)
      → ACK     → socket.setToBeAsked(false), responseCount--

  AckSenderThread × 1
    loop: RequestList.sendAck()
      → write ACK on each pending socket, reset list

  CSCompetingThread × 1
    loop 40 times:
      sleep(random ms)
      HostStatus.prepareForCCS()  — bump clock, record request ts
      broadcast REQUEST to all sockets where isToBeAsked==true
      spin-wait until responseCount == 0       ← busy-wait!
      enter CS  (write "Entering" to configTry, sleep 20 ms, write "Leaving")
      HostStatus.prepareForCSEnd()
      DeferredRequestList.sendAck()


  Cluster view (10 VMs, full mesh TCP)
  ───────────────────────────────────────────────────────────────
  VM1 ─── VM2
   │ ╲   ╱ │
   │  ╲ ╱  │
   │  ╱ ╲  │
   │ ╱   ╲ │
  VM3     VM4  ···  VM10

  Wire format:  "type,lamportTimestamp,senderId,debugInfo"
  e.g.          "request,42,3,Request message sent from hostId=3..."
                "ACK,43,5,ACK message sent from hostId=5..."
```

---

## Strengths

1. **Correct core algorithm.** REQUEST/ACK flow, Lamport-clock update on receive, and the tiebreak (timestamp then sender-id) all match the published Ricart–Agrawala spec. The `configTry` run log confirms correct mutual exclusion with no overlapping critical-section entries.
2. **Lamport clock is thread-safe.** `HostStatus.incrementAccordingToLamport()` is `synchronized`, preventing clock corruption across the N listener threads.
3. **Deferred-request optimisation implemented.** The code correctly withholds ACKs until after leaving the CS and then flushes the deferred list, implementing the Agrawala optimisation.
4. **Clean message framing.** CSV string over `DataOutputStream.writeUTF` / `readUTF` is simple and effective for this scale.
5. **Separation of concerns.** Seven focused classes keep responsibilities distinct (state, messaging, sending, listening, competing).

---

## Weaknesses and Issues

### Critical

| # | Location | Issue |
|---|---|---|
| 1 | `CSCompetingThread.java:108–110` | **Busy-wait spin loop** (`while(responseCount > 0) {}`) burns 100 % of a CPU core while waiting for ACKs. |
| 2 | `MessageListenerThread.java:49,132–135` | **Dead code / null method**: `inString = String(in)` calls a private method that always returns `null`; `inString` is never read. |
| 3 | `PleaseGodHelpMe.java:32,88` | **Hardcoded absolute path** (`/home/004/s/sx/sxd130930/docs/configTry`) makes the code non-portable. |
| 4 | `PleaseGodHelpMe.java:88–94` | **Race condition in discovery**: read → append to a shared file is not atomic; two nodes starting simultaneously can assign the same ID or corrupt the file. |
| 5 | `PleaseGodHelpMe.java:102,111` | **`ServerSocket` never closed** (`ss.close()` is commented out with the author's own `DONT EVER FORGET` warning). This leaks the OS port. |
| 6 | `RequestList.java:9` | **`import org.omg.CORBA.Request`** — CORBA was removed in Java 11 (JEP 320); this import will cause a compile error on any modern JDK. |

### Code Quality

| # | Location | Issue |
|---|---|---|
| 7 | All 9 `.java` files | `//package aosproject;` is commented out, so all classes are in the unnamed package. |
| 8 | `PleaseGodHelpMe.java:143` | `Thread.currentThread().sleep(1000)` is a deprecated pattern; `Thread.sleep(1000)` is the correct static call. |
| 9 | `HostStatus.java:12` | `boolean needToAsk[]` is `public`, has a magic size of 9, and is never written or read anywhere. |
| 10 | `CSCompetingThread.java:18` | `minNoOfMsgsForCS` is initialised to `20` instead of `Integer.MAX_VALUE`, so if the first CS round uses fewer than 20 messages the minimum will never be correctly tracked. |
| 11 | All files | Pervasive commented-out code (`//System.out.println(...)`, entire blocks), TODO stubs from auto-generated code, and debug strings embedded in production messages. |
| 12 | `PleaseGodHelpMe.java` | Class name `PleaseGodHelpMe` and variables like `varUsedToSetCurrentHostId`, `varUsedToPrintLater` are not suitable for production or academic submission. |
| 13 | `worked/` directory | Compiled `.class` files are committed. Build artefacts should be excluded via `.gitignore`. |
| 14 | `aosproject/tryScrapBook.jpage` | IDE scratch file committed to the repository. |
| 15 | `aosproject/configTry` | Actual runtime output (node log) committed alongside source code instead of being excluded or placed in a separate results folder. |

---

## What Would Improve the Score

### Replace the busy-wait with a proper synchronisation primitive (+10 pts)

```java
// BEFORE (CSCompetingThread.java:108)
while (hostStatus.getResponseCount() > 0) { }

// AFTER — use a CountDownLatch or Object.wait/notify
// In HostStatus:
private CountDownLatch responseLatch;

public synchronized void prepareForCCS() {
    isHostCompetingForCS = true;
    ++hostClock;
    clockOfRecentCSRequestMade = hostClock;
    responseLatch = new CountDownLatch(pendingCount);
}

public synchronized void decreaseResponseCount() {
    --responseCount;
    responseLatch.countDown();
}

// In CSCompetingThread:
hostStatus.getResponseLatch().await(); // blocks without burning CPU
```

### Fix the Lamport update to the canonical form (+3 pts)

```java
// BEFORE (HostStatus.java:26–34) — increments both then takes max
public synchronized long incrementAccordingToLamport(long msgClock) {
    long localHostClock = this.hostClock;
    localHostClock++;
    msgClock++;
    this.hostClock = (localHostClock >= msgClock ? localHostClock : msgClock);
    return this.hostClock;
}

// AFTER — standard form: max(local, msg) + 1
public synchronized long incrementAccordingToLamport(long msgClock) {
    this.hostClock = Math.max(this.hostClock, msgClock) + 1;
    return this.hostClock;
}
```

### Add a build system (+5 pts)

Add a `pom.xml` (Maven) or `build.gradle` (Gradle) so the project can be compiled and packaged with a single command and run on any JDK.

### Add a proper config file / CLI arguments (+4 pts)

Replace the hardcoded path and shared-filesystem discovery with a simple `config.properties` passed as a command-line argument:

```
# config.properties
nodeCount=10
port=2030
peers=vm1.example.com,vm2.example.com,...
```

### Add unit tests (+10 pts)

The `HostStatus` and `Message` classes are pure Java and easily testable with JUnit 5:

```java
@Test
void lamportClockTakesMax() {
    HostStatus h = new HostStatus(1, 10);
    long result = h.incrementAccordingToLamport(99);
    assertEquals(100, result); // max(0, 99) + 1
}
```

### Add Javadoc and a proper README (+8 pts)

Document each class, what algorithm invariant it upholds, and how to build and run the project.

---

## Outdated / Inefficient Approaches and Modern Alternatives

| What the code does | Modern alternative |
|---|---|
| One `Thread` per TCP socket (`MessageListenerThread × N`) | Java NIO `Selector` + non-blocking channels, or virtual threads (`Thread.ofVirtual()`, GA since Java 21 LTS) for the same simplicity without OS-thread overhead |
| Shared filesystem file as distributed node-discovery and coordination | Pass an explicit peer list on the command line or in a config file; for real distributed systems use etcd, Consul, or ZooKeeper |
| `DataOutputStream.writeUTF` / CSV string framing | Structured formats: JSON (Jackson), Protocol Buffers, or at minimum length-prefix framing to handle commas in debug strings |
| `System.out.println` for all logging | SLF4J + Logback: log levels (DEBUG/INFO/ERROR), timestamps, thread names, structured output |
| `ArrayList` + `synchronized` methods | `java.util.concurrent.LinkedBlockingQueue` for the request queue (thread-safe, supports `put`/`take` blocking without manual `synchronized` blocks) |
| No build system | Maven or Gradle with a single `mvn package` / `./gradlew jar` producing a runnable JAR |
| No tests | JUnit 5 + Mockito; the algorithm logic in `HostStatus` and the message-routing logic in `MessageListenerThread` can be unit-tested by injecting mock sockets |

---

## How to Build and Run (Current Code)

> **Note:** The code requires a shared NFS filesystem at `/home/004/s/sx/sxd130930/docs/` and JDK ≤ 10 (due to the CORBA import in `RequestList.java`). These steps reflect the original environment.

```bash
# 1. Compile (from the aosproject/ directory)
javac *.java

# 2. Prepare the config file on the shared filesystem
echo "10"   >  /home/004/s/sx/sxd130930/docs/configTry   # total nodes
echo "2030" >> /home/004/s/sx/sxd130930/docs/configTry   # port

# 3. Start one process per VM (start the first VM first, then the others)
java PleaseGodHelpMe
```

The first node to start becomes node 1; each subsequent node reads existing entries from `configTry`, connects to them, then registers itself.
