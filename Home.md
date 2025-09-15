# 6G5Z0059 Software Design and Architecture 2025-26

This resource is a companion to the Manchester Metropolitan University Department of Computing and Mathematics **Software Design and Architecture Module (DTS)** (6G5Z0059).

## Pre-requisites
The examples are in Java, so you will need Java programming knowledge to the level of Advance Programming (6G5Z0041) and an Integrated Development Environment.

We have used Java for this module as we want to concentrate on design issues and do not want to spend time introducing a new language - however the material we will cover is equally applicable for use in other object-oriented programming languages (C# and C++ for example).

Any examples and labs for the design part of the module are command-line applications, rather than using any GUI or Web frameworks. Again this because we want to concentrate on design, without having to spend time on the technicalities of a particular UI framework.

## Terminology
We cannot discuss software design without a common understanding of the terminology. When we introduce terms (special words or names that are common in the field), they will be in **bold**.

Java language keywords will be formatted like this: `keywords`.

There is no single standards body or agency the set or defines these terms precisely (sorry) therefore you might find different names in books and papers that mean the same thing. We have tried to include some alternative names in the material.

-	For generic software design and modelling terms our reference for naming is the Unified Modeling Language Specification (Object Management Group, 2017)
-	For Java specific terminology our reference is the Java® Language Specification (Oracle, 2024).
-	Where there is a conflict between UK English and US English spelling, we will use the US version as US English is most common in the software engineering.

## Principles and Patterns

We might wish that designing and writing software was just a matter of following a set of rules. Instead, software design deals with principles and patterns.

A **Principle** in software engineering is a guideline or a best practice. Understanding and being able to apply the principles will help you make better choices in your software design by following the principle. We are covering the **SOLID** principles written up in a series of books such as Martin and Martin (2007).

A **Design Pattern** is more practical than a principle. Design patterns are general, reusable solutions to common problems encountered during software design. The patterns we cover here were originally defined in Gamma *at al,* (1994).

Design Patterns provide a template or blueprint for solving common design problems. They are expressed in diagrams and code and provide a starting point for adaptation to your specific problem.

# Advice
We have included some **advice** in the material. It is our opinion but is not definitive - every coding and design problem has its own context and forces driving the design, the unique combination of which determines the best design.

> ☑ (U+2611) means that we are advising on things you generally should do.
>
> ☠ (U+2620) means that we are advising on things you generally should *not* do, or at least be very careful about.
>
> ⚠ (U+26A0) means this is a point to pay special attention to or a point of interest. This could be something that causes confusion or something to be aware of that may have undesirable consequences.

# References

These are the references we used when creating this material. All references are available either online or through the MMU Library. Books are available through the University subscription to O'Reilly (https://go.oreilly.com/manchester-metropolitan-university).

Bock, David (no date). The Paperboy, The Wallet, and The Law Of Demeter* Available at: https://www2.ccs.neu.edu/research/demeter/demeter-method/LawOfDemeter/paper-boy/demeter.pdf (Accessed  2024-07-01).

British Standards Institution (2023) *BS ISO/IEC 25010:2023: Systems and software engineering. Systems and software Quality Requirements and Evaluation (SQuaRE). Product quality model.*  Available at: https://bsol-bsigroup-com (Accessed: 2024-07-01).

Cockburn, A. and Paz, J.M.G. de (2025) Hexagonal Architecture Explained: How the Ports & Adapters architecture simplifies your life, and how to implement it. Humans and Technology Inc. *NB this is not available through the library.*

Evans, E. (2003) *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley Professional.

Fowler, M. (2002) Patterns of Enterprise Application Architecture. Addison-Wesley Professional.

Fowler, M. (2003) *UML Distilled : a Brief Guide to the Standard Object Modeling Language, Third Edition*. Addison-Wesley Professional.

Fowler, M. and Beck, K. (2019) *Refactoring : improving the design of existing code*. Second edition. Boston: Addison-Wesley.

Gamma, E., Helm, R., Johnson, R. and Vlissides, J (1994) *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.

GS1 (2024), *GS1 General Specifications Release 24.0*. Available at: https://www.gs1.org/standards/barcodes-epcrfid-id-keys/gs1-general-specifications (Accessed 2024-07-01)

Hombergs, T. (2023) *Get your hands dirty on clean architecture*. Second edition. Birmingham, UK: Packt Publishing Ltd.

Martin, R. C. (2018) *Clean Architecture: A craftsman's guide to software structure and design*. Boston: Prentice Hall.

Martin, R.C. and Feathers, M.C. (2009) *Clean code : a handbook of agile software craftsmanship*. Upper Saddle River, NJ: Prentice Hall.

Martin, R.C. and Martin, M. (2007) *Agile Principles, Patterns, and Practices in C♯*. Upper Saddle River, NJ: Prentice Hall.

Object Management Group (2017) *Unified Modeling Language Specification Version 2.5.1.* Available at: https://www.omg.org/spec/UML

Oracle (2025) *The Java® Language Specification Java SE 24 Edition*. Available at: https://docs.oracle.com/javase/specs/jls/se24/html/index.html

Parnas, D.L. (1972) 'On the criteria to be used in decomposing systems into modules', *Communications of the ACM*, 15(12), pp. 1053–1058. Available at: https://doi.org/10.1145/361598.361623.

Thomas, D. and Hunt, A. (2020) *The Pragmatic Programmer*. 2nd Edition. Pearson Education.
