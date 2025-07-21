# Ports and Adaptors

We can now look at dependencies from an architectural standpoint. Architectural means looking at a higher level of abstraction than the individual class or a small group of classes, but instead think about whole sets of classes that work together to achieve a higher level of functionality.

Define *application** code to mean the 'business logic', the classes and methods that implement the core of the application.

TODO: This might be better to call this the domain code to align with clean architecture.

To be useful, our application needs to deal with technology for things like user interfaces, databases, files, REST APIs. Define the application + these technologies = the **system**.

This is a dependency problem. If we take a direct dependency on these technologies, a change such as changing the database we are using or changeing our REST API structure could require a change in the application code.

We want an architecture that

- Prevents taking any direct dependencies on these technologies. The application code is written without reference to any particular technology or platform. The application is technology-agnostic.

- This means that changes to a technology (such as changing the database the application uses or the operating system it runs on or the credit card provider it uses to take payments) used by the application does not cause the application to change in any way.

- This means that we can use using different technologies to interact with the application, so the same application code is used by (for example) a REST API or a command line interface.

The application has provided interfaces that define the services offered by the application. The application realizes the interfaces.

The application defines required interfaces that define the services needed by the application.

The application communicates with external actors via ‘ports’ which embodies the purpose of the conversation between the application and an external actor (an actor is anything with behavior, whether hardware, software, a person, or an organization).

A primary or driving port a 1..* provided interfaces, a secondary or driven port has 1..* required interfaces.

For every external actor that requires is an adapter exists that adapts the external actor to the port - a GUI for a user, code for a test harness, command line interface for a batch process, an external API for an external company. Adaptors are primary/driving adaptors, or secondary/driven adaptors

Most applications have only two ports, a user port and a database port, however this is not necessarily true. Drawing the architecture as an inside and outside draws attention to the fact that the application (inside) is communicating with things on the outside, and that all outside entities are identical from the point of view of the application.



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

