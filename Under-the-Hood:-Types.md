Assume the following complex type hierarchy.

```
@type T1
@constructor con1[x] = y : string, T1
@constructor con2[x] = y : int, T1

@type T2 : T1
@constructor con3[x, y] = z : string, string, T2

@type T3 : T1
@constructor con4[x, y] = z : int, int, T3
@constructor con5[x, y, z] = w : int, string, string, T3

@type T4 : T3
@constructor con6[x, y] = z : string, int, T4
@constructor con7[x] = y : int, T4

@type F1
@constructor concon[x, y] = z : T4, string, F1

concon[a, x] = b new F1, con6[x, y] = a new T4 <- x = "World", y = 10
```

Souffle currently doesn't offer support for complex typing other than record types. Unfortunately, they also have their shortcomings. In order to support the hierarchy above, paNda does several transformations to generate a final record type that still carries the semantics of the hierarchy.

In the snippet above there are two type hierarchies---the one starting from `T1` and the one starting from `F1`.