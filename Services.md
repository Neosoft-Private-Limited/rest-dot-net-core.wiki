For server-side assets, an abstract service base type is generated. The base type contains the definitions of all the gRPC calls contained in the .proto file. Create a concrete service implementation that derives from this base type and implements the logic for the gRPC calls. For the greet.proto, the example described previously, an abstract GreeterBase type that contains a virtual SayHello method is generated. A concrete implementation GreeterService overrides the method and implements the logic handling the gRPC call.

```c#
public class GreeterService : Greeter.GreeterBase
{
    private readonly ILogger<GreeterService> _logger;
    public GreeterService(ILogger<GreeterService> logger)
    {
        _logger = logger;
    }

    public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
    {
        return Task.FromResult(new HelloReply
        {
            Message = "Hello " + request.Name
        });
    }
}
```
# BloomRPC

BloomRPC aims to provide the simplest and most efficient developer experience for exploring and querying your GRPC services. Install the client, select your protobuf files and start making requests! No extra steps or configuration needed.

# Demo:

[
![service](https://user-images.githubusercontent.com/42858836/147358556-fd106fd3-3512-4b98-9d20-c7fdd0b444db.png)](https://user-images.githubusercontent.com/42858836/147355227-b28d540b-a777-4c50-812d-4fe397532a22.mp4)
