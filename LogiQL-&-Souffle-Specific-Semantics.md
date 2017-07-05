# LogiQL & Souffle Specific Semantics

Certain features are specific to the targeting language. Datalog programs are always allowed to use such features and if the target language is not appropriate, they are simply ignored.

## LogiQL

### Refmode

The `@constructor` annotation can be parameterized in order to declare a refmode relation. The following **Datalog** snippet

    @Constructor(refmode=true)
    tref[x] = y -> string(x), T(y).
    Bar(x, y) <- Foo(_, x), tref[x] = y.

is equivalent to the following **LogiQL** snippet

    T(y), tref(y:x) -> string(x).
    lang:entity(`T).
    Bar(x, y) <- Foo(_, x), tref(y:x).

## Souffle

### Functional Relations

In general, functional relations impose a constraint on the variable in the value position. However, this constraint cannot be enforced when the target language is **Souffle**. In that setup, functional relations simply act as normal ones. 

### Input/Output Annotations

Input and output relations are supported through appropriate annotations.

    @Input Edge(x, y, w) -> string(x), string(y), string(w).
    @Output Path(x, y, w) -> string(x), string(y), string(w).

### Plan Annotation

Rule plans are supported through the (currently primitive) appropriate annotation.

    @Plan(val = "1:(1,2), 2:(1,2)")
    Planned(x) <- Foo(_, x), Bar(x).