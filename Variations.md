# More ways of handling variation

In the previous chapter we gave general guidance to use inheritance to handle variation in structure (for example additional fields) rather than variation in behavior (which is best done using a Strategy). However sometimes we need to handle variations in structure *and* behavior.

For example, we want to give our Product an identity. We introduced the concept of a GTIN13 Value Object that held a globally unique 13-digit Identity that would be understood by any organisation in the supply chain that subscribed to the GS1 system. However, if I want to sell via the Amazon website, Amazon uses its own unique 10 alphanumeric character product identifier called an Amazon Standard Identification Number (ASINs).

> ⚠ Apparently ASINs exist because Amazon originally had only a 10-character `Id` field in the database which was good enough for books (Amazon was originally just a bookseller) and when they expanded into other product types they didn't want to change the database structure. See [https://inventlikeanowner.com/blog/the-story-behind-asins-amazon-standard-identification-numbers/](https://inventlikeanowner.com/blog/the-story-behind-asins-amazon-standard-identification-numbers/).

An ASIN is a base 36 number (0-9 and a-z case-insensitive), and this ASIN class is another example of the immutable Value Object pattern. Unlike GTINs there is no check digit.

``` Java

public final class ASIN {
    private static final int LENGTH = 10;
    private final String id;

    public static boolean isValid(String s) {
        return isValidLength(s) && isValidCharacters(s);
    }

    static boolean isValidLength(String s) {
        return Objects.nonNull(s) && s.length() == LENGTH;
    }

    static boolean isValidCharacters(String s) {
        for (int i = 0; i < LENGTH; i++) {
            char c = s.charAt(i);
            if (!Character.isDigit(c) && !Character.isLetter(c)) return false;
        }
        return true;
    }


    public ASIN(String id) throws InvalidException {

        if (!isValidLength(id)) {
            throw new InvalidLengthException(id, LENGTH);
        }

        if (!isValidCharacters(id)) {
            throw new InvalidCharacterException(id);
        }


        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }
        if (obj == null || getClass() != obj.getClass()) {
            return false;
        }
        ASIN that = (ASIN) obj;
        return this.id.equalsIgnoreCase(that.id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    @Override
    public String toString() {
        return String.format("%s", id);
    }
}

```


Now we use class inheritance to support two variations of products that have different identities - `RetailProduct` is for shops and uses GTIN13 as an identity, `AmazonProduct` is for the Amazon website and uses ASIN as an identity.

``` Java
public class RetailProduct extends Product {
    private final GTIN13 id;

    public RetailProduct(GTIN13 id, FullPrice price, MinimumPrice minimumPrice, TaxCalculation taxCalculation) {
        super(price, minimumPrice, taxCalculation);
        this.id = id;
    }

    public GTIN13 getGtin() {
        return id;
    }
}

public class AmazonProduct extends Product {
    private final ASIN asin;

    public AmazonProduct(ASIN asin, FullPrice price, MinimumPrice minimumPrice, TaxCalculation taxCalculation) {
        super(price, minimumPrice, taxCalculation);
        this.asin = asin;
    }

    public ASIN getAsin() {
        return asin;
    }
}
```

> ⚠ By adding the concept of Ids to Product we have turned it into an **Entity**. Entity is a design or modelling concept - not a Java language feature.
>
> Entities are defined by their identity, not the values in their fields. This means that even if the attributes of an entity change over time, it remains the same entity as long as its identity remains the same, and you would expect an equals() test to return true between two instances of a Product if their Ids matched, even if they had different prices. The value of the id generally cannot be changed once created because the id gets written into many places (not least primary and foreign key values in databases).
>
> Another good example of an Entity is a Student - when you arrive at the university you are given a Student id. This id remains the same through your time at the university, regardless of any name or course changes. Two students with the same or similar names are distinguishable by their ids (one of the reasons we ask you to include your student id on all pieces of submitted work).

## Handling Variation using Inheritance and Aggregation - The Bridge Pattern

Now I want to print details of my Product in various formats for example price tickets or bag labels. My retail operation and Amazon have different rules for how these should be formatted. I have two different *dimensions* of variation, my concrete Product types and the different kinds of printing. 

One solution could be to make a class to handle each pair of variations, for example

- RetailProductPriceTicketPrinter
- RetailProductBagLabelPrinter
- AmazonProductPriceTicketPrinter
- AmazonProductBagLabelPrinter

The problem with this is if I introduce another identity type or another printing requirement, I must create a lot of new classes every time. In fact if there are *n* different product identities and *m* printing requirements, then I will have to produce *n\*m* classes.

The solution is to use the Strategy pattern that handles the *behavioral* variation in printing, combined with the use class inheritance to cope with the *structural* variation in the Product classes.

>  ⚠ Generally Strategies have a single method, but they can have multiple methods. In this example we have multiple methods on the strategy interface, one for handling each kind of product (RetailProduct or AmazonProduct).

The interface:

``` Java
public interface ProductPrinter {

    void print(AmazonProduct product);

    void print(RetailProduct product);
}

```

Make concrete implementations of ProductPrinter interface for PriceTicket and BagLabel


``` Java

public class PriceTicketPrinter implements ProductPrinter{
    @Override
    public void print(AmazonProduct product) {
        System.out.format("Price Ticket for Amazon ASIN:%s Price:%s", product.getAsin(), product.getPrice());
    }

    @Override
    public void print(RetailProduct product) {
        System.out.format("Price Ticket for Retail GTIN:%s Price:%s", product.getGtin(),product.getPrice());
    }
}

public class BagLabelPrinter implements ProductPrinter {
    @Override
    public void print(AmazonProduct product) {
        System.out.format("Bag Label for Amazon ASIN:%s Price:%s", product.getAsin(), product.getPrice());
    }

    @Override
    public void print(RetailProduct product) {
        System.out.format("Bag Label for Retail GTIN:%s Price:%s", product.getGtin(), product.getPrice());
    }
}

```
Now we can extend the `Product` base class with a new `abstract` print() method that takes the abstract `ProductPrinter` type.

``` Java
public abstract class Product {

   //implementation as before

    public abstract void print(ProductPrinter printer);
}
```
The concrete Product implementations now just call the relevant method on the ProductPrinter type.

``` Java
public class AmazonProduct extends Product {
   
    //implementation

    @Override
    public void print(ProductPrinter printer) {
        //do stuff before calling the print implementation
        printer.Print(this); //passes concrete AmazonProduct calls Print(AmazonProduct product)
        //do stuff after calling the print implementation
    }
}

public class RetailProduct extends Product {
   
    //implementation

    @Override
    public void print(ProductPrinter printer) {
        //do stuff before calling the print implementation
        printer.Print(this); //passes concrete RetailProduct, calls Print(RetailProduct product)
        //do stuff after calling the print implementation
    }
}
```

The client code assembles the required variants of product and printer.

``` Java

FullPrice fullPrice = new FullPrice(100.0d);
MinimumPrice minimumPrice = new MinimumPrice(75.0d);
TaxCalculation standardTax = new StandardTax();
Product product = new AmazonProduct(new ASIN("B09P4L33SW"), fullPrice, minimumPrice, standardTax);
ProductPrinter printer = new BagLabelPrinter();
product.print(printer);
// Prints Bag Label for Amazon ASIN:B09P4L33SW Price:120.00

//Change the product to Retail
product = new RetailProduct(new GTIN13(new CompanyPrefix(705353), new ItemReference(135569)), fullPrice, minimumPrice, standardTax);
//replace the BagLabel Printer with PriceTicket Printer
printer = new PriceTicketPrinter();
product.print(printer);
//Prints Price Ticket for Retail GTIN:7053531355692 Price:120.00
```

This design pattern is called the **Bridge** pattern and is used when we two interdependent variations - in our case different concrete products and different printing requirements with an interaction between them.

In our example Product and its subclasses control the structure of a Product and what happens within the abstract `Print(ProductPrinter printer)` method. The various implementation of the `ProductPrinter` interface provide the various print implementations, in our example managing the differences between printing Bag and Price labels.

Whilst not a common pattern, its strength is that it avoids having to produce *n\*m* classes.

- The client can call print() on the abstract Product type passing an abstract ProductPrinter type. The client code remains unchanged with the introduction of new concrete Products or new concrete ProductPrinters.
- If a new concrete Product class is introduced, it just needs to implement the abstract `print` method, and all the implementations of ProductPrinter have to add a new method. 
- If a new concrete ProductPrinter is introduced the new class has to implement `print` methods corresponding to each concrete Product class.
- We are just adding 1 class for each new variation, not *n* or *m* new classes

The original description of the pattern (rather cryptically) was "Decouple an abstraction from its implementation so that the two can vary independently" (Gamma *et al*. 1994 Ch4). The abstract class (in our case Product) is the **abstraction** and the Strategy (in our case the ProductPrinter) is the **implementation**. We have encapsulated the product variations in the ProductClass hierarchy and encapsulated the printer Variations behind a ProductPrinter `interface`. The pattern is the **bridge** between the extensible Product abstraction and variable printing implementation.  

The general form of the Bridge Pattern.

```mermaid
classDiagram
    class Abstraction {
      implementor: Implementor
        operation()*
    }

    <<Abstract>> Abstraction

    class RefinedAbstraction1 {
        operation()
    }

      class RefinedAbstraction2 {
        operation()
    }

    class Implementor {
       operationImplementation()
    }

    <<Interface>> Implementor

    class ConcreteImplementorA {
        operationImplementation()
    }

    class ConcreteImplementorB {
        +operationImplementation()
    }

    Abstraction --> Implementor
    RefinedAbstraction1 --|> Abstraction
      RefinedAbstraction2 --|> Abstraction
    ConcreteImplementorA ..|> Implementor
    ConcreteImplementorB ..|> Implementor

```

``` Java

interface Implementor
{
    void operationImplementation();
}

abstract class Abstraction {
    protected final Implementor implementor;

    public Abstraction(Implementor implementor) {

        this.implementor = implementor;
    }

    public abstract void operation();
}

```

Then use subclassing to create RefinedAbstraction classes

``` Java

class RefinedAbstraction1 extends Abstraction {
    public RefinedAbstraction1(Implementor implementor) {
        super(implementor);
    }

    @Override
    public void operation() {
        //Do something specific to RefinedAbstraction1
        implementor.operationImplementation();

    }
}

class RefinedAbstraction2 extends Abstraction {
    public RefinedAbstraction2(Implementor implementor) {
        super(implementor);
    }

    @Override
    public void operation() {
        //Do something specific to RefinedAbstraction2
        implementor.operationImplementation();
    }
}

```

Create many realizations of the Implementor interface

``` Java

class ConcreteImplementorA implements Implementor{
    @Override
    public void operationImplementation() {
        //Do something specific to A
    }
}

class ConcreteImplementorB implements Implementor{
    @Override
    public void operationImplementation() {
        //Do something specific to B
    }
}
```

Client code can be given any combination of Abstraction and Implementor

``` Java

Implementor implementation = //Any class realizing the Implementor interface
Abstraction abstraction = //Any concreate subclass of Abstraction
abstraction.operation();

```