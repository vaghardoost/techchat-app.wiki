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
        "link":{"type":"number"}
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

## hs-caption
### schema
```
{
    "type":"object",
    "properties":{
        "id":{"type":"string"},
        "captions":{
            "type":"array",
            "items":{
                "type": "object",
                "properties":{
                    "id":{"type":"string"},
                    "text":{"type":"string"},
                    "link":{"type":"number"}
                },
                "additionalProperties":false,
                "required":["caption"]
            }
        }
    },
    "additionalProperties":false,
    "required":["caption"]
}
```
### example
```
{
   "hs_caption": {
       "captions": [
           {"caption": "Damavand"},
           {"caption": "Sabalan"},
           {"caption": "Sahand"},
           {"caption": "Dena"},
           {"caption": "Binalood"}
        ]
    }
}
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/Screenshot_20210212_155525_farhang.com.techchat.jpg" width=240 height=520/>

## hs-photp-caption
### schema
```
"hs_photo_caption": {
                        "type": "object",
                        "properties": {
                            "id": {
                                "type": "string"
                            },
                            "photos": {
                                "type": "array",
                                "items": {
                                    "type": "object",
                                    "properties": {
                                        "id": {
                                            "type": "string"
                                        },
                                        "url": {
                                            "type": "string"
                                        },
                                        "caption": {
                                            "type": "string"
                                        },
                                        "link": {
                                            "type": "string"
                                        }
                                    },
                                    "additionalProperties": false,
                                    "required": [
                                        "url"
                                    ]
                                }
                            }
                        },
                        "additionalProperties": false,
                        "required": [
                            "photos"
                        ]
                    },
```
### example
```
{
                "hs_photo_caption": {
                    "photos": [
                        {
                            "url": "https://www.fantasticirantravel.com/wp-content/uploads/blog-nature-icon-.jpg"
                        },
                        {
                            "url": "https://www.itto.org/iran/image-bin/damavand-mountain-2027.jpg?fillit=700x420"
                        },
                        {
                            "url": "http://www.persiantourismguide.com/wp-content/uploads/2015/09/Sabalan.jpg"
                        },
                        {
                            "url": "https://www.letsvisitpersia.com/wp-content/uploads/2020/06/jame-mosque-of-isfahan-esfahan-iran-1536x799.jpg"
                        },
                        {
                            "url": "http://www.premierpersia.com/images/articles/20160110-16012319.jpg"
                        }
                    ]
                }
            }
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/SVID_20210212_155809_1.gif" width=240 height=520/>

## photo
### schema
```
"photo": {
                        "type": "object",
                        "properties": {
                            "id": {
                                "type": "string"
                            },
                            "url": {
                                "type": "string"
                            },
                            "caption": {
                                "type": "string"
                            },
                            "link": {
                                "type": "string"
                            }
                        },
                        "additionalProperties": false,
                        "required": [
                            "url"
                        ]
                    },
```
### example
```
{
       "photo": {
            "url": "https://www.itto.org/iran/image-bin/damavand-mountain-2027.jpg?fillit=700x420",
             "caption": "Damavand Mountain"
       }
}
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/Screenshot_20210212_154848_farhang.com.techchat.jpg" width=240 height=520/>

## photo-caption-lg
### schema
```
{
                        "type": "object",
                        "properties": {
                            "id": {
                                "type": "string"
                            },
                            "photo": {
                                "type": "object",
                                "properties": {
                                    "id": {
                                        "type": "string"
                                    },
                                    "url": {
                                        "type": "string"
                                    },
                                    "caption": {
                                        "type": "string"
                                    },
                                    "link": {
                                        "type": "string"
                                    }
                                },
                                "additionalProperties": false,
                                "required": [
                                    "url"
                                ]
                            }
                        },
                        "additionalProperties": false,
                        "required": [
                            "photo"
                        ]
                    }
```
### example
```
{
                "photo_caption_lg": {
                    "photo": {
                        "url": "https://www.itto.org/iran/image-bin/damavand-mountain-2027.jpg?fillit=700x420",
                        "caption": "Damavand Mountain"
                    }
                }
            }
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/Screenshot_20210212_155018_farhang.com.techchat.jpg" width=240 height=520/>

## photo-caption-sm
### schema
```
{
                        "type": "object",
                        "properties": {
                            "id": {
                                "type": "string"
                            },
                            "url": {
                                "type": "string"
                            },
                            "caption": {
                                "type": "string"
                            },
                            "text": {
                                "type": "string"
                            },
                            "link": {
                                "type": "string"
                            }
                        },
                        "additionalProperties": false,
                        "required": [
                            "photo",
                            "caption",
                            "text"
                        ]
                    }
```
### example
```
{
                "photo_caption_sm": {
                    "caption": "Damavand Mountain",
                    "url": "https://www.itto.org/iran/image-bin/damavand-mountain-2027.jpg?fillit=700x420",
                    "text": "Mount Damavand is a 5600-m high, potentially active stratovolcano, the highest peak in Iran and the highest volcano in Asia. Damāvand has a special place in Persian mythology and folklore"
                }
            }
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/Screenshot_20210212_155307_farhang.com.techchat.jpg" width=240 height=520/>

## slider
### schema
```
{
                        "type": "object",
                        "properties": {
                            "id": {
                                "type": "string"
                            },
                            "photos": {
                                "type": "array",
                                "items": {
                                    "type": "object",
                                    "properties": {
                                        "id": {
                                            "type": "string"
                                        },
                                        "url": {
                                            "type": "string"
                                        },
                                        "caption": {
                                            "type": "string"
                                        },
                                        "link": {
                                            "type": "string"
                                        }
                                    },
                                    "additionalProperties": false,
                                    "required": [
                                        "url"
                                    ]
                                }
                            }
                        },
                        "additionalProperties": false,
                        "required": [
                            "photos"
                        ]
                    }
```
### example
```
{
        "id": "000",
        "content": [
            {
                "slider": {
                    "photos": [
                        {
                            "url": "https://www.fantasticirantravel.com/wp-content/uploads/blog-nature-icon-.jpg"
                        },
                        {
                            "url": "https://www.itto.org/iran/image-bin/damavand-mountain-2027.jpg?fillit=700x420"
                        },
                        {
                            "url": "http://www.persiantourismguide.com/wp-content/uploads/2015/09/Sabalan.jpg"
                        },
                        {
                            "url": "https://www.letsvisitpersia.com/wp-content/uploads/2020/06/jame-mosque-of-isfahan-esfahan-iran-1536x799.jpg"
                        },
                        {
                            "url": "http://www.premierpersia.com/images/articles/20160110-16012319.jpg"
                        }
                    ]
                }
            }
        ]
    }
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/SVID_20210212_155925_1.gif" width=240 height=520/>

## pro-caption
### schema
```
{
                        "type": "object",
                        "properties": {
                            "id": {
                                "type": "string"
                            },
                            "captions": {
                                "type": "array",
                                "items": {
                                    "type": "object",
                                    "properties": {
                                        "caption": {
                                            "type": "object",
                                            "properties": {
                                                "id": {
                                                    "type": "string"
                                                },
                                                "caption": {
                                                    "type": "string"
                                                },
                                                "bold": {
                                                    "type": "boolean"
                                                },
                                                "size": {
                                                    "type": "number"
                                                },
                                                "center": {
                                                    "type": "boolean"
                                                },
                                                "italic": {
                                                    "type": "boolean"
                                                },
                                                "link": {
                                                    "type": "string"
                                                }
                                            },
                                            "additionalProperties": false,
                                            "required": [
                                                "caption"
                                            ]
                                        },
                                        "photo": {
                                            "type": "object",
                                            "properties": {
                                                "id": {
                                                    "type": "string"
                                                },
                                                "url": {
                                                    "type": "string"
                                                },
                                                "caption": {
                                                    "type": "string"
                                                },
                                                "link": {
                                                    "type": "string"
                                                }
                                            },
                                            "additionalProperties": false,
                                            "required": [
                                                "url"
                                            ]
                                        }
                                    },
                                    "additionalProperties": false,
                                    "oneOf": [
                                        {
                                            "required": [
                                                "caption"
                                            ]
                                        },
                                        {
                                            "required": [
                                                "photo"
                                            ]
                                        }
                                    ]
                                }
                            }
                        },
                        "additionalProperties": false,
                        "required": [
                            "captions"
                        ]
                    }
```
### example
```
{
        "id": "000",
        "content": [
            {
                "pro_caption": {
                    "captions": [
                        {
                            "caption": {
                                "caption": "Title",
                                "size": 23,
                                "bold": true,
                                "italic": true
                            }
                        },
                        {
                            "caption": {
                                "caption": "Non amet id laboris non do esse amet cillum minim labore. Ad est qui do in duis ullamco minim velit aliqua eu ut in cillum excepteur. Anim dolor irure consequat amet ipsum nisi. Ea ea eu elit incididunt mollit occaecat occaecat. Occaecat duis minim mollit culpa cillum culpa esse.Excepteur nisi aute in qui deserunt aliquip eiusmod deserunt enim Lorem occaecat non. Est aliqua occaecat in et eiusmod anim sit Lorem tempor aliquip duis eiusmod reprehenderit id. Commodo consequat ea esse ullamco excepteur aliqua elit in elit anim dolor. Aliquip Lorem amet adipisicing officia tempor dolore qui aliquip dolore incididunt Lorem. Esse nulla incididunt quis cupidatat esse proident reprehenderit dolor. Velit occaecat enim esse ut duis aliqua pariatur."
                            }
                        },
                        {
                            "photo": {
                                "url": "https://www.itto.org/iran/image-bin/damavand-mountain-2027.jpg?fillit=700x420",
                                "caption": "Laboris fugiat cillum aute cillum ea officia mollit ut fugiat sunt eiusmod velit elit."
                            }
                        }
                    ]
                }
            }
        ]
    }
```
### result
<img src="https://github.com/vaghardoost/techchat-app/blob/main/Screenshot_20210212_160501_farhang.com.techchat.jpg" width=240 height=520/>
