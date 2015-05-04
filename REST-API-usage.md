> Base URL: http://dev-back1.techgrind.asia

> Resource URI: /scripts/rest.pike?request=

## Register

##### Request URL: http://dev-back1.techgrind.asia/scripts/rest.pike?request=register

##### METHOD: POST

##### URL Params

````
request : "register"
````
##### Request payload [JSON]

````
{
    "email":"xx@yy.com",
    "password":"temp",
    "password2":"temp",
    "group":"techgrind"
}
````

## Login

##### Request URL: http://dev-back1.techgrind.asia/scripts/rest.pike?request=login

##### METHOD: GET

##### Example call

````
curl -D- -u temp:temp -X GET -H "Content-Type: application/json" Base URL : http://dev-back1.techgrind.asia/scripts/rest.pike?request=login
````

##### Supplying the Authentication headers

1. Build a string in form of username:password
2. Base64 encode the string
3. Supply an "Authorization" header with content "Basic " followed by the encoded string. For example, the string "temp:temp" encodes to "dGVtcDp0ZW1w" in base64, so you would make the request as follows.

````
curl -D- -X GET -H "Authorization: Basic dGVtcDp0ZW1w" -H "Content-Type: application/json" "http://dev-back1.techgrind.asia/scripts/rest.pike?request=login"
````

> Note: String Generation Snippet

> Ref: community-calendar/src/js/steam.coffee

````
JSON.stringify(Authorization: 'Basic '+window.btoa(userid + ":" + password));
````

## Accessing a Room

##### Request URL: http://dev-back1.techgrind.asia/scripts/rest.pike?request=/home/{{Room-name}}

##### METHOD: GET

#### URL Params

````
request : /home/{{Room-name}}
````

##### Example Call: http://dev-back1.techgrind.asia/scripts/rest.pike?request=/home/Groups.gsoc 

 and the response contains me, inventory (list of documents in this room with their keys) and details of the requested object.
    
## Access a Document in a room

##### Request URL: http://dev-back1.techgrind.asia/scripts/rest.pike?request=/home/{{ Room Name }}/{{ Document Name }}

##### METHOD: GET

##### URL Params

##### Example Call: http://dev-back1.techgrind.asia/scripts/rest.pike?request=/home/Groups.gsoc/test-document 


## Viewing Documents

##### Request URL :  http://dev-back1.techgrind.asia/scripts/rest.pike?request=/home/groups.{{group.name}}/{{document.name}}

(OR)

##### Request URL : http://dev-back1.techgrind.asia/scripts/rest.pike?request=/home/{{user.name}}/{{document.name}}

##### METHOD: GET

##### Response

```
{
    "request-method": "GET",
    "request": "/home/",
    "environment": {
        "links": 0,
        "documents": 20,
        "name": "root-room",
        "oid": 111,
        "path": "",
        "description": "The root room contains system documents.",
        "class": "Room",
        "icon": {
            "name": "type_area.gif",
            "oid": 179,
            "title": "",
            "size": 1256,
            "path": "/images/doctypes/type_area.gif",
            "mime_type": "image/gif",
            "description": "",
            "class": "Document"
        }
    },
    "__version": [
        "2013-07-09-1",
        "20150223 08:04:47"
    ],
    "object": {
        "links": 0,
        "documents": 0,
        "name": "home",
        "oid": 41,
        "path": "/home",
        "description": "",
        "class": "Room",
        "icon": {
            "name": "type_area.gif",
            "oid": 179,
            "title": "",
            "size": 1256,
            "path": "/images/doctypes/type_area.gif",
            "mime_type": "image/gif",
            "description": "",
            "class": "Document"
        }
    },
    "me": {
        "links": 0,
        "fullname": "Janarthanan",
        "documents": 0,
        "vsession": "0",
        "name": "dolftax",
        "oid": 11771,
        "id": "dolftax",
        "path": "/home/dolftax",
        "description": "Student",
        "class": "User",
        "icon": {
            "name": "user_unknown.jpg",
            "oid": 159,
            "title": "",
            "size": 778,
            "path": "/images/doctypes/user_unknown.jpg",
            "mime_type": "image/jpeg",
            "description": "",
            "class": "Document"
        }
    },
    "inventory": [
        {
            "path": "",
            "oid": 8979,
            "name": "todipratik's workarea",
            "icon": {
                "name": "type_area.gif",
                "oid": 179,
                "title": "",
                "size": 1256,
                "path": "/images/doctypes/type_area.gif",
                "mime_type": "image/gif",
                "description": "",
                "class": "Document"
            },
            "description": "todipratiks workroom",
            "class": "Room"
        },
        {
            "links": 0,
            "documents": 4,
            "name": "dolftax's workarea",
            "oid": 11773,
            "path": "",
            "description": "dolftaxs workroom",
            "class": "Room",
            "icon": {
                "name": "type_area.gif",
                "oid": 179,
                "title": "",
                "size": 1256,
                "path": "/images/doctypes/type_area.gif",
                "mime_type": "image/gif",
                "description": "",
                "class": "Document"
            }
        },
        {
            "path": "",
            "oid": 89,
            "name": "guest's workarea",
            "icon": {
                "name": "type_area.gif",
                "oid": 179,
                "title": "",
                "size": 1256,
                "path": "/images/doctypes/type_area.gif",
                "mime_type": "image/gif",
                "description": "",
                "class": "Document"
            },
            "description": "guests workroom",
            "class": "Room"
        },
        {
            "links": 0,
            "documents": 3,
            "name": "techgrind's workarea",
            "oid": 971,
            "path": "/home/techgrind",
            "description": "",
            "class": "Room",
            "icon": {
                "name": "type_area.gif",
                "oid": 179,
                "title": "",
                "size": 1256,
                "path": "/images/doctypes/type_area.gif",
                "mime_type": "image/gif",
                "description": "",
                "class": "Document"
            }
        },
        {
            "links": 0,
            "documents": 3,
            "name": "gsoc's workarea",
            "oid": 8989,
            "path": "/home/Groups.gsoc",
            "description": "",
            "class": "Room",
            "icon": {
                "name": "type_area.gif",
                "oid": 179,
                "title": "",
                "size": 1256,
                "path": "/images/doctypes/type_area.gif",
                "mime_type": "image/gif",
                "description": "",
                "class": "Document"
            }
        },
        {
            "links": 0,
            "documents": 0,
            "name": "sTeam's workarea",
            "oid": 69,
            "path": "/home/sTeam",
            "description": "",
            "class": "Room",
            "icon": {
                "name": "type_area.gif",
                "oid": 179,
                "title": "",
                "size": 1256,
                "path": "/images/doctypes/type_area.gif",
                "mime_type": "image/gif",
                "description": "",
                "class": "Document"
            }
        },
        {
            "links": 0,
            "documents": 3,
            "name": "gsoc's workarea",
            "oid": 8989,
            "path": "/home/Groups.gsoc",
            "description": "",
            "class": "Room",
            "icon": {
                "name": "type_area.gif",
                "oid": 179,
                "title": "",
                "size": 1256,
                "path": "/images/doctypes/type_area.gif",
                "mime_type": "image/gif",
                "description": "",
                "class": "Document"
            }
        }
    ],
    "__date": "20150317 08:27:18"
}
```

.. is the result of http://dev-back1.techgrind.asia/scripts/rest.pike?request=/home/groups.gsoc/test-document

> Note: This assumes the user is already authenticated.

== The following is a work in progress ==

## Creating Room

## Creating Containers

## Creating Documents

## Creating Groups

## Deleting Objects
