# Souffle Specific Semantics

Certain features are specific to the targeting language. Datalog programs are always allowed to use such features and if the target language is not appropriate, they are simply ignored.

## Souffle

### Functional Relations

In general, functional relations impose a constraint on the variable in the value position. However, this constraint cannot be enforced when the target language is **Souffle**. In that setup, functional relations simply act as normal ones. 

### Input/Output Annotations

Input and output relations are supported through appropriate annotations.

```
@Input Edge(x, y, w) -> string(x), string(y), string(w).
@Output Path(x, y, w) -> string(x), string(y), string(w).
```

### Plan Annotation

Rule plans are supported through the (currently primitive) appropriate annotation.

```
@Plan(val = "1:(1,2), 2:(1,2)")
Planned(x) <- Foo(_, x), Bar(x).
```