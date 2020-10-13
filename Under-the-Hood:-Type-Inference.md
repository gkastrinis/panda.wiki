The core of the type inference functionality is found in the [TypeInferenceTransformer.groovy](https://github.com/gkastrinis/panda/blob/master/src/main/groovy/org/codesimius/panda/actions/tranform/TypeInferenceTransformer.groovy) class. The main steps of the algorithm are the following

1. Gather all explicit type information from declarations of relations and types

2. Validate rules multiple times, until no rules are left to validate in the current iteration. If the rule set for validation does not change between two subsequent iterations report and error. For each rule do the following steps

3. 1. Relations in the rule head that also have an explicit declaration are marked for validation

3. 2. Relations in the rule head without an explicit declaration are marked for type inference

3. 3. Relations in the rule body are marked for validation

3. 4. For each relation in the rule body, if there is already inferred type information, associate the appropriate type to each expression used in the relation. E.g. if relation `P(x, y)` is inferred to have types `int` and `string`, associate `x` with `int` and `y` with `string`

3. 5. For unary or binary expressions, validate that they have valid (inferred) types. E.g. both expressions in a multiplication have to be of some numerical type (`int` or `real`)

3. 6. Operator `=` has dual semantics. If either side is a variable **and** that variable is not bound in the body by a relation, then it's treated as an assignment (and is associated with the inferred type of the other side)

