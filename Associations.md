# Associations

Associations are relationships beteween two entities, termed "navigation properties" in Entity Framework documentation.

The designer supports creation of both unidirectional and bidirectional associations. In unidirectional associations, the source
entity contains a property of the destination type, but not the other way around. In bidirectional associations,
each class contains a property pointing to the other entity.

As an example, consider the following:

<img src="images/unidirectional.jpg">

This tells us that Entity1 has a collection of Entity2 objects. The type of collection will typically be set as the default value
set in the design surface, but can be overridden (see Association Properties, below).

The generated code for Entity1 would be:



## Unidirectional Associations

[Coming soon]

## Bidirectional Associations

[Coming soon]

### Next Step 
[Inheritance](Inheritance)
