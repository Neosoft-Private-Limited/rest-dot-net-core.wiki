

**Unit testing** plays a very important role in making the software more maintainable. Unit tests involve **_testing a part of an application in isolation from its infrastructure and dependencies_**. It tests one small piece of functionality in a microservice. The unit represents a unit of work – usually a single method in our code.
A controller unit test avoids scenarios such as _filters_, _routing_, and _model binding_.

![TestCase1](https://user-images.githubusercontent.com/80381121/132640329-39cd1c6b-7e9a-4408-acbe-5c787e4e6239.png)

The test pyramid illustrates that you should have a few _UI tests_, many _Integration tests_, and even more _Unit tests_.