#### 

#### Thoughts about the API
(mostly by jmitchell and dew)

1. we need support for the GET, POST, PUT, DELETE http verbs where GET = list, POST = create, PUT = update, DELETE = delete
2. An api route should communicate 2 things: the "path" should identify the RESOURCE and the "http verb" should identify the ACTION being taken (on the resource)

  examples:

  ```GET /api/1.2/deliveryServices``` <-- action=list, resource=all delivery services

  ```GET /api/1.2/deliveryServices/:id```  <-- action=list, resource = delivery services where id = :id

3. we want to limit "route parameters" to id only

  Good: ```GET /api/1.2/deliveryServices/:id```
  Bad:  ```GET /api/1.2/deliveryServices/type/:type```

4. Any "filters" (besides id) should be represented as query parameters instead of route parameters.

   Bad:  ```GET /api/1.2/deliveryServices/type/:type```
   Good:  ```GET /api/1.2/deliveryServices?type=4```

   Think of query parameters as the parts of the where clause (if applicable).

   ```select * from deliveryservice where type = 4```

5. In most cases GET, POST, PUT, DELETE should suffice:

  BAD: ```POST /api/1.2/deliveryServices/:id/update```
  GOOD: ```PUT /api/1.2/deliveryServices/:id```

6. However, there will always be exceptions where you want to perform an action that is not a list, create, update or delete in which this is acceptable:

  examples:

  ```POST /api/1.2/deliveryServices/:id/activate```
  ```POST /api/1.2/deliveryserviceSSLKeys/:id/refresh```
  
7. we want to stick to camelCase in the API

   GOOD: ```/api/1.2/deliveryServices```
   BAD: ```/api/1.2/delivery_services```

8. json should be the default, so no need to specify it

  GOOD: ```GET /api/1.2/deliveryServices/:id```
  Not necessary but won't hurt anything: ```GET /api/1.2/deliveryServices/:id.json```

9. Versioning – Need to think about more.

10. Specifying fields would be a nice to have

 ```GET /api/1.2/deliveryServices/:id?fields=xmlId,displayName```

11. We should discuss what response objects should look like:

  ```{
    xmlId: 'steam-dsn',
    type: 1
  }```

  OR 

  ```{
  xmlId: 'steam-dsn',
  type: {
  id: 1,
  name: 'DNS'
    }
  }```

  OR 

  http://tools.ietf.org/html/draft-kelly-json-hal-07 
  
12. Booleans should be presented as true|false instead of 0|1



#### TODO / Don't forget:

[Profile Parameter cleanup](Profile_Parameter_mess)
