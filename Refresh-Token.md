
### Description
Refresh tokens are credentials that can be used to acquire new access tokens. When access tokens expire, we can use refresh tokens to get a new access token from the authentication component. The lifetime of a refresh token is usually set much longer compared to the lifetime of an access token.
Unlike access tokens, refresh tokens are intended for use only with authorization servers and are never sent to resource servers.

Now, we are going to introduce the refresh token to our authentication workflow:
![RefreshTokenWorkflow](https://user-images.githubusercontent.com/80381121/131812399-f6ffedd2-9a21-4459-9930-091b09b247c9.png)

1. First, the client authenticates with the authentication component by providing the credentials.
2. Then, the authentication component issues the access token and the refresh token.
3. After that, the client requests the resource endpoints for a protected resource by providing the access token.
4. The resource endpoint validates the access token and provides a protected resource.
5. Steps 3 & 4 keeps on repeating until the access token expires.
6. Once the access token expires, the client requests a new access token by providing the refresh token.
7. The authentication component issues a new access token and refresh token.
8. Steps 3 through 7 keeps on repeating until the refresh token expires.
9. Once the refresh token expires, the client needs to authenticate with the authentication server once again and the flow repeats from step 1.

### Code Snippet
Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged.

[![Refresh Token](https://user-images.githubusercontent.com/80381121/131610890-64e6f273-da39-430c-b2f3-67ccc105d87b.png)](
https://user-images.githubusercontent.com/80381121/131802049-5f4c8263-505a-4343-aa9b-0527d6899a61.mp4)


### Reference Links 
***