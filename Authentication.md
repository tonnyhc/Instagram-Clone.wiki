# Server side authentication
Using Django rest framework's built in authentication (TokenAuthentication)
Where when the user tries to log in and the credentials provided are valid e.g username/password, the server sends a JSON response with the Authentication Token and some other user data.

# Client side authentication
When the user logs in successfuly in the API and the token is sent. It is stored in the local storage and used to authorize the user from the client to the server.
