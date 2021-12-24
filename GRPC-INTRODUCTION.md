# Introduction to Grpc
gRPC is a modern, light-weighted, open-source and high-performing Remote Procedure Call system. It works across any environment and was developed by Google in 2015. The first letter of gRPC denotes Google.

It can effectively connect services and supports modern methods such as load balancing, tracing, health checking, and authentication.

gRPC makes use of HTTP/2 for transporting data streams between remote computers. And for processing the data, Google has developed protocol buffers, which are simple text files with extension ‘.proto’.

# What is Grpc?
gRPC is developed by Google on top of RPC.
gRPC uses HTTP/2 under the covers as its transfer protocol and makes use of the benefits of HTTP/2.

gRPC uses Protocol Buffers (Protobuf), Google’s mature open source mechanism for serializing structured data (although it can be used with other data formats such as JSON). Since HTTP/2 relies on the transferred data being binary encoded protobuf plays a very important role for gRPC.

gRPC supports code-generation for many of the most popular programming languages. This can be done as we can easily define services using Protobuf and generate client-side and server-side code based on that definition. In microservices, we may have one service written in Java (the server) and the other one in Python (the client), with gRPC’s code generation we can define our service in Protobuf and generate the stub for both Python and Java easily and we do not have to worry about the contract and the communication between the two application, we can just make use of the generated code and access the methods on server-side as if it was a method defined in client’s codebase. This feature makes gRPC a great option to consider for microservices architecture where polyglot architectures are usually chosen.

![grpc](https://user-images.githubusercontent.com/42858836/147329770-eaad63c8-f8c4-43f2-94e7-98d1a4a2a8cc.png)
# The main benefits of gRPC are:
* Modern, high-performance, lightweight RPC framework.
* Contract-first API development, using Protocol Buffers by default, allowing for language agnostic implementations.
* Tooling available for many languages to generate strongly-typed servers and clients.
* Supports client, server, and bi-directional streaming calls.
* Reduced network usage with Protobuf binary serialization.

# These benefits make gRPC ideal for:
* Lightweight microservices where efficiency is critical.
* Polyglot systems where multiple languages are required for development.
* Point-to-point real-time services that need to handle streaming requests or responses.

# GRPC WORKFLOWS
There are four steps involved in the gRPC workflows. Here are they -
1. Definition of the service contract: In the first step, the communicating service has to be set up with the basic input parameters and return types which can be utilized to call remotely.
2. Generation of gRPC code: Using the .proto file, gRPC special compilers generate the working code with the required classes and methods for the appropriate target language.
3. Implementation of server: Taking the preferred programming language of the user, the server-side code will be implemented.
4. Creation of client stub that is used to call the services.

`syntax = "proto3";`

`option csharp_namespace = "GrpcGreeter";`

`package greet;`

`// The greeting service definition.`
`service Greeter {`
  `// Sends a greeting`
  `rpc SayHello (HelloRequest) returns (HelloReply);`
`}`

`// The request message containing the user's name.`
`message HelloRequest {`
  `string name = 1;`
`}`

`// The response message containing the greetings.`
`message HelloReply {`
  `string message = 1;`
`}`