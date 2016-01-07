#### What we are trying to do
The current ```MySQL<->Perl/Mojo<-HTML->jQuery-in-browser``` has a number of drawbacks:

1. Perl/mojo is (really) hard to maintain
2. There is a lot of duplicated work maintaining a UI and an API on the server side 
3. The single database support of MySQL is not really open
4. Code conventions (table names, col names, etc) have slipped, and it's not clear anymore what the "proper" way to do things is.

Our proposed solution:
Change to ```PostgreSQL<->golang<-JSON->Angular.JS```

#### Thoughts on PostgreSQL and the conversion from MySQL
So first off, yes... proposal is to move everything from MySQL to PostgreSQL and to not support both databases, but have a migration, and have 1.x use MySQL and 2.x and beyond use PostgreSQL. How is that better just supporting MySQL? The MySQL license is incompatible with ours and PostgreSQL's is not. See https://www.wikivs.com/wiki/MySQL_vs_PostgreSQL for more info. 

We will create a "migration" script that takes the data from MySQL in 1.x and enters it into a 2.x PostgreSQL database with the 2.0 (cleaned up) schema. 


#### Thoughts on golang and "frameworks"
TBD

#### Thoughts about the API
(started by jmitchell and dew)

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

13. Use swagger for API documentation, testing and validation


#### Thoughts on The client
?

#### Conventions 
##### Database
1. Everything in the database is lowercase and snake_case
2. Tables are singular so ```server``` not ```servers```
3. Links (foreign keys) to other tables are with that table name. so ```server``` has a ```cachegroup``` column that links to ```cachegroup.id```, not a ```cachegroup_id``` column.
4. All tables have an sequenced primary key called ```id``` (including the linking tables like ```profile_parameter```)
4. Need to decided on value of created_at and updated_at column

##### API 
See API section
##### Code
TBD

#### TODO / Don't forget:

##### Database / schema cleanup
* Type table usage evaluation
* Nix job* stuff in to something way more simple
* Refactor servercheck table (aa ... bb cols?)
* Rethink To_extensions and how the schema works
* [Profile Parameter cleanup](Profile_Parameter_mess)
* Decide on customer app / system operator app split. Same App, different privs, or different app?
  * From that the user/role definitions will make sense

#### Open issues / Questions
Feel free to add!