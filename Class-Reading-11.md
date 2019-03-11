# Basic access authentication
* is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request.
*  In basic HTTP authentication, a request contains a header field of the form Authorization: Basic <credentials>, where credentials is the base64 encoding of id and password joined by a colon.

## Security
* The BA mechanism provides no confidentiality protection for the transmitted credentials.
* Basic Authentication is typically used in conjunction with HTTPS to provide confidentiality.

# What is JSON Web Token?

* JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.

## When should you use JSON Web Tokens?

* Authorization: This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. 

* Information Exchange: JSON Web Tokens are a good way of securely transmitting information between parties.

### What is the JSON Web Token structure?
* In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:

* Header
* Payload
* Signature

### How do JSON Web Tokens work?
* In authentication, when the user successfully logs in using their credentials, a JSON Web Token will be returned.
