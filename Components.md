# Components

Components are **template blocks** of Datalog code that can be instantiated multiple times and connect with other instantiated components. They provide a way to create a pipeline of stages that feed their results to other stages down the line. A stage appearing multiple times in the pipeline may produce different results each time depending on the inputs provided by other stages.

## Declaration

```
component Simple {
    P1(x, y) -> int(x), string(y).
    P2(z) <- P1(x, _), x > 10, z = x*3.
}
```

A component may **extend** another component. Extending a component has the semantics of simply including its contents in the second component. Currently, components cannot be nested.

```
component Base {
    P3(x) <- Q(x).
}
component Core : Base {
    P4(x) <- P3(x).
}
```

The above snippet is equivalent to the following

```
component Core {
    P3(x) <- Q(x).
    P4(x) <- P3(x).
}
```

## Instantiation

Instantiations of components happen using the `as` keyword. Instantiating a component has the semantics of prefixing every Datalog clause it contains, with the instantiation id.

```
Simple as Step1, Step2

component Dummy {
    P5(42).
}
as Step3
```

In the above snippet, instantiating component `Simple` as `Step1` is semantically equivalent to the following

```
Step1:P1(x, y) -> int(x), string(y).
Step1:P2(z) <- Step1:P1(x, _), x > 10, z = x*3.
```

## Propagation

```
Step1 {*} -> Step2
Step2 {*} -> .
```