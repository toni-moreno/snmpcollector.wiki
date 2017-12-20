# Measurements
[Measurements](https://docs.influxdata.com/influxdb/v1.1/concepts/glossary/#measurement) are the basic Influxdb structure let us group series of the  same type/origin.

When data are gathered from  SNMP devices we can group them together as we wish when snmp data are scalar objects but is mandatory  group snmp tabular objects in the same measurement.

## View

Configured **Measurements** are shown as table. This will appear every time you navigate from menu.

![SNMP Metric List](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Measurements/config_measurements_list.JPG)

## Add/Edit Measurements

- **Add**: In the Measurements list click on new button ![New Button](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Tables/new_button.JPG)

- **Edit**: Click on Measurement edit's button ![Edit Button](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Tables/edit_button.JPG)

The Create/Modify form will show up:

![Create/Modify Measurements](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Measurements/config_measurements_edit.JPG)

### Configuration Parameters

Type of settings|Config Parameter| Description
----------------|----------------|----------------
Core settings|ID| Text String that uniquely identify the measurement recommended use the MIB Name prefixed/suffixed with some other string data we can easily identify (as manufacturer or model) that will help us to look in the Measurement config section, should be unique in the database
||Name|This will be the Measurement name created in the Database when sending data, will let us to query data with  "SELECT * from <Name>..."
Measurement settings|GetMode|<ul><li><strong>value</strong>: in  this mode you will be able to group arbitrary scalar metrics.</li><li><strong>(snmp Table) Direct Indexed Tag</strong>: in this mode you will be able to group tabular based data and the specified BaseIndex will give us the TAG name to identify any table row.</li><li><strong>(snmp Table) Indirect Indexed Tag </strong>: in  this mode you will  be able to group tabular based data but we need get TAG name from other table so will need 2 different OID's de IndexOID and de TagOID ( from other table)</li></ul>
||IndexOID| (only required for SNMP Table based data) The OID will be queried to get row Tag Values of the table.
||TagOID|(only required for SNMP indirect Tag based data) the OID will be queried to get TAG value names from other table.
||IndexTAG| (only required for SNMP Table based data) the tag name will be sent to distinguish among different rows.
||IndexTAGFormat|(only required for SNMP Table based data) enable custom format for TAGS based on parameters from values and indexes from IndexOID ( parameters as $IDX1 and $VAL1) or TagOID when measurement is defined as indirect indexes defined ( parameters $IDX2 and $VAL2). <br/> Default format is $VAL1 for direct indexed tables and $VAL2 for indirect indexed.<br/> example: `[$IDX1]-$VAL1` will be sent as tag a "[2]-eth2 (see IndexTagFormat below for more detailed info) "   
||IndexAsValue| (only required for SNMP Table based data) if true we will send TagValue direct from  the numeric Index (useful with tables without string names -- Some IBM disk arrays has this kind of tables--)
||Fields| A list of metricID which will be part of this measurement and what to do with the value.<br/><br/><ul><li><strong>Report always:</strong>in this mode the vale gathered for this Metric by the agent will be sent to the output db</li><li><strong>Never report:</strong>in this mode the value gathered for this metric will not be sent, it has sense when we need this value as a input parameter for computed metrics (metrics of type String-Eval) </li> <li><strong>Report if non zero:</strong>in this  mode the value is not sent if the result cooked or captured is `0`</li><ul>
Extra settings|Description|Some useful description to administrators

_**Notes**_:
We recommend to set all indexed metrics on a same measurement, this will reduce the polling time to create the index or filters.
### IndexTagFormat Definition

Enable user define a custom format for TAGS based on parameters from values and indexes from IndexOID or TagOID when measurement is defined as indirect indexes defined. 

Current variable inputs are only IDX1,VAL1 for direct indexed measurements and also IDX2,VAL2 when indirect indexed measurements.

To refer to these variables you could prepend a '$' to the variable name. If not definition exist,default format will be $VAL1 for direct indexed tables and $VAL2 for indirect indexed.

User can also take parts of each variable and apply transformation to get desired tag name by only use the following  syntax

`${VAR|SELECTOR|TRANSFORMATOR}`

* VAR : the variable source, could be referenced several times in the same definition
* SELECTOR: (by default the complete variable string) will select a bit of the VARIABLE, could be void string and the default value will be selected
* TRANSFORMATOR (by default STRING) will apply a transformation on the previously selected bit of variable, could be void string and the default value will be selected

$VAR will be equivalent to ${VAR|ALL|STRING} and also to ${VAR||}

#### defined selectors 
* __ALL__: complete string
* __DOT[X:Y]__ : splits variable in an array of numbers and select only from the Xth to the Yth value, if X is omitted 0 will be chosen , if  Y is omitted the last element on the splitted array will be chosen , in this mode DOT[0:] is equivalent to ALL. Counter always begins from 0 and both X and Y position will be included in the final selection
* __REGEX/regex-expression/substitution-expression/__: (since 0.7.3) Regex based Substitution pattern , each section is described in the following table

regex section|meaning
-------------|--------
 __regex-expresion__| could be any valid [golang based regular expressions](https://github.com/google/re2/wiki/Syntax). These regular expressions should have defined [capturing groups](http://www.regular-expressions.info/refcapture.html)<br/> __Limitation__:  we can not use the "\|" character because of this character would alter the `${VAR\|SELECTOR\|TRANSFORMATOR}` struct.  ( In the future would should improve syntax to avoid this limitation).
 __substitution-expression__| any string containing valid [back references](http://www.regular-expressions.info/refcapture.html) ie "\1, \2, \3, ..... etc", for previously defined capturing groups
 


#### Defined transformations 

* __STRING__ : return the selected value as an string
* __DEC2ASCII__: decode a dotted separated string with numbers as ascii bytes of a string ("100.101.102.97.117.108.116" will be "default")
 
#### Example

We can use inetCidrRouteIfIndex as example:
The following is the output from one row of the table with "snmpwalk".
````
IP-FORWARD-MIB::inetCidrRouteIfIndex.ipv4."0.0.0.0".0.2.0.0.ipv4."10.0.2.2" = INTEGER: 2
````
equivalent to that.(I've separated baseOID from Index)
````
BaseOID[1.3.6.1.2.1.4.24.7.1.7]+ INDEX[.1.4.0.0.0.0.0.2.0.0.1.4.10.0.2.2] = INTEGER: 2
````
when looking for index info here inetCidrRouteEntry (http://oid-info.com/get/1.3.6.1.2.1.4.24.7.1), we have found the following
```
INDEX {
inetCidrRouteDestType, ipv4(1), ipv6(2), ipv4z(3), ipv6z(4)) = 1
inetCidrRouteDest,	= 4 - 0.0.0.0
inetCidrRoutePfxLen,    = 0.2
inetCidrRoutePolicy,    = 0.0
inetCidrRouteNextHopType = 1
inetCidrRouteNextHop  = 4 -> 10.0.2.2
}
````
In this case we would like by example take RouteDest and RouteNextHop as IndexTAG with

```
${IDX1|DOT[2:5]|STRING} -> ${IDX1|DOT[12:15]|STRING}
````
this will equivalent to 
````
${IDX1|DOT[2:5]|} -> ${IDX1|DOT[12:15]|}
````
And the output result will be
````
0.0.0.0 -> 10.0.2.2
````
### Multi edit in Measurements

Multi edit has 2 options: Remove and Change property

1. Remove: Allows to remove all the selected items

2. Change property: Allows to change the selected property of all the selected items. The properties are the same defined in the configuration.

Property| Type| Options/Values
----------------|----------------|----------------
IndexTag| Input| Tag Name (string)
IndexAsValue| Selector| True/False

## Measurement configuration Examples

### A.Setting up Measurements with different report conditions:

Let's create a Measurement that includes  the following Metrics, indexed by ifName:

(TODO)...

> ### 1. Add needed metrics to get our new string eval metric:

> ID|FieldName|BaseOID|DataSrcType|ExtraData|GetRate|Scale|Shift|IsTag
> --|---------|-------|-----------|---------|-------|-----|-----|-----
> ifHCInUcastPkts|In.packets|.1.3.6.1.2.1.31.1.1.1.7|COUNTER64| |false|0|0|false
> ifHCInOctets|In.bytes|.1.3.6.1.2.1.31.1.1.1.6|COUNTER64| |false|0|0|false

