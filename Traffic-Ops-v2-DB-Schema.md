## The below links may be stale. Use the [Traffic Control 3](Traffic Control 3) pages for new features and plans after the Postgres migration

## Type Table
* Jan’s proposal is to have 6 types table.
  * each type table will only attach to one table. e.g. server_type
  * possible use constrain-checks for some types. e.g. staticdnsentry
* DeliveryService types are just DNS and HTTP - the rest are attributes for those
* No Edge/Mid type but a Cache type - turn on forward/reverse proxy

## Status Table
* Use constraint-checks instead of table

## Jobs Table
* Currently the only jobs are "purge" jobs so rename to purge_jobs?
* If we see that we need a job table for other jobs consider adding a jobs table later

## ServerCheck Table
* Remove me
* These are operation readiness checks.  It is strictly a page you can look at - nothing happens when a check fails - no one gets notified or anything.

## Server Table
* Define what is in this table
* Should this table be renamed to Caches and ONLY contain cache servers? If so, where do the other servers go? I.e. Riak, Influx, etc.
* Would like to build topology based on something other than the profile
  * Would like to have a parent/child relationship
  * Need to know what is actually the Mid/Edge
    * So we know priority to take down servers etc

## Cache Groups Table
* Currently you can add servers from multiple CDNs into a cachegroup. Although flexible, I think this causes confusion. Add cdn_id FK to cachegroup table and enforce only servers from the same CDN can exist in cachegroup.

## CDN Table
* Moving the domain_name parameter to the CDN table
* Get rid of "ALL" CDN. If we rename Server table to Cache table and find another place for Riak, Influx, etc. Then there is probably no need for an "ALL" CDN.

## Delivery Service Table
* Change xml_id to name
* Configurable routing name per DS
* multi field values in a single column need to be broken out and normalized.
  * example: response and request headers
* long description fields - need to be properly named
  * long_desc - used for actual long description of the DS
  * long_desc1 - notes on who requested the DS. maybe rename to notes?
  * long_desc2 - contains the service name <-- should go away imo. we should already have a field for service name.
* currently this table has many fields specific to http or dns delivery services. maybe 2 tables is warranted? i.e. Http_deliveryservice and dns_deliveryservice...something to think about.

## DeliveryService_Server Table
* currently only contains Edge caches assign to a DS. this is confusing. Either rename it to deliveryservices_edgecaches or include ALL caches assigned to a DS including mids.

## Users Table
* remove contact details?
* remove token?

## Tenants table
* this is a new table containing "tenants". For example, the XYZ Corporation might have 2 delivery services on the CDN. XYZ Corporation is the "tenant".

## Tenants_DeliveryServices table
* a new table required to map delivery services to tenants.

## Tenants_Users table
* this is a new table required to scope content for certain users to the tenants assigned to the user. See Thoughts on Roles / Permissions [https://github.com/Comcast/traffic_control/wiki/Traffic_Ops_20#thoughts-on-roles--permissions]

## Logs 
* rename to change_logs to clarify the intent of the table?

## Profile Params
* remove the ‘,driveLetters' they should be separate rows
* configFile field is over loaded, we should split this out
* Should we keep iso generation functionality?

## Roles
* Do we need this table anymore or will roles be enforced by PostGres? Something to discuss.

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
* implement natural keys
* Use booleans instead of 0|1
* Eliminate the use of "magic numbers". For example, ds.qStringIgnore and ds.protocol can currently be 0, 1 or 2 where each has a special meaning.
* foreign key references should always contain `_id` e.g. `something_id`
* table names should always be plural e.g. `server_types`