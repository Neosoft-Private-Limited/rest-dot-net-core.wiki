Clean Architecture is a software architecture intended to keep the code under control without all tidiness that spooks anyone from touching a code after the release. The main concept of Clean Architecture is the application code/logic which is very unlikely to change, has to be written without any direct dependencies. So it means that if I change my framework, database, or UI, the core of the system(Business Rules/ Domain) should not be changed. It means external dependencies are completely replaceable.

There are four layers of clean architecture,
* **Domain**
* **Application**
* **Infrastructure**
* **User Interface**

![Cleanarch](https://user-images.githubusercontent.com/80381121/132321466-f08ab7f0-d129-4a86-8970-20174bf27800.png)

In Clean architecture, the **Domain** and **Application** layers remain at the center of the design which is known as the **Core** of the system.

### Domain

The domain layer contains enterprise logic, entities, enums, exceptions, interfaces. Enterprise logic can be shared across many systems.

### Application

the Application layer contains business logic and types. The business logic will typically only be used within the system.

**Core** should not be dependent on data access and other infrastructure concerns so those dependencies are inverted. This is achieved by adding interfaces or abstractions within **Core** that are implemented by layers outside of Core. For example, if you wanted to implement the _Repository_ pattern you would do so by adding an _interface_ within **Core** and adding the _implementation_ within **Infrastructure**.

All dependencies flow _inwards_ and Core has no dependency on any other layer. Infrastructure and Presentation depend on Core, but not on one another.

### Infrastructure
### User Interface