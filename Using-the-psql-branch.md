## Software Prerequisites

* Ensure that all migrations from master have been applied to the Traffic Ops database (when 1.8.x is available use 1.8.x instead as starting point)
* psql [PostgreSQL 9.5.4] (https://www.postgresql.org/download/)
* Install the [MySQL to PostgreSQL data migration tool](https://github.com/dimitri/pgloader)   
  (Mac users) Homebrew:  ```brew install pgloader```

## Steps:
```$ git clone git@github.com:Comcast/traffic_control.git```

```$ cd traffic_control/traffic_ops/app```

```$ git checkout psql```

```$ carton```

```$ db/admin.pl createuser```

```$ db/admin.pl dropdb```

```$ db/admin.pl createdb```

```$ pgloader mysql://root@localhost/to_development postgresql:///to_development```


