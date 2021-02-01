Service redirects means that all received requests of services are forwards to another service and in front, receiver service can request back to client from service redirected.In simpler terms all task of a service.In simple terms,responsible all task of a service move to another service

here For easier explain, "service redirected to another service" called **sub service** and "Acceptor service" called **com service**

## why a service redirects?
redirect is very important for a **programmer** and **a person dosen't know what is the programming**.some people may be interested in having a service but it should be have a code or script and when they dont know how we can programming for service,infact it is impossible to have a service.and a programmer should for any service build up a new code and copy that .a programmer can create a lot of service account and create one service and all of thease account redirect to one code.programmer have one code and too many service and a person want to have one of thease service.service connected to a web panel like a book store or personal blog or any scenario may can happens. so redirects it's useful and important.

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

## from-server contexts
There are 4 context about redirection in **"to-server"** requests
- **redirect**:redirect service to another service
- **redirect-list**:get list of services redirect to this service
- **redirect-release**:release this servive from com service
- **redirect-remove**:remove a sub service from this service redirected list

here is json schema of this commands:
### redirect list
```
{
    "context":"redirect-list"
}
```
> send only that and result is all of service redirected to you
### redirect release
```
{
    "context":"release-redirect"
}
```
> send only that and result is if your service redirected then release

### redirect remove
```
{
    "context":"remove-redirect",
    "content":{
        "service":100001
    }
}

