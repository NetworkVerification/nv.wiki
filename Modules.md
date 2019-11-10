Currently this page is a collection of ideas relating to NV modules. We're using it to keep track of ideas, questions, thoughts, examples, etc. that will inform our design.

**Needs**:
1. Modules should be able to represent an SRP, much like the Syntax.network type does now.
2. Given a module that represents an SRP, we should be able to get a solution that can be used later on.
i. For example, `let m = solution RIP`. In SMT terms, this should declare a symbolic map `m` and a requires clause which constraints `m` to be the solution of `RIP`. 
3. Users should be able to declare modules, and reference module fields, e.g. `RIP.merge`
4. We should be able to typecheck modules (and probably also do type inference). We've run into a lot of problems where transformations propagate incorrect types, and being able to spot these automatically would be very helpful. 

**Questions**:
1. Should modules be able to contain a topology, or should they all reference one overarching topology?
i. Pros: Can represent different logical levels of connectivity, non-generic algebras need a topology to be meaningful.
ii. Cons: Modules which use another solution have to map between topologies, makes node and edge types unclear (one type per topology?)
2. Should we include something like OCaml functors? These let us represent routing algebra combinators in the same language as the algebras.
3. How should we handle scoping of module elements?

**Thoughts**:
1. We've talked about generalized assertion functions which take full solutions instead of individual node/attribute pairs. Those would work nicely with this change.
