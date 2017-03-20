# Runtime Options

SNMPCollector has an embedded online device state and data measurement viewer, which help us to monitor how data has been gathered for each device.
On the device list you will see if device is active ![devactive](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/active_button.JPG) or have been stoped ![devnotactive](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/desactived_button.JPG) by the administrator. You can also see if there is any connectivity problems ![notconnected](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/notConnected_button.JPG)

![Device List](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/runtime_device_list.jpg)

On the eye icon you will see both state and number of measurements/metrics configured on that device 

![Device Basic Stats](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/runtime_device_list_host_info.jpg)

## System description

![Host Info](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/runtime_device_info_operations.JPG)

## Runtime Operations

Operation|Description
---------|-----------
SNMP State | Enable or disable online the selected SNMP Device
SNMP Debug | Enable or disable SNMP Debugging
Log Level | Change Log level online
Force Flt Update | Force filter update on the next poll
Download Log File | Download the log file related with device

## Measurement online data

![Meas Online data](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/runtime_device_measurement_data_explorer.jpg)

![Meas Detailed Info](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Runtime/runtime_device_data_tooltip_detail.jpg)
