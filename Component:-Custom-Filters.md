# Custom  Filters
Create a filter directly from OID queries on related SNMP Device and related Measurement.

## View

Configured **Custom Filters** are shown as table. This will appear every time you navigate from menu.

![Custom Filter List](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/CustomFilters/customfilter_overview.JPG)

## Add/Edit Custom Filters

- **Add**: In the OID Conditions list click on new button ![New Button](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Tables/new_button.JPG)

- **Edit**: Click on OID Condition edit's button ![Edit Button](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/Tables/edit_button.JPG)

A modal will shown up with some steps that the user must complete:

### 1. Select related SNMP Device:

Select the `SNMP Device` to do the query:

![Select Device](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/CustomFilters/customfilter_new_modal_init.JPG)

### 2. Select related Measurement:

If it has connection available, select the Measurement Group and Measurement to load the indexed OID:

![Connection data panel](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/CustomFilters/customfilter_connectiondata_panel.JPG)

### 3. Select values

Click on `Send Query` button and query values will shown. After that, the user can add values from query result and from custom values:
#### a. Query Result
Select the values on the checkbox

![Query Result](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/CustomFilters/customfilter_queryresult_panel.JPG)

#### b. Custom Values

Click on `Add Values` and Custom values form will appear:

![Query Result](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/CustomFilters/customfilter_customitems_panel.JPG)


### Configuration Parameters

 Config Parameter| Description
----------------|----------------
ID| Text String for each
Description| The measurement on which filter could be applied if selected in the device.
Items| Items to filter <ul><li>TagID - Value to filter</li><li>Alias to apply on filter</li></ul>


### Creating Measurement Filter

Once a Custom Filter is added, the user can create a new Measurement Filter and assign the related Measurement and Custom filter to it

![Meas Filter](https://github.com/toni-moreno/snmpcollector/blob/gh-pages/images/webUI/CustomFilters/customfilter_newfilter_filled.JPG)

## Examples

### A.Setting up Measurements with different report conditions:

Let's create a Measurement that includes  the following Metrics, indexed by ifName:

(TODO)...

> ### 1. Add needed metrics to get our new string eval metric:

> ID|FieldName|BaseOID|DataSrcType|ExtraData|GetRate|Scale|Shift|IsTag
> --|---------|-------|-----------|---------|-------|-----|-----|-----
> ifHCInUcastPkts|In.packets|.1.3.6.1.2.1.31.1.1.1.7|COUNTER64| |false|0|0|false
> ifHCInOctets|In.bytes|.1.3.6.1.2.1.31.1.1.1.6|COUNTER64| |false|0|0|false

