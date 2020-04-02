 related to this EPIC #6  
`As an administrator I want to authenticate with my mail and password so that I access to my administration`

### Business Rules:
#### Back:
- API: 
```curl
/assosuite/api/authentication/authorized
```
- request authentication payload 
```json
{"mail" : "administrator@assosuite.fr",
" password" : ""}
```
- admin information should be stored in mongodb and the appli is initialized with it on launching
- need POJO  should contains : _username_, _password_, encodedPassword, role (for now SUPERADMIN, that has all authorities)
- POJO extends Adherent parent class and add password field and role
- Use a JWT authentication to give access to the administrator
- on request on the API above  following response is returned:
 ```json
{"mail" : "administrator@assosuite.fr",
"role":"SUPERADMIN"}
```
- on bad credentials  spring security throw a badcredential exception.
- should customize default BadCredentialException from spring 

#### Front:
url- 
```bash
https://local.assosuite.com/
```
- modal displayed see maquette 
- need Login component:
**state** ==> username, password
- add an authentication service 
- password is provided at build of backend 
- on error credentials show a messages in red "bad credentials " in the modal of authentication
- both field username and password required

### Resources:
- https://www.springboottutorial.com/spring-boot-react-full-stack-with-spring-security-basic-and-jwt-authentication
- - We need to respect some rules for our security , see here https://restfulapi.net/security-essentials/
- https://grobmeier.solutions/spring-security-5-jwt-basic-auth.html

- https://dzone.com/articles/integrating-spring-boot-and-react-with-spring-secu-1
- https://www.codementor.io/@hantsy/protect-rest-apis-with-spring-security-and-jwt-ms5uu3zd6
- https://howtodoinjava.com/spring-boot2/security-rest-basic-auth-example/
https://medium.com/@ziatheonlyone/spring-rest-api-part-3-spring-security-basic-authentication-3fd20342745b


**Use cases** : 
*  Use the URL dedicated to Assos_suite to connect to the app, then you will be on the first page that propose to you the use of the email and the password of the Administrator
*  Then you click on "SE CONNECTE" to be connected as ADMIN