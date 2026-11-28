# Design Note – Practical 7

**IS-A relationships.** A Developer is an Employee, and an Employee is a Person. Each child can be used wherever its parent is expected, so inheritance fits. Person holds what every person has (a name), Employee adds employment details, and Developer adds a programming language.

**HAS-A relationship.** An Employee has a Department. A department is not a kind of employee, so it is stored as an attribute (composition). This keeps the classes independent: a Department can change or be reused without altering the Employee hierarchy, and the Employee constructor checks that it receives a real Department object.

**super().** Each constructor calls `super().__init__()` so parent setup, such as the blank-name check, is written once and reused instead of copied.

**Overriding.** `describe()` exists in all three classes with the same name and signature. Employee extends Person's version, and Developer extends Employee's version by calling `super().describe()` and adding its own details. Callers use one consistent interface.

**Salary property.** `salary` is read like a normal attribute, but the setter rejects negative values and converts the amount to a float. Without the setter, any code could assign an invalid salary directly, and the validation would have to be repeated everywhere.
