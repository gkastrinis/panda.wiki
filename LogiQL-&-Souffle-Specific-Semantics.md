# LogiQL & Souffle Specific Semantics

Certain features are specific to the targeting language. Datalog programs are always allowed to use such features and if the target language is not appropriate, they are simply ignored.

## LogiQL

### Refmode

The `@constructor` annotation can be parameterized in order to declare a refmode relation. The following Datalog snippet

    @Constructor(refmode=true)
    tref[x] = y -> string(x), T(y).
    Bar(x, y) <- Foo(_, x), tref[x] = y.

is equivalent to the following LogiQL snippet

    T(y), tref(y:x) -> string(x).
    lang:entity(`T).
    Bar(x, y) <- Foo(_, x), tref(y:x).

## Souffle

### Functional Relations

In general, functional relations impose a constraint on the variable in the value position. Given the following example

    AnimalPopulation[species, region] = population

a single pair of (`species`, `region`) should only have a single `population` value. But, such constraints cannot be enforced when the target language is Souffle. In that setup, `AnimalPopulation` is a normal relation 

### Plan Annotation
### Input/Output Annotations