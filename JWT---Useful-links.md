# Resources
### About JSON Web Tokens (JWT)
[Introduction](https://jwt.io/introduction)  
[Get JWT Handbook](https://auth0.com/resources/ebooks/jwt-handbook)  
[JWT on Wikipedia](https://en.wikipedia.org/wiki/JSON_Web_Token)  
[JWT Debugger](https://jwt.io#debugger-io)  

### Barebones demo with Express and jsonwebtoken
[Simple Tutorial](https://auth0.com/learn/token-based-authentication-made-easy/)  
[Simple repo](https://github.com/blackslate/JWT_demo/blob/main/server.js)   
[Simple REPL](https://repl.it/join/ptfgytpb-blackslate)  

### Tutorial: Creating an Authorization header with Postman
[Tutorial](https://dev.to/loopdelicious/using-jwt-to-authenticate-and-authorize-requests-in-postman-3a5h)  
[Tutorial repo](https://github.com/auth0-blog/nodejs-jwt-authentication-sample)  
[Test Collection](https://documenter.getpostman.com/view/3232248/auth0-nodejs-jwt-auth/7LnAi4o)  

[Managing Postman Environments](https://learning.postman.com/docs/sending-requests/managing-environments/)  
[Postman JavaScript Reference](https://learning.postman.com/docs/writing-scripts/script-references/postman-sandbox-api-reference/#the-pm-object)  
[Online Workspace](https://web.postman.co/workspace/My-Workspace~a0ad5cb8-7770-45f5-8942-7ade1e2143bb/collection/14136191-8add891b-658e-4001-bbdf-d7637469c4b8?ctx=documentation)  

### npm 
[express](https://www.npmjs.com/package/express)  
[jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)  
[express-jwt](https://github.com/auth0/express-jwt) 
[base64url](https://www.npmjs.com/package/base64url)  
[jws](https://www.npmjs.com/package/jws)  
[jwa](https://www.npmjs.com/package/jwa)  

# Concepts
[Encryption vs Encoding](https://danielmiessler.com/study/encoding-encryption-hashing-obfuscation/)  
[Stateless vs Stateful](https://blog.dreamfactory.com/stateful-vs-stateless-web-app-design/)  

# Effort vs Talent
Carol Dweck:  
[The Effect of Praise on Mindsets](https://www.youtube.com/watch?v=TTXrV0_3UjY)  
[A Study on Praise and Mindsets](https://www.youtube.com/watch?v=NWv1VdDeoRY)  

# Challenge
Create a barebones HTML page that uses [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) to retrieve a quote from http://localhost:3001/api/protected/random-quote. (This page is served by the app you used for the Postman tutorial).

Tips:
* The [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) object allows you to send requests to a server from a page in a browser, and to add headers to the request.
* Use [open('POST', url) and send(params)](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/setRequestHeader) to pass username and password and retrieve a token
* Use [setRequestHeader](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/setRequestHeader) to add the token to the quote request.

<details><summary>Cheat</summary>
<p>

[Suggested solution](https://github.com/blackslate/JWT_sampler)

</p>
</details>
