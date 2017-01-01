# Intro to SnmpCollector 

## What is SnmpCollector

SnmpCollector is an Open Source tool an  is full featured Generic SNMP data collector with Web Administration Interface witch has as main goal simplify  the configuration for getting data from any  device witch snmp protocol support and send resulting data to a influxdb.

The main goal of the snmpcollector develo

## Features

These are the features for the snmp agent and the webui embedded tool

### SNMP Agent Features

* SNMP versions 1, 2/2c, 3
* Support for gather any SNMP (ASN.1) data type.
* Support for pre-process incremental counters to difference or/and rate conversion
* Support for pre-process gathered STRINGS to get any sub-string as integer
* Support for Online Post Process data from previously gathered data 
* Gather of SNMP Scalar an Tabular values.
* Support for filtering table rows, based on snmp data conditions (OIDConditions)
* Support for table row filtering,based on fixed rules (fileConditions) 
* Support for Overide column aliases with custom labels
* Send self monitoring stats to any influxdb 
* Support for Influxdb > 1.0
* SQLite/MySQL SQL based configuration 
* influxdb complete customized  measurements,field and tag names

### WebUI Features

* Complete configuration Interface for all objects
* Snmp web console as snmpget/snmpwalk replacement
* Automatic snmp conectivity check
* Online Runtime data viewer for all gathered metrics.
* Online Configuration reload
* Online device activation/deactivation , and log 
* REST API support

# Installation 

Head to and download the latest release.

Debian | RedHat
-------|--------
[deb](http://snmpcollector-rel.s3.amazonaws.com/builds/snmpcollector_latest_amd64.deb)|[rpm](http://snmpcollector-rel.s3.amazonaws.com/builds/snmpcollector-latest-1.x86_64.rpm)

If you have any problems please open issue to the snmpcollector

# Configuration 

## 1.- Main configuration 

Default config file  /etc/snmpcollector/config.toml

````toml
############################
# General Config
############################

[general]
 # InstanceID will be a string identifying the collector , It will be useful when
 # more than one running on the same server, this ID will be shown in the WebUI.
 instanceID = "WAN Communicactions"
 # datadir set the directory where the data will be placed , also sqlite db if set as db engine
 # if not set the default datadir will be placed in the configuration directory
 # datadir = "/var/lib/snmpcollector"

 # there are as many logs as devices configured
 # logdir set the Directory path for each device individual log, default is /var/log/snmpcollector
 # logdir = "/var/log/somelogpath"
 # NOTE: main process log is now sent to standard output 
 # logLevel set the main process log level
 # valid values: panic,fatal,error,warn,info,debug
 logLevel = "warn"

 ############################
 # DataBase Config
 ############################

[database]
 #type sets the sql backend , valid values sqlite3,mysql
 type = "sqlite3"
 # these parameters are only for mysql
 # host = 127.0.0.1:3306
 # user = "root"
 # password = ""
 # name sets the database name
 name = "snmpcollector"
 # sqllogfile sets the name for a file in the log/ directory where sql backend will write all SQL transactions
 # sqllogfile = "sql.log"
 # debug adds extra verbosity to the SQL log
 debug = false

############################
# Self Monitorig Config
############################
#config for sending self monitoring metrics to our default influx db
# Sent Measurements will be <prefix>selfmon_gvm with the following fields
# runtime_goroutines
# *mem.alloc
# *mem.mallocs
# *mem.frees
# *gc.total_pause_ns
# *memory.heap
# *gc.pause_per_second
# *gc.pause_per_interval
# *gc.gc_per_second
# *gc.gc_per_interval

[selfmon]
 #enable true/false enable/disable self monitoring
 enabled = true
 #send data Frequency
 freq = 60
 #prefix for measurement naming
 prefix = ""
 #adds extra tags to the measurement config should be set as a csv - tag=value1,tag2=value2,...,tagN=valN
 extratags = [ "instance=snmpcollector01" ]

############################
# Embedded WebServer Config
############################

[http]
 #port where webserver will listen waiting for connections
 port   = 8090
 #Admin credentials to access to the SnmpCollector agent
 adminuser = "adm1"
 adminpassword = "adm1pass"
 #When more than one instance you will need customize the cookie_id allowing navigate to all instances
 cookieid ="my_instance_cookie"
````
 
## 1- Adding Influxdb output databases

## 2- Defining Metrics 

Config Parameter| Description
----------------|----------------
id| Text String that uniquely identify the metric recommended use the MIB Name, should be unique in the database
fieldName | set the "field" name inside a Influx measurement, could be the same of id or not, should be unique inside the measurement where the metric will be sent.
isTag|If true data will be sent as a Influxdb "TAG". (default is false)
baseOID|Snmp OID for this metric ( could be the base OID when it belongs to a snmp indexed table), could not be set only if datasrctype is of type "String Eval".
DataSrcType|Origin data type could be one of these:<br/><ul><li>(SNMP Asn1 Type) Gauge</li><li>(SNMP Asn1 Type) Gauge32</li><li>(SNMP Asn1 Type) Integer</li><li>(SNMP Asn1 Type) Integer32</li><li>(SNMP Asn1 Type) UInteger32</li><li>(SNMP Asn1 Type) Counter-32</li><li>(SNMP Asn1 Type) Counter-64 [compute increments]</li><li>(SNMP Asn1 Type) TimeTicks [translate to seconds]</li><li>(SNMP Asn1 Type) OctetString</li><li>(SNMP Asn1 Type) String</li><li>(SNMP Asn1 Type) IPAddress</li><li>(Internal) Hardware Address (MAC)</li><li>(Internal) String Parser</li><li>(Internal) Evaluated Expression [Computed data]</li></ul>
ExtraData| data needed to special data types as String Eval(evaluated expression needed) or String Parser(regex needed)
GetRate| Only useful on  counter types , if true value sent will be the computed difference and after divided by the number of elapsed seconds between snmp calls
Scale| if set (as a floating point value) computed data will be scaled before sent.
Shift| if set (as a floating point value) computed data will be shifted before sent.
Description | any useful discretion to understand data gathered for this metric ( recommended place here units of the measurement).

The SnmpCollector Metric engine computes all its data and sent them as floating point values to the database, except for tags that will be sent as text strings

## 3- Defining Measurements

## 4- Defining Measurement Groups

## 5- Defining Measurement Filters

## 6- Defining Snmp Devices


