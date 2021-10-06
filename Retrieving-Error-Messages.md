we have implemented two methods to get error messages in our project.
* Retrieving Error Messages from database
* Retrieving Error Messages from resource file

## Retrieving Error Messages from database

### Description

We have stored all error messages in database and retrieving it whenever required. We have also implemented caching of error messages.

### Code Snippet

```bash
public class Message
    {
        public Guid MessageId { get; set; }
        public string Code { get; set; }
        public string MessageContent { get; set; }
        public string Language { get; set; }
        public MessageType Type { get; set; }

        public enum MessageType
        {
            Information,
            Error,
            Warning
        }
    }
```


```bash

```


```bash
code
```

```bash
code
```