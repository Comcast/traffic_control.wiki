## Type Table
* [ ] Jan’s proposal is to have 6 types table.
  * each type table will only attach to one table. e.g. server_type
  * possible use constrain-checks for some types. e.g. staticdnsentry
* [ ] Phil to re-work the type table
* DeliveryService types are just DNS and HTTP - the rest are attributes for those
* No Edge/Mid type but a Cache type - turn on forward/reverse proxy

## Status Table
* Use constraint-checks instead of table

## Jobs Table
* [ ] Jan to get rid of Job table and to have an active purge table
* If we see that we need the job table later down the road we can add it

## ServerCheck Table
* [ ] Jan to drop this table and clean up code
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
* Configurable routing name per DSy

## Things to Think About
* Currently we only use host_regexp  - should we remove path_regexp and header_regexp?
* ISSUE: surrogate key — how hard would it be to update tables when a key changes

## User Data
* Get rid of contact info for users
* Get Portal its own DB for this data

## General DB Stuff
* foreign key references should always contain `_id` e.g. `something_id`
* table names should always be plural e.g. `server_types`