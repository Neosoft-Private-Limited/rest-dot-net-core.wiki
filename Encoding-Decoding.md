### Why do we need the data-protection system?
Data Security Expectation is simple, my data should be secure between server round trips, even if there is a un-trusted client call. so after server round trip server should have assurance that data is untouched. in short we need a Authentic data transfer.
The data-protection system is a set of cryptography APIs used by ASP.NET Core to encrypt data that must be handled by an untrusted third-party.


**Encoding** is the process of putting a sequence of characters such as letters, numbers and other special characters into a specialized format for efficient transmission.

**Decoding** is the process of converting an encoded format back into the original sequence of characters. 

Encoding and decoding are used in data communications and storage.

### NuGet Packages

* **Microsoft.AspNetCore.DataProtection.Abstractions** - it is the core namespace.
* **Microsoft.AspNetCore.DataProtection.Extensions** - it is used to take advantages of additional APIs that which is not belong to core packages.

### Code Snippet

Use of Data protection is really simple, we just need to import **AspNetCore.DataProtection** namesapce, and to protect the data we need to use **Protect()** method as shown below,

![Security1](https://user-images.githubusercontent.com/80381121/133088149-d1878ff7-9b18-4a92-b795-55f4e851c1d8.png)

 ```bash
public class EventVmCustomMapper : ITypeConverter<Event, EventListVm>
    {
        private readonly IDataProtector _protector;

        public EventVmCustomMapper(IDataProtectionProvider provider)
        {
            _protector = provider.CreateProtector("");
        }
        public EventListVm Convert(Event source, EventListVm destination, ResolutionContext context)
        {
            EventListVm dest = new EventListVm()
            {
                EventId = _protector.Protect(source.EventId.ToString()),
                Name = source.Name,
                ImageUrl = source.ImageUrl,
                Date = source.Date
            };
            return dest;
        }
    }
```

 (To use protect() method we need to create data protector using data protection provider) that's it.


![Security2](https://user-images.githubusercontent.com/80381121/133088161-498a8444-a693-4f9f-98ff-499f79f8d251.png)
