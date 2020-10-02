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

In the snippet above there are two type hierarchies---the one starting from `T1` and the one starting from `F1`. The general workflow of the transformation algorithm is the following

1. For each constructor, a new type is generated that represents its structure. The structure is a record of all key parameters.

```
.type __SYS_TYPE_con1 = [v0:symbol]
.type __SYS_TYPE_con2 = [v0:number]
.type __SYS_TYPE_T1_byStr = [v0:symbol]
.type __SYS_TYPE_con3 = [v0:symbol, v1:symbol]
.type __SYS_TYPE_con4 = [v0:number, v1:number]
.type __SYS_TYPE_con5 = [v0:number, v1:symbol, v2:symbol]
.type __SYS_TYPE_con6 = [v0:symbol, v1:number]
.type __SYS_TYPE_con7 = [v0:number]
```

2. Every type in the same hierarchy must have the same structure in order to enable polymorphism. The structure comprises of a selector record, i.e. only one part is non-nil at a time. Each part in the record represents a constructor type (from (1)). The order is not strictly defined but it is consistent throughout the transformations.

```

```

3. For every type, a new relation is generated in order to keep entries of that type.

```

```

4. Additionally, rules are generate to propagate entries from subtypes to supertypes.

```

```