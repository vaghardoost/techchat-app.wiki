Service redirections means that all received services are forwards to another service and in front service of receiver client message of other service can request back to client from of service redirected.

here for easer explains, service redirected to another service called **sub service** and Acceptor service called **com service**

## why a service redirects?
redirect is very important for a **programmer** and **a person dosen't know what is the programming** some of people can may like have service but it should be have a code or script and when they dont know how we can programming for service,infact it is impossible to have a service.and a programmer should for any service build up a new code and copy that .a programmer can create a lot of service account and create one service and all of thease account redirect to one code.programmer have one code and too many service and a person want to have one of thease service.service connected to a web panel like a book store or personal blog or any scenario may can happens. so redirects it's useful and important.

## redirect rules
- a sub service can not redirect to another service(first need release or remove)
- a com service can not redirect to another service
- a free service can not redirect to a sub service
> sub service can start and login may happening disharmony but there is no limit about that

## example
redirect is **from-server** request and can emit after login.if you do not have code can use this [web panel](http://103.215.221.139:3000/)
a service want to redirect send request redirect to other service and for this need id and email of com service.if a service do not like many service not redirect to that never share email with other person.

for example this is request of redirect
```
{
    "context":"redirect",
    "content":{
        "email":"service@mail.com",
        "id":1000016
    }
{
```
if email and id exists redirect will done.