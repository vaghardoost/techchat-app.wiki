Data exchange between the server and the service is usually done for service settings. if service started before, another script or code can do login and emit message to **"to-server"** listener of server.if a script logged in to a service only have premission to send data to server and not client.also the clients request has not receive.
## service to server request schema
```
{
    "type":"object",
    "properties":{
        "context":{"type":"string"},
        "message":{"tyep":"string"},
        "content":{"type":"object"}
    },
    "additionalProperties":false,
    "required":["context"]
}
```
### explain properties:
- **context**: task or the reason of request
- **message**: message of request to explains for some context (optional)
- **content**: data of request may some context dose not has content (optional)

for example change name request it like this:
```
{
    "context":"update-name",
    "content":{
        "name":"new name"
    }
}
```
## context
- **redirect** : redirect or forward all client messages to another service 
- **redirect-release** : if this service redirected to another service release the service _(no content)_
- **redirect-list** : list of services redirected to this service _(no content)_
- **redirect-remove** :  remove a redirected service to this service
- **retoken** : change service token _(no content)_
- **update-description** : change service info descrption
- **update-name** : change service info name
- **update-username** : change service info unique name
- **find-service-username** : search username and find that by unique name
- **update-color** : change service info color theme
- **datapack** : test validate a datapack

> each context has content schema except no content contexts