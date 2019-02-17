## Delegation / Differential Inheritance
- A delegate prototype is an object that serves as a base for another object
- When you inherit from a delegate prototype, the new object gets a reference to the prototype
- Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances
- One major drawback to delegation is that it’s not very good for storing state
- In order to preserve instance safety, you need to make a copy of the state for each object
## Concatenative Inheritance / Cloning / Mixins
- Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects
## Functional Inheritance
- Functional inheritance makes use of a factory function, and then tacks on new properties using concatenative inheritance
- Functions created for the purpose of extending existing objects are commonly referred to as functional mixins
- Functional inheritance allows you to use the function closure to encapsulate private data
## Composition Over Class Inheritance
- Composition is: *Simpler *More expressive *More flexible
## Stamps
- Stamps are composable factory functions





















