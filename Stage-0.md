###1. Introduction

The most basic parallelism support is to be investigated at this stage. New IR instructions to express creating/spawning threads and then joining/synchronizing are introduced. 

###2. Goals

* To provide the most basic parallelism support into the IR.
* To showcase the generality of PIR design. This is to be done through providing simple example programs in Cilk and OpenMP and how they translate to PIR.

###3. Instructions

####3.1 _fork_ Instruction

_fork_ is a terminator instruction with two successor blocks:
* A **detached** block for which a new task is to be created and submitted to the runtime system.
* A **continue** block that will be executed by the spawning thread.

The syntax for a _fork_ instruction looks like:

                                       fork label <detached>, label <continue>

**Note:** depending on the convention of the target parallel framework; the spawning thread either executes the first or second block. For example, in Cilk, the spawning thread would execute the second argument block (the _<continue>_ block above) while the the first block would be submitted to the runtime and possibly be executed by another thread. This is the opposite of what OpenMP would do. In an OpenMP's _parallel_ region, the master/spawning thread is assigned thread index 0. This is logically equivalent to executing the _<detached>_ block above which submitting the _<continue>_. block to the runtime. That being said, I think this detail can be taken care of in the lowering pass of the corresponding framework. In other words, we can fix one convention in the IR and then switch _fork_'s children block in the lowering pass if necessary.