This site contains my notes on research directions in X10.

* APGAS programming model
  * The async/finish model of concurrency
    * collecting finish
  * Multi-place execution (`at`)
  * Atomic operations (`when`, `atomic`)
  * Clocks -- anonymous and named
    * clocked final
  * Global references, place local handles
* X10 Type System
  * Constrained types
    * Type-checking for even simple constrained types is undecidable.
  * Generic types
  * Place types
* Static analysis, Compilation and run-time
  * Performance model
  * Efficient execution at scale
  * Compilation to CUDA
  * Polyhedral X10
    * MHP for clocked polyhedral programs is undecidable
  * Deadlock-freedom and determinacy (race checking)

* Application frameworks and libraries
  * Distributed Arrays
  * M3R -- main-memory map-reduce
  * ScaleGraph
  * Global Matrix Library
  * Global Load Balancing Library

* Interoperability with Java
* Formal semantics for X10
  * SOS semantics


* [Resilient and Elastic X10](Resilient-X10)
  * Happens Before Invariance
  * Resilient Store
  * Implementation with Sockets
  * Implementation on UFLM