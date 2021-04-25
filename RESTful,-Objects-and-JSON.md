## HTTP

HTTP stands for [Hyper Text Transfer Protocol](https://developer.mozilla.org/en-US/docs/Web/HTTP). It is a set of rules that enable us to send any kind of hypermedia document: json, xml, txt, html or even a movie over the internet.

## Client-Server

**Client** - sends a **request**. Usually it is a browser (website client), but can be any running program (android app, desktop app).

**Server** - receives a request and sends a **response** back to the client. Usually consists of: one ore more computers and database(s).

Client by itself has nothing and is only able to request something: page (html), styling (css), code (js), data (json). The exact file formats will differ, but the idea of requesting something from a server and getting a response back is the same in almost all scenarios.

## Web Service

[Web Service](https://en.wikipedia.org/wiki/Web_service) is what you can call a server. It is one or more computers hosted somehwere on the internet for one purpose only- process client requests.

### REST

[REST](https://searchapparchitecture.techtarget.com/definition/RESTful-API) has a scary definition- REpresentational State Transfer. Though in a nutshell, it is a kind of web service which serves a JSON.

REST is the most common kind of web service and therefore will be the focus for the rest of this chapter.

#### Locating Resources

Locating resources in REST is very intuitive. A resource will sit on a server in any case, let's say `mycoolserver.com`. Along with a web service, a client (website) might also be hosted on that server. Therefore, it's often a good idea to suffix REST part with `/api` in order to segregate api from a website. Here is how to do typical REST query:

- `mycoolserver.com/api/people`- gets all people;
- `mycoolserver.com/api/people/tom`- gets person named "tom"
- `mycoolserver.com/api/people/tom/pets`- gets all pets which Tom has.

As you can see, REST allows us to neately provide endpoints for both different and related resources.

### SOAP

[SOAP](https://www.w3schools.com/xml/xml_soap.asp) or Simple Object Access Protocol- is a kind of web service which serves XML.

This is an old one and mostly no longer used format for the new web services, therefore we will not talk much about it in the future.

## Request

[HTTP request method or a verb](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)  is used to specify a kind of request. Here is a list of the most common ones.

All HTTP requests require a URL- a link to a server and endpoint which can process the request. Some requests also support sending a body- for example a text for a server to save.

### Body

Request body is something which is usually sent with [POST](#POST), [PUT](#PUT) or [PATCH](#PATCH) requests. It is usaully a JSON or XML. These days, the dominating request body format is JSON.

Let's say we have 2 people. One of them is Tom- male, 28 years, id 1. Another one is Juliet- female, 26 years, id 2. Tom has a single pet- a dog named Mouser, however it is not known what pets does Juliet have. You need to store them both in a request body.

#### JSON

[JSON](https://en.wikipedia.org/wiki/JSON) - stands for JavaScript Object Notation. It's the most lightweight way of transfering structured data. 

`{}`- marks an object  
`""`- property name or its text(or date) value  
`[]`- array  
`:`- property:value delimeter
`,`- property seperator
`null`- unknown

For example, representing Tom and Juliet in json looks like this:

```json
[
    {
        "Id": 1,
        "Name": "Tom",
        "Gender": "Male",
        "Age": 28,
        "Pets": [
            {
                "Type": "Dog",
                "Name": "Mouser"
            }
        ]
    },
    {
        "Id": 2,
        "Name": "Juliet",
        "Gender": "Female",
        "Age": 26,
        "Pets": null
    }
]
```

JSON does not support comments. If you really need to write one, you can always use an ignored field, for example `"_comment": "this is not very recommended"`.

#### XML

[XML](https://en.wikipedia.org/wiki/XML) - stands for Extensible Markup Language. It's the file format used most widely in request body prior to JSON. It does have way more overhead, because of the way tags are organized and for the fact that it supports more than just having data in it (there is a capability of running actual scripts inside).

XML is very similar to HTML in that every property has an opening and a closing tag and a value in between. Like this: `<mytag>My value</mytag>`.

For example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<People>
   <Person>
      <Id>1</Id>
      <Age>28</Age>
      <Gender>Male</Gender>
      <Name>Tom</Name>
      <Pets>
         <Pet>
            <Name>Mouser</Name>
            <Type>Dog</Type>
         </Pet>
      </Pets>
   </Person>
   <Person>
      <Id>2</Id>
      <Age>26</Age>
      <Gender>Female</Gender>
      <Name>Juliet</Name>
      <Pets null="true" />
   </Person>
</People>
```

As you can see for yourself, the XML format is taking up way more characters (419) compared to the JSON one (332).

### GET

Gets a specified resource. Requests using [GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/GET) should only retrieve data.

#### Example

GET https://myfancyserver.com/people

Gets all people.

### POST

Submits an entity to the specified resource, often causing a change in state or side effects on the server. Sending [POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST) twice often results in a duplicate. Usually used for creating a resource.

#### Example

POST https://myfancyserver.com/people

```json
[
    {
        "Id": 3,
        "Name": "Domiiii",
        "Gender": "Female",
        "Age": 25,
        "Pets": null
    }
```

Creates a new person.

### PUT

Applies **full modifications** (replaces existing values with values from payload) to a resource. Sending [PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PUT) multiple times should result in the same outcome (update with the same values). Usually used for updating a resource.

#### Example

PUT https://myfancyserver.com/people/1

```json
{
    {
        "Name": "Tom",
        "Gender": "Male",
        "Age": 30,
        "Pets": []
    }
}
```

Updates person of Id 1- they no longer have any pets and their age is now 30.

### PATCH

Applies **partial modifications** to a resource. Running [PATCH](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/PATCH) multiple times maybe either yield the same results or not.

#### Example

PUT https://myfancyserver.com/people/1

```cs
{
    "Age": 31
}
```

Sets the age of a person of id 1 to 31.

### DELETE

Deletes the specified resource. Running [DELETE](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/DELETE) twice should result in an error.

#### Example

DELETE https://myfancyserver.com/people/3

Deletes person with Id 3.

## Postman

Is a tool to send HTTP requests. You can [download it for free here](https://www.postman.com/downloads/).

