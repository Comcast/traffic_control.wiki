## Overview

The Traffic Ops API is a collection of API routes designed to help developers manipulate CDN resources programmatically. Each API route consists of an [HTTP method](http://www.restapitutorial.com/lessons/httpmethods.html) and a resource path. When creating API routes, it is important to follow the current conventions represented in the Traffic Ops codebase to ensure consistency and ease of use for API consumers.

## HTTP Methods

The HTTP method is used to convey the intent of the API route. Supported HTTP methods include:

* **POST** (create)
* **GET** (read)
* **PATCH** (modify) <-- not currently supported so use PUT with a full update/replace
* **PUT** (full update/replace)
* **DELETE** (delete)

## Resource path / Route parameters

The resource path identifies the resource or resources to take action on. Some resource paths require route parameters to uniquely identify a resource. Route parameters should only be used with values that uniquely identify a resource. Examples of valid resource paths include:

* **/api/{version}/foos** (identifies a collection of foos)
* **/api/{version}/foos/{id}** (identifies a specific foo by a unique identifier)
* **/api/{version}/servers/{hostname}** (identifies a specific server by a unique hostname)

## Query parameters

Query parameters are commonly used to manipulate an API response. This may include filtering, sorting, etc. Query parameters should be camelcase. Examples include:

* **/api/{version}/foos?status=active** (identifies a collection of active foos)
* **/api/{version}/foos?orderBy=firstName&sort=desc** (identifies a collection of foos sorted by first name, descending)

## API Route

Together the HTTP method and the resource path form an API route. Examples include:

* **POST /api/{version}/foos** (creates a foo)
* **GET /api/{version}/foos** (retrieves a collection of foos)
* **GET /api/{version}/foos/1** (retrieves foo #1)
* **PUT /api/{version}/foos/1** (updates/replaces foo #1)
* **DELETE /api/{version}/foos/1** (deletes foo #1)

If a resource can only exist in relation to another resource, a nested route may be more appropriate:

* **POST /api/{version}/divisions/1/regions** (creates a region for divison #1)
* **GET /api/{version}/divisions/1/regions** (retrieves a collection of regions related to divison #1)
* **GET /api/{version}/divisions/1/regions/1** (retrieves region #1)
* **PUT /api/{version}/divisions/1/regions/1** (updates/replaces region #1)
* **DELETE /api/{version}/divisions/1/regions/1** (deletes region #1)

## Request Payload

A request payload is the JSON sent to the server from the client via a POST or PUT request. GET or DELETE requests normally do not include a request payload. Example:

> POST /api/1.2/foos HTTP/1.1  
> Content-Type: application/json
> 
> { "name" : "bob", "age" : 27, "orgId" : 4 }

## Response Payload

A response payload is the JSON sent to the client from the server via a POST, GET, PUT, or DELETE request. Most successful GET requests contain a response node represented as a hash or an array. Nested objects (i.e. org) should be flattened and include a unique identifier and label if possible. Examples:

<pre>
GET /api/1.2/foos/1 HTTP/1.1  
Content-Type: application/json

{ 
  "response" : { 
    "id" : 1, 
    "name": "bob", 
    "age" : 27, 
    "orgId" : 4,
    "orgName" : "Marketing"
  } 
}
</pre>

<pre>
GET /api/1.2/foos HTTP/1.1  
Content-Type: application/json

{ 
  "response" : [
     { "id" : 1, "name": "bob", "age" : 27, "orgId" : 4, "orgName" : "Marketing" },
     { "id" : 2, "name": "sally", "age" : 32, "orgId" : 5, "orgName" : "Finance" }
  ]
}
</pre>

Successful POST (create) and PUT (update/replace) requests should return the updated (or created) resource as part of the response along with an alerts node represented as an array of messages. Message levels include success, info, warning or error. Examples:

<pre>
POST /api/1.2/foos HTTP/1.1  
Content-Type: application/json

{ 
    "name" : "bob", 
    "age" : 27,
    "orgId" : 4
}

{ 
  "response" : { 
    "id" : 1, 
    "name" : "bob", 
    "age" : 27, 
    "orgId" : 4,
    "orgName" : "Marketing"
  },
  "alerts" : [
     { "level" : "success", "text": "Foo created successfully" }
  ],
}
</pre>

<pre>
PUT /api/1.2/foos/1 HTTP/1.1  
Content-Type: application/json

{ 
    "name" : "bob", 
    "age" : 27,
    "orgId" : 4
}

{ 
  "response" : { 
    "id" : 1, 
    "name" : "bob", 
    "age" : 27,
    "orgId" : 4,
    "orgName" : "Marketing"
  },
  "alerts" : [
     { "level" : "success", "text": "Foo updated successfully" }
  ]
}
</pre>

Unsuccessful POST, GET, PUT, or DELETE requests should return an alerts node represented as an array of messages. Message levels include success, info, warning or error. In addition, an optional response node may be included. Examples:

<pre>
PUT /api/1.2/foos/1 HTTP/1.1  
Content-Type: application/json

{ 
    "name" : "bob"
}

{ 
  "alerts" : [
     { "level" : "error", "text": "name field required" },
     { "level" : "error", "text": "orgId field required" }
  ]
}
</pre>

<pre>
GET /api/1.2/foos/23 HTTP/1.1  
Content-Type: application/json

{ 
  "alerts" : [
     { "level" : "error", "text": "Forbidden. Foo#23 not assigned to user." }
  ]
}
</pre>

## Response Codes

API consumers rely on accurate response codes from the API in order to react accordingly. The TO API currently employs the following HTTP Status Codes.

* **200 - OK** - (The request has succeeded.)
* **400 - Bad Request** (The request was invalid. This response code is common when required fields are unspecified, formatted incorrectly, or invalid filters are requested.)
* **401 - Unauthorized** (The request authentication failed. The credentials that the client supplied were missing or invalid.)
* **403 - Forbidden** (The request credentials authenticated, but the requesting user is not authorized to access the given resource or perform the requested action.)
* **404 - Not Found** (The requested resource does not exist.)
* **500 - Server Error** (The server failed to fulfill the request for any reason not covered with the other status codes.)

## Roles

* It is important to lock down certain API routes to users with elevated permissions. Consider whether or not your API route needs to be limited to users with the Admin or Operations role. Any attempt to access the API route without these permissions should result in a **403 - Forbidden**

## Versioning

* If creating a new API route, use the latest version. (at the moment, the latest version of the API is 1.2)
* If modifying an existing API route, consider the extent of the change and if significant create an issue so an API version upgrade can be discussed.

## Documentation

Without documentation, API consumers won't know how to use the API route. Make sure you write comprehensive documentation for new API routes or update the documentation when changing an API route. Existing API documentation is published [here](http://traffic-control-cdn.net/docs/latest/development/traffic_ops.html#api).

Comprehensive documentation of an API route includes:

* Auth required? yes/no
* Role(s) required
* Route parameters (if applicable)
* Query parameters (if applicable)
* Request payload properties / example (if applicable)
* Response payload properties / example (if applicable)

## Change Log

It is important that any API routes that result in the modification of data (POST, PUT, DELETE) creates a change log entry on success. For example:

```
&log( $self, "Created new user with username: " . $username, "APICHANGE" );
```

## Formatting

Please ensure your code is [formatted properly](http://traffic-control-cdn.net/docs/latest/development/traffic_ops.html#perl-formatting-conventions).

## Other Notes

* Use the plural form of a resource

> /api/users

* Use snake_case in API routes

> /api/foo_bars

* Use camelCase for query parameters

> /api/users?hairColor=brown

* Use camelCase in the JSON sent between the client and server

<pre>
GET /api/1.2/foo_bars/1 HTTP/1.1  
Content-Type: application/json

{ 
  "response" : { 
    "id" : 1, 
    "fullName": "Bob Simpson", 
    "hairColor" : "brown" 
  } 
}
</pre>