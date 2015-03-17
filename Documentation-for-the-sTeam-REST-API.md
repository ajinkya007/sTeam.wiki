> Base URL: http://dev-back1.techgrind.asia

> Resource URI: /scripts/rest.pike?request=

## Register

METHOD [POST]

Request URL: http://dev-back1.techgrind.asia/scripts/rest.pike?request=register

#### Query String

request : "register"

#### Request payload

````
{
    "email":"xx@yy.com",
    "password":"temp",
    "password2":"temp",
    "group":"techgrind"
}
````

## Login

Method [GET]

##### Example

````
curl -D- -u temp:temp -X GET -H "Content-Type: application/json" Base URL : http://dev-back1.techgrind.asia/scripts/rest.pike?request=login
````

##### Supply the Authentication headers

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

## Creating Documents

METHOD [PUT]

Request URL: https://dev-back1.techgrind.asia:444/documents/create

##### Parameters

Name | Type | Example
---- | ---- | -------
mode | String | EmptyDocument
object | Number | 1773
env | Number | 1773

##### Example

https://dev-back1.techgrind.asia:444/documents/create?mode=EmptyDocument&object=11773&env=11773

## Uploading Documents

METHOD [POST]

Request URL: https://dev-back1.techgrind.asia:444/scripts/upload.pike

#### Request Payload


https://dev-back1.techgrind.asia:444/home/user_name/object_name


