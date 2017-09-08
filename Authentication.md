# Uberbooking uses a JWT based user authentication using JWT bearer authentication middleware

I used this repo as a basis for my own code: https://github.com/Longfld/ASPNETcoreAngularJWT
There is plenty of material on the web about how to do that, some useful links may be:
* https://pioneercode.com/post/authentication-in-an-asp-dot-net-core-api-part-3-json-web-token
* http://youknowriad.github.io/angular2-cookbooks/stateless-authentication.html
* https://jwt.io/introduction/

So basically each time the front-end wants to request information to the .Net Core 2 back-end it should also send a Token in the Request Header. This token represents the user information and it will be used to authenticate each request. Each token has an expiration time.

To get a token you need to make a request to **POST /api/TokenAuth/** with a body like:
```
{
	email:'user1@something.com',	
	password:'user1psd'
}
```

The Reponse will be something like:
```
{
    "state": 1,
    "msg": null,
    "data": {
        "requertAt": "2017-09-08T18:03:03.274738-05:00",
        "expiresIn": 2400,
        "tokeyType": "Bearer",
        "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6InVzZXIxQHNvbWV0aGluZy5jb20iLCJJRCI6IjAiLCJuYmYiOjE1MDQ5MTE3ODMsImV4cCI6MTUwNDkxNDE4MywiaWF0IjoxNTA0OTExNzgzLCJpc3MiOiJNeUlzc3VlciIsImF1ZCI6Ik15QXVkaWVuY2UifQ.ylhtvdxZFruhlK_Bx7PGBvqCOKaVSHt04lllPzyhgcg4eh11dFk-4HipbmdIL48lbpnW994Zv_C44doykBAlxuBjYi3IZrEZMboaFr6x837zM1GV1pp-dtEDwa1Kcd3yHxjfBpMNMhEkOOO8zrLyROd4dR1PDhgN1sDaun8oBTDdfIREvsKpfVKJyh3ZfSUOKdbLSwvGk51mQFncswuoyoAeR75QkfkyxVKgLJ1t5vix9CWQ7Z8o6HvKwO1AQo0DgFbuzCJh_VHld2uDfIh-BX_ndvAXCrzb0cB7tf5IOxyZooArmJhiYrLzFedOrSwshQz2oTUgJd5A8x0TEJ3RMQ"
    }
}
```
Then on each follow up call you need to pass in the Header of the requests:
** Authorization: Bearer BEARER_TOKEN.**

For this example would be: **Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1b......**


# ISSUES
Whenever you restar the focking web server your prior token will not be useful any longer. So, if we put a Load Balancer in front of the webapi servers the tokens can't be shared between them.
We need a way to authenticate the user using an external authentication JWT method. Maybe Kong? https://getkong.org/about/