# Influx Servers

Defined InfluxDB Servers where collected metrics are stored.

## View

Configured Influx Servers are shown as table. This will appear every time you navigate from menu.

![influx servers list](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/InfluxServers/config_influx_servers_list.jpg)


## Add/Edit InfluxDB output databases

- **Add**: In the InfluxDB Servers list click on new button ![New Button](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Tables/new_button.JPG)

- **Edit**: In the desired item click the Edit button 

The Create/Modify form will show up:

![New button](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/InfluxServers/config_influx_servers_edit.jpg)

### Configuration Parameters

These are the following parameters, that let you create an HTTP based InfluxDB Connection

Config Parameter| Description
----------------|----------------
ID| Text String that uniquely identify the influxdb connection
Host| the hostname/IP to connect
Port| the port to connect
DB| the influxdb Database
User| the user which you need to login to the influx db
Password|a valid password
Retention Policy| the  database retention  policy
Timeout|
User Agent| HTTP user agent sent to the database backend ( useful to debug input data from de backend view), if not set the agent will send as user agent _snmpCollector-`<InstanceID>`_ (from the [general] config.toml section)
Description| some useful description to administrators

### Dummy Server 
On first execution , there is not any database configured, and anyway you could add devices and restart agent. In this  scenario a internal "dummy Server" is created to send data from all gathered devices, and finally this dummy server will discard them.

### The "default" Server
SnmpCollector is able to send its own stats to a InfluxDB , It will look for a influx-server  named "default" to use as output backend, if doesn't exist It will send over the Dummy Server.

(Pending define default and dummy influxservers)
