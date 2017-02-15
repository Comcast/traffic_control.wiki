#### What we are trying to do
The current MySQL<->Perl/Mojo<-HTML->jQuery-in-browser has a number of drawbacks:

1. Perl/mojo is (really) hard to maintain
2. There is a lot of duplicated work maintaining a UI and an API on the server side 
3. The single database support of MySQL is not really open
4. Code conventions (table names, col names, etc) have slipped, and it's not clear anymore what the "proper" way to do things is.

Our proposed solution:
Change to PostgreSQL<->[PostgREST](http://postgrest.com/)+<->Angular.JS


#### Feature Parity 
Not all features in TO 1.0 are being used... Some can be removed from TO because there are off the shelf tools that do the function better, some can be removed because they never really worked, and we found other ways to get the job done, and some were a bad idea from the beginning. Going through them menu-item by menu-item:

| Feature  | 3.0           | Notes                        |
|-----------|---------------------------|------------------------------|
| Health->Table View |![](http://traffic-control-cdn.net/docs/latest/_images/good.png) | | 
| Health->Graph View| ![](http://traffic-control-cdn.net/docs/latest/_images/bad.png)| Move all graphs and dashboards to Grafana, and just link from TO|
|Health->Server Checks| ![](http://traffic-control-cdn.net/docs/latest/_images/info.png)| Current status is broken, and the backing database schema is very ugly. Need to discuss more.|
| Health->Daily Summary| ![](http://traffic-control-cdn.net/docs/latest/_images/bad.png)| Move all graphs and dashboards to Grafana, and just link from TO|
| | | |
|Deliveryservices | ![](http://traffic-control-cdn.net/docs/latest/_images/good.png) | Some details are going to change, but we need CRUD for delivery services
| DS->Federation | ![](http://traffic-control-cdn.net/docs/latest/_images/good.png) | |
| | | |
| Servers | ![](http://traffic-control-cdn.net/docs/latest/_images/good.png) | | 
| Servers->Upload CSV| ![](http://traffic-control-cdn.net/docs/latest/_images/good.png) || 
||||
|Parameters->* |  ![](http://traffic-control-cdn.net/docs/latest/_images/info.png) | Parameter table is getting an overhaul. |
||||
| Generate ISO |  ![](http://traffic-control-cdn.net/docs/latest/_images/info.png) | Need to discuss more. Is this really used? Aren't there smarter ways to achieve this? | 
| Queue Updates |  ![](http://traffic-control-cdn.net/docs/latest/_images/info.png) | Config state machine will make this obsolete? | 
| DB Dump |  ![](http://traffic-control-cdn.net/docs/latest/_images/info.png) | Very handy, but is it needed in the TO UI? (I think so)| 
| Snapshot CRConfig |  ![](http://traffic-control-cdn.net/docs/latest/_images/info.png) | Config state machine will make this obsolete? | 
| Invalidate Content  |![](http://traffic-control-cdn.net/docs/latest/_images/good.png) ||
|Manage DNSSEC Keys |![](http://traffic-control-cdn.net/docs/latest/_images/good.png) ||
||||
| Misc->* |![](http://traffic-control-cdn.net/docs/latest/_images/good.png) | With the below exceptions|
| Misc->Hardware| ![](http://traffic-control-cdn.net/docs/latest/_images/bad.png)| Too Dell specific, and too messy. Not part of core TO functionality|
| Misc->ASNs| ![](http://traffic-control-cdn.net/docs/latest/_images/bad.png)|Need a way to do this that other people can understand|
| Misc->Data Types| ![](http://traffic-control-cdn.net/docs/latest/_images/info.png)| Reviewing type table usage|
||||
| Change Log| ![](http://traffic-control-cdn.net/docs/latest/_images/good.png)| |
|Help->* |![](http://traffic-control-cdn.net/docs/latest/_images/bad.png)| Really start using the release notes tab? |

#### PostgREST as the API
![](http://traffic-control-cdn.net/images/to_3_arch_v1.png)

#### Thoughts on Roles / Permissions 

Rethink how roles are implemented. Consider a role a grouping of api endpoints. Ex: Admin role can use all api endpoints, Ops role can use a subset of api endpoints...etc, etc. See how functions are grouped by roles here as an example: https://codex.wordpress.org/Roles_and_Capabilities

#####Roles proposal:

######6 roles

* Super Admin - Can do everything across all delivery services
* Ops Admin - Can do almost everything across all delivery services
* Ops Read-only - Can view everything across all delivery services

* Tenant Admin - Can do everything within the scope of their assigned delivery services
* Tenant Ops - Can do everything a Tenant Admin can do, but can't CRUD Sub-Tenants or Users
* Tenant Read-Only - Can view everything within the scope of their assigned delivery services, can create reports and notifications 

Note: If you login as LDAP, you'll be assigned the Ops Read-Only role

Note: No "disallowed" role. Instead user.active can be true|false

######Requirements:

* A tenant table
* A tenant_id FK in the deliveryservices table
* A User <--> Tenants join table to assign Tenants to users (only necessary for Tenant* roles)
* Multiple roles for a user is possible. Even having a different role for each tenant is possible. example:

```Cindy | Tenant Admin | Tenant1```

```Cindy | Tenant Read-Only | Tenant2```

* Ryan's requirements [Tenant Hierarchy and Role Assignment](https://docs.google.com/document/d/1kPw45vcqJfR3b_xmXMUxy9ibhWvuBJhZ7xWoi3JlC6E/edit?usp=sharing)


######Nice to have:
 
Hierarchy of tenants. example:

* Parent Tenant
  * Child Tenant1
  * Child Tenant2

```Cindy | Tenant Admin | Parent Tenant```

^^ this means Cindy is a Tenant Admin of Parent Tenant, Child Tenant1 and Child Tenant2




#### Thoughts on the client (TO UI)

The current Perl/Mojo<-HTML->jQuery-in-browser implementation of Traffic Ops tightly couples a significant portion of data processing with the presentation layer (HTML). With TO 2.0, the presentation layer and the data layer will be split into two distinct applications. 

* Application #1 - TO API 2.0 built in Golang serves as a request-response message system expressed in JSON. It is responsible for fetching / processing data through publicly exposed endpoints. Presentation is no longer a concern of the server.

* Application #2 - TO UI 2.0 built in HTML, CSS, Javascript is responsible for handling the presentation and interaction with the data provided from the TO API. The TO UI is nothing more than one of potentially many API consumers. 

By seperating concerns between the 2 applications (UI presentation / markup (TO UI) and fetching / processing data (TO API)), parallel development efforts become achievable.

Optionally, a SPA (single page application) framework may be employed (i.e. AngularJS) to provide a better user experience. SPA applications load all the HTML, CSS and Javascript resources at once and don't rely on subsequent page loads or refreshes.

#### Conventions 
##### Database
1. Everything in the database is lowercase and snake_case
2. Tables are singular so ```servers``` not ```server```
3. Links (foreign keys) to other tables are with that table name. so ```server``` has a ```cachegroup``` column that links to ```cachegroup.id```, not a ```cachegroup_id``` column. **Note: this is pending the surrogate key decision**
4. All tables have a surrogate primary key called ```id``` (including the linking tables like ```profile_parameter```)
**Under review - Phil to create a "natural key" schema to see how that feels**
4. Need to decide on value of created_at and updated_at column

##### API 
See API section
##### Code
For the go server: all in with "golint and go vet" (even though some of those rules seem pedantic).

#### TODO / Don't forget:

##### Database / schema cleanup
[See details page](/Comcast/traffic_control/wiki/Traffic-Ops-v2-DB-Schema)

* Decide on customer app / system operator app split. Same App, different privs, or different app?
  * From that the user/role definitions will make sense

#### Open issues / Questions
* Come up with standard for ingesting and exporting data
  * Example: Import server csv `app/lib/ui/UploadServerCsv.pm`