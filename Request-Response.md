
### Description

**Describing Responses**

An API specification needs to specify the responses for all API operations. Each operation must have at least one response defined, usually a successful response. A response is defined by its HTTP status code and the data returned in the response body and/or headers. 

An API can respond with various media types. JSON is the most common format for data exchange, but not the only one possible. It contains
* **HTTP Status Codes** -Under responses, each response definition starts with a status code, such as 200 or 404. An operation typically returns one successful status code and one or more error statuses.
* **Response Body** - The schema keyword is used to describe the response body.
Here response body defines _Success Status_, _Message_, _Error(if any)_ and _Data_.

![RequestResponse1](https://user-images.githubusercontent.com/80381121/131999166-a313c858-7c08-450b-930b-2768395b30f1.png)

**Response That Returns a File** - An API operation can return a file, such as an image or PDF.

![RequestResponse3](https://user-images.githubusercontent.com/80381121/132000154-ac154a79-e785-4706-b587-b2671212daf6.png)

**Describing Request Body**

The POST, PUT and PATCH requests can have the request body (payload), such as JSON or XML data. In Swagger terms, the request body is called a body parameter. 
Many APIs transmit data as an object, such as JSON. Schema for an object should specify _type: object_ and properties for that object. For example, the
Event/POST operation with this JSON body:

![RequestResponse2](https://user-images.githubusercontent.com/80381121/131999184-d392b8b6-5923-4409-b3b6-0e05b3d34d27.png)

### Code Snippet
Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged.


### Demo

Demo video to get the clear result view of above implemented module.

[![Request Response](https://user-images.githubusercontent.com/80381121/131610890-64e6f273-da39-430c-b2f3-67ccc105d87b.png)](https://user-images.githubusercontent.com/80381121/131469304-e031a300-af55-4e29-bf6c-7c1686bbd426.mp4)


### Reference Links 
***