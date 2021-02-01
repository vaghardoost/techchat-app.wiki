Datapack is the main part of this system. datapack is a json that service send to client and application first validation that after that create in the form of a scroll of views.

Datapack json has some rules and json schema.datapack is a json and this json has 4 key and 2 key of them is optional
- **id**: is name of datapack.it useful when client request back to a service and show what datapack clicked
- **env**: shortened enviroment mean background color or image _(optional)_
- **input**: each service has an input section similar to "messengers" at the bottom of its page.this is an array of arrays and show what button pinned bottom and if datapack has not input key inout text only create on bottom of service page _(optional)_
- **content**: The most important part of the datapack.it list of view to show data.

### example
a soild validate datapack
```
{
    "id":"main-service",
    "input":[["key #1"],["key #2"]],
    "env":{
        "color":"#FFFFFF"
    }
    "content":[]
}
```

# content
At this time,there is **8** type of content in techchat app.

Every content has a property called **"link"**.value of this property is id of another service if a content has that and client tap on this,client content automatically open that service id.
## caption
### schema
```
{
    "type": "object",
    "properties":{
        "id":{"type":"string"},
        "text":{"type":"string"},
        "link":{"type":"string"}
    },
    "additionalProperties":false,
    "required":["caption"]
}
```
### example
```
{
   "caption":{
      "text":"hello world",
      "id":"caption"
   }
}
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/img/hello%20world.jpg"/>