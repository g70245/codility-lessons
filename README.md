# Codility Lessons

Independent algorithm practice solutions in Java and Go.

## Solutions

| Task | Language | Approach |
| --- | --- | --- |
| [StoneWall](StoneWall.go) | Go | Monotonic stack |
| [MaxDoubleSliceSum](MaxDoubleSliceSum.java) | Java | Incremental candidate sums |
| [Peaks](Peaks.java) | Java | Peak detection and block partitioning |
| [Flags](Flags.java) | Java | Peak spacing |
| [CountNonDivisible](CountNonDivisible.java) | Java | Frequency map and divisor pairs |
| [CommonPrimeDivisors](CommonPrimeDivisors.java) | Java | GCD and factor reduction |
| [CountSemiprimes](CountSemiprimes.java) | Java | Sieve and prefix sums |
| [FibFrog](FibFrog.java) | Java | Search over Fibonacci jumps |

## Usage

Each Java file defines a separate `Solution` class. Compile one task at a time with a JDK supporting Java 8 streams. For Go, call `Solution` in `StoneWall.go` from a test in the same package (`solution`).

## StoneWall

```mermaid
flowchart TD
    A{"More heights?"} -->|Yes| B["Read next height"]
    B --> C{"Stack top greater than height?"}
    C -->|Yes| D["Pop and count block"]
    D --> C
    C -->|No| E{"Stack top equal to height?"}
    E -->|Yes| A
    E -->|No or empty| F["Push height"]
    F --> A
    A -->|No| G["Return count plus stack size"]
```

The stack tracks unfinished blocks. Each height is pushed and popped at most once per input position, yielding O(n) time and O(n) worst-case space.
