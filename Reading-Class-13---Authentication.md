* In the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request.
* HTTP Basic authentication (BA) implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages; rather, HTTP Basic authentication uses standard fields in the HTTP header, removing the need for handshakes.
* Basic authentication is usually used in conjunction with https.
* JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
*  Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties.
* JWT is handy for authentication and information exchange.
* JWT consist of three parts, separated by dots: header, payload, and signature.
* The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HMAC SHA256 or RSA.
* The payload contains the claims. There are three types of claims: registered, public, and private claims.
* To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.