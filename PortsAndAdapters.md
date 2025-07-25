# Ports and Adapters

## Mixing of application code and technology code

We can now look at dependencies from an architectural standpoint. Architectural means looking at a higher level of abstraction than the individual class or a small group of classes, but instead think about whole sets of classes that work together to achieve a higher level of functionality.

Let us define the term *application* code to mean the 'business logic', the classes and methods that implement just the application functionality.

To be useful however, our application needs to deal with **technology** for things like user interfaces, databases, files, REST APIs.

The **application** together with these technologies is what makes up our software product.

A problem arises when our application code becomes dependent on these technologies because changing the database we are using or changing our REST API structure could require a change in the application code.

For example, take this piece of code from the Full Stack module.

```javaScript
const addNewAttendee = (event_id, user_id, done) => {
    const sql = 'INSERT INTO `attendees` (event_id, user_id) VALUES (?, ?)';
    let values = [event_id, user_id];

    db.run(sql, values, function (err) {
        if (err) return done(err);
        return done(null);
    })
}
```
the `addNewAttendee` is business logic (its what we want the software to do) but the implementation mixed up with the technology code (here its all the all code to INSERT INTO the database). We can't change the database, or replace the database with file storage without affecting the application code. The application code is dependent on the technology.

We want an application an architecture that is

- Independent of any particular UI, so your application could have a web UI and/or a command line UI.
- Independent of any database technology, or indeed any technology for persisting data
- Independent of any technology that the application code might want to use to talk to the outside world (sending email or SMS messages, for example)

so that we can change any technology elements of the overall produce without changing any of our application code.

To do this, we are going to use the **Ports and Adapters** architecture (Cockburn and Paz, 2025). The Ports and Adapters architecture is also known as Hexagonal Architecture.

> ⚠ There are two spellings of the word *adapter* in use, the American spelling "adapter" and the British spelling "adaptor". The Ports and Adapters architecture uses the American spelling.

The way we achieve this is using Dependency Inversion. Instead of the application code depending on the technology code, the dependency is inverted and the application code defines and owns interfaces to the outside world.

## Example

Using the Shipping charges example from earlier, here is an implementation that mixes the application code with the technology code.

```java
class ShippingCharge {
    final static double UK_CHARGE_PER_KG = 0.0;
    final static double EUR_CHARGE_PER_KG = 1.25d;
    final static double ROW_CHARGE_PER_KG = 5.5d;
    final static double ROW_MIN_CHARGE = 10.0d;


    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in); // Create a Scanner object

        System.out.print("Select a country to ship to (UK, EUR, ROW): ");
        String country = scanner.nextLine();
        System.out.print("Enter the weight of the package in kg: ");
        double weight = scanner.nextDouble();

        switch (country.toLowerCase()) {
            case "uk":
                System.out.format("Shipping cost to %s: %f%n", country, UK_CHARGE_PER_KG);
                break;
            case "eur":
                System.out.format("Shipping cost to %s: %f%n", country, EUR_CHARGE_PER_KG * weight);
                break;
            case "row":
                System.out.format("Shipping cost to %s: %f%n", country, Math.max(ROW_MIN_CHARGE, weight * ROW_CHARGE_PER_KG));
                break;
            default:
                System.out.println("Shipping to this country is not available.");
        }
        scanner.close(); // Close the scanner
    }
}
```
The **application** code is the business logic that calculates the shipping charge based on the country and weight of the package.

The **technology** code is the code that reads input from the user and prints output to the console, as well as the database of shipping charges, in this case expressed as constants in the code. Although that might not look like a database, it is still technology code because it is not part of the business logic of the application.

The mixing of application code and technology code means that if we want to change the way we read input (for example, to read from a file or a REST API) or change the way we keep the shipping charges (for example, to use a database or a configuration file), we have to change the application code.

### Step 1: Define the interface *provided* by the application code
The first step is to define the interface that the application code provides to the outside world. This interface defines the services that the application offers. In this case the interface is very simple, it just takes a country and a weight and returns the shipping charge.

For now, we call the interface `Provided` because this is the interface that is provided the outside world.

```java
public enum Country {
    UK, EUR, ROW
}

public interface Provided {
    double calculate(Country country, double weight);
}
```
Note that the Country enum is used to define the countries that the application supports and is part of the public provided interface.

### Step 2: Define the interface *required* by the application code
The next step is to define what the application code requires from the outside world. In this case, the application needs to be able to look up the shipping charges and any minimum charge for each country.
We define the services the application needs as an interface, and for now lets call this `Required`.

```Java
public interface Required {
    double getMinCharge(Country country);
    double getCostPerKg(Country country);
}
```

Again note that the Country enum is used to define the countries that the application supports and is part of the public required interface.

### Step 3: Create the class that will contain the application code

In this example, the application code is so simple we can implement it in a single class.

The class that implements the `Provided` interface (the interface it offers to the outside world). The class depends on and uses the `Required` interface to look up the shipping charge data from the outside world.


```java
class ShippingCalculator implements Provided {
    private final Required required;

    public ShippingCalculator(Required required) {
        this.required = required;
    }
}

```

Having setup our basic class structure, we can now implement the `calculate` method that provides the shipping charge calculation.

```java
    double calculate(Country country, double weight) {
        switch (country) {
            case UK:
            case EUR:
                double costPerKg = required.getCostPerKg(country);
                return weight * costPerKg;
            case ROW:
                double rowCostPerKg = required.getCostPerKg(country);
                double minCharge = required.getMinCharge(country);
                double cost = weight * rowCostPerKg;
                return Math.max(cost, minCharge);
            default:
                throw new IllegalArgumentException("Unknown country: " + country);
        }
    }
```
We would be better off refactoring the `calculate` method to use a strategy pattern, so that each country has its own strategy for calculating the shipping charge.

First define a private strategy interface that defines the method for calculating the shipping charge. Its private because it is only used within the `ShippingCalculator` class, and is not part of the public interface.

```java
interface ShippingCostStrategy {
    double calculate(double weight);
}
```
Next, we implement the strategy for each country:

```java
class UKShippingStrategy implements ShippingCostStrategy {
    private static final double ZERO = 0.0d;

    UKShippingStrategy() {
    }

    @Override
    public double calculate(double weight) {
        return ZERO;
    }
}

class EURShippingStrategy implements ShippingCostStrategy {
    private final double costPerKg;

    EURShippingStrategy(double costPerKg) {
        this.costPerKg = costPerKg;
    }

    @Override
    public double calculate(double weight) {
        return weight * costPerKg;
    }
}

class ROWShippingStrategy implements ShippingCostStrategy {
    private final double minCharge;
    private final double costPerKg;

    ROWShippingStrategy(double minCharge, double costPerKg) {
        this.minCharge = minCharge;
        this.costPerKg = costPerKg;
    }

    @Override
    public double calculate(double weight) {
        return Math.max(minCharge, weight * costPerKg);
    }
}
```
Now our `calculate` method can use these strategies to calculate the shipping charge:

```java
 @Override
public double calculate(Country country, double weight) {
    return getStrategy(country).calculate(weight);
}


ShippingCostStrategy getStrategy(Country country) {
    double costPerKg = required.getCostPerKg(country);
    return  switch (country) {
        case UK -> new UKShippingStrategy();
        case EUR -> new EURShippingStrategy(costPerKg);
        // Note: The ROW strategy uses both min charge and cost per kg
        case ROW -> new ROWShippingStrategy(required.getMinCharge(country), costPerKg);
        default -> throw new IllegalArgumentException("Unknown country: " + country);
    };
}
```
We now have a class that implements the `Provided` interface and uses the `Required` interface to look up the shipping charges. The application code is now independent of any particular technology.

### Step 4: Hide the implementation of the application code
We obviously need a way to create the `ShippingCalculator` class and provide it with the `Required` interface, but the client should only know about the `Provided` interface.

This is done by creating a factory that privately creates the `ShippingCalculator` class and provides it with the `Required` interface. This hides the implementation details from the client and allows the client to only depend on the `Provided` interface.

In this example, we have used the Java feature of allowing an interface to have a static method to create an instance of the interface. This is a helper method that creates the `ShippingCalculator` class and provides it with the `Required` interface. The `Required` interface has to be public, but the `ShippingCalculator` class and its constructor can now be private.

The client code is unaware of the implementation details and only needs to depend on the `Provided` interface.

```java
public interface Provided {
    double calculate(Country country, double weight);

    static Provided create(Required required) {
        return new ShippingCalculator(required);
    }
}
```
### Step 5: Implement the `Required` interface
The `Required` interface needs to be implemented by a class that looks up the shipping charges.

```Java
public interface Required {
    double getMinCharge(Country country);
    double getCostPerKg(Country country);
}
```

This class can use any technology to store the shipping charges, in this case we will use a simple class that provides the shipping charges from a map, but this could easily be replaced with a file or database lookup.

```Java
    static class ShippingCostDatabase implements Required {
    private final Map<Country, Double> costPerKgMap = new EnumMap<>(Country.class);
    private final Map<Country, Double> minChargeMap = new EnumMap<>(Country.class);

    public ShippingCostDatabase() {
        costPerKgMap.put(Country.UK, 0.0);
        costPerKgMap.put(Country.EUR, 1.25d);
        costPerKgMap.put(Country.ROW, 5.5d);

        minChargeMap.put(Country.UK, 0.0);
        minChargeMap.put(Country.EUR, 0.0);
        minChargeMap.put(Country.ROW, 10.0);
    }

    @Override
    public double getMinCharge(Country country) {
        return minChargeMap.get(country);
    }

    @Override
    public double getCostPerKg(Country country) {
        return  costPerKgMap.get(country);
    }
}
```
### Step 6: Configure the software product

We need another piece of code to decide which implementation of the `Required` interface to use, and to glue the provided interface up with a user interface. This is the code that configures the software product and is not part of the application code, nor it it part of the code that implements the `Required` interfaces - it is configuration code.

In this example we are going to use the classic main() method to configure the software product.

```java
    public static void main(String[] args) {
        Required shippingCostDatabase = new ShippingCostDatabase(); // Create an instance of ShippingCostDatabase
        Provided shippingCostCalculator = Provided.create(shippingCostDatabase); // Create an instance of Provided with the shipping cost database
        run(shippingCostCalculator);
    }
```
The `run` method is the code that interacts with the user, it is not part of the application code, nor is it part of the `Required` interface implementation.

```java
    private static void run(Provided shippingCostCalculator) {
    Scanner scanner = new Scanner(System.in); // Create a Scanner object

    System.out.print("Select a country to ship to (UK, EUR, ROW): ");
    String country = scanner.nextLine();
    System.out.print("Enter the weight of the package in kg: ");
    double weight = scanner.nextDouble();

    switch (country.toLowerCase()) {
        case "uk":
            System.out.format("Shipping cost to %s: %f%n", country, shippingCostCalculator.calculate(Country.UK, weight));
            break;
        case "eur":
            System.out.format("Shipping cost to %s: %f%n",country, shippingCostCalculator.calculate(Country.EUR, weight));
            break;
        case "row":
            System.out.format("Shipping cost to %s: %f%n", country, shippingCostCalculator.calculate(Country.ROW, weight));
            break;
        default:
            System.out.println("Shipping to this country is not available.");
    }
    scanner.close(); // Close the scanner
}
```
The `ShippingCalculator` application becomes a technology independent component, it **realizes** the `Provided` interface and **depends on** the `Required` interface.

Both the `Provided` and `Required` interfaces are the public interfaces to and from the application code, and they are defined and owned by the application code.

```mermaid
classDiagram
    direction LR
    class ShippingCalculator {
    }

    class Required {
        <<interface>>
        +getMinCharge(Country country) : double
        +getCostPerKg(Country country) : double
    }

    class Provided {
        <<interface>>
        +calculate(Country country, double weight) : double
    }

    ShippingCalculator ..|> Provided
    ShippingCalculator ..> Required

```

## The Ports and Adapters Architecture defined

### Ports

In the Ports and Adapters architecture (Cockburn and Paz, 2025)  **ports** are the boundary of the application code. The application code is only allowed to interact with the outside world via these ports. In Java we would define the ports as Java interfaces using the `interface` keyword (as we did in the example above).

A **driving** port is a port that a port defined by the application code and called by the outside world, it is the entry point into the application code and requests the application code do something. Typically, it is some form of user interface or REST API that interacts with the driving port, but in all cases the application code doesn't know about what is using the port.

Typical driving ports are for configuring the application code, performing administration tasks, or providing some business functionality.

> ⚠ You may find descriptions of Ports and Adapters that use the terms *primary* or *inbound* port instead of *driving* port. The terms are interchangeable.

A **driven** port is a port that is defined and used by the application code to request services from the outside world.

Typical driven ports are for getting data from a database, calling an external API or sending a notification (such as an email or SMS message).

> ⚠ You may find descriptions of Ports and Adapters that use the terms *secondary* or *outbound* port instead of *driven* port. The terms are interchangeable.

The term **port** is an abstraction. in Java, ports are realized as one or more Java interfaces defined by the application code.

Driving ports are realized as **provided** interfaces - a provided interface is an interface defined and implemented by the application code.

Driven ports are realized as **required** interfaces - a required interface is an interface defined and consumed by the application code. The interface is realized by something else which provides the services needed by the application code.

### Actors and Adapters
In the Ports and Adapters architecture, an **actor** is anything that interacts with the application code via a port.

A **driving actor** is often the person using the application, but it can also be another software application, a hardware device, or even a test harness that calls the driving port to request some action from the application code.

A **driven actor** is an actor that the application code will make service requests to. Databases and filesystems are examples of driven actors.

The application code has defined the interfaces that make up the ports, and usually these interfaces are not directly used by the actors.

Instead, the actors interact with the ports code via **adapters**.

A command line interface (CLI) or a Web user interface (GUI) are examples of driving adapters that allow a person actor to interact with the application code via the driving port. A driving adapter depends on and uses the interfaces provided by the application code.

Code that generates SQL Select, Insert, Update and Delete commands and passes them to a database is would be an  example of driven adapters that allow the application code to interact with a database via the driven port. A driven adapter realizes (implements) the interfaces required by the application code.

## The Configurator

The final piece of the Ports and Adapters architecture is the **Configurator**. The configurator is responsible for instantiating the application code and the adapters, and wiring them together. The configurator is not part of the application code, nor is it part of the ports or adapters.

It is a separate piece of code that is responsible for configuring the software product.

Once the configurator has wired the application code and the adapters together, the application code can be used.

## Flow of execution

The flow of execution starts with the driving actor, which uses a driving adapter, which calls the driving ports, which in turn calls the application code. The application code then calls the driven ports, which are implemented by driven adapters that interacts with the driven actor.

```mermaid

flowchart TD
    subgraph Driving Actors
        DRIVING_ACTOR1[Web UI User]
        DRIVING_ACTOR2[CLI User]
    end

    subgraph Driving Adapters
        DRIVING_ADAPTER1[Web UI Adapter]
        DRIVING_ADAPTER2[CLI Adapter]
    end

    subgraph Driving Ports
        DRIVING_PORT1[Driving Port 1]
        DRIVING_PORT2[Driving Port 2]
    end

    subgraph Application Core
        A[Application Code]
    end

    subgraph Driven Ports
        DRIVEN_PORT1[Driven Port 1]
        DRIVEN_PORT2[Driven Port 2]
    end

    subgraph Driven Adapters
        DRIVEN_ADAPTER1[Database Adapter]
        DRIVEN_ADAPTER2[External API Adapter]
    end

    subgraph Driven Actors
        DRIVEN_ACTOR1[Database]
        DRIVEN_ACTOR2[External API]
    end


    DRIVING_ACTOR1--> DRIVING_ADAPTER1
    DRIVING_ACTOR2--> DRIVING_ADAPTER2

    DRIVING_ADAPTER1--> DRIVING_PORT1
    DRIVING_ADAPTER2--> DRIVING_PORT2

    DRIVING_PORT1 --> A
    DRIVING_PORT2 --> A

    A --> DRIVEN_PORT1
    A --> DRIVEN_PORT2

    DRIVEN_PORT1 --> DRIVEN_ADAPTER1
    DRIVEN_PORT2 --> DRIVEN_ADAPTER2

    DRIVEN_ADAPTER1 --> DRIVEN_ACTOR1
    DRIVEN_ADAPTER2 --> DRIVEN_ACTOR2



```




## Code structure for P&A

Cockburn and Paz (2025 p. 76) suggests different folder structures depending on if the ports are declared with the application or (so that adaptors only have to depend on the ports) declared separately.
```Text
App
-- Driven Ports
-- Driving Ports
-- Application Code
Driven Apaptors
Driving Adaptors
```
With separated port declarations

```Text
Application Code
Ports
-- Driven Ports
-- Driving Ports
Driven Apaptors
Driving Adaptors
```
Alternative names for Driving and Driven Ports would be Provided and Required

Alternative names for Driving and Driven Ports and Adaptors would be Inbound/Outbound
```Text
Application Code
Ports
-- Inbound Ports
-- Outbound Ports
Inbound Apaptors
Outbound Adaptors
Relationship
```

## Persistence Ports and Persistence Adaptors -The Repository Pattern

TODO

