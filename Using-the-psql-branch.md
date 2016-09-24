## Software Prerequisites

* Ensure that all migrations from master have been applied to the Traffic Ops database (when 1.8.x is available use 1.8.x instead as starting point)
* psql [PostgreSQL 9.5.4] (https://www.postgresql.org/download/)
* Install the [MySQL to PostgreSQL data migration tool -- pgloader 3.3.1](https://github.com/dimitri/pgloader)   
  (on a MAC with homebrew, just do `brew install pgloader` to install)
  

## Steps:
```$ git clone git@github.com:Comcast/traffic_control.git```

```$ cd traffic_control/traffic_ops/app```

Switch to the **psql** branch   
```$ git checkout psql```

Update your dependencies to include the Postgres DBIX library   
```$ carton```

Verify that your **traffic_ops/app/db/dbconf.yml** has the appropriate settings for the target postgres database that you want to create   

Example dbconf.yml:   

```
production:
driver: postgres
open: host=127.0.0.1 port=5432 user=to_user password=twelve dbname=traffic_ops_db sslmode=disable
```

Create the database user to associate the database to (default is 'to_user')   
```$ db/admin.pl createuser --env=production```

Create the database to (default is 'to_production')   
```$ db/admin.pl createdb --env=production ```

Run the pgloader to convert your database from MySQL to Postgres where **traffic_ops_db** is the name of both of
your old and new database   
```$ pgloader mysql://root@localhost/traffic_ops_db postgresql:///traffic_ops_db```

Run the goose migration to correct the database types to work with the latest Traffic Ops code   
```db/admin.pl upgrade --env=production```

##Congrats, welcome to Traffic Ops on Postgres!

## In case you screw up commands   
If needed 'deleteuser' will remove the user   
```$ db/admin.pl dropuser --env=production``` 

If needed 'dropdb' will drop the database   
```$ db/admin.pl dropdb --env=production```

