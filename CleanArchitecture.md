# Clean Architecture

Ports and Adaptors only has inside (the application) and outside (the technology) and doesn’t specify how the inside is structured.

Clean architecture introduces the idea of a **Use Case**, **Model** (Entities and Value Objects) and **Domain Services**. Together these make up the domain.

The Use Case follows the Ports and Adaptors model of having a driving port (called by technology) and one or more driven ports (called by the use case).

The Use Case class therefore provides (implements) the driving interface (input port) and require (depend upon) the driven interface (output port)

Both driving and driven interfaces are owned by the use case, and the both the input port and output port adaptors depend on the use case.

Adaptors use the driving interfaces and implement the driven interfaces.

Use Case Implementation in a Clean Architecture

Hombergs (2023 p. 33) described an opinionated way of implementing use cases.

The use case implementation would

- take input
- validate business rules
- update model state and save the updated model (if required)
- return an output.

The application.port.in.usecase interface takes a parameter object implemented as an immutable java record. The record constructor provides the opportunity to validate all input to the use case, for example using Java Bean Validation annotations.

There is a unique parameter object (from Fowler, 2018) type for each use case (in other words, don’t reuse parameter objects between multiple use cases). The parameter object class the same name as the use case.

An alternative pattern name is DTO, but originally this was for transfer between processes.

Whilst input parameters are validated by the parameter object, business rule validation is the responsibility of the use case implementation, for example, delegated to the model entities or implemented by the implementation class. The distinction betwen input validation and the business rule validation is that the rule validation requires access to the domain model.

In the Hombergs structure, the Use Case is a specification, the implementation class resides in the application.domain.service package and has the naming convention XYZService implements XYZUseCase.

The use case implementation returns a use case specific response record containing only data required. The response should not contain domain entities (but can presumably contain value objects).

Use Case specific inputs
Usecase specific inputs are recommended for each usecase to avoid issues such as optional parameters (the example given being register and update usecases, only the update input will require an id in the input to identfiy the entity to be updates. Also the reuse of input classes introduces coupling.

Use Case specific outputs
As with use case specific inputs, the recommendation is that outputs are specific to use case, again to avoid optional fields and coupling between use cases.

Query Service Implementation
Hombergs discusses treating queries as use cases (using the same implementation as above) identifying them as a query by passing a record taking the Query naming convention.

