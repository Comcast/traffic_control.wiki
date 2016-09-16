## Prerequisites:

1. All migrations from master have been applied to the Traffic Ops database (when 1.8.x is available use 1.8.x instead as starting point)
2. psql (PostgreSQL) 9.5.4
3. Install [MySQL to PostgreSQL data migration tool](https://github.com/dimitri/pgloader)

## Steps:

```1. git checkout psql```

```2. cd traffic_control/traffic_ops/app```

```3. db/admin.pl dropdb```

```4. db/admin.pl createdb```

```5. pgloader mysql://root@localhost/to_development postgresql:///to_development```

```6. delete goose_db_version table in postgres```

```7. db/admin.pl upgrade (to revert the data types back to mysql types per db/migrations/fix_column_types.sql)```

```8. db/admin.pl --env=test dropdb```

```9. db/admin.pl --env=test createdb```

```10. db/admin.pl --env=test reset (to reset to_test based on create_tables.sql)```

```11. db/admin.pl --env=integration dropdb```

```12. db/admin.pl --env=integration createdb```

```13. db/admin.pl --env=integration reset (to reset to_integration based on create_tables.sql)```

## Test:

```1. cd traffic_control/traffic_ops/app```

```2. prove -qrp t (run unit tests)```

```3. prove -qrp t_integration (run integration tests)```

```4. bin/start.pl and open localhost:3000```

