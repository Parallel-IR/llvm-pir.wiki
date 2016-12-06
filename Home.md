### Welcome to the Parallel Intermediate Representation (PIR) wiki!

Here, we will document our efforts to extend the IR of an existing compiler framework to natively support parallelism. As a vehicle for proof-of-concepts, an extension of llvm IR will be designed and implemented. However, **two of our main design goals** (more details later) are: 1) neither to get tied down to a specific compiler framework, 2) nor to get tied down to a specific parallel framework.

**This wiki has the following main goals:**
* To document our ideas and design goals for how a minimal IR extension should look like.
* To provide a roadmap to incrementally integrate parallelism into the IR.
* Along with the roadmap, to provide examples of parallel programs in C/C++ and how their PIR counterparts should look like. This is to be done to each parallel feature before it actually gets implemented in PIR.
* To actively provide updates on what features are currently supported as we progress through implementation.