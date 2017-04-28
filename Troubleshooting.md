# Review Logs

snmpcollector has a complete set of log files to review all what is happening while gathering snmp data from our infrastructure. All logs are located in the same directory LOG_DIR.

Default LOG_DIR is at `/var/log/snmpcollector` if snmpcollector has been installed with  debian and redhat based packages. is  at `/opt/snmpcollector/log` in docker and always can be set with -log option  passed to the snmpcollector binary.

If installed with debian/redhat packages you can also tune this parameters in these files

* rpm /etc/sysconfig/snmpcollector
* deb /etc/default/snmpcollector

### Main agent logs

`$LOG_DIR/snmpcollector.log`

Show basic initialisation process and the result of runtime administration from the web ui
Default Level: set in the main config.toml file under the general section
Supported Levels:  panic,fatal,error,warn,info,debug
Can be changed online?: no

### HTTP access logs

`$LOG_DIR/http_access.log`

Show us all http access request the result and response time. This log has not levelling support

### Device specific logs

`$LOG_DIR/<device_id>.log`

This is the main log when you if you have problems with only a set of devices and only under certain conditions.

Default Level: set in the device configuration section on the configuration database
Supported Levels:  panic,fatal,error,warn,info,debug
Can be changed online?: yes in the runtime webui

### SNMP debug logs

`$LOG_DIR/snmpdebug_<device_id>_<measurement_id>.log`

This log is disabled by default and can be enabled online on the webui , when stabilising snmp links with remote devices snmpcollector has one link by measurement. When enabling snmpdebug log each measurement on the device will create a new file with snmp protocol related debug. This debug will help us to review connection and or snmp protocol related problems.

### SQL debug log

`$LOG_DIR/sql.log`

This log is disabled by default.

Default Level: set in the main config.toml file under the general section
Supported Levels:  on/off ( debug = true /  debug = false)
Can be changed online?: no

# Review Device statistics

