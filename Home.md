# Datalog Specification

Relations are the building blocks of a Datalog program. A **relation** is semantically similar to a database table. It has a unique name and represents a collection of entries conforming to the same structure. Entries have parts, each with a specific **type** --either primitive or user specified. Datalog programs comprise of a collection of rules. A **rule** joins various relations and infers new entries for other relations.

## Relations

The following relation represents a graph edge. It has three parts. The first two parameters represent the two vertices being connected (with type string) while the last one represents the given weight for that edge (with type int).

    Edge(x, y, c)

## Types

The following primitive types are supported:
* string
* int (decimal, octal, or hexadecimal values)
* float (decimal or exponential values)
* boolean (true, false)

A user could also define custom types. Types definitions use the annotation `@type` (case insensitive). and may declare a (non-primitive) supertype.

    @type Animal
    @Type Cat -> Animal

## Declarations

A declaration must include valid types for each parameter of the declared relation.

    $ Edge(x, y, c) -> string(x), string(y), int(c).
    $ HasPet(x, p) -> string(x), Animal(p).

## Rules