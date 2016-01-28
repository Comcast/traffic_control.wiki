## Type Table
* Jan’s proposal is to have 6 types table.
  * each type table will only attach to one table. e.g. server_type
  * possible use constrain-checks for some types. e.g. staticdnsentry
* DeliveryService types are just DNS and HTTP - the rest are attributes for those
* No Edge/Mid type but a Cache type - turn on forward/reverse proxy

## Status Table
* Use constraint-checks instead of table

## Jobs Table
* Remove me
* If we see that we need the job table later down the road we can add it

## ServerCheck Table
* Remove me
* These are operation readiness checks.  It is strictly a page you can look at - nothing happens when a check fails - no one gets notified or anything.

## Server Table
* Define what is in this table
* Would like to build topology based on something other than the profile
  * Would like to have a parent/child relationship
  * Need to know what is actually the Mid/Edge
    * So we know priority to take down servers etc

## CDN Table
* Moving the domain_name parameter to the CDN table

## Delivery Service Table
* Change xml_id to name
* Configurable routing name per DS
* multi field values in a single column need to be broken out and normalized.
  * example: response and request headers
* long description fields - need to be properly named
  * long_desc - used for actual long description of the DS
  * long_desc1 - notes on who requested the DS
  * long_desc2 - contains the service name 

## Profile Params
* remove the ‘,driveLetters' they should be separate rows
* configFile field is over loaded, we should split this out
* Should we keep iso generation functionality?

### Think about
* Profiles have a type not the servers
* Servers should be able to have multiple profiles
  * Hardware Profile Table
    * Hardware Parameter Table
  * Operating System Profile Table
    * Operation System Parameter Table
  * Software Profile
    * Software Parameter Table
* Create a Cachegroup Param table and a DS Param table
* Create a review committee for commits, etc


## Things to Think About
* Currently we only use host_regexp  - should we remove path_regexp and header_regexp?
* ISSUE: surrogate key — how hard would it be to update tables when a key changes

## User Data
* Get rid of contact info for users
* Get Portal its own DB for this data

## General DB Stuff
* foreign key references should always contain `_id` e.g. `something_id`
* table names should always be plural e.g. `server_types`