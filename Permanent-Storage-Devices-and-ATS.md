
We have seen problem with our R730XD installation in Non-RAID mode where removal of disk drive and a reboot would get into these conditions

- OS Drive would be wiped by ATS(/dev/sdy now becomes /dev/sdx)
- Cache Disks are getting wiped clean due to cache disk swapping ordre (sometime the whole cache!)

The goal is to make sure ATS not wiping clean the OS drive and/or cache drives.

This is based on this page : <http://run.tournament.org.il/target-based-persistent-device-naming/>

### Adding a script to create the /dev/disk/by-target symlink to /dev/sd*

/usr/local/sbin/detect_disk.sh

```
#!/bin/bash
# Written by Ez-Aton to assist with disk-to-port mapping
# $1 - disk device name
name=$1
name=${name##*/}
# Full disk
TGT_PATH=`/usr/bin/lsscsi | grep -w /dev/$name | awk '{print $1}' | tr -d ] | tr -d [`
if [ -z "$TGT_PATH" ]
then
	# This is a partition, so our grep fails
	name=`echo $name | tr -d [0-9]`
	TGT_PATH=`/usr/bin/lsscsi | grep -w /dev/$name | awk '{print $1}' | tr -d ] | tr -d [`
fi
echo "TGT_PATH=$TGT_PATH"
```

### Adding the 60-persistent-disk-ports.rules

This probably need some work. Not sure about the order of the 50-ats-rules vs this one. But somehow it works.

/etc/udev/rules.d/60-persistent-disk-ports.rules

```
# By Ez-Aton, based partially on the built-in udev block device rule
# forward scsi device event to corresponding block device
ACTION=="change", SUBSYSTEM=="scsi", ENV{DEVTYPE}=="scsi_device", TEST=="block", ATTR{block/*/uevent}="change"

ACTION!="add|change", GOTO="persistent_storage_end"
SUBSYSTEM!="block", GOTO="persistent_storage_end"

# skip rules for inappropriate block devices
KERNEL=="fd*|mtd*|nbd*|gnbd*|btibm*|dm-*|md*", GOTO="persistent_storage_end"

# never access non-cdrom removable ide devices, the drivers are causing event loops on open()
KERNEL=="hd*[!0-9]", ATTR{removable}=="1", SUBSYSTEMS=="ide", ATTRS{media}=="disk|floppy", GOTO="persistent_storage_end"
KERNEL=="hd*[0-9]", ATTRS{removable}=="1", GOTO="persistent_storage_end"

# ignore partitions that span the entire disk
TEST=="whole_disk", GOTO="persistent_storage_end"

# for partitions import parent information
ENV{DEVTYPE}=="partition", IMPORT{parent}="ID_*"

# Deal only with SAS disks
KERNEL=="sd*[!0-9]|sr*", ENV{ID_SERIAL}!="?*", IMPORT{program}="/usr/local/sbin/detect_disk.sh $tempnode", ENV{ID_BUS}="scsi"
KERNEL=="sd*|sr*|cciss*", ENV{DEVTYPE}=="disk", ENV{TGT_PATH}=="?*", SYMLINK+="disk/by-target/disk-$env{TGT_PATH}", OWNER="ats"
#KERNEL=="sd*|cciss*", ENV{DEVTYPE}=="partition", ENV{ID_SERIAL}!="?*", IMPORT{program}="/usr/local/sbin/detect_disk.sh $tempnode"
KERNEL=="sd*|cciss*", ENV{DEVTYPE}=="partition", ENV{ID_SERIAL}=="?*", IMPORT{program}="/usr/local/sbin/detect_disk.sh $tempnode", SYMLINK+="disk/by-target/disk-$env{TGT_PATH}p%n"

ENV{DEVTYPE}=="disk", KERNEL!="xvd*|sd*|sr*", ATTR{removable}=="1", GOTO="persistent_storage_end"
LABEL="persistent_storage_end"
```

### Change the profile parameters

```
Drive_Prefix=/dev/disk/by-target/disk-
Drive_Letters=0:0:0:0,0:0:1:0,0:0:2:0,0:0:3:0,0:0:4:0,0:0:5:0,0:0:6:0,0:0:7:0,0:0:8:0,0:0:9:0,0:0:10:0,0:0:11:0,0:0:12:0,0:0:13:0,0:0:14:0,0:0:15:0,0:0:16:0,0:0:17:0,0:0:18:0,0:0:19:0,0:0:20:0,0:0:21:0,0:0:22:0,0:0:23:0
```

### Applying configuration

```
[root@psp6cdatsec06 ~]# /opt/ort/traffic_ops_ort.pl badass warn https://cdn1cdcms01.coxlab.net chs:w@term@rk
Sat Feb 27 20:39:54 UTC 2016
Version of this script: 0.53c
WARN Sleeping for 3 seconds: ...
ERROR Deleting directories older than 1456000794
ERROR Lines for /opt/trafficserver/etc/trafficserver//storage.config from Traffic Ops do not match file on disk.
ERROR Config file storage.config line only on disk :    /dev/sda volume=1
ERROR Config file storage.config line only on disk :    /dev/sdb volume=1
ERROR Config file storage.config line only on disk :    /dev/sdc volume=1
ERROR Config file storage.config line only on disk :    /dev/sdd volume=1
ERROR Config file storage.config line only on disk :    /dev/sde volume=1
ERROR Config file storage.config line only on disk :    /dev/sdf volume=1
ERROR Config file storage.config line only on disk :    /dev/sdg volume=1
ERROR Config file storage.config line only on disk :    /dev/sdh volume=1
ERROR Config file storage.config line only on disk :    /dev/sdi volume=1
ERROR Config file storage.config line only on disk :    /dev/sdj volume=1
ERROR Config file storage.config line only on disk :    /dev/sdk volume=1
ERROR Config file storage.config line only on disk :    /dev/sdl volume=1
ERROR Config file storage.config line only on disk :    /dev/sdm volume=1
ERROR Config file storage.config line only on disk :    /dev/sdn volume=1
ERROR Config file storage.config line only on disk :    /dev/sdo volume=1
ERROR Config file storage.config line only on disk :    /dev/sdp volume=1
ERROR Config file storage.config line only on disk :    /dev/sdq volume=1
ERROR Config file storage.config line only on disk :    /dev/sdr volume=1
ERROR Config file storage.config line only on disk :    /dev/sds volume=1
ERROR Config file storage.config line only on disk :    /dev/sdt volume=1
ERROR Config file storage.config line only on disk :    /dev/sdu volume=1
ERROR Config file storage.config line only on disk :    /dev/sdv volume=1
ERROR Config file storage.config line only on disk :    /dev/sdw volume=1
ERROR Config file storage.config line only on disk :    /dev/sdx volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:0:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:10:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:11:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:12:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:13:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:14:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:15:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:16:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:17:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:18:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:19:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:1:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:20:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:21:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:22:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:23:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:2:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:3:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:4:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:5:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:6:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:7:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:8:0 volume=1
ERROR Config file storage.config line only in TrOps:    /dev/disk/by-target/disk-0:0:9:0 volume=1
ERROR Creating backup of file on disk for storage.config.
ERROR Creating backup of file in TrOps for storage.config.
ERROR Lines for /etc/udev/rules.d//50-ats.rules from Traffic Ops do not match file on disk.
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sda", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdb", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdc", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdd", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sde", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdf", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdg", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdh", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdi", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdj", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdk", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdl", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdm", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdn", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdo", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdp", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdq", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdr", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sds", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdt", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdu", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdv", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdw", OWNER="ats"
ERROR Config file 50-ats.rules line only on disk :      KERNEL=="sdx", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:0:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:10:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:11:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:12:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:13:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:14:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:15:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:16:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:17:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:18:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:19:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:1:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:20:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:21:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:22:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:23:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:2:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:3:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:4:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:5:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:6:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:7:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:8:0", OWNER="ats"
ERROR Config file 50-ats.rules line only in TrOps:      KERNEL=="disk/by-target/disk-0:0:9:0", OWNER="ats"
ERROR Creating backup of file on disk for 50-ats.rules.
ERROR Creating backup of file in TrOps for 50-ats.rules.
ERROR Copying /tmp/ort/1456605594/trafficserver/config_trops/storage.config to /opt/trafficserver/etc/trafficserver//storage.config
ERROR Copying /tmp/ort/1456605594/trafficserver/config_trops/50-ats.rules to /etc/udev/rules.d//50-ats.rules
Use of uninitialized value in concatenation (.) or string at /opt/ort/traffic_ops_ort.pl line 1947.
Use of uninitialized value in concatenation (.) or string at /opt/ort/traffic_ops_ort.pl line 1947.
ERROR Copying /tmp/ort/1456605594/trafficserver/config_trops/storage.config to /opt/trafficserver/etc/trafficserver//storage.config
ERROR Copying /tmp/ort/1456605594/trafficserver/config_trops/50-ats.rules to /etc/udev/rules.d//50-ats.rules
ERROR ATS configuration has changed, trafficserver needs to be restarted.
ERROR Trying to restart trafficserver.
ERROR trafficserver restarted successfully.
```

### Traffic Server started fine

```
[root@psp6cdatsec06 ~]# tail -1000 /opt/trafficserver/var/log/trafficserver/diags.log  | grep -v _Rec
[Feb 27 20:41:36.668] Server {0x2b9269d84060} NOTE: cache clustering disabled
[Feb 27 20:41:36.695] Server {0x2b9269d84060} NOTE: ip_allow.config updated, reloading
[Feb 27 20:41:36.710] Server {0x2b9269d84060} NOTE: cache clustering disabled
[Feb 27 20:41:36.712] Server {0x2b9269d84060} NOTE: logging initialized[3], logging_mode = 3
[Feb 27 20:41:36.712] Server {0x2b9269d84060} NOTE: loading plugin '/opt/trafficserver/libexec/trafficserver/astats_over_http.so'
[Feb 27 20:41:36.712] Server {0x2b9269d84060} NOTE: loading plugin '/opt/trafficserver/libexec/trafficserver/cacheurl.so'
[Feb 27 20:41:36.712] Server {0x2b9269d84060} NOTE: loading plugin '/opt/trafficserver/libexec/trafficserver/header_rewrite.so'
[Feb 27 20:41:36.713] Server {0x2b9269d84060} NOTE: loading plugin '/opt/trafficserver/libexec/trafficserver/regex_revalidate.so'
[Feb 27 20:41:36.713] Server {0x2b9269d84060} NOTE: loading plugin '/opt/trafficserver/libexec/trafficserver/remap_stats.so'
[Feb 27 20:41:36.714] Server {0x2b9269d84060} NOTE: loading SSL certificate configuration from /opt/trafficserver/etc/trafficserver/ssl_multicert.config
[Feb 27 20:41:36.961] Server {0x2b9269d84060} NOTE: traffic server running
[Feb 27 20:41:39.617] Server {0x2b9271514700} NOTE: cache enabled
```