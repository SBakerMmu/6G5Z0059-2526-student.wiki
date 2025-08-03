# Clean Architecture

**Clean Architecture** is another software architecture pattern has things in common with the Ports and Adapters architecture discussed previously (and some other architectural ideas) and was an attempt to bring together multiple ideas into a single actionalable idea (Martin, 2018).

The discussion of the Ports and Adaptors architecture only has inside (the application code) and outside (the technology) and doesn’t specify how the inside is structured. It does however specify that the inside application code defines ports (implemented as `interfaces` in Java) that define the boundaries of the application code and everything else (the outside) drives or is driven by the application code. We are going to take this further and discuss how to structure the application code.

Unfortunately, some of the terminology used in descriptions of Clean Architecture is different to that used in Ports and Adapters, so we are going to describe Clean Architecture (CA) using the basic terminology of Ports and Adapters and adding in some other terminology from descriptions of Clean Architecture.

Clean architecture introduces the idea of splitting what we called the application code into a **Domain Model** and **Use Cases**.

## Implementing the Domain Model

We will define the Domain Model as being the Entities, Value Objects and Domain Services that model the business domain. We will use a slightly more complex example to illustrate this, that of a Basket in an online e-commerce shopping application.

Entities are objects that have an identity and a lifecycle. The Basket is example of an entity because it has an identity (usually the BasketId) and a lifecycle (it is created, updated and deleted) over many steps in shopping process.

For example a `Customer` is an Entity, as it has an identity (a unique identifier such as a customer number) and a lifecycle (it can be created, updated, and deleted). Similarly, a class representing a Product would be an Entity because it has an identity (a ProductId or SKUCode) and a lifecycle.

We met Value Objects earlier and are immutable objects that represent a value that is important to the domain. GTIN codes (representing the product code printed as a barcode) are an example of a Value Object. Other examples of Value Objects in the e-commerce domain might be `Price` (representing a price).

Sometimes there is significant process, algorithm or calculation in the domain is not a natural responsibility of an Entity or Value Object. In which case these are implemented in services (which we defined earlier). The characteristics of a domain service are that it is stateless and parameters and results are domain Entities or domain Value Objects. Services are named for an activity (verb), rather than an entity (noun). There might be a single implemenation of the domain service, or the service might be defined as Strategy so variations can be more easily implemented.

Togther all the business rules (such as the maintaining the invariants or how values are calculated) are implemented within either the Entities, Value Objects or Domain Services. For example, the Basket Entity would have methods to add and remove items, calculate the total price, and apply discounts, potentially using multiple Value Objects and Domain Services.

The domain model should be independent of any particular usage in any software product (i.e. the implementation is common to all possible software products), so for example the same domain model could be used in a web application, a mobile application, or a command-line application.

> ⚠ The original description and diagram in Martin (2018 Ch8) only talked about Entities. We have expanded our definition of the Domain Model to include Value Objects and Domain Services.

## Use Cases
A **Use Case** is a component that delivers some value as part of a specific software product. Recall that in Ports and Adapters we described the application code as having a driving port (called by technology) and one or more driven ports (called by the application code). A Use Case component defines and implements exactly one interface for the driving port and requires an uses 0..* driven interfaces. The use case component encapsulates all the behaviour required for a single use case for one driving actor in one software product.

We would write different Use Case components for example to create a Basket and update a Basket. Both use cases would use the same Entities and DomainServices, but the inputs and outputs for the Use Case would be different. For example its likely that the "Create Basket" Use Case would take a CustomerId as an input and return a BasketId, whereas the "Update Basket" use case would take a BasketId as inputs.

Furthermore, the Use Case component only uses the primitive types such as `String`, `int` or `boolean` or defines its own immutable types for inputs and outputs which are specific to the Use Case. This makes every use case component independent of other use case components, and avoids the coupling that would occur if we used the same input or output types across multiple use cases. If we are using Java, custom input and output types are often implemented as immutable `record` classes. All driving and driven interfaces use these custom types, which are often referred to as **Parameter Objects**  or **Data Transfer Objects (DTOs)**.

## Interface Adapters, Frameworks and Drivers

As with Ports and Adapters, what Clean Architecture calls **Interface Adapters** are the adapters that convert between the requirements of the Use Case component and the requirements of the frameworks and drivers. Frameworks are typically UI frameworks (include Web frameworks), drivers are typically database drivers such as JDBC or JPA, or other drivers for other technologies such as messaging systems.

## Example implementation

Converting our example of calculating a shipping charge to a clean architecture style, the `applicationcode` package splits into two packages: `applicationcode.domainmodel` and `applicationcode.usecase`.

```Text
applicationcode
-- domainmodel
-- usecase
infrastructure
Software Product
```
The `applicationcode.domainmodel` package contains the domain model, which includes a `ShippingRegion` class as an Entity which represents a shipping region as well as the `ShippingCostStrategy` strategy interface and its concrete implementations. The code in the domain model is independent of any particular use case and holds the business rules for calculating a shipping cost.

```Java
package applicationcode.domainmodel;

public class ShippingRegion {
    private final ShippingCostStrategy strategy;
    private Region region;

    public ShippingRegion(Region region, ShippingCostStrategy strategy) {
        this.region = region;
        this.strategy = strategy;
    }

    public double calculate(double weight) {
        return strategy.calculate(weight);
    }

    @Override
    public String toString() {
        return String.format("ShippingRegion{region=%s, strategy=%s}", region, strategy.getClass().getSimpleName()
        );
    }
}
```

The `applicationcode.usecase` package contains individual use cases. Each use case provides a driving port (implements the `provided` interface) and requires one or more driven ports (depends on the `required` interfaces).

For example, a use case to calculate shipping costs might be implemented as follows in an `applicationcode.usecase.calculateshipping` package:

```Java
package applicationcode.usecase.calculateshipping;


public class ShippingCost {
    private final double minCharge;
    private final double costPerKg;

    public ShippingCost(double minCharge, double costPerKg) {
        this.minCharge = minCharge;
        this.costPerKg = costPerKg;
    }

    public double getMinCharge() {
        return minCharge;
    }
    public double getCostPerKg() {
        return costPerKg;
    }
}

public interface Required {
    String getRegionCode(String countryCode);

    ShippingCost getShippingCostForRegion(String regionCode);
}

public interface Provided {
    static Provided create(Required required) {
        return new UseCase(required);
    }
    double calculate(String countryCode, double weight);
}

class UseCase implements Provided {
    private final Required required;

    UseCase(Required required) {
        this.required = required;
    }

    @Override
    public double calculate(String countryCode, double weight) {
        if (countryCode == null || countryCode.isEmpty()) {
            throw new IllegalArgumentException("Country code cannot be null or empty");
        }

        String regionCode = required.getRegionCode(countryCode);

        if (regionCode == null || regionCode.isEmpty()) {
            throw new IllegalArgumentException("Region code cannot be null or empty");
        }

        ShippingCost shippingCost = required.getShippingCostForRegion(regionCode);

        if (shippingCost == null) {
            throw new IllegalArgumentException("No shipping cost found for region: " + regionCode);
        }

        if (weight <= 0) {
            throw new IllegalArgumentException("Weight must be greater than zero");
        }

        Region region = Region.valueOf(regionCode);

        ShippingRegion shippingRegion = ShippingRegionFactory.create(region, shippingCost.getMinCharge(), shippingCost.getCostPerKg());

        return shippingRegion.calculate(weight);
    }
}
```

We can also have a use case that doesn't use the domain model because it is simple logic that doesn't require any business rules or domain entities or (more likely) is a query.

For example, a use case to query available shipping countries costs might be implemented as follows in an `applicationcode.usecase.listavailablecountries` package:

```Java
package applicationcode.usecase.listavailablecountries;

public interface Provided {
    static Provided create(Required required) {
        return new UseCase(required);
    }
    Set<String> list();
}

public interface Required {
    Set<String> getRegionCodes();
    Set<String> getCountryCodes();
}

class UseCase implements Provided {
    private final Required required;

    UseCase(Required required) {
        this.required = required;
    }

    @Override
    public Set<String> list() {
        return Set.copyOf(required.getCountryCodes());
    }
}

```

A database adaptor class in the `infrastructure` package implements the `Required` interfaces and a CLI adaptor class in the `infrastructure` package uses the different use cases' `Provided` interfaces to drive the application.

```mermaid
classDiagram
    direction LR
    class DrivingAdaptor{
    }

    class UseCase{
    }

    class DomainModel{
    }

    class DrivenAdaptor{
    }

    DrivingAdaptor ..> UseCase
    UseCase ..> DomainModel
    UseCase <.. DrivenAdaptor
```

Both the driving and driven adapters (the outside) depend on the use case, and the use case depends on the domain model. Neither use case or domain model depend on either the driving or driven adapters. All dependencies are point inwards, from the outside to the inside.

## Benefits of a Clean Architecture implementation

The Clean Architecture implementation of our example is more complex than the Ports and Adapters implementation because it splits the application code into a Domain Model and Use Cases. However, it has several benefits:

- Domain Model is independent of any particular use case, so it can be reused across multiple use cases.
- Use Cases encapsulate the behaviour required for a specific use case, making it easier to understand
- Each Use Case has its own input and output types, which avoids coupling between use cases and makes it easier to change one use case without affecting others.

Each use case implementation

- takes an input as a set of parameters (often implemented as a custom immutable type specific to the use case)
- validates input (e.g. checks for null or empty values, checks for valid values)
- validate business rules using the domain model
- works with the domain model, updating domain model state and save the updated model (if required)
- return an output (again often implemented as a custom immutable type specific to the use case)


