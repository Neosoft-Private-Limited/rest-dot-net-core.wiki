The **Flow of Control** begins at the **controller**, moves through the **use case**, and then winds up executing the **presenter**.

The flow of control can be understood by following diagram, 

![FlowControl](https://user-images.githubusercontent.com/80381121/132514242-452bfc15-700a-49db-8151-1c6857a2b23b.png)

### Get All Categories Flow of Control

* A request is received by the _CategoryController_ then the _GetAllCategories_ action is invoked.

* The flow of control begins at the controller, moves through the use case, and then winds up executing the presenter(In _Clean Architecture_ terms, the _WebUI_ would be the _presentation layer_).

* Then the _Use Case(Application-specific business rules)_ needs to call the _presenter_ by using a great design pattern, **Mediator**. It has two great benefits that fit really well with the Clean Architecture:

   1. Objects delegate their interaction to a mediator object instead of interacting with each other directly.
   1. It should be possible to change the interaction between a set of objects independently.


* The _GetAllCategories_ use case asks the repositories about the Catogories. It will call the query _GetCategoriesListQueryHandler_.

* Then the HTTP response message will be build by Base Response.
* The _CategoryController_ asks the presenter for the current response.



