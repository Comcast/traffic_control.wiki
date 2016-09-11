## The below links may be stale. Use the [Traffic Control 3](Traffic Control 3) pages for new features and plans after the Postgres migration

## Decisions from last meeting
* moving from mySQL to postgreSQL
* migration strategy - hard cutover to go/postgreSQL/angular - aiming for Q3
  * we will use a script to cut over the db
    * this script will map to the new data schema
    * will be run on cutover
    * feature parody
* Pull Requests - must submit go test cases, go doc, and swagger doc
* Have the DB do most of the work using views
* No frameworks - use the generation tool as a jump off point
  * Generate new db code but only add changes - don’t overwrite entire code base because we will lose custom code
* API Documentation - use Swager UI
* Versioning - don’t use ‘.’ e.g. ‘2.0’ use ‘v2'

## API
* we voted on plural
  * e.g. /api/servers /api/servers/:id
* all urls to be lowercase and underscores
  * e.g. /api/delivery_services
* versioning should have no ‘.'
  * v1, v2, etc
  * versioning should not roll with the software
* No generic filtering.  We will decide on an as needed bases.
  * e.g. servers table - list by location or cache group but not by interface_name
  * if you want a filter added you must provide a good use case
* Pagination -  will revisit in v3
* stats api calls will now go to ‘api/v2/stats'
  * e.g. '/api/v2/stats/delivery_services'
* When doing an update must post entire object
* Using Hal for linking
* Documentation
  * User docs stays on RST on website
  * API docs use Swagger Docs
  * Developer docs use goDoc
* goTests
* Variables
  * Integers should be ints not strings
  * Bool should be true/false

## Database
* updated_at will use the ‘last updated function'
* created_at will default to time.now

##Action Items
* [ ] Phil - to mock using surrogate keys  
* [ ] Phil - to prototype the Type table  
* [X] Rob & Phil - Explore methods vs functions  
  * After seeing Phil's demo we have decided to move forward with methods.  
* [ ] Phil & Jackie - refactor profile and parameter tables  
* [ ] Jackie & Brian - demo puppet/hiera  
* [ ] Jan - remove ServerCheck table and clean up code  
* [ ] Jan - remove Jobs table and clean up code  
* [ ] Jeff - check if we can get iso generation for free somewhere else in Comcast  
* [ ] Dan & Jeremey - prototype the Role/User schema
* [ ] Jackie & Mark - prototype the DS table refactor