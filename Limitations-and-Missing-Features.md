# Libraries

There are various libraries from the previous implementation ([feldspar-language](../../../../Feldspar/feldspar-language) and [feldspar-compiler](../../../../Feldspar/feldspar-compiler)) that would be good to port to RAW-Feldspar. These include:

  * [Repa-style multi-dimensional vectors](../../../../Feldspar/feldspar-language/blob/master/src/Feldspar/Vector.hs)
      - Many utility functions from there could also be added to the current vector library.
  * [Sequential vectors](../../../../Feldspar/feldspar-language/blob/master/src/Feldspar/Seq.hs)
  * [Streams](../../../../Feldspar/feldspar-language/blob/master/src/Feldspar/Stream.hs)
      - But note that a more powerful streaming library is available in [feldspar-synch](../../../../emilaxelsson/feldspar-synch).
  * The [Par monad](../../../../Feldspar/feldspar-language/blob/master/src/Feldspar/Par.hs)
      - It seems likely that it can be implemented just as a library on top of the [concurrency interface](../../blob/master/src/Feldspar/Run/Concurrent.hs).
  * [Bit vectors](../../../../Feldspar/feldspar-language/blob/master/src/Feldspar/BitVector.hs)

# Data parallelism

The previous implementation had some support for generating data parallel code (OpenMP pragmas) from vector computations based on the `Pull` and `Push` types (and data parallelism was indeed one of the main motivations of the vector library). Doing this in RAW-Feldspar would require a way to express parallel loops and use these e.g. when folding a pull vector or writing a push vector to memory.

Ideally one would like such data parallelism to play well together with the task parallelism provided by the concurrency interface, so doing this right requires some thought.

# Memory allocation

RAW-Feldspar currently allocates all memory on the stack. This is a good default that works well provided the required memory fits in the stack. However, it would be good to also be able to allocate on the heap when needed.

  * This can currently be done using foreign calls to `malloc` and `free`, but a more integrated approach would be preferred.

(The previous implementation allocates all memory dynamically on the heap.)

## Memory safety

The previous implementation maintained a pure semantics by silently allocating and copying arrays when needed. RAW-Feldspar puts much of the memory management in the hands of the user (see [Tut4_MemoryManagement.hs](../../blob/master/examples/Tut4_MemoryManagement.hs)), which means that there are more opportunities to write nonsensical programs.

The plan is to regain safety using static analysis based on formal verification. This work is currently carried out [in a fork](../../../../nick8325/raw-feldspar).

# Exported and non-inlined functions

The previous implementation (until the addition of [feldspar-io](../../../../emilaxelsson/feldspar-io)) only supports writing pure functions, and the compiler generates a corresponding C function to be called from other C code. In contrast, RAW-Feldspar only generates a runnable `main` definition. RAW-Feldspar should allow the option of exporting functions to other C code.

It would also be good to support non-inlined local functions. For example, using [fft](../../blob/master/examples/FFT.hs) twice in a program results in two pieces of similar-looking code. It is often preferred to generate a function definition from `fft` and call that twice in the program.
