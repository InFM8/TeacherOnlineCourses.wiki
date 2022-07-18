JSON Web Token (JWT)

*  Users will start by authenticating with a username and password managed by Auth0.
*  Once authenticated, the client will receive a [JWT](https://jwt.io/introduction/) representing an access token.
*  The client will include the access token in the authorization header of every request to a secure endpoint.
*  The server will validate the access token and determine if it has the right permissions, using the information within the token.

For more [info](https://auth0.com/blog/spring-boot-authorization-tutorial-secure-an-api-java/).