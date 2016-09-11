## The below links may be stale. Use the [Traffic Control 3](Traffic Control 3) pages for new features and plans after the Postgres migration

###Initial Ideas for Traffic Stats 2.0.  
_This list is considered a work in progress; feel free to add to it._

**All IPv6**
- Use IPv6 for all communication; overall design goal of TC 2.0

**Better HTTPS support**
- Remove the need for httpd proxy

**Generic Input interface.**
- Provide a way for other programs to write data to InfluxDb via Traffic Stats

**High Availability**
- Traffic Stats currently runs on a single machine.  We need a HA solution possibly using RAFT or hot/cold.

**Easier configuration**
- Make it easier to configure of all components possibly via better/tighter integration with Traffic Ops.

**Integrate more stats**
- Store stats from Traffic Router, Traffic Monitor, Traffic Ops, etc.

**Backups**
- Provide a mechanism in Traffic Stats to backup data.  Possibly a job that runs on cron or some other means.

**Long Term storage**
- Figure out the feasibility and changes necessary to store data for at least 3 years

**Easier way to create ad-hoc graphs**
- May be a function of Grafana/Chronograf

**Explore Influx TICK stack**
- See what other pieces we want to integrate


config servers in config file, then TO

try multiple traffic monitors

fancy connect string. (all servers in cluster).

remove seelog.xml
