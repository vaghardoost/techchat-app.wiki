# start service

This wiki is for programming services here we know about that how we can have a service!
first you need make a service inside of techchat server. service account work by email and if you have email you can go <a href="http://103.215.221.139:3000/" target="_blank">service manager</a> and register a new service.this is not only way to register a new service you can use your own code and connect to server then login and do settings.
after that server see your request and send an email to your email address and that contain an id and a token.

your service account have 3 properties

- Email
- ID
- Token

service **ID** is public and all messaging between the service and the server is done with ID. service **Email** is little secret and use for redirecting message between services, and service **Token** is secret and it's like password of service.

## Connect Codes To Service
For connecting to server first need setup security after that has 2 way
- login
- start service

The login was described above.start service meaning code connected to service and can recieve data, process, and send data.if a code start a service in fact no another code can start the same service again.but another code and do login.

After start the service, any client that sends a request for that service will be redirected to that code and that code can do request back.

> There is no limit for programming language.each programming language can support **socket.io** can be a code for manage service.

## example
### solid json

after setup security a code emit "start-service" with thease content
```
{
   "id":100001,
   "token":"0b25b8cd85685185a6ae08a0b555d52fd56c6babc8d39c7910"
}
```
if id and token was true then server request back
```
{
  context: 'start-service',
  result: true,
  message: 'connect to service successful',
  content: {
    id: 100003,
    token: '0b25b8cd85685185a6ae08a0b555d52fd56c6babc8d39c7910',
    email: 'example@mailserver.com',
    description: 'this is new lego service',
    name: 'lego service',
    username: null,
    redirect: []
  }
}
```