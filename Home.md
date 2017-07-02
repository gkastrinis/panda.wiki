# Datalog Specification

Relations are the building blocks of a Datalog program. A **relation** is semantically similar to a database table. It has a unique name and represents a collection of entries conforming to the same structure. Entries have parts, each with a specific type --either primitive or user specified. Datalog programs comprise of a collection of rules. A **rule** joins various relations and infers new entries for other relations.

## Relation