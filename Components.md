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

Instantiations of components happen using the `as` keyword. 

```
Simple as Step1, Step2

component Dummy {
    P5(42).
}
as Step3
```

Instantiating a component has the semantics of prefixing every Datalog clause it contains, with the instantiation id. In the above snippet, instantiating component `Simple` as `Step1` is semantically equivalent to the following

```
Step1:P1(x, y) -> int(x), string(y).
Step1:P2(z) <- Step1:P1(x, _), x > 10, z = x*3.
```

## Propagations

Instantiated components can propagate their results to components further down the pipeline (for more see below in *External Relations*). The keyword `*` may be used in order to propagate every relation in the component. Propagations use the following syntax

```
Step1 {*} -> Step2
Step2 {P2} -> Step3
```

In addition to propagating to instantiated components, relations may be propagated to global space. The keyword `.` is used for such purpose. The semantics is that the component id prefix is dropped from the propagated relations.

```
Step1 {P1} -> .
Step2 {*} -> .
```

The above snippet is equivalent to the following

```
P1(x, y) <- Step1:P1(x, y).
P1(x, y) <- Step2:P1(x, y).
P2(x) <- Step2:P2(x).
```

## External Relations

Components can refer to relations that originate from outside the component in two ways. First, mention global relations which are not declared in a component but in global space. And second, mention relations that are declared in previous components in the pipeline.

### From global space

In the first case, relations are used without any additional indication. DeepDoop employs a simple heuristic to identify relations declared inside the component and ones that originate from global space. If a relation either has a declaration inside the current component or it appears in the head of a rule, then it is assumed to originate in this component. Otherwise, it is assumed to be a global relation.

```
P(x) -> int(x).

component Test {
   Q(x) -> int(x).
   W(x) <- Q(x), x > 42.
   R(x) <- P(x), W(x).
}
as T1
```

The above snippet is equivalent to the following

```
P(x) -> int(x).
T1:Q(x) -> int(x).
T1:W(x) <- T1:Q(x), x > 42.
T1:R(x) <- P(x), T1:W(x).
```

### From previous components

In the second case, relations are explicitly annotated to originate from previous components. This is achieved through the `@ext` suffix in the name of the relation. In such scenarios special rules are auto-generated to propagate data.

```
Q(10).
Q(20).
Q(30).

component First {
    P(x) <- Q(x), x > 10.
}
as Step1

component Second {
    P(42).
}
as Step2

component Third {
    P(x) <- Q(x), !P@ext(x).
}
as Step3

Step1 {*} -> Step3
Step2 {*} -> Step3
Step3 {*} -> .
```

The above snippet is equivalent to the following

```
Q(10).
Q(20).
Q(30).

Step1:P(x) <- Q(x), x > 10.
Step2:P(42).
Step3:P(x) <- Q(x), Step3:P:__eXt(x).

Step3:P:__eXt(x) <- Step1:P(x).
Step3:P:__eXt(x) <- Step2:P(x).
P(X) <- Step3:P(x).
```