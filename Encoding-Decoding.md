### Why do we need the data-protection system?
Data Security Expectation is simple, my data should be secure between server round trips, even if there is a un-trusted client call. so after server round trip server should have assurance that data is untouched. in short we need a Authentic data transfer.
The data-protection system is a set of cryptography APIs used by ASP.NET Core to encrypt data that must be handled by an untrusted third-party.


**Encoding** is the process of putting a sequence of characters such as letters, numbers and other special characters into a specialized format for efficient transmission.

**Decoding** is the process of converting an encoded format back into the original sequence of characters. 

Encoding and decoding are used in data communications and storage.

### NuGet Packages

* **Microsoft.AspNetCore.DataProtection.Abstractions** - it is the core namespace.
* **Microsoft.AspNetCore.DataProtection.Extensions** - it is used to take advantages of additional APIs that which is not belong to core packages.