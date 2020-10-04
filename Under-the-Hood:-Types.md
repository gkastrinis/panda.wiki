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

P(x, z), con6[x, y] = z new T4 <- x = "Hello", y = 42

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
.type __SYS_TYPE__T1 = [
	v0:__SYS_TYPE_con1,
	v1:__SYS_TYPE_con2,
	v2:__SYS_TYPE_T1_byStr,
	v3:__SYS_TYPE_con3,
	v4:__SYS_TYPE_con4,
	v5:__SYS_TYPE_con5,
	v6:__SYS_TYPE_con6,
	v7:__SYS_TYPE_con7]
```

3. For every type, a new relation is generated in order to keep entries of that type.

```
.decl T1(v0:__SYS_TYPE__T1) // T1
.decl T2(v0:__SYS_TYPE__T1) // T2
.decl T3(v0:__SYS_TYPE__T1) // T3
.decl T4(v0:__SYS_TYPE__T1) // T4
.decl F1(v0:__SYS_TYPE__F1) // F1
.decl con1(v0:symbol, v1:__SYS_TYPE__T1) // string x T1
.decl con2(v0:number, v1:__SYS_TYPE__T1) // int x T1
.decl con3(v0:symbol, v1:symbol, v2:__SYS_TYPE__T1) // string x string x T2
.decl con4(v0:number, v1:number, v2:__SYS_TYPE__T1) // int x int x T3
.decl con5(v0:number, v1:symbol, v2:symbol, v3:__SYS_TYPE__T1) // int x string x string x T3
.decl con6(v0:symbol, v1:number, v2:__SYS_TYPE__T1) // string x int x T4
.decl con7(v0:number, v1:__SYS_TYPE__T1) // int x T4
.decl T1_byStr(v0:symbol, v1:__SYS_TYPE__T1) // string x T1
```

4. Additionally, rules are generate to propagate entries from subtypes to supertypes.

```
T1(v0) :- T2(v0).
T1(v0) :- T3(v0).
T3(v0) :- T4(v0).
```

Finally, the rest of the code using the T1 hierarchy is transformed as follows

```
.decl P(v0:symbol, v1:__SYS_TYPE__T1) // string x T4

P("Hello", [nil, nil, nil, nil, nil, nil, ["Hello", 42], nil]),
con6("Hello", 42, [nil, nil, nil, nil, nil, nil, ["Hello", 42], nil]),
T4([nil, nil, nil, nil, nil, nil, ["Hello", 42], nil]) :- 1=1.
```

Similarly to the above, the core using the F1 hierarchy is transformed as follows

```
.type __SYS_TYPE_concon = [v0:__SYS_TYPE__T1, v1:symbol]
.type __SYS_TYPE_F1_byStr = [v0:symbol]

.type __SYS_TYPE__F1 = [v0:__SYS_TYPE_concon, v1:__SYS_TYPE_F1_byStr]

.decl F1(v0:__SYS_TYPE__F1) // F1
.decl concon(v0:__SYS_TYPE__T1, v1:symbol, v2:__SYS_TYPE__F1) // T4 x string x F1
.decl F1_byStr(v0:symbol, v1:__SYS_TYPE__F1) // string x F1

concon([nil, nil, nil, nil, nil, nil, ["World", 10], nil], "World", [[[nil, nil, nil, nil, nil, nil, ["World", 10], nil], "World"], nil]),
F1([[[nil, nil, nil, nil, nil, nil, ["World", 10], nil], "World"], nil]),
con6("World", 10, [nil, nil, nil, nil, nil, nil, ["World", 10], nil]),
T4([nil, nil, nil, nil, nil, nil, ["World", 10], nil]) :- 1=1.
```

## Type Optimization

Assume a simple snippet defining a type.

```
num(x) : int

@type Shape
Q(x) : Shape
Q(@"567") <- num(42)
```

As already discussed, the normal transformation for that code would be the following

```
.decl num(v0:number) // int
.decl Q(v0:__SYS_TYPE__Shape) // Shape
.decl Shape_byStr(v0:symbol, v1:__SYS_TYPE__Shape) // string x Shape
.decl Shape(v0:__SYS_TYPE__Shape) // Shape
.type __SYS_TYPE_Shape_byStr = [v0:symbol]
.type __SYS_TYPE__Shape = [v0:__SYS_TYPE_Shape_byStr]
Q(v0) :- num(42), Shape_byStr("567", v0).
```

Such simple type hierarchies can be simplified by an additional argument to the `@type` annotation.

```
@type(opt=true) Shape
```

This results in the following optimized code

```
.decl num(v0:number) // int
.decl Q(v0:symbol) // Shape
.decl Shape(v0:symbol) // Shape
Q("567") :- num(42).
```

## No Default Constructor

It is possible to remove the default constructor (`<Root Type>:byStr`) in a complex hierarchy by an additional argument to the `@type` annotation.

```
@Type(noDefault=true) Fruit
@type Apple : Fruit
@constructor byId[x] = a : int, Fruit

byId[42] = a new Apple
```

The snippet above results in the following code

```
.decl byId(v0:number, v1:__SYS_TYPE__Fruit) // int x Fruit
.decl Fruit(v0:__SYS_TYPE__Fruit) // Fruit
.decl Apple(v0:__SYS_TYPE__Fruit) // Apple
.type __SYS_TYPE_byId = [v0:number]
.type __SYS_TYPE__Fruit = [v0:__SYS_TYPE_byId]
byId(42, [[42]]), Apple([[42]]) :- 1=1.
Fruit(v0) :- Apple(v0).
```