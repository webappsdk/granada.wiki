# C++ REST SDK OAuth 2.0 server

This article proposes an **implementation of an authorization server in C++ using C++ REST SDK (Casablanca) based on the The OAuth 2.0 Authorization Framework specifications** [1].

*"OAuth defines four grant types: Authorization Code, Implicit, Resource Owner Password Credentials, and Client Credentials. It also provides an extension mechanism for defining additional grant types."* [1] The proposed authorization server in this article implements the first two methods: "Authorization Code Grant" and "Implicit Grant", the other two are not implemented due to use and security reasons.

I present two coded examples one using native C++ objects to store data and another using Redis data structure server. The first option in my opinion must only be used for testing purposes, I strongly recommend the use of Redis.

I used **sessions for managing resource access level**. I recommend reading these previous articles: [Standard structure for C++ REST SDK servers](https://github.com/webappsdk/granada/wiki/Standard-structure-for-CPP-REST-SDK-servers), and the one on sessions: [C++ REST SDK sessions](https://github.com/webappsdk/granada/wiki/Sessions-in-CPP-REST-SDK).

## Contents

* Code
* Example case
* Authorization Code Grant
* Implicit Grant
* Clients and Users registration
* Sessions.
* C++ REST SDK (Casablanca) integration
* * Classes
* * Oauth 2.0 Controller
* * * Creation
* * * GET POST DELETE methods
* * Resource server
* * Server configuration properties
* * Example
* Conclusions
* References

## Code

* [OAuth 2.0 server](https://github.com/webappsdk/granada/tree/master/Release/samples/granada/oauth2-server)
* [Reference Documentation](https://github.com/webappsdk/doc/tree/master/granada/html).

This code has been tested on Linux and MacOS X. The server using [Redis](http://redis.io/) uses [Alex Nekipelov Redis client library](https://github.com/nekipelov/redisclient).

## Example case

*"A user owns messages posted on a board (for example a Twitter user). One day the user starts using an external application called client (example: Twitpic), this application needs to have access to the user's resources (his/her messages, contacts etc.). For having that access the client will need the authorization of the user. That is why Twitpic will use the Authorization server of Twitter so users can give permissions over their resources."*

In the example case above we have introduced what we call roles in the Oauth 2.0 framework:

**Client**: Application requesting access to the user resources.
**Resource owner**: The user.
**Authorization server**: The server issuing access tokens to the client after successfully authenticating the resource owner and obtaining authorization.
**Resource server**: The server hosting the protected resources [,the user's resources], capable of accepting and responding to protected resource requests using access tokens. [1]

There are different ways for a user to authorize access to his/her resources to an application. I'm going to present two of them: The Authorization Code Grant and the Implicit Grant. 

## Authorization Code Grant

In this pattern client will request a code by the intermediation of the user. Once it has a code the client will be able to request access tokens to access the user's resources.

The authorization code provides a few important security benefits, such as the ability to authenticate the client, as well as the transmission of the access token directly to the client without passing it through the resource owner's user-agent and potentially exposing it to others, including the resource owner.[1] 

![Authorization Code Grant Schema](https://github.com/webappsdk/doc/blob/master/granada/resources/img/oauth2-authorization-code-grant.gif)
*Authorization Code Grant flow.*

