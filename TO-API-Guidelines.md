## Overview

The TO API is a collection of API routes designed to help developers manipulate CDN resources programmatically. Each API route consists of an [HTTP method](http://www.restapitutorial.com/lessons/httpmethods.html) and a resource path. When creating API routes, it is important to follow the current conventions represented in the TO codebase to ensure consistency and ease of use for API consumers.

## HTTP Methods

The HTTP method is used to convey the intent of the API route. Supported HTTP methods include:

* **POST** (create)
* **GET** (read)
* **PUT** (update/replace)
* **PATCH** (partial update/modify)
* **DELETE** (delete)

## Resource path / Route parameters

The resource path identifies the resource or resources to take action on. Some resource paths require route parameters to uniquely identify a resource. Route parameters should only be used with values that uniquely identify a resource. Examples of valid resource paths include:

* **/api/{version}/foos** (identifies a collection of foos)
* **/api/{version}/foos/{id}** (identifies a specific foo by a unique identifier)
* **/api/{version}/servers/{hostname}** (identifies a specific server by a unique hostname)

## Query parameters

Query parameters are commonly used to manipulate an API response. This may include filtering, sorting, etc. Examples include:

* **/api/{version}/foos?status=active** (identifies a collection of active foos)
* **/api/{version}/foos?orderBy=name&sort=desc** (identifies a collection of foos sorted by name, descending)

## API Route

Together the HTTP method and the resource path form an API route. Examples include:

* **POST /api/{version}/foos** (creates a foo)
* **GET /api/{version}/foos** (retrieves a collection of foos)
* **GET /api/{version}/foos/1** (retrieves foo #1)
* **PUT /api/{version}/foos/1** (updates/replaces foo #1)
* **PATCH /api/{version}/foos/1** (partially updates/modifies foo #1)
* **DELETE /api/{version}/foos/1** (deletes foo #1)

If a resource can only exist in relation to another resource, a nested route may be more appropriate:

* **POST /api/{version}/foos/1/bars** (creates a bar for foo #1)
* **GET /api/{version}/foos/1/bars** (retrieves a collection of bars related to foo #1)
* **GET /api/{version}/foos/1/bars/1** (retrieves bar #1)
* **PUT /api/{version}/foos/1/bars/1** (updates/replaces bar #1)
* **PATCH /api/{version}/foos/1/bars/1** (partially updates/modifies bar #1)
* **DELETE /api/{version}/foos/1/bars/1** (deletes bar #1)

## Request Payload

A request payload is the JSON sent to the server from the client via a POST, PUT or PATCH request. GET or DELETE requests normally do not include a request payload. Example:

> POST /api/1.2/foos HTTP/1.1  
> Content-Type: application/json
> 
> { "name" : "bob", "age" : 27 }

## Response Payload

A response payload is the JSON sent to the client from the server via a POST, GET, PUT, PATCH or DELETE request. Most successful GET requests contain a response node represented as a hash or an array. Examples:

<pre>
GET /api/1.2/foos/1 HTTP/1.1  
Content-Type: application/json

{ 
  "response" : { 
    "id" : 1, 
    "name": "bob", 
    "age" : 27 
  } 
}
</pre>

<pre>
GET /api/1.2/foos HTTP/1.1  
Content-Type: application/json

{ 
  "response" : [
     { "id" : 1, "name": "bob", "age" : 27 },
     { "id" : 2, "name": "sally", "age" : 32 }
  ]
}
</pre>

Most POST, PUT, PATCH or DELETE requests or unsuccessful GET request should contain an alerts node represented as an array of messages. Examples:

<pre>
PUT /api/1.2/foos/1 HTTP/1.1  
Content-Type: application/json

{ 
  "alerts" : [
     { "level" : "success", "text": "User updated" }
  ]
}
</pre>

<pre>
PUT /api/1.2/foos/1 HTTP/1.1  
Content-Type: application/json

{ 
  "alerts" : [
     { "level" : "error", "text": "Username field required" },
     { "level" : "error", "text": "Email field required" }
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
