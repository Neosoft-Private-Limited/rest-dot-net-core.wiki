
### Description

It’s a best practice to confirm the email of a newly registered event. So, admin should get an email notification whenever an event would be created. To use email service, here we will use **SendGrid** email service. SendGrid is a cloud-based SMTP provider that allows you to send email without having to maintain email servers, and it is easy to host using Microsoft Azure cloud as well. 

### NuGet Packages
We need to install **SendGrid** package from NuGet Package Manager.

### Code Snippet

appsettings.json file has specified the values for the _FromAddress_, the _ApiKey_, and the _FromName _as key-value pairs.
` "EmailSettings": {
    "FromAddress": "apoorvrane@gmail.com", //gill@test.com
    "ApiKey": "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", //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
    "FromName": "Gill" //Gill
  },`

```bash
 "EmailSettings": {
    "FromAddress": "apoorvrane@gmail.com", //gill@test.com
    "ApiKey": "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", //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
    "FromName": "Gill" //Gill
  },
```


### Demo

Demo video to get the clear result view of above implemented module.

[![Email](https://user-images.githubusercontent.com/80381121/131610890-64e6f273-da39-430c-b2f3-67ccc105d87b.png)](https://user-images.githubusercontent.com/80381121/131332892-e4e1637f-8bdf-4f2e-945b-a7344025791e.mp4)


### Reference Links 
***