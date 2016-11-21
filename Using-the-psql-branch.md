## Software Prerequisites

* Ensure that all migrations from master have been applied to the Traffic Ops database (when 1.8.x is available use 1.8.x instead as starting point)
* psql [PostgreSQL 9.6.0] (https://www.postgresql.org/download/) - [Release] (https://www.postgresql.org/about/news/1650/)
* Install the [MySQL to PostgreSQL data migration tool -- pgloader 3.3.1](https://github.com/dimitri/pgloader)   
  (on a MAC with homebrew, just do `brew install pgloader` to install)
  

## Steps:
```$ git clone git@github.com:Comcast/traffic_control.git```

```$ cd traffic_control/traffic_ops/app```

Switch to the **psql-rebase** branch   
```$ git checkout psql-rebase```

Update your dependencies to include the Postgres DBIX library   
```$ carton```

Verify that your **traffic_ops/app/db/dbconf.yml** has the appropriate settings for the target postgres database that you want to create   

Example dbconf.yml:   

```
production:
driver: postgres
open: host=127.0.0.1 port=5432 user=traffic_ops password=twelve dbname=traffic_ops sslmode=disable
```

Create the database user to associate the database to (default is 'to_user')   
```$ db/admin.pl createuser --env=production```

Create the database to (default is 'to_production')   
```$ db/admin.pl createdb --env=production ```

Run the pgloader to convert your database from MySQL to Postgres where **traffic_ops_db** is the name your old database and **traffic_ops** is the name of your new database.

**NOTE: The new database name has been renamed to traffic_ops to follow Postgres convention and allow for ease of use**

```$ pgloader --cast 'type tinyint to smallint drop typemod' --cast 'type varchar to text drop typemod' --cast 'type double to numeric drop typemod' mysql://root:passwd@localhost/traffic_ops_db postgresql:///traffic_ops```

Note, if you get this error (think it happens on newer MySQL versions): 

```
$ pgloader --cast 'type tinyint to smallint drop typemod' mysql://root:passwd@localhost/to_development postgresql:///to_development
2016-09-24T18:24:19.057000+01:00 LOG Main logs in '/private/tmp/pgloader/pgloader.log'
2016-09-24T18:24:19.060000+01:00 LOG Data errors in '/private/tmp/pgloader/'
An unhandled error condition has been signalled:
   MySQL Error [1055]: "Expression #6 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'information_schema.rc.UPDATE_RULE' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by"

$
```

use http://stackoverflow.com/questions/23921117/disable-only-full-group-by to fix (the my.cnf change worked for me, it's not there in MAC/homebrew, just create it and restart MySQL)

Run the sql script to correct the database types to work with the latest Traffic Ops code. For example: 

```psql -Utraffic_ops -h172.18.0.1 -p5432 traffic_ops < traffic_ops/app/db/convert_data_types.sql```

##Congrats, welcome to Traffic Ops on Postgres!

## In case you screw up commands   
If needed 'deleteuser' will remove the user   
```$ db/admin.pl dropuser --env=production``` 

If needed 'dropdb' will drop the database   
```$ db/admin.pl dropdb --env=production```

