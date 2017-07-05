![](https://github.com/gkastrinis/deepdoop/blob/master/deepdoop-logo.png)

# Datalog Specification

Relations are the building blocks of a Datalog program. A **relation** is semantically similar to a database table. It has a unique name and represents a collection of entries conforming to the same structure. Entries have parameters, each with a specific **type** --either primitive or user-specified. Datalog programs comprise of a collection of rules. A **rule** joins various relations and infers new entries for other relations.

## Relations

The following relation represents a graph edge. It has three parameters. The first two parameters represent the two vertices being connected (with type string) while the last one represents the given weight for that edge (with type int). `x`, `y` and `weight` are variables that are bound to specific values from this relation. A relation has the semantics of a set (of entries).

    Edge(x, y, weight)

### Functional Relations

A different syntax is used for functional relations. Such relations have two parts. A list of key parameters and a single value parameter.

     AnimalPopulation[species, region] = population

A functional relation has the semantics of a map. The combination of values in key positions uniquely identify the value in the value position. This implicit functional constraint will not allow the following two entries to co-exist at the same time.

     AnimalPopulation["Dragon", "Greece"] = 1
     AnimalPopulation["Dragon", "Greece"] = 7

## Types

The following primitive types are supported:
* string
* int (decimal, octal, or hexadecimal values)
* float (decimal or exponential values)
* boolean (true, false)

A user could also define custom types. Types definitions use the annotation `@type` (case insensitive) and may declare a (non-primitive) supertype as well.

    @type Animal
    @Type Dog -> Animal

## Declarations

A declaration must include valid types for each parameter of the declared relation.

    Edge(x, y, weight) -> string(x), string(y), int(weight).
    PetName(p, n) -> Animal(p), string(n).

It is not necessary to declare every single relation. DeepDoop will **infer** types for undeclared relations based on their usage in rules.

## Rules

A rule has two parts --a head and a body. Relations in the body act as filters combined either **conjunctively** (using `,`) or **disjunctively** (using `;`). Relations in the body can appear negated using `!`. When the body holds then the head is inferred to hold as well. Rules may directly or indirectly use recursion. That is, a relation used in the body may also appear in the head.

    Path(x, y, weight) <- Edge(x, y, weight).
    Path(x, y, weight) <- Edge(x, z, w1), Path(z, y, w2), weight = w1 + w2.

All (*see constructors below*) variables appearing in the head of a rule must be positively bound in the body. The special variable name `_` can be used for variables of no importance.

    Connection(x, y) <- Path(x, y, _).
    IndirectConnection(x, y) <- Path(x, y, _), !Edge(x, y, _).

Non-primitive types can also appear in a rule's body (but not in the head) treated as normal relations.

    OwnsCat(x, c) <- OwnsPet(x, c), Cat(c).

A Datalog engine is responsible for evaluating rules until a **fixpoint** is reached. A fixpoint is when no new entries can be inferred from evaluating any rule.

## Asserting Facts

The simplest (but not the only) way to assert input facts is through trivial rules. Those are rules with trivial bodies. The following rules use valid syntax:

    Edge("v1", "v2", 10).
    Edge("v3", "v1", 42) <- .
    Edge(x, y, w) <- x = "v1", y = "v4", w = 2.

## Aggregations

Aggregate predicates can be used to infer data for a collection of entries in relations. Currently, the supported predicates are `min`, `max` and `count`.

    MinEdgeWeight[x] = m <- agg<<m = min(w)>> Edge(_, x, w).
    MaxEdgeWeight[x] = m <- agg<<m = max(w)>> Edge(x, _, w).
    NumOfEdgesWithMaxWeight[x] = c <-
        agg<<n = count()>> MaxEdgeWeight[x] = max, Edge(x, _, max).

## Negation/Aggregation & Recursion

Negated relations or aggregations are not allowed to be part of a recursive cycle. The following are not valid rules.

    // examples

## Constructors

Creating values of a user-specified type is done using constructors. Constructors are special functional relations declared using the `@constructor` annotation.

    @Constructor
    boughtAPet[owner, name] = pet -> string(owner), string(name), Animal(pet).

On a rule's head constructors have special semantics. A constructor is used to create a **unique** value based on the values of the key positions. For every different (`owner`, `name`) pair a unique Animal typed value is created and bound to variable `pet`. Thus, variables appearing in the value position of constructors in a rule's head need not be bound in the rule's body. The type constructed in the rule may be any valid subtype of the declared type. 
    
    boughtAPet[owner, name] = pet new Animal,
    PetHasName[pet] = name <- owner = "George", name = "Tango".
    
    boughtAPet[owner, name] = pet new Dog,
    PetHasName[pet] = name <- owner = "John", name = "Ghost".

When appearing in a rule's body normal relation semantics hold.

    HasTwoPets(owner) <-
        boughtAPet[owner, _] = pet1,
        boughtAPet[owner, _] = pet2, pet1 != pet2.

## Annotation Blocks

Annotations that apply to declarations can also appear in block syntax. The provided annotations will apply accumulatively to every declaration inside the block.

    @Type, @Output {
        Cat
        PersianCat -> Cat
    }

    @Type {
        Bird -> Animal
        @Output Eagle -> Bird
    }

## Components

[Documentation](https://github.com/gkastrinis/deepdoop/wiki/Components)

## LogiQL & Souffle Specific Semantics

[Documentation](https://github.com/gkastrinis/deepdoop/wiki/LogiQL-&-Souffle-Specific-Semantics)
